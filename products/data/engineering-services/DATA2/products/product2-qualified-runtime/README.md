# DATA2 — Product 2: Qualified Runtime

## Current Qualified Runtime — .NET 10

The current executable realization has undergone
differential qualification against the declared
9 Service Guarantees.

The qualified runtime inventory contains 38 files.

Qualified runtime identity record SHA-256
(delivery-facing representation):

`a61901b6159c8eb0748470b9b5ffc84c558cc6b907d14931bfc58b3eb74d6957`

The runtime is included in Qualified Delivery
1.1.0.

Technical qualification does not establish
publication or unrestricted distribution rights.

## Historical runtime baseline

The following material records the preceding qualified
realization and preserves its historical evidence.

---

**Version: 1.0.0**

Lifecycle scope: LCS-08 through LCS-10.

## Executable Realization

The DATA2 executable realization implements the authoritative
persistent document storage service contract.

Technology binding: .NET and SQLite.

## Executable Qualification

| Qualification evidence | Result |
|---|---:|
| Service Guarantees | 9/9 satisfied |
| Historical interaction observations | 22 |
| Complementary observations | 19 |
| Independent observation evaluation | 41/41 |
| Negative qualification controls | 2/2 |
| Technical failure checks | 4/4 |

## Demonstrated Technical Properties

- Contract admission before persistent access.
- Stable document identity.
- Controlled document state evolution.
- Conditional mutation safety.
- Content integrity verification.
- Non-mutating retrieval of established state.
- Consistent content and classification observation.
- Legacy database migration compatibility.

## Qualified Runtime Identity

Qualified executable:

`DATA2_IndexStoreRunner.dll`

SHA-256:

`65c45f568d743d29c3291c1ed5945bec9ef38727d03b17de0ee1c01a8f89760d`

The frozen runtime inventory contains 29 files.

A byte-identical non-incremental executable rebuild
was demonstrated.

## Qualification Boundary

Qualification concerns the exact evaluated runtime
and its declared service guarantees.

The presence of platform-specific dependencies does not
establish qualification on every platform.

## Availability

Qualified Runtime has been established.

Binary distribution remains subject to redistribution review.

[Explore Qualified Delivery](../product3-qualified-delivery/)

[Explore Assured Specification](../product1-assured-integration-ready-specification/)

[Return to DATA2](../../)
