# Forecast KPI patterns

The formulas use synthetic object names and illustrate intent only. They assume the approved version is resolved upstream per ADR-001; DAX validates and consumes that contract rather than dynamically guessing the latest submission.

## Version and cohort guard

```dax
Eligible Cohort Ready :=
VAR ApprovedVersionCount =
    CALCULATE(
        DISTINCTCOUNT(FactForecast[ForecastVersionKey]),
        KEEPFILTERS(FactForecast[IsApprovedVersion] = TRUE())
    )
VAR EligibleRows =
    CALCULATE(
        COUNTROWS(FactForecast),
        KEEPFILTERS(FactForecast[IsApprovedVersion] = TRUE()),
        KEEPFILTERS(FactForecast[IsEligibleForError] = TRUE()),
        KEEPFILTERS(DimDate[IsClosedFiscalPeriod] = TRUE())
    )
RETURN
    ApprovedVersionCount = 1 && EligibleRows > 0
```

This compact guard is intended for a single target-period/horizon evaluation context. Production validation checks exactly one approved version **per target period × horizon** upstream; a report-level total must not infer readiness from one global distinct count.

## Bias and weighted error

```dax
Forecast Bias Qty :=
VAR EligibleForecast =
    CALCULATE(
        SUM(FactForecast[ForecastQty]),
        KEEPFILTERS(FactForecast[IsApprovedVersion] = TRUE()),
        KEEPFILTERS(FactForecast[IsEligibleForError] = TRUE()),
        KEEPFILTERS(DimDate[IsClosedFiscalPeriod] = TRUE())
    )
VAR EligibleActual =
    CALCULATE(
        SUM(FactForecast[ActualQty]),
        KEEPFILTERS(FactForecast[IsApprovedVersion] = TRUE()),
        KEEPFILTERS(FactForecast[IsEligibleForError] = TRUE()),
        KEEPFILTERS(DimDate[IsClosedFiscalPeriod] = TRUE())
    )
RETURN
    IF([Eligible Cohort Ready], EligibleForecast - EligibleActual)
```

The common implementation below is mathematically **WAPE** (sum of absolute errors divided by sum of actuals), even when organizations label it “weighted MAPE.” In this illustrative policy, `IsEligibleForError` is an upstream governed flag that excludes or separately classifies zero/negative actuals; no row is silently discarded inside the measure.

```dax
Weighted Absolute Error % :=
VAR EligibleActual =
    CALCULATE(
        SUM(FactForecast[ActualQty]),
        KEEPFILTERS(FactForecast[IsApprovedVersion] = TRUE()),
        KEEPFILTERS(FactForecast[IsEligibleForError] = TRUE()),
        KEEPFILTERS(DimDate[IsClosedFiscalPeriod] = TRUE())
    )
VAR AbsoluteError =
    CALCULATE(
        SUMX(
            FactForecast,
            ABS(FactForecast[ForecastQty] - FactForecast[ActualQty])
        ),
        KEEPFILTERS(FactForecast[IsApprovedVersion] = TRUE()),
        KEEPFILTERS(FactForecast[IsEligibleForError] = TRUE()),
        KEEPFILTERS(DimDate[IsClosedFiscalPeriod] = TRUE())
    )
RETURN
    IF([Eligible Cohort Ready] && EligibleActual > 0, DIVIDE(AbsoluteError, EligibleActual))
```

```dax
Forecast Accuracy % :=
VAR ErrorRate = [Weighted Absolute Error %]
RETURN
    IF(NOT ISBLANK(ErrorRate), MAX(0, 1 - ErrorRate))
```

The floor above is one transparent presentation policy, not a universal definition. A governed implementation may allow negative accuracy or choose a different metric, but it must not mix transformations in one trend.

## Like-for-like value add

```dax
Process Value Add (pp) :=
VAR PlannedError = [Planned Weighted Absolute Error %]
VAR NaiveError = [Naive Weighted Absolute Error %]
VAR CohortsMatch = [Planned and Naive Cohorts Match]
RETURN
    IF(CohortsMatch && NOT ISBLANK(PlannedError) && NOT ISBLANK(NaiveError),
        NaiveError - PlannedError
    )
```

The result is a **percentage-point delta**, not a relative percentage improvement. `[Planned and Naive Cohorts Match]` represents an upstream/tested cohort-key parity contract; a missing baseline returns blank/not-ready rather than changing the denominator.

## Comparable fiscal periods

```dax
Accuracy Change vs Prior Closed Fiscal Month :=
VAR CurrentOffset = SELECTEDVALUE(DimDate[FiscalMonthOffset])
VAR CurrentClosed = SELECTEDVALUE(DimDate[IsClosedFiscalPeriod], FALSE())
VAR PriorClosed =
    CALCULATE(
        SELECTEDVALUE(DimDate[IsClosedFiscalPeriod], FALSE()),
        FILTER(ALL(DimDate), DimDate[FiscalMonthOffset] = CurrentOffset - 1)
    )
VAR PriorAccuracy =
    CALCULATE(
        [Forecast Accuracy %],
        FILTER(ALL(DimDate), DimDate[FiscalMonthOffset] = CurrentOffset - 1)
    )
RETURN
    IF(HASONEVALUE(DimDate[FiscalMonthOffset]) && CurrentClosed && PriorClosed,
        [Forecast Accuracy %] - PriorAccuracy
    )
```

Fiscal offsets avoid assuming that a fiscal month aligns with `DATEADD(..., -1, MONTH)`. A current partial period, an unclosed prior period, or a multi-period selection returns blank and is explained by a companion status measure.

## Edge-case behavior

| Scenario | Expected public pattern |
|---|---|
| No approved or multiple approved versions | Fail contract and return blank/not-ready; never choose latest in the visual |
| Submission after governed cutoff | Exclude until an approved restatement creates a traceable version |
| Actual = 0 or negative/return | Follow explicit eligibility policy; report separately when operationally material |
| Missing naive baseline | PVA is blank/not-ready; planned error remains independently visible |
| Current or prior period is partial | Do not publish a closed-period change; label partial operational view |
| Empty filtered cohort | Blank with reason, not zero accuracy/error |
| Multiple fiscal months selected | Suppress single-period delta or use a separately governed range comparison |
