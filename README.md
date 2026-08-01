# Forecast Accuracy Analytics

[![Power BI](https://img.shields.io/badge/Power%20BI-Analytics-F2C811)](https://powerbi.microsoft.com/)
[![Microsoft Fabric](https://img.shields.io/badge/Fabric-Direct%20Lake-742774)](https://www.microsoft.com/microsoft-fabric)
[![Portfolio](https://img.shields.io/badge/content-sanitized-2E7D32)](#safe-portfolio-scope)

A decision-focused Power BI case study for measuring forecast accuracy, diagnosing bias, comparing planning horizons, and evaluating process value add.

> [!NOTE]
> This public portfolio version documents the problem-solving approach and design system. It does not contain company data, branding, production report files, or proprietary formulas.

## Business question

Forecast performance is not one number. Leaders need to know whether error is improving, where bias persists, which horizon is dependable, and whether the planning process outperforms a naive baseline.

```mermaid
flowchart LR
    A[Actual demand] --> K[Forecast KPI facts]
    F[Forecast versions] --> K
    N[Naive baseline] --> K
    K --> S[Shared semantic model]
    S --> Q[Quarterly view]
    S --> M[Monthly view]
    S --> D[Diagnostic detail]
```

## Experience design

| Page | User decision |
|---|---|
| Read me | Understand definitions, scope, and navigation |
| Quarterly Overview | Assess strategic trend and quarter-over-quarter movement |
| Monthly Overview | Identify recent deterioration, bias, and lag behavior |
| Forecast Accuracy Detail | Investigate product, warehouse, customer group, and horizon |
| Supporting pages | Provide drill-through and focused visual interactions |

The verified report snapshot contains seven pages and combines KPI cards, trend and combo charts, matrices, decomposition analysis, slicers, navigation actions, and Deneb visuals.

## KPI framework

| KPI | Why it matters | Interpretation guardrail |
|---|---|---|
| Weighted MAPE | Scales absolute error by actual volume | Handle zero-actual populations explicitly |
| MPE / Bias | Detects systematic over- or under-forecasting | Positive and negative errors can cancel |
| RMSE | Penalizes large misses | Sensitive to scale and outliers |
| Forecast Accuracy | Communicates performance intuitively | Publish the exact transformation from error |
| Process Value Add | Compares plan against a naive baseline | Baseline and horizon must be consistent |
| Lag 0–4 accuracy | Shows stability by planning horizon | Compare like-for-like fiscal periods |

## Report flow

```mermaid
journey
    title Forecast review decision path
    section Orient
      Confirm definitions and filters: 5: Analyst
    section Diagnose
      Compare quarter and month trends: 5: Planner
      Locate bias by horizon: 4: Planner
    section Investigate
      Drill to product-location detail: 5: Analyst
    section Act
      Prioritize recurring misses: 5: Leader
```

## Repository map

| Path | Purpose |
|---|---|
| [`docs/report-design.md`](docs/report-design.md) | Page hierarchy, interactions, and visual strategy |
| [`docs/testing.md`](docs/testing.md) | Reconciliation, filter, accessibility, and performance tests |
| [`report/page-inventory.yaml`](report/page-inventory.yaml) | Sanitized report contract |
| [`samples/dax-patterns.md`](samples/dax-patterns.md) | Generic KPI patterns using fabricated data objects |
| `.tours/architect-overview.tour` | Guided walkthrough for a hiring-manager review |

## Key design choices

- Separate strategic quarterly review from operational monthly diagnosis.
- Keep signed bias beside absolute-error metrics so accuracy cannot hide direction.
- Compare the submitted forecast with a naive baseline to measure value add.
- Use shared Calendar, Product, Warehouse, Customer Grouping, and Horizon dimensions.
- Reserve dense detail for drill-through instead of overloading the executive overview.
- Use narrative measures to explain changes, while preserving traceable numeric KPIs.

## What I can explain in an interview

- Selecting the correct grain for forecast-versus-actual comparisons.
- Avoiding misleading accuracy results when actual quantity is zero.
- Designing horizon comparisons and fiscal period context in DAX.
- Building a report journey from headline KPI to root-cause detail.
- Reconciling report results to curated Gold facts and data-quality gates.

## Safe portfolio scope

The structure and aggregate artifact counts were verified against a working Fabric/Power BI implementation. All examples and labels in this repository are generalized, and no business records or operational endpoints are included.
