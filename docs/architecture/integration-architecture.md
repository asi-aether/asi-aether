# Integration architecture

Integrations are proposed boundaries, not configured connections. Each
integration should have an owner, documented contract, supported version
range, authentication model, timeout behavior, failure semantics and
observability expectations.

## Integration classes

| Class | Intended direction |
| --- | --- |
| AION engine | AETHER coordinates workloads through an explicit engine contract |
| Applications | Applications consume documented AETHER and AION capabilities |
| Compute providers | AETHER adapters expose resource capabilities without leaking provider-specific assumptions |
| Knowledge systems | Retrieval and storage adapters enforce authorization and data boundaries |
| Identity providers | Platform identity integrates through an explicitly selected federation or identity contract |

## Contract lifecycle

1. State the use case, data exchanged and authority of each participant.
2. Define authentication, authorization, versioning and compatibility rules.
3. Specify timeout, retry, idempotency, cancellation and error behavior.
4. Document telemetry and audit events without exposing sensitive payloads.
5. Validate with contract tests when implementations exist.

Do not add integration code or credentials until the integration is selected
and authorized. Keep provider adapters isolated so providers can be replaced
without changing application contracts.
