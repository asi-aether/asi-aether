# AION Engine API Documentation

This documentation is aligned with the PHP application in
`asi-aether-aion-engine-node-api/`. Source headers identify it as the **ASI Node
API** and describe its entry point as an API gateway. This is a source-based
description of the repository, not evidence that the service is deployed or
that every configured capability is enabled.

## Current implementation

The primary request handler and route dispatch are in [`../index.php`](../index.php).
Apache rewrites, environment-file blocking, log-file access denial, and
directory-index configuration are described by [`../.htaccess`](../.htaccess);
effective behavior depends on server configuration.

The application is an implemented PHP gateway with source for health routes,
provider/model and chat proxies, streaming and chunked chat, AARAB endpoints,
history and memory, RAG search, media processing, coding-agent operations,
dashboard and Sheets endpoints, and internal routes. Some feature areas are
explicitly gated by configuration. Route declarations and source code do not
prove that a feature is enabled, reachable, or production-ready.

## Source map

| Source path | Responsibilities visible in this checkout |
| --- | --- |
| `../index.php` | Request validation, CORS and OPTIONS handling, session setup, route matching, authentication/context, and response dispatch |
| `../Config/` | Runtime configuration, database access, and vertical configuration |
| `../Gateway/` | Provider clients, orchestration, DTOs, and gateway exceptions |
| `../Services/Cache/` | Redis client |
| `../Services/Integrations/` | Google Sheets client |
| `../Services/Logging/` | Structured application logging |
| `../Services/Media/` | Media-processing service |
| `../Services/Memory/` | Conversation memory |
| `../Services/Resilience/` | Circuit breaker and rate limiter |
| `../Services/Retrieval/` | Retrieval-augmented generation service |
| `../Services/Security/` | Access context and network policy |
| `../Services/Storage/` and `../Services/Text/` | Storage client and title generation |
| `../tests/` | Standalone health-endpoint and logger test scripts |

`../error_log.log` is a runtime log and is intentionally not reproduced or
documented by contents here. Do not commit credentials, private request data,
or log excerpts.

## Endpoint families

The root `index.php` route table and dispatch functions define the source-level
endpoint catalog. Current route families include health and readiness aliases,
models and provider health, chat and SSE chat, OpenAI-compatible completions,
AARAB processing/agents/history/brain, memory and RAG, media analysis/status,
coding-agent workflows, dashboards, title generation, and Sheets integration.
Exact methods and paths should be taken from the route table in source rather
than inferred from this summary.

The Engine retains an authenticated `POST /strata/missions` route for existing
clients to proxy supported owner-scoped mission actions to the Strata API.
Configure `AION_STRATA_API_URL` with the HTTPS Strata API origin and
`AUTH_USERINFO_URL` with Keystone's HTTPS `/users/me` endpoint. The Aether
AION Atlas source now uses Keystone's authenticated
`POST /users/me/strata/missions` route for Strata persistence; browser clients
must never call Strata directly. See
[`06-integration/application-integration.md`](06-integration/application-integration.md).

The gateway also resolves a vertical context, validates the user profile,
establishes access context, applies tenant/user rate limiting, and checks
configuration gates for selected capabilities. Treat those as source-defined
behavior and review the complete call path before describing access guarantees.

The Sheets source routes include `GET /sheets/health`, `GET /sheets/test`,
`POST /sheets/read`, `POST /sheets/analyze`, `POST /sheets/report`, and
`GET /sheets/diagnostics`. The read and analyze routes use the authenticated
user's Google Sheets credentials; all Sheets routes remain subject to the
`SHEETS_ENABLED` capability gate, which fails closed when unset.

## Interpreting the rest of this documentation

The architecture, engine-domain, intelligence, interface, security, integration,
operations, and roadmap documents describe intended designs unless they name a
matching implementation path. Some concepts (including inference, retrieval,
memory, and runtime integration) have related PHP code, but the documents do
not automatically specify those classes' actual behavior. Use the source map
above and inspect the implementation before relying on a contract or control.

## Tests and verification

Two PHP test scripts are present: `tests/HealthEndpointTest.php` exercises
health-route aliases, and `tests/LoggerTest.php` checks file-backed logging and
redaction. They are source evidence only until executed successfully. Do not
run the health test in an environment where it could append to a tracked
runtime log without first arranging an isolated log location.

