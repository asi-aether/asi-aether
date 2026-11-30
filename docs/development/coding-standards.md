# Coding standards

These are general expectations for future implementation; language-specific
standards must be selected when code is introduced.

- Keep changes cohesive, readable and covered by focused tests.
- Prefer explicit interfaces and dependency boundaries over unnecessary
  abstraction.
- Reuse existing patterns and avoid duplicated responsibilities.
- Validate inputs and surface errors explicitly; avoid silent fallbacks.
- Keep secrets, credentials and environment-specific configuration out of
  source control.
- Do not perform destructive database, data or infrastructure operations
  without explicit authorization and safeguards.
- Document public contracts, security assumptions and operational behavior.
- Consider compatibility and migration impact when changing interfaces.
- Make setup and deployment automation idempotent where applicable.

These standards do not imply that a language, framework or production service
has been selected.
