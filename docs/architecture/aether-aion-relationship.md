# AETHER and AION relationship

## Product boundary

- **ARYBIT AETHER — Intelligence Infrastructure:** owns platform services,
  infrastructure coordination, resource management, integration, governance
  and operations.
- **ARYBIT AION — Intelligence Engine:** owns model execution, inference,
  reasoning, orchestration of intelligence workloads and runtime behavior.
- **Applications:** own product-specific workflows and consume platform and
  engine capabilities through governed interfaces.

The relationship is **AETHER powered by AION**. The brand statements are
**AETHER — Infrastructure for Intelligence** and **AION — Engineered to
Think**.

## Integration rule

AETHER should consume AION through documented, versioned interfaces. AETHER
may request or coordinate an intelligence workload and provide infrastructure
context; AION remains responsible for executing the workload and reporting
its lifecycle and outcome. The exact protocol, schemas and deployment
topology are not selected.

Do not couple applications to internal AION implementation details or make
AETHER's platform API a substitute for engine-specific behavior.

## Evolution

Keep AION independently identifiable and evolvable even when it shares
infrastructure or a release with AETHER. Changes to the boundary should
preserve compatibility where practical and be recorded as an ADR when they
materially change responsibilities or contracts.
