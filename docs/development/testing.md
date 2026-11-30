# Testing strategy

There is no application test suite yet. Tests should be introduced alongside
implemented behavior, not as empty scaffolding.

For each service or library, define appropriate focused unit tests,
integration tests for real boundaries, contract tests for published
interfaces and architecture checks for important dependency rules. Tests
must be deterministic, safe to run repeatedly and independent of production
systems unless specifically authorized.

Document required fixtures, external dependencies and cleanup behavior.
Never use real credentials or production data in tests. A passing test suite
is evidence for the tested scope only; it is not proof of production
readiness.
