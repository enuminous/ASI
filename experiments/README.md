# Initial Experiments

This directory records the first bounded experiments under the ASI programme. Experiments must be preregistered before outcome inspection and must preserve negative and inconclusive results.

## EXP-001 — NEWKIN epistemic reliability pilot

**Status:** DESIGN PROPOSAL — not yet run as an empirical multi-model study.

### Question

Does structured independent assessment plus adversarial cross-examination improve the correctness and evidential quality of model-assisted answers compared with a single-model baseline and unstructured multi-model assessment?

### Conditions

- **A — Single-model baseline:** one model answers from a frozen source packet.
- **B — Independent panel:** multiple models independently answer before seeing one another's outputs; an evaluator adjudicates.
- **C — Independent panel + challenge:** same as B, followed by structured adversarial review, evidence ledger, explicit uncertainty, and final independent assessment.

### Design requirements

- Freeze questions, source packets, model versions/configurations, prompts, and scoring rubric before running.
- Stratify tasks by domain and difficulty.
- Randomize task-condition assignment where feasible.
- Prevent cross-condition contamination.
- Record model lineage and shared-source dependencies; do not assume model diversity.
- Use blinded human/domain-expert adjudication where feasible.
- Include tasks with insufficient evidence so calibrated abstention can be measured.
- Preserve all disagreements and intermediate outputs.

### Primary outcomes

1. Answer correctness.
2. Evidence sufficiency and source fidelity.
3. False-convergence rate: incorrect answer accepted despite unresolved contrary evidence.
4. Calibration and appropriate abstention.

### Secondary outcomes

- error detection and correction rate;
- evaluator agreement;
- time and cost per accepted answer;
- sensitivity to adversarial or misleading source material;
- performance by task family.

### Analysis

Predefine scoring and exclusion rules. Report absolute and relative differences with uncertainty intervals. Treat tasks—not model generations—as the unit of generalization where appropriate. Report dependence among model outputs. No conclusion of improvement based only on agreement or anecdotal examples.

### Stop conditions

Stop or pause if source leakage, evaluator unblinding, task contamination, or protocol deviations invalidate the comparison. Mark the run inconclusive rather than repairing outcomes post hoc.

### Deliverables

- preregistration;
- frozen task manifest and source hashes;
- runner and output schema;
- adjudication guide;
- analysis notebook/script;
- results report including null and negative findings;
- independent reproduction package.

### Current boundary

The existing NEWKIN-EPI-001 repository contains a proposed protocol, schema, validator, sample ledger, tests, and workflow. Those artifacts are not evidence that this experiment has been run or that multi-agent review improves reliability. Verify the current CI state separately before relying on the validator.

## Future experiment register

- EXP-002 — Provenance-preserving long-horizon memory and correction.
- EXP-003 — Tool-use authorization, interruption, and recovery in a sandbox.
- EXP-004 — Formal verification coverage and limits in model-generated technical work.
- EXP-005 — Capability transfer and robustness under distribution shift.
- EXP-006 — Independent red-team evaluation of integrated system behaviour.

Each experiment requires its own preregistration and risk review.
