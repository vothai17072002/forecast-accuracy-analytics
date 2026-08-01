# Operating model and failure handling

## Decision rights

| Decision | Accountable role | Consulted roles |
|---|---|---|
| KPI meaning, threshold, and action | Business metric owner | Planning, finance, semantic owner |
| Fact grain and source reconciliation | Data domain lead | Source owner, semantic owner |
| DAX and relationship behavior | Semantic owner | Report owner, QA |
| Page journey and visual acceptance | BI product owner | Users, accessibility, semantic owner |
| Capacity/performance budget | Platform owner | BI and semantic owners, FinOps |
| Release and rollback | Service/release owner | All artifact owners |

## Failure modes

These are architecture-derived risks and proposed controls, not a claim that the represented implementation experienced each incident or currently operates every control.

| Failure | Decision impact | Detection/control | Mitigation | Escalation owner |
|---|---|---|---|---|
| Duplicate or missing approved forecast version | KPI can mix submissions or disappear | Grain/cutoff contract test by target period and horizon | Fail closed; resolve upstream and republish the governed cohort | Data domain lead |
| Late or partial actuals distort trend | Apparent deterioration/improvement is not comparable | Completeness watermark and closed-period gate | Label operational partial view; exclude executive comparison; use governed restatement | Metric owner |
| Planned and naive baseline populations drift | PVA attributes population change to planning value | Cohort-key checksum and eligible-row reconciliation | Blank PVA until both populations match | Semantic owner |
| Weighted error hides a long-tail segment | Portfolio KPI looks healthy while a segment fails | Segment distribution, bias, and low-volume cohort review | Pair headline with diagnostic cohorts; revise metric portfolio if needed | Business metric owner |
| Signed bias cancels across segments | Over- and under-forecasting net to a benign total | Absolute error plus directional segment checks | Prevent bias-only status; escalate material opposing segments separately | Planning lead |
| Hierarchy or fiscal-calendar change breaks comparability | Historical trend shifts without operating improvement | Effective-dated dimension/calendar contract test | Mark definition boundary or approved backfill; never splice silently | Data domain lead |
| Measure or relationship regression | Filters return incorrect totals or ambiguous paths | Golden DAX query suite and relationship tests | Roll back semantic definition/version | Semantic owner |
| Bookmark, drill-through, or hidden-filter residue | User acts on a different cohort than the page displays | Reset/navigation/filter-state acceptance tests | Restore deterministic state and show filter breadcrumb | Report owner |
| Slow page, Direct Lake fallback, or capacity spike | Review is delayed and users export around the product | Performance Analyzer plus query/capacity/fallback telemetry | Reduce DAX, cardinality, and interaction fan-out before capacity change | BI/platform owner |
| Wrong semantic environment | Valid visuals show the wrong lifecycle stage | Post-deploy binding assertion and smoke test | Rebind, block release, and roll back the report artifact | Release owner |
| Custom visual fails policy, accessibility, or compatibility | Critical comparison is unavailable or non-compliant | Dependency inventory and security/accessibility regression | Use a certified/native fallback and pin the approved version | Report owner/security |
| Authorization or export path exposes restricted detail | Confidential planning data leaves intended audience | Negative persona tests, audit log, Build/export/RLS review | Revoke access, contain export, investigate, and correct policy/model | Security/model owner |

## Observability and rollback contract

- **Data health:** freshness watermark, eligible-row count, duplicate-version count, and reconciliation variance.
- **Metric health:** cohort-key parity, blank/not-ready rate, definition version, and golden-query regression result.
- **Experience health:** page/visual P50 and P95, query count, interaction fan-out, Direct Lake fallback, and critical accessibility defects.
- **Adoption signal:** decision-path usage can inform simplification, but usage volume alone is not business impact.
- **Rollback:** release owner restores the last trusted report binding; semantic owner restores the last trusted metric version; data owner restores or republishes the last trusted cohort. The affected as-of period is labelled until all three agree.

## 10× scale discussion

Measure row growth, cardinality, concurrent sessions, query shape, fallback, and capacity peaks first. Evolution options include narrower facts, aggregate tables, hot/cold history, field reduction, page-query budgets, calculation simplification, capacity isolation, or domain model separation. Each trades freshness, cost, reuse, and operational complexity.

## Release flow

Data contract → DQ/reconciliation → semantic regression → report functional/accessibility/performance tests → environment binding → smoke test → approval. Rollback units and owners are declared before promotion.
