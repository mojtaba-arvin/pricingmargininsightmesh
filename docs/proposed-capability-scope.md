# Proposed Capability Scope

All items below are **proposed reusable capability areas**, not implemented software.

| Area | Proposal-level intent | Unresolved details |
|---|---|---|
| Cost composition | Represent cost components used in pricing/margin analysis. | Component model, allocation, units, timing, currency, rounding. |
| Price elasticity | Support analysis of price elasticity. | Data requirements, estimation method, assumptions, validation. |
| Promotion economics | Support analysis of promotion economics. | Baselines, attribution, incremental effects, time windows. |
| Fee normalization | Normalize fee inputs for comparison. | Fee taxonomy, taxes, inclusions, currency, jurisdiction. |
| Margin boundaries | Represent margin boundaries or constraints. | Definition of margin, cost basis, thresholds, authority. |
| Quote comparison | Compare quote alternatives. | Comparable scope, terms, fees, validity, exclusions. |
| Explainable revenue scenarios | Describe revenue scenarios with inspectable assumptions. | Scenario variables, calculation semantics, sensitivity, evidence. |

## Explicitly not established

- Any formula, algorithm, statistical method, model, or calculation result.
- Currency conversion, tax, fee, or accounting policy.
- Price recommendations, automatic repricing, quote generation, or contract decisions.
- Data connectors, customer/supplier records, or commercial integrations.
- APIs, schemas, package interfaces, deployment architecture, or hosting.
- Target user roles or decision authority.
- A released package or independent product.

## Host decision

The package host and integration point are open. Do not create a new repository based on this proposal. Only an explicit approved CREATE disposition can authorize an independent repository; PACKAGE, EXTEND, MERGE, DEFER, REJECT, and PROPOSED cannot.
