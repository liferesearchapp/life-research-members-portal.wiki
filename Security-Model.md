# Security Model

What protects an API route, in the order it runs. Every property on this page is **enforced by a
test**, not by convention, because each is the kind of thing that decays the moment it depends on
someone remembering.

```typescript
async function handler(req, res) {
  if (!methodAllowed(req, res, ["PATCH"])) return;   // 1. verb
  const account = await getAccountFromRequest(req, res);
  if (!account) return;                              // 2. authentication
  if (!assertAuthorized(res, canAccessAccount(...))) return;  // 3. authorization
  // 4. query, through a projection that excludes personal data where the route is public
}
```

---

## 1. Method gating

Next routes a request to a handler **by path alone**, so without a gate every handler runs on every
verb: `GET /api/delete-account/5` would delete the account.

`methodAllowed(req, res, [...])` answers anything undeclared with `405` and an `Allow` header, and
is the **first statement** of every handler — a check that runs after a query has already been
issued protects nothing. `HEAD` is accepted wherever `GET` is.

**Enforced:** `tests/api/route-authorization.test.ts` fails if any of the 83 routes lacks the
guard, places it after another statement, declares a verb that is not a real HTTP method, or keeps
a hand-rolled `req.method !==` check alongside it.

**Severity, stated honestly:** this is hygiene and defence in depth, not a patched hole.
Authentication is a bearer token in the `Authorization` header, not a cookie, so an ungated route
was never reachable cross-origin the way a CSRF target would be. What it cost was that a client
sending the wrong verb succeeded silently, that anything treating `GET` as safe (prefetch, retries)
could drive a write, and that the day this app gains a cookie session, every ungated route becomes
a real target at once.

---

## 2. Authentication

`getAccountFromRequest` validates the bearer token against MS Graph and resolves it to an `account`
row, sending its own `401` and returning `null` when it cannot. See
[[Authentication|Authentication]] for the token flow and the email/id reconciliation.

**Enforced:** every route must reference an authentication or authorization primitive, **or** be on
an allowlist that pairs the path with the reason it is safe to expose. 64 routes are guarded; 19
are anonymous by design. A new route that is neither fails CI — making a route public is a
deliberate, reviewable act rather than an oversight.

### What is anonymous, and why

| Group | Routes | Reason |
|---|---|---|
| Public profile projections | `member`, `product`, `grant`, `event`, `partner`, `supervision` `/[id]/public` | Public-facing profile pages; the projections were tightened to expose no home contact or sign-in fields |
| Landing-page counts | `/api/public-counts` | Integers only. No rows, no personal data |
| Reference lookups | 12 `all-*` routes (topics, keywords, faculties, levels, sources, statuses, types, scopes, targets) | Static metadata that populates form dropdowns. Not tenant-scoped, no personal data |

If any of the reference lookups should require a login, the change is one line each: add
`getAccountFromRequest` and drop the allowlist entry.

---

## 3. Authorization

Authentication says *who*; authorization says *whether*. These are different questions and the
second one is per-institute — there is no global "is admin" flag to test. See
[[Authentication|Authentication]] for the helper table.

Two mistakes to avoid:

- **Do not re-derive access checks per route.** `canAccessAccount`, `hasAnyInstituteAccess` and
  friends exist because the rules (super admin, shared-institute administration, self-service) are
  easy to get subtly wrong.
- **Authenticating is not authorizing.** Routes used to call `getAccountFromRequest` and then use
  a caller-supplied institute identifier without checking the caller could reach it. That is what
  `requireInstituteAccess` now does for every list endpoint.

---

## 4. Projections

A public endpoint must not return a private field, and the cheapest way to guarantee that is to
never select it. The shared Prisma `select` objects in
[`prisma/helpers.ts`](https://github.com/liferesearchapp/life-research-members-portal/blob/main/prisma/helpers.ts)
define what "public" means for each entity.

**Enforced:** `tests/api/public-projections-pii.test.ts` asserts that no public projection exposes
an address, phone, login email or `is_super_admin` field, and that nested relations inside a public
response use only the shared safe member shape — the case where a leak sneaks in through an
`include` two levels down.

---

## 5. Audit log

*Landing in [#38](https://github.com/liferesearchapp/life-research-members-portal/pull/38); this
section describes what merges with it.*

Every request that changes data, and every read of a `private` route, is recorded in an
append-only `auditEvent` table: who acted, which route, which `[id]`, the method, and the resulting
status. Refusals are recorded too, since a run of denied attempts is exactly the pattern an audit
should surface.

It exists because single requests are unremarkable and **sequences** are not. The motivating case
(issue [#12](https://github.com/liferesearchapp/life-research-members-portal/issues/12)) is an
institute admin adding a member, using the edit rights that grants, and removing them again — three
legitimate-looking requests that only mean something together.

The table is append-only in the **database**, not merely in application code: a trigger refuses
`UPDATE` outright and refuses `DELETE` unless the session deliberately sets an `audit_purge` flag,
which is how retention purges run. The application never sets that flag, so no application path can
rewrite history, including code written by whoever is being audited.

Two properties to know before relying on it: logging **fails open**, so a broken log does not fail
the request (a policy choice, changeable in one place), and the rows are **personal data**, so
access and retention deserve the same care as the accounts they describe.

---

## Reporting a problem

Security issues should go to the maintainers directly rather than into a public issue.

## Related pages

- [[Authentication|Authentication]] — token flow, roles, and the authorization helpers
- [[Backend|Backend]] — the full route reference, with the auth status of each
- [[Continuous Integration|Continuous-Integration]] — the tests that enforce all of the above
