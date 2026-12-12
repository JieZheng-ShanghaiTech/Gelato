# As-built architecture and trust boundaries

Gelato is a host-orchestrated TypeScript workspace. The runtime advances an
artifact-backed state machine; packages do not share mutable clinical objects
or bypass the host's trusted resolvers.

## Four decision-support stages

1. **Patient state.** Governed case evidence, timelines, semantic features,
   and knowledge context are assembled into an evidence bundle. A draft state
   is validated and locked against its inputs.
2. **Candidate planning.** The planner receives only governed context and emits
   candidate interventions. A candidate is not a recommendation or order.
3. **Safety review.** Deterministic checks and a regional-guideline feasibility
   proxy produce findings and revision requirements that feed back into
   candidate revision and re-ranking. Site feasibility is not inferred.
4. **Final verification.** Trusted resolvers re-read referenced artifacts,
   verify lineage and safety disposition, and build a clinician-review package.

## Mapping to the AAAI-27 broad-to-local method

The [AAAI-27 paper](paper.md) presents Gelato as a broad-to-local workflow that
maps onto the runtime stages above:

| Paper stage | Runtime stages and packages |
| --- | --- |
| Event-driven incremental patient-state tracking | Governed evidence assembly and locked snapshots (`@gelato/pi-evidence`, `@gelato/pi-semantic`, `@gelato/pi-patient-state`) |
| Action exploration with multi-view evidence | Cross-jurisdictional governed retrieval and candidate-only planning (`@gelato/pi-knowledge-warehouse`, `@gelato/pi-intervention-planner`) |
| Safety- and jurisdiction-aware deliberation | Candidate safety checks and regional-guideline proxy (`@gelato/pi-clinical-safety-review`) feeding revision in `@gelato/pi-intervention-planner` |
| Traceable clinician-review output | Lineage/digest verification and terminal clinician-review package build (`@gelato/pi-final-verifier`, `@gelato/agent-core`) |

Semantic preflight, knowledge retrieval, evidence loading, persistence, and
evaluation support these stages but do not weaken their boundaries.

## Trust boundaries

| Boundary | Trusted responsibility | Untrusted or constrained input |
| --- | --- | --- |
| Semantic sidecar | release validation and file policy | data files and returned rows |
| Host runtime | clocks, resolvers, stores, policy bindings | model/tool requests |
| Package tools | closed schemas and deterministic gates | candidate prose and refs |
| Retrieval adapters | allowlists, provenance, explicit backend config | external content |
| Final verifier | ref re-resolution and digest comparison | caller-supplied artifact bodies |

Missing artifacts, policy versions, source bindings, or resolver capabilities
cause an unavailable/rejected result rather than a best-effort clinical claim.
PostgreSQL table names and historical audit identifiers are compatibility
surfaces, not branding APIs.
