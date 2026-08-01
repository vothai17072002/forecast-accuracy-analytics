# Senior/Team Lead interview guide

## 30-second answer

The product avoids treating forecast accuracy as one percentage. It governs forecast version and cohort, separates quarterly decisions from monthly diagnosis, pairs weighted error with signed bias, and measures value add against a like-for-like naive baseline. The lead-level challenge is balancing analytical depth with correctness, performance, accessibility, and release governance.

## Five-minute path

1. Clarify forecast grain, version cutoff, horizon, and closed-period rules.
2. Explain the KPI portfolio and why no metric stands alone.
3. Walk from executive overview to product-location detail.
4. Discuss visual-query budget and the 387-object maintainability signal.
5. Show the release-blocking test matrix and binding control.
6. Close with failure ownership and 10× evolution triggers.

## Challenge questions

- Is your “wMAPE” actually WAPE, and why does the naming matter?
- How do you handle actual = 0 or intermittent demand?
- Can a forecast appear accurate while being operationally biased?
- How do you compare a partial current month fairly?
- Why not create a separate semantic model for this report?
- What is your first action when P95 render time breaches target?

## Leadership narrative

- Start with the decision and metric ambiguity, not the visual catalogue.
- Explain which decision rights belong to business, data, semantic, report, platform, and release owners.
- Defend one rejected alternative and name the condition that would make you revisit the decision.
- Walk one failure from detection through containment, accountable escalation, and rollback.
- At 10× scale, ask which dimension actually grew—rows, cardinality, concurrency, query complexity, or freshness—before prescribing capacity.

## Evidence discipline

Use observed/inferred/proposed language and never invent adoption, savings, team scope, KPI improvement, incident history, or production control maturity. Present this repository as a sanitized architecture and governance case study; describe personal ownership only when approved evidence supports it.
