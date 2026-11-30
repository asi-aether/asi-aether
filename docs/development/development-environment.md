# Development environment

No application development environment is defined yet because the repository
contains no service implementation or dependency manifest.

When implementation begins:

1. Select the language and toolchain for a specific component.
2. Record supported operating systems and exact setup prerequisites.
3. Use a reproducible dependency-management approach and commit appropriate
   lock files.
4. Provide `.env.example` only when the implementation requires configuration;
   never include real secrets or environment-specific values.
5. Document startup, test, lint, formatting and teardown commands.
6. Make local setup safe to repeat and avoid destructive database or
   infrastructure operations.

Do not install every technology listed in the [technology strategy](../../README.md#10-technology-strategy).
