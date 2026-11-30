# Security architecture

## Status

This is a set of design objectives, not a description of deployed controls.
Threat modeling and implementation-specific review are required before
relying on any control.

## Design objectives

- Apply least privilege to users, workloads and service identities.
- Authenticate service-to-service communication and authorize each operation.
- Protect secrets with a dedicated secret-management approach; never store
  credentials in source control or logs.
- Plan encryption in transit and at rest, including key ownership and
  rotation.
- Isolate tenant data and workloads according to validated threat models.
- Produce tamper-aware audit records for security-relevant decisions and
  administrative operations.
- Minimize sensitive data collection, propagation and retention.
- Monitor security events and define response ownership before operating
  services.
- Assess private-network and air-gapped operation requirements explicitly.

## Trust boundaries

Treat application callers, AETHER services, AION execution, external
providers, knowledge stores and administrative interfaces as distinct trust
boundaries until analysis demonstrates otherwise. Define authentication,
authorization, allowed data flows and failure behavior at each boundary.

See [identity and access](identity-and-access.md),
[audit and governance](audit-and-governance.md) and
[data residency](data-residency.md).
