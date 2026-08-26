# Reporting

Reporting is built into the portal. It replaced the Power BI dashboard, which needed a licence, a
desktop client, and a manual refresh, and which published several figures that were wrong.

| Report | Route | Who can see it |
|---|---|---|
| Institute report | `/<institute>/reports` | Admins of that institute |
| Cross-institute report | `/admin-reports` | Super admins |

Both query the live database with the caller's own permissions, so an institute admin sees their
own institute and nothing else. There is no export step and no separate refresh cycle.

---

## Why the numbers differ from the old dashboard

This is the first question anyone asks when comparing a Power BI screenshot with the portal, so it
is worth stating plainly: **eight metrics were corrected, and the portal is the one to trust.**

The old dashboard counted products, grants and supervisions by joining them to the people attached
to them — authors, involved members, principal supervisors. That did two things at once:

- **Inflated**: a product with three registered authors counted three times.
- **Dropped**: a product with no registered author counted zero times, and vanished silently.

So the published totals were both too high and missing rows. The corrected metrics count the
records themselves. `npm run reporting:validate` prints the full list of corrections with the
reason for each, and `npm run reporting:parity` runs the old and new definitions side by side
against a live database so the difference is a reviewable fact rather than an assertion.

Four Power BI measures (grant milestone dates, event notes) were DAX expressions inside the
compressed `.pbix` data model and could not be read back out. They are **inferred, not ported**.
Confirm against the original before quoting those specific figures.

---

## How it is built

The reporting module is configuration, not a pile of bespoke pages. It lives in
[`src/reporting`](https://github.com/liferesearchapp/life-research-members-portal/tree/main/src/reporting),
which has its own README with the implementation detail.

| Piece | What it is |
|---|---|
| **Metric** | A named query with a declared shape (scalar, breakdown, series, table). 39 institute metrics and 11 cross-institute metrics are registered. |
| **Spec** | A declarative description of a report: pages, and the tiles on each. The institute report is 6 pages / 39 tiles; the admin report is 2 pages / 11 tiles. |
| **Engine** | Renders a spec: resolves each tile's metric, applies filters, folds long category tails into "Other", and draws the chart. |

Adding a tile means registering a metric and naming it in a spec. No new page, route, or component
is needed, and CI checks that every tile resolves to a metric of the right shape.

### Filters and cross-filtering

Selecting a slice — a faculty, a product type, a login-recency bucket — scopes the whole page, and
selections AND together rather than replacing one another. This is asserted, not assumed: the
parity script checks that two selections narrow to the intersection, that a blank slice filters on
`IS NULL`, and that a dated bucket round-trips through its date predicate back to the same count.

### One rule if you touch this code

**Client code must never import `src/reporting/metrics`.** Doing so pulls `PrismaClient` into the
browser bundle. Titles and dimension labels come from the API, not from importing the registry.

---

## Bilingual output

Every metric and tile label exists in English and French, and the report follows the app's language
setting. Three things are deliberately *not* translated: a person's name, an institute's name, and
`grant.title` — the first two are proper nouns, and the third has no French column in the schema.

`npm run reporting:parity -- --fr` renders the whole report in French, which is the quick way to
check that `name_fr` is really being used rather than silently falling back.

---

## Verification

The metrics are SQL, so their correctness cannot be established by unit tests with a mocked
Prisma. They are checked against a real SQL Server in CI — see
[[Continuous Integration|Continuous-Integration]] — against a deterministic fixture built to
contain exactly the rows that used to be miscounted: products with no author, grants with no
involved member, supervisions with no principal supervisor.

Locally:

```bash
npm run db:push && npm run db:seed   # a throwaway SQL Server, seeded
npm run reporting:parity             # institute metrics + the corrected-vs-Power BI delta
npm run reporting:admin              # cross-institute metrics + cross-filter assertions
npm run reporting:validate           # every tile resolves to a real metric (no database needed)
```

To point the parity report at real data, use a **read-only** connection string and pass
`-- --no-assert`: the assertions describe the synthetic fixture, not production.

---

## Known gaps

- **The Adoption page still reads `last_login`, not the audit log.** It reports how stale accounts
  are, from a single overwritten date. The audit log added in
  [#16](https://github.com/liferesearchapp/life-research-members-portal/issues/16) now records who
  did what and when (see [[Security Model|Security-Model]]), so logins over time and
  who-edited-what are answerable from the data — but no report reads it yet. That is the obvious
  next piece of reporting work.
- **The Members map is a ranked list**, not a map. A bubble map compares counts poorly and would
  add a mapping dependency.
- **`/admin-reports` inherits the app's institute-selection gate**, so a super admin must pick some
  institute before the cross-institute report will render. Exempting that route is a one-line
  change, deliberately not made unilaterally.
- **Charts add roughly 150 kB** to the bundle (Recharts). Acceptable for an admin-only page.

---

## Related pages

- [[Continuous Integration|Continuous-Integration]] — how the reporting metrics are verified
- [[Power BI Dashboard|Power-BI-Dashboard]] — the superseded dashboard, kept as history
- [[Database|Database]] — the two-tier tenancy the metrics have to respect
