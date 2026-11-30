# System architecture

## Status

This is the proposed logical architecture. No platform services or
interfaces described here are implemented by this repository.

## Logical layers

```mermaid
flowchart TB
  APP["Arybit applications<br/>AARAB · GeoAlterSense · DIOS · Arybit AI"]
  AETHER["AETHER infrastructure<br/>Platform · infrastructure · knowledge · agents · governance"]
  AION["AION intelligence engine<br/>Inference · reasoning · runtime · distributed execution"]
  RES["Computational resources<br/>CPU · GPU · memory · storage · networking"]
  APP -->|"governed interfaces"| AETHER
  AETHER -->|"documented engine integration"| AION
  AION -->|"workload execution"| RES
```

The arrows show intended dependency directions, not current integrations.
Applications should consume stable interfaces; AETHER should coordinate
platform and infrastructure concerns; AION should execute intelligence
workloads on allocated resources.

## Cross-cutting concerns

Identity and access, configuration, audit, governance and observability
apply across layers. Their ownership, enforcement points, data flows and
failure behavior must be specified before implementation. They are design
requirements, not existing controls.

## Deployment and process boundaries

The logical layers do not require one service per component. Early versions
may run multiple responsibilities together. Split components only when
independent scaling, isolation, release cadence, fault containment or team
ownership justifies the operational cost.

See [deployment models](../deployment/deployment-models.md) for deployment
considerations.
