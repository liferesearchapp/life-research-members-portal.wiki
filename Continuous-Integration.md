# Continuous Integration

Every pull request, and every push to `main`, runs the workflow in
[`.github/workflows/ci.yml`](https://github.com/liferesearchapp/life-research-members-portal/blob/main/.github/workflows/ci.yml).

This page describes what runs, what each check actually catches, and where the tests live. For
manual test procedures, see [[Testing and Migration Guide|Testing-and-Migration-Guide]] — the two
are complementary: this page is about what a machine verifies on every change.

**Figures below reflect `main` at the time of writing.** They are the kind of number that drifts,
so treat the counts as orientation and the commands as the source of truth: `npm run test` prints
the current totals in a few seconds.

---

## At a glance

| Job | Needs a database? | Typical time | What it protects |
|---|---|---|---|
| `check` | no | ~2m 25s | Types, lint, unit tests, coverage floors, report specs, production build |
| `reporting-integration` | yes — SQL Server 2022 service container | ~1m 10s | That the reporting metrics return the right numbers against a real database |

Both jobs run in parallel and both are **required status checks** in the `Daniel Rules` ruleset,
alongside one approving review. Direct pushes and force-pushes to `main` are blocked, so the only
way a change reaches `main` is green CI plus a review.

A concurrency group cancels an in-progress run when new commits are pushed to the same branch, so
a busy pull request does not queue up stale runs.

---

## Job 1: `check`

No database. Everything here runs against the checkout alone.

| Step | Command | What it catches |
|---|---|---|
| Install dependencies | `npm ci` | A `package-lock.json` out of sync with `package.json`. Also runs `prisma generate` via `postinstall`. |
| Generate Next type declarations | writes a minimal `next-env.d.ts` | `next-env.d.ts` is git-ignored and only written when Next runs, so a clean checkout cannot resolve `*.png` imports without it. Without this step the typecheck fails on a fresh clone but passes locally — a confusing class of "works on my machine". |
| Typecheck | `npx tsc --noEmit` | Type errors anywhere, including in tests and scripts. |
| Lint | `npm run lint` | ESLint (`eslint-config-next`) warnings and errors. |
| Unit tests with coverage | `npm run test:coverage` | The suite below, and the coverage floors. |
| Upload coverage report | artifact `coverage`, kept 14 days | Nothing by itself. Uploaded even when the run fails, which is when someone wants to open the HTML report. |
| Reporting spec validation | `npm run reporting:validate` | A report tile pointing at a metric that does not exist, or one of the wrong shape. |
| Reporting fold rules | `npm run reporting:fold` | The donut "Other" folding rules. |
| Production build | `npm run build` | Anything that only breaks in a real Next build: bad imports, server code pulled into a client bundle, failed static generation. |

---

## Job 2: `reporting-integration`

Stands up `mcr.microsoft.com/mssql/server:2022-latest` as a service container and exercises the
reporting layer against it.

This job exists because **metric correctness lives in SQL, not in TypeScript**. The unit tests mock
Prisma, so they structurally cannot see a regression in a query. These assertions compute ground
truth with *independent* queries — counting join tables directly rather than through the metrics'
own filters — so a metric cannot pass by agreeing with itself.

| Step | Command | Notes |
|---|---|---|
| Create database and push schema | `npm run db:push -- --accept-data-loss`, retried | `prisma db push` creates the SQL Server database itself, so no `sqlcmd` step is needed. Retrying it **is** the readiness probe: SQL Server accepts TCP connections before it has finished recovering its system databases, so a health check that only probes the port passes too early. |
| Audit log integrity | `npm run audit:check` | Applies the audit migration on top of the `db push` schema (which proves the two definitions agree), writes an event through Prisma, and confirms the table refuses `UPDATE` and `DELETE` while the documented purge works. Append-only is a property of the database, and `tests/api/audit.test.ts` mocks Prisma, so nothing else can check it. |
| Seed the fixture | `npm run db:seed` | Deterministic (fixed-seed PRNG), so CI and a laptop produce identical numbers. |
| Institute report parity and assertions | `npm run reporting:parity` | Every institute metric, the corrected-vs-Power BI delta, institute isolation, and that every declared table column key exists in what its metric returns. |
| Cross-institute report assertions | `npm run reporting:admin` | Every super-admin metric, plus cross-filtering: selecting an institute or a login-recency bucket must scope the whole page. |

### The fixture

`src/reporting/scripts/seed-test-db.ts` builds 4 institutes — `alpha` (rich), `beta`, `gamma`
(inactive), `delta` (empty) — with 60 members, 180 products, 45 grants, 35 events, 50 supervisions
and 25 organizations.

It is shaped to expose specific bugs rather than to look realistic: some products have no
registered author, some grants no involved member, some supervisions no principal supervisor.
Those are precisely the rows the old Power BI count dropped silently, so a regression toward the
old behaviour shows up as a failing assertion rather than as a plausible-looking number.

---

## The test suite

**101 tests across 15 files**, run by [Vitest](https://vitest.dev) in two projects, because the
suites need different globals:

| Project | Files | Environment |
|---|---|---|
| `node` | `tests/**/*.test.ts`, `src/**/*.test.ts` | node |
| `components` | `tests/**/*.test.tsx` | jsdom, via `tests/setup/jsdom-setup.ts` |

Run one project on its own with `npm run test -- --project components`.

### Where the tests are, and what they cover

| File | Tests | Covers |
|---|---|---|
| `tests/api/all-lists-auth.test.ts` | 16 | Every `all-*` list endpoint authenticates and scopes to the caller's institute |
| `src/utils/member-search.test.ts` | 12 | Member search matches across the English *and* French fields (faculty, member type, keyword, about-me, problem), case-insensitively, with any-word behaviour for multi-word queries |
| `tests/api/audit.test.ts` | 10 | The audit wrapper: what it records, that refusals and thrown handlers are still recorded, that a failed log write does not fail the request, and that it leaves the response object alone |
| `tests/api/method-allowed.test.ts` | 8 | The HTTP-method gate: 405s, the `Allow` header, HEAD/GET, case handling |
| `tests/components/nav-menu.test.tsx` | 8 | The navbar rendered in a DOM: links, French labels, loading state, active-route detection |
| `tests/nav/nav-items.test.ts` | 7 | The role-to-menu mapping, as pure logic |
| `tests/api/public-projections-pii.test.ts` | 7 | One test per public Prisma projection asserting it exposes no address, phone, login or `is_super_admin` field, plus a check that nested public relations use only the shared safe member shape |
| `tests/api/route-authorization.test.ts` | 9 | **Architecture tests** — see below |
| `tests/api/all-members-auth.test.ts` | 6 | `all-members` requires authentication and institute access |
| `tests/api/require-institute-access.test.ts` | 5 | The shared institute-access guard |
| `tests/api/delete-account.test.ts` | 4 | Account deletion: the final super admin cannot be removed, concurrent deletions serialize so one survives, a target promoted mid-deletion is re-checked, and a transaction conflict is retried |
| `tests/api/grant-super-admin.test.ts` | 4 | Only a super admin can promote; wrong verbs are refused before authenticating |
| `tests/api/update-last-login.test.ts` | 3 | `last_login` is stamped on POST, and refused on GET |
| `tests/api/grant-admin.test.ts` | 1 | Granting institute admin assigns an administrator without creating a member or a membership |
| `tests/components/environment.test.tsx` | 1 | Smoke test for the jsdom project itself, so "infra broken" is distinguishable from "component broken" |

### Architecture tests

`tests/api/route-authorization.test.ts` is worth understanding separately. Rather than one test per
route, it scans all **83 files** under `src/pages/api/**` and asserts three properties that would
otherwise decay the moment they depend on someone remembering:

1. **Every route gates access, or is explicitly listed as public.** 64 routes are guarded; 19 are on
   an allowlist that pairs each path with the reason it is safe to expose (public profile
   projections, the PII-free landing-page counts, and reference lookups that populate dropdowns).
   Making a route public is therefore a deliberate, reviewable act rather than an oversight.
2. **Every route declares the HTTP methods it accepts, as the first statement of its handler.** A
   method check that runs after a query has already been issued protects nothing. It also asserts
   the declared verbs are real and unduplicated, and that no hand-rolled `req.method !==` check
   survives, so there is one mechanism rather than two that can drift.

3. **Every route that mutates, or serves personal data, is audited.** 47 routes are wrapped in
   `withAudit`: the 40 that change state, the 6 `private` routes that serve personal data, and the
   sign-in stamp. It also asserts the reverse — that plain reference reads are *not* audited, since
   a row per dropdown fetch would bury the rows that matter — and that each audited route names its
   action after its own path, so actions stay unique and greppable.

Currently declared: 43 `GET`, 21 `PATCH`, 10 `PUT`, 7 `DELETE`, 3 `POST` (one route accepts both
`GET` and `POST`).

The payoff is that a route added next year cannot silently skip either property — CI fails, and the
failure message says exactly what to add.

---

## Coverage

`npm run test:coverage` writes `coverage/` (HTML, lcov, json-summary) and **enforces floors**.

| Metric | Current | Floor |
|---|---|---|
| Statements | 37.02% (354/956) | 31% |
| Lines | 37.02% | 31% |
| Branches | 81.81% (144/176) | 76% |
| Functions | 47.91% (23/48) | 37% |

**The number is deliberately not a whole-repo figure.** Measured across everything, coverage is
about 3.5% — a figure made of 200-plus React components with no tests, two one-off migration
scripts, and the reporting metrics that the SQL job verifies instead. A number like that cannot
move and cannot gate anything.

So coverage is scoped to the logic that can be unit-tested without a DOM (`src/utils/**/*.ts` and
`src/components/navbar/**`), and every exclusion in `vitest.config.mts` names what verifies that
area instead:

| Excluded | Verified instead by |
|---|---|
| `**/*.tsx` outside the navbar | nothing yet — the scope grows as components gain tests |
| `src/pages/api/**` | the architecture test above, which covers all 83 routes structurally |
| `prisma/helpers.ts` | `public-projections-pii.test.ts`, which asserts on its contents |
| `src/reporting/**` | the `reporting-integration` job, against a real database |

The floors are a **ratchet, not an aspiration**: they exist to catch a helper quietly losing its
test, not to claim the layer is well covered. It is not — every helper under `utils/front-end` sits
at 0%, and that is visible in the report rather than hidden by the scoping.

One consequence worth knowing before "fixing" the number: when the navbar components entered the
scope, the headline figure *fell* from 42% to 33%, because untested code became visible while
covered code went up. Widening scope and watching the number drop is how this is meant to grow. Do
not restore the number by narrowing the scope again.

---

## Running the same checks locally

Everything CI runs has a local equivalent, and CI deliberately invokes the same npm scripts a person
would, rather than its own inlined commands.

| Command | What it does |
|---|---|
| `npm run test` | Both vitest projects |
| `npm run test -- --project components` | Component tests only |
| `npm run test:coverage` | Tests plus coverage and the floors |
| `npx tsc --noEmit` | Typecheck |
| `npm run lint` | ESLint |
| `npm run build` | Production build |
| `npm run reporting:validate` | Report specs resolve to real metrics |
| `npm run reporting:fold` | Donut folding rules |
| `npm run db:push` / `npm run db:seed` | Create and seed a local test database |
| `npm run reporting:parity` | Institute metrics against a live database |
| `npm run reporting:admin` | Cross-institute metrics against a live database |

The database-backed commands need a local SQL Server. See
[[Local Development|Local-Development]] and `src/reporting/README.md`:

```bash
docker run -d --name rims-test -e ACCEPT_EULA=Y -e MSSQL_SA_PASSWORD='RimsTest!2026dev' \
  -e MSSQL_PID=Developer -p 14330:1433 mcr.microsoft.com/mssql/server:2022-latest
npm run db:push   # creates the database named in DATABASE_URL if it does not exist
npm run db:seed
```

---

## What CI does not cover

Stated plainly, because a green tick is easy to over-read:

- **No end-to-end or browser tests.** Nothing drives a real browser through a real login. The
  Microsoft sign-in path in particular is exercised only by hand.
- **Component coverage is one component deep.** The infrastructure exists (jsdom, Testing Library),
  and the navbar uses it; forms and tables do not yet.
- **No deployment verification.** Nothing checks that a merge actually reaches Heroku in a working
  state.
- **No performance or load testing**, and no accessibility checks.
- **The reporting job proves the numbers, not the pixels.** A chart could render wrongly with
  entirely correct data behind it.

Manual procedures in [[Testing and Migration Guide|Testing-and-Migration-Guide]] cover part of this
gap; the rest is genuinely uncovered.

---

## Adding a check

The convention is that CI calls an npm script, so anything CI does can be reproduced locally with
the same words.

1. Add the script to `package.json`.
2. Add a step to the appropriate job in `.github/workflows/ci.yml` — the fast `check` job unless it
   genuinely needs a database.
3. Make sure it **exits non-zero on failure**, and verify that it does by deliberately breaking
   something. A gate that cannot fail is worse than no gate, because it reads as coverage.
4. Document it here.

If a new check should also *block* merges, it has to be added to the required status checks in the
`Daniel Rules` ruleset (Settings → Rules → Rulesets). A job that is not listed there reports on
pull requests but does not prevent a merge.

---

## Related pages

- [[Local Development|Local-Development]] — setting up a development environment
- [[Testing and Migration Guide|Testing-and-Migration-Guide]] — manual test procedures
- [[Deployment via Heroku|Deployment-via-Heroku]] — how the app is deployed
- [[Database|Database]] and [[Prisma|Prisma]] — schema and ORM
