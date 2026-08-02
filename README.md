# Forecast Accuracy Analytics

[![Power BI](https://img.shields.io/badge/Power%20BI-Analytics-F2C811)](https://powerbi.microsoft.com/)
[![Portfolio quality](https://github.com/vothai17072002/forecast-accuracy-analytics/actions/workflows/portfolio-quality.yml/badge.svg)](https://github.com/vothai17072002/forecast-accuracy-analytics/actions/workflows/portfolio-quality.yml)

A Power BI case study for answering a practical question: **where is the forecast going wrong, and what should the planning team do next?**

This repository explains the report design, metric rules, testing approach, and operating model. It is written for readers with different levels of technical experience; you do not need to know Power BI or supply-chain terminology to start.

> [!NOTE]
> This is a privacy-safe portfolio case study. It does not include company data, branding, production report files, or proprietary formulas.

## In one minute

A single “forecast accuracy” score rarely tells the full story. A good review also needs to show:

- whether forecasts are consistently too high or too low;
- whether performance changes as the forecast date gets closer;
- which products, locations, or customer groups drive the misses;
- whether the planning process beats a simple baseline forecast.

The proposed report moves from a high-level trend to a specific cause, without placing every chart on one crowded page.

```mermaid
flowchart LR
    A[See the trend] --> B[Find the weak period]
    B --> C[Check bias and forecast horizon]
    C --> D[Drill into product and location]
    D --> E[Agree the next action]
```

## Choose your path

| If you want to... | Start here |
|---|---|
| Understand the idea quickly | Read this page, then [`docs/report-design.md`](docs/report-design.md) |
| Check how the metrics are defined | [`docs/metric-contracts.md`](docs/metric-contracts.md) |
| Review technical and architecture choices | [`docs/architecture-decisions.md`](docs/architecture-decisions.md) |
| See how the solution is tested and operated | [`docs/testing.md`](docs/testing.md) and [`docs/operating-model.md`](docs/operating-model.md) |
| Prepare for a project walkthrough | [`docs/interview-guide.md`](docs/interview-guide.md) |

## Questions the report should answer

| Question | Report view |
|---|---|
| Is forecast performance improving? | Quarterly and monthly trend |
| Are we usually over-forecasting or under-forecasting? | Signed bias beside absolute error |
| How early can we make a dependable forecast? | Accuracy by forecast horizon |
| Where are the largest recurring misses? | Product, warehouse, and customer-group detail |
| Does planning add value? | Submitted forecast compared with a naive baseline |

## Metric guide in plain language

| Metric | Plain-language meaning | Important caution |
|---|---|---|
| WAPE | Total absolute forecast error divided by total eligible demand | High-volume items have more influence |
| Bias / MPE | Shows whether forecasts tend to be too high or too low | Positive and negative errors can cancel each other |
| RMSE | Gives extra weight to large misses | Results depend on the scale of the data |
| Forecast accuracy | Converts error into an easy-to-read score | The exact formula must be published |
| Process Value Add | Tests whether planning beats a simple baseline | Both forecasts must use the same period and horizon |

Zero demand, incomplete periods, and forecast versions can change the result significantly. Their treatment is defined explicitly in the [metric contracts](docs/metric-contracts.md), rather than hidden inside a visual.

## Report journey

The observed report structure contains seven pages. Each page has one job:

1. **Read me** — explain definitions, scope, and navigation.
2. **Quarterly overview** — show the long-term direction.
3. **Monthly overview** — identify recent changes.
4. **Forecast detail** — investigate the drivers of error.
5. **Supporting and drill-through pages** — answer focused follow-up questions without overloading the overview.

The snapshot also contains 387 report objects, including layout and navigation elements. That is treated as a maintenance and performance risk to manage—not as a measure of success.

## Design choices

- Keep quarterly review separate from monthly diagnosis.
- Show bias next to accuracy so direction is never hidden.
- Compare the submitted forecast with a simple, consistent baseline.
- Reuse shared Calendar, Product, Warehouse, Customer Group, and Horizon definitions.
- Move dense detail into drill-through pages.
- Use written explanations only when they can be traced back to numeric measures.

See [architecture decisions](docs/architecture-decisions.md) for the alternatives considered and the conditions that would change these choices.

## What is in the repository

| Path | What you will find |
|---|---|
| [`docs/report-design.md`](docs/report-design.md) | Page flow, interactions, and visual design rules |
| [`docs/metric-contracts.md`](docs/metric-contracts.md) | Metric definitions, edge cases, owners, and actions |
| [`docs/architecture-decisions.md`](docs/architecture-decisions.md) | Decisions, alternatives, and trade-offs |
| [`docs/operating-model.md`](docs/operating-model.md) | Reliability, security, performance, and ownership |
| [`docs/testing.md`](docs/testing.md) | Tests required before a release |
| [`report/page-inventory.yaml`](report/page-inventory.yaml) | Privacy-safe report structure |
| [`samples/dax-patterns.md`](samples/dax-patterns.md) | Generic DAX examples using fabricated objects |
| [`scripts/validate_portfolio.py`](scripts/validate_portfolio.py) | Automated structure, link, syntax, and privacy checks |

## Evidence and limits

The seven-page structure and aggregate metadata counts were observed through read-only metadata on **2026-08-01**. The metric examples, service targets, and operating controls are proposed design patterns; they are not claims of production performance or business impact.

## Related projects

- [Shared Control Tower Semantic Model](https://github.com/vothai17072002/supply-chain-control-tower-semantic-model)
- [Inventory Health Control Tower](https://github.com/vothai17072002/inventory-health-control-tower)
- [Fabric Medallion Supply Chain Platform](https://github.com/vothai17072002/fabric-medallion-supply-chain-platform)
