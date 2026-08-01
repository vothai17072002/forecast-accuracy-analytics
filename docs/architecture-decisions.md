# Architecture decisions

These are sanitized reference decisions derived from the documented design. They demonstrate decision quality and revisit logic; they do not claim formal production approval, personal decision authority, or a complete historical ADR log.

## ADR-001 — Govern forecast version and as-of selection upstream

- **Decision:** Resolve the approved forecast version/horizon cohort before executive KPI aggregation.
- **Alternatives:** Let each visual choose a version; aggregate every submitted version; select latest timestamp dynamically without cutoff governance.
- **Consequence:** Logic becomes reproducible, but late submissions require an explicit restatement policy.
- **Revisit trigger:** Planning cadence or version semantics change.

## ADR-002 — Pair weighted error with cohort and bias diagnostics

- **Decision:** Use volume-weighted error for portfolio performance, but pair it with signed bias and segment distributions.
- **Alternative:** One universal accuracy percentage.
- **Consequence:** The product is more honest about high-volume dominance, at the cost of additional explanation.
- **Revisit trigger:** Users require intermittent-demand or low-volume methods such as scaled error.

## ADR-003 — Process Value Add uses a like-for-like naive baseline

- **Decision:** Compare planned and naive forecasts over identical period, horizon, and eligibility populations.
- **Consequence:** Missing baseline data blocks PVA rather than silently changing the cohort.
- **Revisit trigger:** Baseline method or business benchmark changes.

## ADR-004 — Separate overview and diagnostic pages

- **Decision:** Keep quarterly/monthly decision pages concise and move dense analysis to drill-through/detail.
- **Alternative:** One canvas with every visual and slicer.
- **Consequence:** More navigation state must be tested, but executive clarity and query control improve.
- **Revisit trigger:** Usage telemetry shows users consistently bypass a page or journey.

## ADR-005 — Bind reports through environment-aware deployment

- **Decision:** Treat semantic-model binding as a deployment parameter with a post-deploy assertion.
- **Consequence:** Promotion needs an explicit release step; accidental Dev binding becomes release-blocking.
- **Revisit trigger:** Deployment tooling provides a stronger native binding guarantee.
