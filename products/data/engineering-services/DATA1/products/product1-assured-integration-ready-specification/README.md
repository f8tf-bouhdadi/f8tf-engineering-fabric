# DATA1 Product 1 — Assured Integration-Ready Engineering Service Specification

## Version

1.0.1

## Lifecycle Scope

LCS-01 through LCS-07.

## Engineering Assurance

- 8 authoritative Service Guarantees.
- 2 contractual interfaces.
- 5 RM-ODP viewpoint specifications.
- 6 correspondence specifications.
- 7 correspondence rules.
- 67 correspondence links.
- 8 Specification Proof Obligations.
- 9 realization responsibilities.
- 6 UML projections.

Revision 1.0.1 explicitly establishes the supported
temporal domain and preserves the existing guarantees.

The revised registration and query representations
passed 48 temporal schema checks.

## Download

- [Assured Specification 1.0.1](https://github.com/f8tf-bouhdadi/f8tf-engineering-fabric/releases/tag/data1-assured-integration-ready-specification-v1.0.1)

The complete package contains 56 files
and 55 integrity manifest entries.

## Recipient Verification

Verify the archive against its published SHA-256 checksum.

After extraction, run:

    bash ./VERIFY_CLIENT.sh

Optional representation verification:

    python scripts/verify_product1_contracts.py
    python scripts/verify_temporal_contracts.py

The required Python dependencies are documented
inside the package.

## Boundary

Product 1 establishes specification assurance.

It does not contain executable qualification
or an operational runtime delivery.
