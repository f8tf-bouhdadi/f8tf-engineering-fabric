# DATA1-ES — Deterministic Audit Query Engineering Service

**Register reliably. Query deterministically. Preserve traceability.**

DATA1-ES is a reusable Engineering Service for systems
that require reliable audit-index registration and
deterministic retrieval of recorded information.

## Engineering Promise

Register audit-index entries through an explicit
contractual interface and retrieve consistent results
under equivalent queries and unchanged indexed state.

![DATA1 Enterprise View](uml/01_ODP_Enterprise_UseCases.svg)

## When DATA1 Is Relevant

- Engineering verification and audit.
- Industrial event traceability.
- Administrative transaction history.
- Financial-system audit trails.
- Distributed-system observability.
- AI-system execution traceability.

These are potential application contexts, not
claims of sector-specific qualification.

## Service Guarantees

DATA1-ES establishes eight Service Guarantees:

1. Stable contractual interface.
2. Explicit registration outcome.
3. Registration idempotence.
4. Conflicting identity rejection.
5. Existing-entry preservation.
6. Source-reference preservation.
7. Deterministic query results.
8. Repeatable query execution.

## Lifecycle Products

### Product 3 — Qualified Delivery

LCS-11 through LCS-16.

A sealed delivery verified and operated from an isolated
client environment without requiring development source code.

**Download and evaluate DATA1.**

- [Download Qualified Delivery 1.2.0](https://github.com/f8tf-bouhdadi/f8tf-engineering-fabric/releases/download/data1-qualified-runtime-delivery-v1.2.0/F8TF_DATA1_QUALIFIED_RUNTIME_DELIVERY_1.2.0.tar.gz)
- [Download SHA-256 checksum](https://github.com/f8tf-bouhdadi/f8tf-engineering-fabric/releases/download/data1-qualified-runtime-delivery-v1.2.0/F8TF_DATA1_QUALIFIED_RUNTIME_DELIVERY_1.2.0.tar.gz.sha256)
- [Release details](https://github.com/f8tf-bouhdadi/f8tf-engineering-fabric/releases/tag/data1-qualified-runtime-delivery-v1.2.0)

[Evaluation and usage conditions](../../../../EVALUATION_TERMS.md)

**Evaluation prerequisites**

- .NET 10 runtime.
- Windows x64 with Bash in the exercised environment.
- SHA-256 verification and standard shell utilities.
- Writable runtime-state and response locations.

**Quick evaluation**

1. Download the archive and SHA-256 checksum.
2. Verify the sealed archive SHA-256 and extract it.
3. Read `README_OPERATOR.md`.
4. Execute `bash ./VERIFY_QUALIFIED_RUNTIME.sh`.
5. Execute `bash ./VERIFY_RUNTIME.sh`.
6. Review the registration and query verification outcomes.

The runtime verification uses an isolated SQLite database.

Contractual client interactions are available through
`REGISTER_DATA1.sh` and `QUERY_DATA1.sh`, together with the supplied
integration schemas and samples.

These procedures verify delivered runtime identity
and documented operational behaviour. They do not
constitute a complete independent requalification
of all eight Service Guarantees.

- [Explore Qualified Delivery 1.2.0](products/product3-qualified-delivery/)

### Product 2 — Qualified Runtime

LCS-08 through LCS-10.

An exact executable realization qualified against
all eight DATA1 Service Guarantees.

- [Explore Qualified Runtime](products/product2-qualified-runtime/)

### Product 1 — Assured Integration-Ready Engineering Service Specification

LCS-01 through LCS-07.

The authoritative Service Contract, RM-ODP specifications,
correspondences, UML projections, specification assurance
and integration responsibilities.

- [Explore Assured Specification 1.0.1](products/product1-assured-integration-ready-specification/)

## Contractual Interaction

![DATA1 Computational View](uml/03_ODP_Computational_Sequences.svg)

## Previous Public Delivery

The original Standard Qualified Delivery 1.0
remains available as a historical qualified baseline.

- [Standard Qualified Delivery 1.0](https://github.com/f8tf-bouhdadi/f8tf-engineering-fabric/releases/tag/data1-standard-qualified-delivery-v1.0)

## Engineering Service Composition

DATA1-ES is an autonomous Engineering Service.

It can participate in qualified compositions
that combine deterministic audit queries with
complementary data services.

## Evaluation and Contact

Discuss your specific interaction requirements,
integration constraints and acceptance criteria.

- [Contact and technical discussion](https://github.com/f8tf-bouhdadi/f8tf-engineering-fabric/discussions)
