# COM1-ES — Bounded Framed Message Interaction Engineering Service

COM1-ES is a reusable communication engineering brick with explicit Service
Guarantees and three successive assurance products designed to reduce risk
across specification, realization and delivery:

- **Product 3 — Qualified Delivery**
  reduces **Delivery & Acquisition Risk**.
- **Product 2 — Qualified Runtime**
  reduces **Realization & Qualification Risk**;
- **Product 1 — Assured Integration-Ready Engineering Service Specification**
  reduces **Specification & Integration Risk**;

The complete public engineering surface remains inspectable from the Service
Contract and Service Guarantees through specification, integration,
qualification and independent client verification.

## When COM1-ES Is Relevant

COM1-ES is intended for systems in which application messages are exchanged
over a stream-oriented communication environment and message boundaries,
complete reception and interaction-failure isolation must be explicit
contractual properties.

Typical situations include:

- length-prefixed TCP application protocols;
- integration gateways receiving framed messages;
- industrial or legacy socket-based services;
- communication boundaries where incomplete or oversized messages must not
  enter normal application processing.

COM1-ES is not merely a framing implementation.

It is an Engineering Service whose Product 1 specification makes the required
interaction guarantees explicit, preserves them across the RM-ODP viewpoints
and exposes an integration-ready realization prescription.

## Engineering Service Products

COM1-ES is provided through three successive lifecycle products governed by
the same authoritative Service Guarantees.

### Product 3 — Qualified Delivery

**Download and evaluate COM1.**

