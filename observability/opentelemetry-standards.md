# OpenTelemetry Tracing Standards

To ensure cross-service visibility, all microservices must implement OpenTelemetry for distributed tracing.

## Required Tags (Baggage)
Every trace must include the following attributes at the root span:
- `service.name`: The name of the microservice.
- `service.version`: The semantic version / git hash of the deployment.
- `tenant.id`: For multi-tenant systems, the ID of the client making the request.
- `transaction.id`: The core correlation ID that travels across all HTTP and Message Bus boundaries.

## Propagation
Context propagation must use the **W3C Trace Context** standard (`traceparent` and `tracestate` HTTP headers).

```mermaid
sequenceDiagram
    participant User
    participant Gateway as API Gateway
    participant Auth as Auth Service
    participant Pay as Payment Service

    User->>Gateway: POST /pay
    Note over Gateway: Generates Trace ID: 4bf92f...
    Gateway->>Auth: Validate JWT (traceparent: 4bf92f...)
    Auth-->>Gateway: OK
    Gateway->>Pay: Process (traceparent: 4bf92f...)
    Note over Pay: Logs attached to Trace ID
    Pay-->>User: 200 OK
```
