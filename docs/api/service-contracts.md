# Service contract boundaries

The following capability names describe intended boundaries, not available
APIs. Contract details must be designed, reviewed and tested before use.

| Boundary | Intended responsibility | Questions to resolve |
| --- | --- | --- |
| Platform | Common AETHER capabilities and discovery | Which operations are shared, and who may invoke them? |
| Infrastructure | Environment and resource abstractions | How are provider details isolated and resource authority enforced? |
| Compute | Resource requests and workload placement | What are allocation, quota, cancellation and failure semantics? |
| Knowledge | Authorized retrieval and knowledge lifecycle | How are source permissions, provenance, residency and deletion represented? |
| Agents | Agent and workflow lifecycle | What are execution limits, approval gates and termination semantics? |
| Governance | Policy and evidence lifecycle | Which policy is authoritative and how are decisions audited? |
| AION integration | Intelligence workload execution | How are model selection, input handling, status and result metadata represented? |

For each contract specify ownership, consumers, data classification,
authentication, authorization, schema, version compatibility, failure
semantics, observability and test strategy.
