# Application Integration

**Status: Source implementation present for the Aether AION Atlas; deployment and live connectivity are unverified.**

## Application responsibilities

Applications own their domain workflows, user-facing interaction, product policy,
and application-specific data. The Aether AION Atlas source connects to the Aether Engine for engine
capabilities and to Keystone for owner-scoped Strata mission persistence.
Mercury remains the mission execution and status authority; Strata stores the
bounded mission record. This repository does not establish that the services
are deployed or reachable.

## Integration pattern

An application authenticates its users, obtains an authorized engine context through
an approved platform or deployment boundary, requests a declared AION capability, and
handles bounded outcomes. It must not rely on model output as proof of authorization or
correctness. Application data access remains under the application's own policy.

## Contract requirements

Define caller identity, tenant scope, capability, input/output schemas, data
classification, deadlines, idempotency, status/result access, audit, and errors.
Applications should have explicit fallback behavior when AION is unavailable; they
must not imply success when execution was skipped.

## Aether AION Atlas mission persistence

The Atlas calls Keystone's authenticated `POST /users/me/strata/missions` route
for owner-scoped mission operations. Keystone forwards supported mission CRUD
actions and the user's bearer token to
`https://aether-aion-strata-engine.arybit.co.ke/api/v1/missions` over verified
HTTPS. Strata derives ownership from its authenticated user context; callers
cannot choose an owner ID. Keystone's upstream is configured with
`AION_STRATA_API_URL`, which defaults to the HTTPS production host. The
Aether Engine's `POST /strata/missions` route remains available for existing
clients, but the Atlas source uses Keystone for this data path.

Atlas login and user-profile requests use Keystone at
`https://aether-keystone-identity.arybit.co.ke`. Keystone validates the bearer
token before proxying; Strata independently verifies the same user through
`AUTH_API_BASE` (`/users/me`). Configure the Strata identity URL to Keystone;
do not pass identity-service secrets to the browser.

Mission execution, approval, cancellation, retry, and status polling remain on the
Mercury API. Atlas stores the Mercury mission ID, objective, AOI polygon, status,
and limited workflow metadata in Strata; it does not copy evidence or full request
payloads. Atlas browser code must use the Keystone proxy rather than call Strata
directly. The Atlas origin must remain in the Keystone CORS allowlist.

