# Private and on-premises deployment

Private and on-premises operation are design targets, not supported product
deployments.

Evaluate ownership of compute, storage, networking, identity, secrets,
monitoring, patching, backups, upgrades and incident response. Document
hardware and capacity assumptions, connectivity requirements, update
distribution, external dependencies and offline operation constraints.

Air-gapped operation requires a separate dependency, artifact, update and
security review. Do not imply it is supported until the full lifecycle is
tested without external connectivity.
