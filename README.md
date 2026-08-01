# Forecast Accuracy Analytics

[![Power BI](https://img.shields.io/badge/Power%20BI-Analytics-F2C811)](https://powerbi.microsoft.com/)
[![Microsoft Fabric](https://img.shields.io/badge/Fabric-Direct%20Lake-742774)](https://www.microsoft.com/microsoft-fabric)
[![Portfolio](https://img.shields.io/badge/content-sanitized-2E7D32)](#safe-portfolio-scope)
[![Portfolio quality](https://github.com/vothai17072002/forecast-accuracy-analytics/actions/workflows/portfolio-quality.yml/badge.svg)](https://github.com/vothai17072002/forecast-accuracy-analytics/actions/workflows/portfolio-quality.yml)

A decision-focused Power BI case study for measuring forecast accuracy, diagnosing bias, comparing planning horizons, and evaluating process value add.

> [!NOTE]
> This public portfolio version documents the problem-solving approach and design system. It does not contain company data, branding, production report files, or proprietary formulas.

## Executive brief

| | Senior/Lead view |
|---|---|
| Problem | A single “accuracy” number can hide direction, horizon instability, aggregation bias, or failure to beat a naive baseline. |
| Product decision | Separate strategic quarterly review, operational monthly diagnosis, and detailed root-cause analysis while sharing one governed semantic contract. |
| Main trade-off | Rich diagnostic navigation improves explainability but increases visual-query, accessibility, and maintenance cost. |
| Leadership control | KPI definitions, page decision rights, performance budget, release evidence, and escalation paths are explicit artifacts. |
| Evidence boundary | Seven pages and report/model metadata are **observed** as of 2026-08-01. KPI examples, SLOs, and operating controls are **illustrative/proposed**, not claimed business outcomes. |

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

The observed report snapshot contains seven pages and 387 report objects, including layout/navigation objects. That count is a **maintainability and performance audit signal**, not a success metric: active visual-query count, interaction fan-out, render latency, accessibility, and page ownership must be budgeted explicitly.

## KPI framework

| KPI | Why it matters | Interpretation guardrail |
|---|---|---|
| WAPE (often labelled “weighted MAPE”) | Divides summed absolute error by summed eligible actual volume | Govern naming and zero/negative-actual eligibility explicitly |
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
| [`docs/metric-contracts.md`](docs/metric-contracts.md) | Governed definitions, populations, edge cases, owners, and actions |
| [`docs/architecture-decisions.md`](docs/architecture-decisions.md) | Forecast/version, baseline, aggregation, and report-boundary decisions |
| [`docs/operating-model.md`](docs/operating-model.md) | Failure modes, performance, security, release, and team decision rights |
| [`docs/testing.md`](docs/testing.md) | Release-blocking test matrix and evidence contract |
| [`docs/interview-guide.md`](docs/interview-guide.md) | Executive pitch, architecture walkthrough, and challenge questions |
| [`report/page-inventory.yaml`](report/page-inventory.yaml) | Sanitized report contract |
| [`samples/dax-patterns.md`](samples/dax-patterns.md) | Generic KPI patterns using fabricated data objects |
| [`scripts/validate_portfolio.py`](scripts/validate_portfolio.py) | CI gate for machine contracts, links, syntax, and public-release safety |
| [`.tours/architect-overview.tour`](.tours/architect-overview.tour) | Guided walkthrough for a hiring-manager review |

## Key design choices

- Separate strategic quarterly review from operational monthly diagnosis.
- Keep signed bias beside absolute-error metrics so accuracy cannot hide direction.
- Compare the submitted forecast with a naive baseline to measure value add.
- Use shared Calendar, Product, Warehouse, Customer Grouping, and Horizon dimensions.
- Reserve dense detail for drill-through instead of overloading the executive overview.
- Use narrative measures to explain changes, while preserving traceable numeric KPIs.

## Quality attributes

| Attribute | Design response | Evidence status |
|---|---|---|
| Metric correctness | Version cutoff, eligible-actual cohort, zero-demand policy, like-for-like baseline | Contract proposed; sample logic illustrative |
| Performance | Per-page query budget, interaction review, DAX Server Timings, fallback telemetry | Protocol proposed; production latency not disclosed |
| Accessibility | Non-color encoding, keyboard order, alt text, focus visibility, screen-reader summary | Acceptance criteria proposed |
| Reliability | Closed-period policy, binding check, last trusted semantic/Gold version, rollback | Operating contract proposed |
| Changeability | PBIR-friendly structure, ADRs, CI validation, KPI owner approval | Portfolio CI included; production adoption not claimed |

## Decisions and trade-offs

- **WAPE versus segment fairness:** volume weighting is useful at portfolio level but can hide poor low-volume segments; pair it with cohort views and signed bias, and do not conflate WAPE with row-level MAPE.
- **Closed versus partial periods:** executive comparison uses comparable closed cohorts; incomplete-period views are clearly labelled and not mixed into trend claims.
- **Planned versus naive baseline:** Process Value Add compares identical horizon, period, and eligibility populations.
- **Shared model versus report-local logic:** reusable calculations stay governed; visual-only presentation logic stays in the report.
- **Diagnostic depth versus performance:** drill paths carry detail; overview pages receive a stricter visual/query budget.

See [`docs/architecture-decisions.md`](docs/architecture-decisions.md) for alternatives and revisit triggers.

## Senior/Team Lead discussion map

- Selecting the correct grain for forecast-versus-actual comparisons.
- Avoiding misleading accuracy results when actual quantity is zero.
- Designing horizon comparisons and fiscal period context in DAX.
- Building a report journey from headline KPI to root-cause detail.
- Reconciling report results to curated Gold facts and data-quality gates.
- How KPI owners, data engineers, semantic owners, report owners, and operations share accountability.
- How the report fails, what blocks release, and what is rolled back.
- How the design changes at 10× data volume or concurrency without over-engineering today.

## Related case studies

- [Shared Control Tower Semantic Model](https://github.com/vothai17072002/supply-chain-control-tower-semantic-model)
- [Inventory Health Control Tower](https://github.com/vothai17072002/inventory-health-control-tower)
- [Fabric Medallion Supply Chain Platform](https://github.com/vothai17072002/fabric-medallion-supply-chain-platform)

## Safe portfolio scope

The structure and aggregate artifact counts were observed through read-only Fabric/Power BI metadata. All examples and labels are generalized, and no business records or operational endpoints are included. The repository demonstrates reasoning and controls; it does not assert individual authorship, team size, adoption, savings, or KPI improvement without approved evidence.
