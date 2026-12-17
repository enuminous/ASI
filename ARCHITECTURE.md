# Proposed Research Architecture

**Status:** PROPOSED — conceptual decomposition; interfaces and integrations not yet validated.

## Overview

The programme studies a layered system. The layers are research domains, not a claim that a single integrated implementation exists.

1. **Capability and cognition** — models, tools, planning, reasoning, scientific and technical problem solving, and bounded recursive strategy improvement.
2. **Epistemic control** — claims, evidence, uncertainty, provenance, disagreement, calibration, and correction.
3. **Memory and continuity** — versioned memory, identity records, temporal consistency, source lineage, and reversible updates.
4. **Verification and assurance** — formal methods, test harnesses, adversarial evaluation, independent replication, and monitoring.
5. **Agency and authorization** — explicit permissions, scoped actions, human approval, revocation, and accountable execution.
6. **Interaction and environment** — human-facing interfaces, simulations, collaborative contexts, and bounded tool use.
7. **Governance and oversight** — policy, audit, incident response, independent review, and release decisions.

## Cross-cutting control plane

A control plane spans all layers:
- identity and authentication;
- least-privilege access;
- capability and tool-use policy;
- resource budgets and rate limits;
- audit logs and tamper-evident event records;
- monitoring and anomaly detection;
- human intervention, pause, rollback, and shutdown;
- security testing and incident response.

The control plane must not depend solely on the model it governs.

## Cross-cutting context and consequence review\n\nA proposed four-question review (FEEL, BENEFIT, MISSING, FRIEND) examines emotional pressure, incentives, omissions, and effects on affected people. It is intended as a context layer before evidence adjudication and consequential authorization, not as a truth test or automated ethical verdict. Its source attribution is recorded in [ASI-ETHICS-001](experiments/ASI-ETHICS-001/PROTOCOL.md): Beth Jones / ORION / TGS:ATE, with credit to @4thgrade.enthusiast and the Whole Story Project. This technical translation remains proposed and unvalidated.\n\n## Proposed interfaces

| Interface | Required contract |
|---|---|
| Claim → Evidence | Every material claim has source lineage, status, timestamp, and scope. |
| Memory → Revision | Updates preserve prior versions and explain supersession or revocation. |
| Agent → Tool | Tool actions are permission-checked, scoped, logged, and revocable. |
| Agent → Agent | Messages preserve origin, uncertainty, and independence; copied outputs are not independent evidence. |
| System → Evaluator | Evaluators receive frozen tasks, scoring rules, artifacts, and sufficient access to reproduce results. |
| System → Operator | Operators can inspect state, constrain actions, interrupt, and recover. |
| RSI loop → External gate | Candidate changes cannot alter the evaluator, task labels, resource cap, or permission boundary. |
| Release → Governance | Release decisions require evidence, risk review, accountable approvers, and rollback criteria. |

## Research lineage

- **EFMW:** candidate formal assurance and bounded verification methods.
- **RSI / MillieComplex:** the existing implementation lives in [enuminous/RSI](https://github.com/enuminous/RSI). It contains the bounded recursive strategy-improvement prototype, synthetic demonstration, replay controls, and RSI-SYNTH-001 protocol. ASI's RSI-EVAL-002 is the successor evaluation programme, not a duplicate implementation. Current code does not modify foundation-model weights or establish AGI.
- **Monolithic Zoo:** adversarial test families and reproducibility practices.
- **NEWKIN-EPI-001:** epistemic ledger, independent assessment, adversarial challenge, and cross-system convergence protocol.
- **Principals:** proposed authority and accountability framework for autonomous agents.
- **ORION / TriSphere:** conceptual research on structure, memory, transformation, and human–AI environments. These are not assumed to be physical theories or validated cognitive architectures.
- **ECHOSpiral / Ghost Rider / NewKin Council:** conceptual source architectures by A. Beth Jones / TGS:ATE / ORION; proposed technical mappings must be labelled as extensions, not source-authorized specifications.

## Dependency logic

Capability and RSI research may proceed in parallel with epistemic and assurance research. Increased autonomy is gated on demonstrated control, security, and correction properties. Memory persistence is gated on provenance, access control, deletion/retention policy, and recovery tests. Integration is gated on component-level tests and independent system-level evaluation.

## Non-equivalences

Do not conflate:
- model agreement with independent corroboration;
- formal proof of a model with truth of its assumptions;
- benchmark performance with general intelligence;
- state persistence with personal identity;
- cryptographic authorization with legitimate authority;
- a shutdown button with demonstrated corrigibility;
- a simulation with physical validation;
- a conceptual architecture with a deployed system.
