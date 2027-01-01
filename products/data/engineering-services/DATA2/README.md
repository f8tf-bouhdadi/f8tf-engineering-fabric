# DATA2-ES — Assured Persistent Document Storage Engineering Service

**Preserve document content. Control state transitions. Verify integrity.**

## Enterprise Need

Establish, preserve, retrieve, replace and remove persistent
documents while maintaining control of their identity,
current state and content integrity.

## Engineering Service

DATA2 provides contractual persistent document management
with explicit operation outcomes and conditional mutation.

![Enterprise View](uml/01_ODP_Enterprise_UseCases.svg)

## Service Guarantees

1. Document identity preservation.
2. Document establishment and replacement.
3. Retrieval determination.
4. Deletion determination.
5. Metadata and classification consistency.
6. Contractual interaction rejection.
7. Explicit operation outcomes.
8. Conditional mutation safety.
9. Document content integrity.

## Lifecycle Products

### Product 3 — Qualified Delivery

Sealed delivery verified and operated in an isolated client environment.

**Download and evaluate DATA2.**

- [Download Qualified Delivery 1.1.0](https://github.com/f8tf-bouhdadi/f8tf-engineering-fabric/releases/download/data2-qualified-runtime-delivery-v1.1.0/F8TF_DATA2_QUALIFIED_RUNTIME_DELIVERY_1.1.0.tar.gz)
- [Download SHA-256 checksum](https://github.com/f8tf-bouhdadi/f8tf-engineering-fabric/releases/download/data2-qualified-runtime-delivery-v1.1.0/F8TF_DATA2_QUALIFIED_RUNTIME_DELIVERY_1.1.0.tar.gz.sha256)
- [Release details](https://github.com/f8tf-bouhdadi/f8tf-engineering-fabric/releases/tag/data2-qualified-runtime-delivery-v1.1.0)

[Evaluation and usage conditions](../../../../EVALUATION_TERMS.md)

**Evaluation prerequisites**

- .NET 10 runtime.
- Windows x64 with Bash in the exercised environment.
- SHA-256 verification and standard shell utilities.
- Python 3 for operational verification.
- Writable database and response locations.

**Quick evaluation**

1. Download the archive and SHA-256 checksum.
2. Verify the sealed archive SHA-256 and extract it.
3. Read `README_OPERATOR.md`.
4. Execute `bash ./VERIFY_QUALIFIED_RUNTIME.sh`.
5. Execute `bash ./VERIFY_RUNTIME.sh`.
6. Review the document-management verification outcomes.

The runtime verification uses an isolated SQLite database.

Contractual client interactions are available through
`RUN_DATA2.sh`, together with the supplied
integration schemas and samples.

These procedures verify delivered runtime identity
and documented operational behaviour. They do not
constitute a complete independent requalification
of all nine Service Guarantees.

[Explore Qualified Delivery 1.1.0](products/product3-qualified-delivery/)

### Product 2 — Qualified Runtime

Exact executable realization qualified against nine Service Guarantees.

[Explore Qualified Runtime](products/product2-qualified-runtime/)

### Product 1 — Assured Integration-Ready Engineering Service Specification

Authoritative specifications, contracts, RM-ODP viewpoints and assurance.

[Explore Assured Specification](products/product1-assured-integration-ready-specification/)

## Demonstrated Engineering Results

| Evidence | Result |
|---|---:|
| Service Guarantees | 9 satisfied |
| Evaluated observations | 41/41 |
| Negative qualification controls | 2/2 |
| Technical failure checks | 4/4 |
| Technical lifecycle | LCS-01 through LCS-16 |

## Contractual Integration

Four JSON interaction types: put, get, delete and stats.

![Computational View](uml/03_ODP_Computational_Sequences.svg)

## Composition and Reuse

DATA2 is an autonomous reusable Engineering Service.

Composition-level guarantees require separate qualification.

## Evaluation and Contact

[Contact F8TF](https://github.com/f8tf-bouhdadi/f8tf-engineering-fabric/discussions)
