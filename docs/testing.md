# Testing strategy

## Data reconciliation

- Reconcile forecast and actual totals at the published fact grain.
- Compare naive and planned forecasts over identical eligible populations.
- Confirm fiscal month and quarter mappings against the governed calendar.
- Test zero, blank, negative, and late-arriving actuals.

## Semantic behavior

- Verify each KPI with no filter, one selection, and multiple selections.
- Validate Lag 0–4 behavior around month boundaries.
- Confirm customer, product, and warehouse filters do not create ambiguous paths.
- Test current, prior month, and prior quarter measures at year boundaries.

## Report behavior

- Validate navigation and reset actions on every primary page.
- Confirm drill-through retains only intended filters.
- Check tooltips explain both value and context.
- Test keyboard order, contrast, alternative text, and focus visibility.
- Profile slow visuals and reduce unnecessary interaction fan-out.

## Release gate

A report is publishable only when KPI reconciliation, semantic filter tests, navigation, accessibility, and target-environment binding all pass.
