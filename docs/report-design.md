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

### Monthly Overview

- More responsive month-over-month signals.
- Forecast version and lag analysis.
- Context for emerging deterioration or improvement.

### Forecast Accuracy Detail

- Dense diagnostic grid and drill-through context.
- Product-location and customer-group breakdowns.
- Reconciliation path back to governed fact records.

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
