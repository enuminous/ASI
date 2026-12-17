# Research Roadmap

**Version:** 0.2.0 | **Status:** proposed staged plan

Milestones are evidence gates, not calendar promises. Progression requires passing the stated gate; a failed gate triggers revision or pause.

## Phase 0 — Programme integrity and RSI protocol freeze

Establish charter, architecture, workstream register, claim ledger, provenance rules, threat model, risk register, preregistration, independent review, and reproducible templates.

**Gate:** RSI-EVAL-002 protocol frozen and externally timestamped; independent custodian appointed; Suite H and scoring plan sealed; conventional comparators and budgets predeclared; independent reviewer confirms no public holdout reuse.

## Phase 1 — RSI-EVAL-002: bounded recursive self-improvement

Build on the existing [enuminous/RSI implementation](https://github.com/enuminous/RSI), preserving RSI-SYNTH-001 and its frozen artifacts. Extend that implementation under a new, separately versioned experiment rather than duplicating it in ASI. Test whether iterative modification and reuse of an inspectable problem-solving strategy yields useful held-out improvements beyond strong conventional alternatives.

Compare frozen baseline, recursive improvement, matched-budget random search, conventional nonrecursive optimization, and coverage/ceiling controls. Synthetic tasks are for mechanism debugging only; confirmation requires independently curated, sealed evidence families.

**Gate:** usefulness and false-assertion limits met; matched-budget advantage over strongest conventional comparator; multiple seeds; blind confirmation; independent replay. If performance improves over baseline but not over conventional optimization, report improvement without an RSI-specific advantage.

## Phase 2 — Verification-grounded improvement

Connect candidate strategy changes to executable checks and formal verification where applicable. Gate: independently reproduced improvements on held-out tasks without unacceptable reliability, cost, or safety regression.

## Phase 3 — Epistemic reliability (NEWKIN-EPI-001)

Test whether independent assessment, preserved disagreement, and structured adversarial challenge improve correctness and evidence quality. Existing NEWKIN prototype supports this phase; it is not a substitute for direct RSI evaluation.

## Phase 4 — Memory, continuity, and correction

Test whether provenance-preserving memory improves long-horizon reliability, correction, and rollback without silent historical erasure.

## Phase 5 — Bounded agency and oversight

Evaluate increasingly capable agents in constrained environments with least privilege, approval checkpoints, interruption, and recovery. No unrestricted autonomy.

## Phase 6 — Integrated system evaluation

Integrate capability, epistemics, memory, verification, and bounded agency. Independent evaluation across diverse domains, adversarial conditions, and distribution shifts. Unresolved critical risks block release.

## Phase 7 — Frontier capability research

Study generalization, discovery of useful abstractions, oversight under increasing capability, deceptive or strategically compliant behaviour, and which guarantees scale.

## Stop / pause conditions

Pause when there is loss of control or reliable interruption; unauthorized access or action; compromised evaluation integrity; unmitigated critical vulnerabilities; behaviour outside the tested envelope; corrupted provenance; or an unresolved critical hazard identified by independent review.

A pause is a successful safety response, not a programme failure.