- [Download Qualified Delivery](https://github.com/f8tf-bouhdadi/f8tf-engineering-fabric/releases/download/com1-qualified-runtime-delivery-v1.0.0/F8TF_COM1_QUALIFIED_RUNTIME_DELIVERY_1.0.0.tar.gz)
- [Download SHA-256 checksum](https://github.com/f8tf-bouhdadi/f8tf-engineering-fabric/releases/download/com1-qualified-runtime-delivery-v1.0.0/F8TF_COM1_QUALIFIED_RUNTIME_DELIVERY_1.0.0.tar.gz.sha256)

Requirements: .NET 8 Runtime, Bash, Python 3, tar and sha256sum.

The published archive retains its historical Qualified Runtime Delivery name.

Product 3 extends Product 2 through the delivery boundary and establishes an
independently verifiable and operable Qualified Delivery.

Product 3 documentation:

- [Product 3 — Qualified Delivery](products/product3-qualified-delivery/README.md)

Its public presentation remains separate from Product 2 and does not alter
the Product 1 or Product 2 engineering boundaries.

The authoritative COM1-ES Service Guarantees are not redefined between these
three products.

### Product 2 — Qualified Runtime

**Public qualification documentation**

Product 2 extends Product 1 through executable realization, executable
qualification and Qualified Runtime Identity.

Public Product 2 documentation exposes qualification and runtime-identity
information without publishing the private development source tree.

The qualified runtime is included in Product 3:

- [COM1 Qualified Runtime Delivery 1.0.0](https://github.com/f8tf-bouhdadi/f8tf-engineering-fabric/releases/tag/com1-qualified-runtime-delivery-v1.0.0)

Product 2 documentation:

- [Product 2 — Qualified Runtime](products/product2-qualified-runtime/README.md)

### Product 1 — Assured Integration-Ready Engineering Service Specification

**Public downloadable product**

Product 1 defines and assures the COM1-ES specification and provides the
integration-ready realization prescription.

The assured specification is published as:

- [COM1 Assured Integration-Ready Specification 1.0.0](https://github.com/f8tf-bouhdadi/f8tf-engineering-fabric/releases/tag/com1-assured-integration-ready-specification-v1.0.0)

Product 1 documentation:

- [Product 1 — Assured Integration-Ready Engineering Service Specification](products/product1-assured-integration-ready-specification/README.md)

## Product 1 — Public Specification Surface

This public surface exposes:

**COM1-ES Product 1 — Assured Integration-Ready Engineering Service Specification**

Product 1 defines what COM1-ES commits to provide, how its authoritative Service
Guarantees are preserved across the RM-ODP specification chain, and how an
independent integrator may derive a conforming realization without redefining
the Service Contract or Service Guarantees.

## Enterprise Objective

Enable bounded application-message interaction over a stream-oriented
transport so that message boundaries are explicit, inadmissible or incomplete
framed inputs are not treated as valid messages, and failure of one interaction
does not prevent subsequent interactions.

## Authoritative Service Guarantees

COM1-ES defines four authoritative Service Guarantees:

- `G-COM1-BOUNDED` — Bounded Frame Acceptance
- `G-COM1-COMPLETE` — Complete Frame Reception
- `G-COM1-RESPONSE` — Response After Complete Admissible Input
- `G-COM1-ISOLATION` — Client Interaction Failure Isolation

See:

- [Service Contract](SERVICE_CONTRACT.md)

## RM-ODP Engineering Service Specification

The Service Contract and Service Guarantees are specified through five RM-ODP
viewpoint specifications:

1. [Enterprise Specification](specification/enterprise.md)
2. [Information Specification](specification/information.md)
3. [Computational Specification](specification/computational.md)
4. [Engineering Specification](specification/engineering.md)
5. [Technology Specification](specification/technology.md)

The Service Guarantees remain authoritative across these specifications.

## Specification Assurance

The preservation of the authoritative Service Guarantees across the Product 1
specification and correspondence structure is made explicit through:

- applicable correspondence mappings between RM-ODP viewpoint specifications;
- Specification Proof Obligations derived from those mappings.

See:

- [RM-ODP Correspondence Specifications](specification/COM1_ODP_CORRESPONDENCE_SPECIFICATIONS.md)
- [Specification Proof Obligations](assurance/SPECIFICATION_PROOF_OBLIGATIONS.md)

## UML Projections

The authoritative RM-ODP textual specifications have corresponding UML
projections for engineering communication and integration:

1. [Enterprise UML](uml/enterprise.puml)
2. [Information UML](uml/information.puml)
3. [Computational UML](uml/computational.puml)
4. [Engineering UML](uml/engineering.puml)
5. [Technology UML](uml/technology.puml)
6. [RM-ODP / UML4ODP Correspondence UML](uml/correspondences.puml)

The five viewpoint UML projections and the transversal correspondence UML
projection do not introduce additional Service Guarantees, RM-ODP viewpoints or
lifecycle stages.

See also:

- [RM-ODP / UML Index](specification/ODP_UML_Index.md)

## Integration Readiness

Product 1 exposes the realization prescription required by an independent
integrator to derive a conforming implementation while preserving the upstream
Service Contract and Service Guarantees.

See:

- [Product 1 Realization Mapping](realization/PRODUCT1_REALIZATION_MAPPING.md)
- [Integrator Traceability Map](integration/INTEGRATOR_TRACEABILITY_MAP.md)

The Integrator Traceability Map provides a guarantee-to-realization navigation
projection and introduces no new Service Guarantee, specification obligation,
Specification Proof Obligation or realization responsibility.

## Product 1 Boundary

Product 1 includes specification assurance and realization mapping.

It does not include:

- an executable realization;
- executable qualification;
- Qualified Runtime;
- delivery qualification;
- Qualified Delivery;
- independent client operation.

Those concerns belong to subsequent lifecycle products.

## Product 1 Chain

    Service Contract
        ->
    Authoritative Service Guarantees
        ->
    RM-ODP Specifications
        <->
    UML Projections

    RM-ODP Specifications
        ->
    RM-ODP Correspondence Mappings
        ->
    Specification Proof Obligations
        ->
    Specification Assurance
        ->
    Product 1 Realization Mapping
        ->
    Assured Integration-Ready Engineering Service Specification
