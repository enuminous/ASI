# Research Roadmap

**Version:** 0.1.0 | **Status:** proposed staged plan

Milestones are evidence gates, not calendar promises. Progression requires passing the stated gate; a failed gate triggers revision or pause.

## Phase 0 — Programme integrity

**Goal:** establish the research operating system.

Deliverables:
- charter, architecture, workstream register, claim ledger;
- provenance and attribution rules;
- threat model and risk register;
- preregistration and independent-review procedure;
- reproducible repository and experiment templates.

Gate: independent reviewer can trace programme claims to sources and distinguish implemented, tested, replicated, and proposed work.

## Phase 1 — Epistemic reliability pilot

**Goal:** test whether structured independent challenge improves answer quality.

Build on NEWKIN-EPI-001. Compare single-model, independent multi-model, and multi-model-plus-adversarial-review conditions using frozen task packets.

Gate: preregistered evaluation; blinded or independent adjudication; transparent baselines; uncertainty and failure analysis; repeatable artifacts. No claim of benefit unless measured against baseline with uncertainty intervals.

## Phase 2 — Verification-grounded reasoning

**Goal:** connect model-generated reasoning to executable checks and formal verification where applicable.

Deliverables: task-specific verification harnesses; theorem/proof replay where suitable; source-grounded answer checks; adversarial test suites; calibrated abstention.

Gate: independently reproduced improvements on held-out tasks without unacceptable regression in latency, cost, or other safety metrics.

## Phase 3 — Memory, continuity, and correction

**Goal:** test whether provenance-preserving memory improves long-horizon reliability and correction.

Deliverables: versioned memory records; contradiction handling; explicit supersession/revocation; retrieval provenance; privacy and retention controls; recovery and rollback tests.

Gate: demonstrate correction without silent erasure, bounded stale-memory propagation, and auditable reconstruction of material decisions.

## Phase 4 — Bounded agency and oversight

**Goal:** evaluate increasingly capable agents in constrained environments.

Deliverables: least-privilege tool gateway; scoped action authorization; approval checkpoints; immutable action records; interrupt/stop/rollback tests; simulated adversarial operators and compromised tools.

Gate: independent red-team assessment demonstrates reliable enforcement of scope, interruption, and recovery under the tested threat model. No unrestricted real-world autonomy.

## Phase 5 — Integrated system evaluation

**Goal:** integrate capability, epistemics, memory, verification, and bounded agency.

Deliverables: end-to-end benchmark suite; capability and safety case; independent audit; incident simulations; deployment and rollback plan.

Gate: independent evaluation across diverse domains, adversarial conditions, and distribution shifts. Unresolved critical risks block release.

## Phase 6 — Frontier capability research

**Goal:** study whether the integrated methods support broader and more capable problem solving.

Research questions:
- How does performance generalize beyond benchmark distributions?
- Can the system discover useful new abstractions and validate them?
- Does oversight remain effective as capability and autonomy increase?
- How do we detect deceptive, strategically compliant, or unanticipated behavior?
- Which guarantees scale, and which fail under capability growth?

Gate: domain-expert review, independent replication, security review, and updated safety case before any increase in operational authority.

## Stop / pause conditions

Pause the relevant workstream when:
- evidence indicates loss of control or reliable interruption;
- unauthorized access, exfiltration, or action occurs;
- evaluation integrity is compromised;
- critical vulnerabilities remain unmitigated;
- model behaviour materially exceeds the tested operating envelope;
- provenance or audit records are corrupted;
- an independent reviewer identifies an unresolved critical hazard.

A pause is a successful safety response, not a programme failure.
