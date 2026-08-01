# Release-blocking test matrix

Evidence values are intentionally omitted from this public case study. A production release must attach query output, screenshots, traces, or approval records to each blocking test.

| ID | Test | Input/filter scenario | Expected result | Tolerance | Owner role | Blocking |
|---|---|---|---|---|---|---|
| FA-DQ-01 | Fact grain uniqueness | Product × location × period × horizon × version | No duplicate eligible rows | 0 duplicates | Data engineering | Yes |
| FA-DQ-02 | Actual reconciliation | Closed fiscal period | Semantic actual equals governed Gold total | Agreed rounding only | Data/metric owner | Yes |
| FA-DQ-03 | Approved version cutoff | Each target period × horizon at governed as-of | Exactly one upstream-approved version; later submissions excluded | Exact | Data engineering | Yes |
| FA-KPI-01 | Zero actual policy | Actual = 0, forecast > 0 | Result follows approved exclusion/alternate-error rule | Exact contract | Metric owner | Yes |
| FA-KPI-02 | Bias sign | Known over- and under-forecast cases | Sign and label match approved convention | Exact | Metric owner | Yes |
| FA-KPI-03 | Like-for-like PVA | Same cohort, horizon, and period | Planned and naive errors use identical population | 0 cohort drift | Semantic owner | Yes |
| FA-KPI-04 | Empty/not-ready population | No eligible actual or missing baseline | KPI returns blank/not-ready explanation, never a fabricated zero | Exact | Semantic/report owner | Yes |
| FA-TIME-01 | Closed-period comparison | Current partial versus prior closed month | Partial period is excluded or explicitly labelled | Exact | Product owner | Yes |
| FA-TIME-02 | Late restatement | Actual/forecast arrives after cutoff | Published result changes only through approved versioned restatement | Exact audit trail | Metric/data owner | Yes |
| FA-TIME-03 | Fiscal boundary | Current/prior fiscal period across year boundary | Comparison follows fiscal offset, not calendar-month assumption | Exact | Semantic owner | Yes |
| FA-SEM-01 | Filter totals | None, single, and multi-select dimensions | Totals reconcile and relationship path remains unambiguous | Agreed rounding | Semantic owner | Yes |
| FA-UX-01 | Navigation/reset | Every primary page | Predictable default state and intended retained filters | Exact | Report owner | Yes |
| FA-A11Y-01 | Accessibility | Keyboard, screen reader, contrast, non-color status | Meets agreed WCAG-oriented acceptance criteria | 0 critical defects | Report/QA | Yes |
| FA-PERF-01 | Query budget | Representative high-cardinality filter | P95 meets approved page/visual budget | Approved target | BI/platform | Yes |
| FA-SEC-01 | Authorization | Allowed and restricted personas | RLS/export behavior matches policy | 0 unauthorized access | Security/model owner | Yes |
| FA-DEP-01 | Environment binding | Post-deployment | Report points to the intended target semantic model | Exact | Release owner | Yes |

## Edge-case suite

Synthetic fixtures cover late actuals, duplicate forecast versions, submissions after cutoff, returns/negative actuals, intermittent demand, missing hierarchy attributes, fiscal year boundaries, empty filter states, missing naive baselines, and partially closed periods. Each fixture records the expected eligibility state, metric value or blank reason, and restatement behavior.

## Performance evidence protocol

Capture Performance Analyzer output, DAX Server Timings for critical queries, active visual-query count, result cardinality, Direct Lake/fallback behavior, and capacity context. Increasing capacity is not the first response to inefficient DAX or excessive visual interaction.
