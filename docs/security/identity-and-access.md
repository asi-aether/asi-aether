# Identity and access

Identity and access capabilities are planned design concerns, not implemented
features.

## Requirements to resolve

- Identify human users, services, agents and administrative identities
  distinctly.
- Select authentication and federation mechanisms for the supported
  deployment context.
- Define role-based permissions and resource-scoped authorization; roles
  alone may not express all tenant or data boundaries.
- Enforce least privilege and deny-by-default behavior at service boundaries.
- Define service credential issuance, storage, rotation, revocation and
  workload identity.
- Make authorization decisions auditable without recording secrets.
- Specify behavior during identity-provider or policy-service outages.

Do not invent roles, permissions, token formats or identity endpoints before
the use cases and threat model are established.
