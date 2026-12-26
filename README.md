# PricingMarginInsightMesh — Shared Package Proposal

**Status: proposed shared capability; no standalone CREATE authorization.**

A proposal for reusable pricing and margin primitives—not an approved independent product, repository, or service.

## Decision boundary — read before treating this repository as a product

Prior planning classifies PricingMarginInsightMesh as a **proposed shared capability/package** for pricing, margin, and revenue analysis. It is not an approved independent repository.

The existence of this public repository, its name, its About description, or the proposal below does **not** constitute approval to create or operate a standalone product repository or service.

- Only an explicit, approved **CREATE** decision authorizes an independent repository.
- **PACKAGE**, **EXTEND**, **MERGE**, **DEFER**, **REJECT**, and **PROPOSED** do not authorize independent-repository creation.
- No standalone CREATE authorization is established here.
- Until a host repository and integration decision are explicitly approved, this remains a proposal/reference profile. Do not release a package or present it as an available service.

See [creation and authorization boundary](docs/creation-authorization-boundary.md).

## Proposed reusable capability areas

The proposed package profile covers reusable primitives for:

- cost composition;
- price elasticity;
- promotion economics;
- fee normalization;
- margin boundaries;
- quote comparison;
- explainable revenue scenarios.

These are proposal areas only. No formulas, schemas, APIs, algorithms, models, data sources, or implementation behavior are established by this repository.

See [proposed capability scope](docs/proposed-capability-scope.md) and [package proposal](docs/package-proposal.md).

## What remains undecided

- Which existing product or shared platform, if any, should host these primitives.
- Which capabilities should be packaged together versus extended in an existing component.
- Required inputs, outputs, formulas, currencies, fee/tax treatment, and rounding rules.
- Intended users, authority, data sources, integration contracts, and acceptance evidence.
- Whether any future independent repository is justified; that requires its own explicit approved CREATE decision.

See [discovery questions](docs/discovery-questions.md).

## Current status

**Implemented:** no package implementation is established by this repository's current contents.

**Released:** no package release or standalone service is authorized or claimed.

**Verified:** no pricing, margin, elasticity, promotion, fee, quote, or revenue-scenario behavior is claimed as validated.

Do not infer approval or implementation from this repository's public existence.

## Repository engineering baseline

The inherited engineering baseline remains available while the proposal is evaluated.

- The canonical public Agent Skills catalog is at [.agents/skills/README.md](.agents/skills/README.md).
- Repository-specific agent guidance is in [AGENTS.md](AGENTS.md).
- The inherited Pending Work recovery contract is documented in [docs/architecture/pending-work-recovery.md](docs/architecture/pending-work-recovery.md); it describes repository engineering workflow, not pricing functionality.
- The Gateway operation-routing contract is documented in [docs/gateway-operation-routing.md](docs/gateway-operation-routing.md). The central Gateway uses an Issue Inbox; the authenticated GitHub integration can create and read Issues for request transport, so the absence of a dedicated Gateway tool is not a tooling blocker.
- The original template README and positioning are preserved at [docs/bootstrap-template-reference.md](docs/bootstrap-template-reference.md) and [docs/bootstrap-template-positioning.md](docs/bootstrap-template-positioning.md).

## Documentation

- [Package proposal](docs/package-proposal.md)
- [Creation and authorization boundary](docs/creation-authorization-boundary.md)
- [Proposed capability scope](docs/proposed-capability-scope.md)
- [Discovery questions](docs/discovery-questions.md)
- [Documentation index](docs/product-documentation-index.md)
- [Proposal positioning](docs/project-positioning.md)

## License

This repository retains its inherited MIT license. That license does not authorize creation of a standalone product repository or imply that a package implementation is approved.
