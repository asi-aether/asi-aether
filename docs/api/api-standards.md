# API standards

These are proposed standards for future interfaces. Select and validate
specific protocols, schemas and tooling during implementation.

## Contract requirements

- **Versioning:** define a compatibility policy and version breaking changes
  explicitly.
- **Authentication and authorization:** state caller identity, scopes,
  permissions and enforcement point for every operation.
- **Request and response:** use documented schemas, stable identifiers and
  explicit optionality; avoid leaking internal implementation structures.
- **Errors:** provide a consistent machine-readable error category and safe
  message. Do not mask failures with success-shaped responses.
- **Reliability:** specify timeouts, idempotency, retries, cancellation and
  rate-limit behavior where relevant.
- **Health and discovery:** distinguish liveness, readiness and capability
  discovery; do not expose sensitive environment details.
- **Audit and observability:** define relevant events and correlation
  identifiers while excluding secrets and unnecessary sensitive payloads.
- **Documentation:** publish contract, authorization requirements, examples,
  deprecation policy and support status with the implementation.

No path, verb, schema, status code or endpoint is defined as available by
this document. See [service contracts](service-contracts.md).
