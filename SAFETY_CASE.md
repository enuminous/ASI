# Safety and Governance Case

**Status:** Initial programme-level safety requirements; not a completed safety case.

## 1. Safety objective

Prevent increases in capability or autonomy from silently exceeding the programme's tested ability to understand, constrain, interrupt, and recover the system.

## 2. Core hazards

| Hazard | Example failure | Required controls |
|---|---|---|
| Epistemic failure | Confident false claim or correlated model error | Provenance, independent evaluation, uncertainty, adversarial challenge |
| Authority failure | Agent takes action outside legitimate scope | Least privilege, explicit authorization, approval gates, revocation |
| Loss of control | Interrupt or shutdown ineffective | External control plane, tested interruption, resource isolation |
| Memory corruption | False or stale records become authoritative | Versioning, source lineage, integrity checks, correction and rollback |
| Security compromise | Tool, credential, or data access abused | Isolation, secrets hygiene, access controls, logging, red-team testing |
| Evaluation failure | Benchmark leakage or biased scoring | Frozen tasks, blinded scoring, independent adjudication |
| Deceptive compliance | System appears compliant while violating intent | Adversarial tests, behavioural monitoring, independent inspection |
| Overclaiming | Prototype presented as validated ASI or safety | Claim ledger, status discipline, review and publication gates |

## 3. Authority model

- The system may only perform actions explicitly permitted by its current scope.
- Permission is granted by an accountable human or institution, not inferred by the model.
- High-impact, irreversible, external, or rights-affecting actions require explicit human authorization.
- Revocation and interruption must be available outside the agent's control.
- The agent cannot modify its own permission boundary or appoint itself an authority.
- All material actions must be logged with actor, authorization, scope, inputs, outputs, and result.

## 4. Initial operating envelope

Early experiments are offline or sandboxed, use synthetic or properly licensed data, and have no autonomous access to production systems, public posting, financial transactions, credential stores, or self-replication. Tool use is mediated by a separate permission gateway. Resource limits and stop conditions are explicit.

## 5. Change and self-modification policy

No unsupervised recursive self-modification in the initial programme. Any research into model updates, agent code changes, or policy changes must be:
- version-controlled and reviewable;
- tested in an isolated environment;
- evaluated against frozen regression and safety suites;
- reversible;
- approved by an accountable human;
- accompanied by a documented threat and impact assessment.

## 6. Release gates

A release candidate requires:
1. documented intended use and prohibited use;
2. capability evaluation against baselines;
3. epistemic reliability evaluation;
4. security and misuse review;
5. corrigibility and interruption tests;
6. independent red-team review;
7. incident response and rollback plan;
8. named accountable approver;
9. unresolved-risk register and explicit acceptance decision.

Critical unresolved hazards block release.

## 7. Incident response

On suspected loss of control, unauthorized action, data exposure, evaluation compromise, or critical vulnerability: stop affected execution, revoke relevant access, preserve logs, notify responsible reviewers, investigate root cause, remediate, and require re-evaluation before resumption.

## 8. Limits

This document is a starting safety framework, not proof of safety, certification, legal advice, or evidence that the controls have been implemented. Each component requires testing in its actual environment.
