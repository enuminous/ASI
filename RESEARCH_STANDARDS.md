# Research and Evidence Standards

## 1. Claim record

Every material claim should record:
- stable claim ID and exact statement;
- claim type: empirical, mathematical, software, interpretive, normative, or speculative;
- author and source provenance;
- assumptions and scope;
- evidence artifacts and methods;
- date and version;
- current epistemic status;
- known counterevidence and limitations;
- reviewer and review independence;
- conditions for revision, supersession, or retraction.

## 2. Epistemic statuses

Use the NEWKIN-EPI-001 vocabulary with explicit operational criteria:
- **ASSERTED:** stated, not yet supported by adequate evidence.
- **SUPPORTED:** at least one relevant evidence source supports the scoped claim.
- **CORROBORATED:** independent evidence sources support it; independence is documented.
- **VERIFIED:** a specified verification procedure has passed for the stated property and assumptions.
- **CONTRADICTED:** adequate evidence conflicts with the claim as stated.
- **UNRESOLVED:** evidence is insufficient, ambiguous, or conflicting.
- **SUPERSEDED:** replaced by a newer scoped claim; prior record retained.
- **REVOKED:** withdrawn with reason; history retained.

Statuses are not a single universal ranking. A mathematical proof, empirical replication, and software test establish different kinds of things.

## 3. Reproducibility

Every experiment must include:
- preregistered question, hypotheses, outcomes, and analysis plan;
- task and dataset provenance, licensing, and frozen versions;
- model/system identifiers and configuration where available;
- prompts, tool settings, seeds, environment, dependencies, and code;
- exclusions, missing data, and deviations;
- raw or privacy-safe reproducible outputs;
- scoring rubric and adjudication protocol;
- uncertainty estimates and negative results.

## 4. Independence

Two model outputs are not independent merely because they come from different products. Record shared base models, training lineage if known, shared tools, shared prompts, shared source packets, and copied intermediate outputs. Human evaluators should be blinded to condition where feasible.

## 5. Evaluation

Report:
- baseline and comparator;
- primary and secondary outcomes;
- confidence or uncertainty intervals;
- calibration and abstention;
- subgroup/task-family performance;
- error taxonomy;
- robustness under perturbation and distribution shift;
- costs, latency, and failure rates;
- all protocol deviations.

No benchmark score alone establishes general intelligence or ASI.

## 6. Formal methods

State the formal system, axioms, definitions, assumptions, theorem statement, proof artifact, toolchain versions, trusted computing base, and replay instructions. Distinguish kernel-checked proofs from informal arguments and from code tests.

## 7. Publication and correction

Publish limitations alongside results. Corrections should append a dated record and link superseded versions. Do not silently rewrite historical claims. External contributions retain attribution and license constraints.

## 8. AI assistance

Disclose material AI assistance in drafting, code generation, analysis, and review. AI-generated content is not independent review of itself. Human responsibility for claims, release decisions, and external communications remains explicit.
