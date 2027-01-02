# COM4-COM5 Client Guide

Evaluate and integrate the bounded local HTTP interactions
provided by COM4 and COM5.

## Try — Obtain the Qualified Delivery

- [Qualified Delivery and qualification summary](https://github.com/f8tf-bouhdadi/f8tf-engineering-fabric/releases/tag/com4-com5-public-qualified-delivery-2027-01-02)
- [COM4 Engineering Service](COM4-ES/)
- [COM5 Engineering Service](COM5-ES/)

Qualified archive SHA-256:

    2a5cfbe06c6df6fed8a4d820ef4857588a8044e4e13fe094b327a049328a26e7

The original archive filename and construction-time candidate
status are preserved to maintain its exact verified identity.

The external qualification summary records the subsequent
internal qualification decision.

### Prerequisites

- Windows.
- .NET 8 ASP.NET Core Runtime.
- Python 3 and jsonschema for independent verification.
- Git Bash for the documented shell commands.

The required runtimes and Python dependency are external
prerequisites.

Verify the downloaded archive:

    sha256sum -c F8TF_COM4_COM5_PUBLIC_DELIVERY_2027-01-02_CANDIDATE.zip.sha256

Compare the digest with the published qualified identity.

Extract into a new client directory.

## Verify — Establish Independent Confidence

From the extracted bundle root:

    sha256sum -c CLIENT_BUNDLE_MANIFEST.sha256

Execute the independent verifier:

    python client/verify_bounded_com4_com5_delivery.py --delivery delivery --registry client/DELIVERY_CANDIDATE_IDENTITY.json --evidence ../client-evidence

Use a fresh evidence directory outside the extracted bundle.

Expected verification results:

    INTEGRITY_CONTROLS=7/7
    INDEPENDENT_HTTP_SCENARIOS=30/30
    CONTRACTUAL_RESPONSE_SCHEMAS=26/26
    HTTP_FRAMEWORK_BOUNDARIES=4/4
    TOTAL_INDEPENDENT_OBSERVATIONS=37/37

The historical candidate status reported by the bundled
verifier must be interpreted together with the external
qualification summary for this exact archive.

The delivery covers twelve internally qualified application
guarantees.

Independent observations are verification results, not
additional application guarantees.

## Integrate — Use the Declared Interfaces

From the delivery directory, verify runtime integrity:

    (cd runtime && sha256sum -c ../RUNTIME_MANIFEST.sha256)

### COM4 — Local HTTP RPC

Start the operator:

    dotnet runtime/F8TF.BoundedCommunication.Operator.dll COM4 0

Use the actual loopback port reported by the host.

Request interface: POST /rpc.

Supported operation: ping.

Example request:

    {"method":"ping","params":{}}

From a second terminal, replace PORT with the reported port:

    curl -i -H "Content-Type: application/json" --data '{"method":"ping","params":{}}' "http://127.0.0.1:PORT/rpc"

Expected HTTP status: 200.

Delivered contractual schemas:

- modules/COM/COM4_HTTP_RPC/contracts/schema/rpc_request.schema.json
- modules/COM/COM4_HTTP_RPC/contracts/schema/rpc_result.schema.json

Stop the COM4 operator after evaluation.

### COM5 — Local HTTP Route Selection

Start the operator:

    dotnet runtime/F8TF.BoundedCommunication.Operator.dll COM5 0

Use the actual loopback port reported by the host.

Request interface: POST /route.

Supported and default route: demo.

Example request:

    {"message":{"text":"hello"},"route_hint":"demo"}

From a second terminal, replace PORT with the reported port:

    curl -i -H "Content-Type: application/json" --data '{"message":{"text":"hello"},"route_hint":"demo"}' "http://127.0.0.1:PORT/route"

Expected HTTP status: 200.

Delivered contractual schemas:

- modules/COM/COM5_ROUTING_PIPELINE/contracts/schema/route_request.schema.json
- modules/COM/COM5_ROUTING_PIPELINE/contracts/schema/route_result.schema.json

Stop the COM5 operator after evaluation.

### Contractual Boundaries

Both interfaces use local loopback HTTP and JSON request bodies.

Maximum request size: 1,048,576 bytes.

The delivered operator contract and the four JSON schemas
remain the authorities for the offered interfaces.

The qualification does not establish:

- Remote RPC invocation.
- Distributed routing.
- Authentication or encryption guarantees.
- Idempotent execution guarantees.
- Production-scale qualification.
- External certification.

Do not infer idempotent execution from the accepted
idempotency_key request field.

Schema validation alone does not establish runtime execution
or customer-specific acceptance.

### Customer-Specific Integration

The public delivery permits bounded technical evaluation
and independent verification.

The qualified executable runtime is included in the delivery.

Additional contractual specifications, technical assessment,
composition and customer-specific qualification may be
requested separately.

Commercial exploitation requires a separate agreement.

- [Engineering Service Evaluation](../../../evaluation/)
- [Evaluation and Usage Conditions](../../../EVALUATION_TERMS.md)
- [Contact F8TF](https://github.com/f8tf-bouhdadi/f8tf-engineering-fabric/discussions)
