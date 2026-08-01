# Metric contracts

These contracts illustrate the governance required for production metrics; numerical thresholds and named owners are intentionally not asserted.

## Shared eligibility contract

- **Base grain:** product × location × fiscal period × forecast horizon × approved forecast version.
- **Version cutoff:** for each target period and horizon, an upstream rule selects exactly one eligible submission at or before a governed UTC cutoff. Missing or duplicate approved versions block publication; the report never guesses “latest.”
- **Actual eligibility:** only approved closed/cohort-complete actuals enter executive trend claims.
- **Restatement:** a late forecast or actual is ignored until a metric owner approves a versioned restatement; prior published results remain traceable.
- **Partial periods:** operational pages may show an explicitly labelled partial cohort, but executive comparisons use closed, like-for-like periods only.
- **Returns/negative actuals:** handled by an approved business rule and tested separately rather than silently folded into the positive-demand denominator.
- **Empty population:** returns blank/not-ready with an explanation; zero is reserved for a valid calculated result.
- **Owner roles:** business metric owner approves meaning; semantic owner implements; data owner reconciles.

| Metric | Definition contract | Edge policy | Decision/action |
|---|---|---|---|
| Bias quantity | Forecast minus actual at eligible grain | Sign convention is documented; cancellation shown beside absolute error | Identify systematic over/under planning |
| Weighted absolute error | Sum absolute error divided by sum actual for the same cohort | Often called wMAPE but mathematically WAPE in this implementation; zero denominator follows approved rule | Compare portfolio-level error |
| Forecast accuracy | Approved bounded transformation of error | Transformation and floor/cap are visible; not mixed across definitions | Communicate intuitive performance |
| RMSE | Root mean squared error over declared population | Scale-sensitive; not compared across incompatible cohorts | Surface large misses |
| Process Value Add | Naive error minus planned error for identical cohort/horizon | State whether result is percentage points or normalized improvement | Test whether planning beats baseline |
| Horizon performance | Accuracy/error grouped by approved lag | Version and as-of cutoff must remain like-for-like | Decide when forecast becomes dependable |

## Governance lifecycle

Proposal → metric-owner approval → semantic implementation → reconciliation → report acceptance → release → usage/quality review → versioned change or deprecation.

## Contract change record

Every definition change records an effective period, rationale, impacted measures/pages, backfill decision, approver role, and compatibility note. Historical trend is restated only when that decision is explicit; otherwise the report marks the definition boundary.
