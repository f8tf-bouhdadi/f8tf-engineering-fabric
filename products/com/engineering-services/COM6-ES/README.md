# COM6-ES — Assured Stream Interaction Engineering Service

## Engineering Promise

Preserve the declared contractual semantics
of continuous information-flow interactions
between Stream Participants.

## When COM6 Is Relevant

- Distributed information-flow interactions.
- Explicit Flow Source and Flow Sink responsibilities.
- Preservation of flow identity and direction.
- Semantically identifiable stream compositions.

## Products

### Product 3 — Qualified Delivery

**Download and evaluate COM6.**

- [Download Qualified Delivery](https://github.com/f8tf-bouhdadi/f8tf-engineering-fabric/releases/download/com6-qualified-delivery-18bb6b51f9883230/F8TF_COM6_SEALED_DELIVERY_18bb6b51f9883230.tar.gz)
- [Download SHA-256 checksum](https://github.com/f8tf-bouhdadi/f8tf-engineering-fabric/releases/download/com6-qualified-delivery-18bb6b51f9883230/F8TF_COM6_SEALED_DELIVERY_18bb6b51f9883230.tar.gz.sha256)
- [Download Independent Client Verifier](https://github.com/f8tf-bouhdadi/f8tf-engineering-fabric/releases/download/com6-qualified-delivery-18bb6b51f9883230/VERIFY_CLIENT_COM6.sh)
- [Download verifier checksum](https://github.com/f8tf-bouhdadi/f8tf-engineering-fabric/releases/download/com6-qualified-delivery-18bb6b51f9883230/VERIFY_CLIENT_COM6.sh.sha256)

The archive retains its historical sealed identity.

Archive SHA-256:

`0e8c021120166b9b39c4eef29144c65cda5ce69f1914fb360e7f3684f404607a`

#### Evaluation prerequisites

- .NET 8 Runtime.
- ASP.NET Core 8 Runtime.
- Bash, curl, tar and SHA-256 verification tools.

#### Quick evaluation

Download the four assets into an evaluation directory.

~~~bash
sha256sum -c F8TF_COM6_SEALED_DELIVERY_18bb6b51f9883230.tar.gz.sha256
sha256sum -c VERIFY_CLIENT_COM6.sh.sha256

workspace="$(mktemp -d)"

COM6_CLIENT_VERIFY_ROOT="$workspace/client" \
COM6_CLIENT_VERIFY_PORT=5197 \
bash VERIFY_CLIENT_COM6.sh \
    F8TF_COM6_SEALED_DELIVERY_18bb6b51f9883230.tar.gz \
    F8TF_COM6_SEALED_DELIVERY_18bb6b51f9883230.tar.gz.sha256

rmdir "$workspace"
~~~

Use an available local port.

The verifier installs and operates COM6 in
an isolated client workspace and removes that
workspace when verification finishes.

Expected verdict:

`COM6 LCS-16 INDEPENDENT CLIENT VERIFICATION AND OPERATION: SATISFIED`

The independent client verification was
successfully replayed on 1 January 2027.

#### Verification results

| Verification responsibility | Result |
|---|---|
| Archive acquisition | Satisfied |
| Archive identity | Satisfied |
| Package integrity | Satisfied |
| Qualified delivery identity | Satisfied |
| Installation, start and availability | Satisfied |
| Logs, stop and uninstall | Satisfied |

The operational GET / endpoint demonstrates
runtime availability only.

It does not expose a technology-specific
Stream Participant interaction or independently
requalify the five Service Guarantees.

[Evaluation and usage conditions](../../../../EVALUATION_TERMS.md)

### Product 2 — Qualified Runtime

Internal executable qualification: 5/5 guarantees.

Qualified runtime components: 6/6.

Qualified Runtime Identity:

`c492257aae913a9f51baaf679b6c74639d84f5a790abe0a2b84df80602ef9776`

The qualified runtime and supporting identity
evidence are included in Product 3.

### Product 1 — Assured Specification

COM6 defines the contractual semantics of
declared Stream Interactions and their
constituent Flows independently of a particular
streaming technology.

Additional specification and integration
material may be requested from F8TF.

## Service Guarantees

| Guarantee | Contractual responsibility |
|---|---|
| G-COM6-01 | Declared Flow Preservation |
| G-COM6-02 | Flow Identity Preservation |
| G-COM6-03 | Flow Direction Preservation |
| G-COM6-04 | Flow Participation Preservation |
| G-COM6-05 | Stream Composition Preservation |

## Contract Boundary

COM6 does not establish loss-free delivery,
ordering, delivery acknowledgement,
exactly-once processing, retries, buffering,
backpressure, persistence, routing,
authentication, authorization or high availability.

These properties require separate engineering
services or explicitly qualified compositions.

COM6 is not a message broker or a complete
streaming platform.

## Integration and Commercial Assessment

[Discuss your integration requirements](../../../../evaluation/)

[Contact F8TF](https://github.com/f8tf-bouhdadi/f8tf-engineering-fabric/discussions)
