# ASI Research Experiments

The programme begins with recursive self-improvement (RSI), not multi-model consensus.

## EXP-001 — RSI-EVAL-002: Bounded Recursive Self-Improvement

**Priority:** First ASI experiment  
**Status:** DESIGN / NOT FROZEN / NOT APPROVED FOR CONFIRMATORY EXECUTION / NOT RUN

Question: Does a bounded recursive procedure that modifies and reuses its own problem-solving strategy produce reproducible, useful held-out improvements beyond a fixed baseline, matched-budget random search, and strong conventional nonrecursive optimization?

This is a minimal operational RSI test. The modifiable object is an inspectable policy/strategy, not foundation-model weights or the system's authority boundary.

- [RSI-EVAL-002 protocol](RSI-EVAL-002/PROTOCOL.md)
- [Decision record](RSI-EVAL-002/DECISION-RECORD.md)

The protocol controls for the Abstention Trap through answerable recall, coverage, false assertions, matched-budget comparators, independent task custody, multiple seeds, and blind confirmation. Numeric thresholds remain unapproved pending power analysis and independent review.

## Existing implementation foundation — enuminous/RSI

[enuminous/RSI](https://github.com/enuminous/RSI) is the existing MillieComplex implementation repository. It contains the executable synthetic demonstration and frozen RSI-SYNTH-001 protocol. Preserve it as the implementation source of truth; do not duplicate or silently replace it inside ASI. RSI-EVAL-002 is the successor evaluation design, to be implemented by extending the existing repo under a separately versioned protocol and experiment record.

## EXP-002 — NEWKIN-EPI-001: Epistemic Reliability

**Status:** DESIGN / EXISTING PROTOTYPE ARTIFACTS / NOT RUN AS A CONFIRMATORY MULTI-MODEL STUDY

Question: Does independent assessment plus structured adversarial challenge improve correctness, source fidelity, calibration, and correction compared with a single-model baseline?

NEWKIN-EPI-001 supplies candidate epistemic controls and an evidence ledger for later RSI experiments. It is a supporting workstream, not the first ASI experiment and not a substitute for testing recursive improvement.

Existing project: https://github.com/enuminous/papers/tree/main/research/newkin-epi-001

## Future experiment register

- EXP-003 — Verification-grounded improvement: test which candidate modifications can be checked by executable tests or formal methods.
- EXP-004 — Provenance-preserving long-horizon memory and correction.
- EXP-005 — Bounded tool-use authorization, interruption, and recovery.
- EXP-006 — Capability transfer and robustness under distribution shift.
- EXP-007 — Independent red-team evaluation of integrated system behaviour.

Every experiment requires a scoped protocol, source lineage, risk review, preregistered outcomes, and explicit failure condition. Negative and inconclusive results are retained.


## EXP-008 — ASI-ETHICS-001: Four-Question Context and Consequence Review

**Priority:** Supporting governance and evaluation protocol  
**Status:** PROPOSED / NOT IMPLEMENTED / NOT FROZEN / NOT RUN

Question: Does a structured review of emotional pressure, incentives, omissions, and human consequences improve contextual judgment without degrading factual accuracy, calibration, or appropriate uncertainty?

- [Protocol](ASI-ETHICS-001/PROTOCOL.md)
- [Decision record](ASI-ETHICS-001/DECISION-RECORD.md)

Source framework: Beth Jones / ORION / TGS:ATE, incorporating the contribution shared by Beth and crediting @4thgrade.enthusiast and the Whole Story Project. This is a proposed technical translation, not a claim of source-author approval. The four questions do not replace evidence, proof, or authorization. This experiment is separate from RSI-EVAL-002 and does not modify its protocol.
