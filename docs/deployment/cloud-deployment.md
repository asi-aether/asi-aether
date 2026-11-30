# Cloud deployment

Cloud deployment is a target to evaluate, not an available deployment
procedure.

Before selecting a provider, document the required regions, data residency,
identity integration, network exposure, secret and key handling, resource
quotas, observability, backup and disaster recovery, cost controls and exit
strategy. Keep provider-specific behavior behind adapters where practical;
avoid claiming portability until tested across the relevant providers.

No cloud account, infrastructure-as-code, provider adapter or cloud runtime is
configured by this repository.
