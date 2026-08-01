# Report design

## Information hierarchy

1. **Outcome:** current accuracy, prior comparison, and trend.
2. **Direction:** over-forecast versus under-forecast bias.
3. **Stability:** performance across forecast horizons.
4. **Segmentation:** product, warehouse, and customer grouping.
5. **Root cause:** detailed records and decomposition paths.

## Page responsibilities

### Quarterly Overview

- Strategic trend and quarter comparison.
- Accuracy, error, bias, and process-value-add KPIs.
- Horizon performance summarized for leadership review.
- **Exit outcome:** agree which horizons/segments require an accountable corrective action.

### Monthly Overview

- More responsive month-over-month signals.
- Forecast version and lag analysis.
- Context for emerging deterioration or improvement.
- **Exit outcome:** distinguish signal from incomplete-period or late-actual noise before escalation.

### Forecast Accuracy Detail

- Dense diagnostic grid and drill-through context.
- Product-location and customer-group breakdowns.
- Reconciliation path back to governed fact records.
- **Exit outcome:** assign a product-location/customer-group investigation with the exact filter context retained.

## Interaction contract

- Global slicers use conformed dimension columns.
- Selecting a chart category changes analytical visuals but not definition text.
- Tooltips expose numerator, denominator, horizon, and current filter context.
- Reset and navigation actions return the reader to a predictable state.
- Hidden support pages are not part of the primary narrative.

## Visual selection

| Need | Preferred visual |
|---|---|
| Current status | KPI/card |
| Trend | Line or line-column combination |
| Directional bias | Diverging bar or signed variance |
| Horizon comparison | Small multiples or compact Deneb design |
| Root-cause path | Decomposition tree |
| Exact detail | Matrix/table with conditional formatting |

## Page decision contract

Each primary page must declare its persona, decision, action owner, escalation threshold, and exit outcome. A visual that does not support that contract is removed, moved to drill-through, or converted to a tooltip.

| Page | Primary audience and cadence | Decision | Governed guardrail | Action owner role | Exit evidence |
|---|---|---|---|---|---|
| Read Me | All consumers; first entry and definition change | Is this the correct cohort, horizon, version, and as-of context? | Definition version, data status, default filters, and metric owner are visible | BI product owner | Consumer enters analysis with an unambiguous filter state |
| Quarterly Overview | Planning leadership; quarterly review | Which segments or horizons require a corrective plan? | Closed comparable cohorts only; target and escalation rules come from the metric contract | Business metric owner | Prioritized exception plus accountable action owner and review date |
| Monthly Overview | Demand planners; monthly operating review | Is recent movement a real planning signal or incomplete/late-actual noise? | Partial periods are labelled and never silently compared with closed periods | Planning lead | Investigation or monitored exception with retained version/horizon context |
| Forecast Accuracy Detail | Analysts and data stewards; investigation | Which product-location/customer-group combinations explain the variance? | Published grain, eligibility, and sign convention remain visible in tooltip/breadcrumb | Domain action owner | Reproducible filter context attached to the follow-up action |
| Supporting/drill pages | Analysts; on demand | What evidence validates or rejects the suspected driver? | Support pages inherit intended filters and cannot redefine governed KPIs | Report owner | Return path preserves the decision state without hidden filter residue |

Threshold values are configuration governed by the business metric owner; this public case study intentionally does not invent production targets.

## State and exception contract

- **Ready:** approved version, complete eligible cohort, and trusted semantic binding are present.
- **Partial:** the cohort is intentionally incomplete; an as-of label and comparability warning are mandatory.
- **Not ready:** version, baseline, actual, or binding contract fails; KPI cards return blank with a reason rather than a misleading zero.
- **Restated:** a previously published cohort changed through an approved process; the effective date and definition/data version remain traceable.

## Performance and maintainability budget

- Count **active query visuals per page**, not decorative objects alone.
- Record P50/P95 visual and page render targets after representative telemetry is available.
- Review interaction fan-out so one slicer does not trigger unnecessary queries.
- Cap matrix cardinality and provide drill paths for long-tail detail.
- Treat custom visuals as governed dependencies with version, accessibility, certification, and fallback review.
- Reassess the page when performance targets are missed before increasing capacity.
