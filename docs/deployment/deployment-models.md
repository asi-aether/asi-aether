# Deployment models

The architecture targets deployment flexibility. These models are not
currently implemented or supported by this repository.

| Model | Design considerations |
| --- | --- |
| Cloud | Provider portability, identity integration, network boundaries, cost and regional data handling |
| Private | Customer-controlled compute, storage, identity, upgrades and operational ownership |
| Hybrid | Explicit data and workload placement across trust boundaries; connectivity and failure modes |
| On-premises | Capacity planning, local operations, update distribution and dependency availability |
| Edge | Constrained resources, intermittent connectivity, local data protection and remote lifecycle management |
| Distributed compute | Scheduling, locality, failure recovery, resource authorization and cross-site observability |

For any selected model, document supported versions, dependencies, trust
boundaries, networking, data flow, backup and recovery, upgrade and rollback,
monitoring, responsibility assignments and tested limitations.

Dedicated Arybit compute hardware, GPU clusters and distributed networking
are future possibilities, not current requirements or available products.
