# ASI — Research Programme

**A research programme toward capable, coherent, corrigible, and accountable superintelligent systems.**

- **Repository:** `enuminous/ASI`
- **Programme status:** Foundational charter and research plan
- **Version:** 0.2.0
- **Initiated:** 2026-12-16
- **Stewardship:** Monolithic LLC / EFMW research
- **Conceptual relationships:** Integrates selected research directions from EFMW, RSI/MillieComplex, NEWKIN-EPI-001, ORION, TriSphere, Principals, and related work. Their authorship and provenance remain distinct.

> **North star:** Develop and rigorously evaluate the scientific, technical, and governance foundations for systems that could exceed human capabilities across a broad range of domains while remaining understandable, corrigible, evidence-responsive, and accountable.

This repository establishes the programme. It does **not** claim that superintelligence has been achieved, that the proposed architecture is complete, or that the component projects have been validated as one system.

## Start here

1. [Programme Charter](CHARTER.md) — mission, scope, assumptions, non-goals, and principles.
2. [Research Architecture](ARCHITECTURE.md) — proposed layers, interfaces, and dependencies.
3. [Research Roadmap](ROADMAP.md) — staged milestones and evidence gates.
4. [Workstreams](WORKSTREAMS.md) — coordinated research areas and deliverables.
5. [Research and Evidence Standards](RESEARCH_STANDARDS.md) — claim states, provenance, reproducibility, and review.
6. [Safety and Governance Case](SAFETY_CASE.md) — threat model, authority boundaries, and release gates.
7. [Initial Experiments](experiments/README.md) — first bounded empirical programme.

## Programme thesis

Capability alone is not a sufficient objective. A system that becomes more capable must also improve its ability to:
- represent what it knows and does not know;
- preserve provenance, uncertainty, disagreement, and revision history;
- detect and correct errors, including correlated errors across models;
- remain corrigible under distribution shift, pressure, and increasing capability;
- distinguish technical capability from legitimate authority;
- expose decisions to independent evaluation and meaningful challenge.

The programme treats these as research hypotheses and engineering requirements to be tested—not as properties already established by naming an architecture.

## Core research question

**Can we develop systems whose general problem-solving capability grows while their epistemic reliability, corrigibility, interpretability, and accountability remain measurable and robust?**

## First experiment: RSI-EVAL-002

The first ASI experiment tests whether a bounded recursive procedure that modifies and reuses its own problem-solving strategy can improve held-out performance beyond a frozen baseline, matched-budget random search, and strong conventional nonrecursive optimization. The modifiable object is an inspectable strategy/policy—not foundation-model weights, external permissions, or the evaluation system. Confirmation requires independent task custody, multiple seeds, matched budgets, blind evaluation, and coverage-aware metrics. See [the protocol](experiments/RSI-EVAL-002/PROTOCOL.md).

**Status: DESIGN / NOT FROZEN / NOT APPROVED FOR CONFIRMATORY EXECUTION / NOT RUN.** The historical RSI-SYNTH-001 PASS remains unchanged. The retrospective Abstention Trap analysis showed why answerable recall, coverage, and strong conventional comparators are mandatory. No general RSI or AGI result is claimed.

## Existing RSI implementation — retain and build on it

The programme's implementation foundation is the existing [enuminous/RSI repository](https://github.com/enuminous/RSI), which contains the MillieComplex recursive strategy-improvement prototype, runnable CLI, deterministic replay and verification commands, archived synthetic demonstration, tests, and the frozen RSI-SYNTH-001 v1.0.0 protocol. RSI-EVAL-002 is the next research/evaluation protocol; it is **not a replacement repository and not a rewrite of that implementation**.

The existing RSI-SYNTH-001 results and artifacts remain intact. RSI-EVAL-002 should reuse and extend the existing code where appropriate, while introducing the stronger comparator arms, coverage-aware outcomes, independent task custody, and confirmation controls specified in its protocol. Changes to the RSI implementation belong in `enuminous/RSI`, with versioned interfaces and provenance recorded here in ASI.

## Context and consequence protocol\n\n[ASI-ETHICS-001](experiments/ASI-ETHICS-001/PROTOCOL.md) formalizes the four questions shared by Beth: FEEL, BENEFIT, MISSING, FRIEND. It is a separate proposed supporting protocol for Ascent, ORION's Gate, and Proofs Arena. It does not alter RSI-EVAL-002 or replace factual evidence evaluation. Attribution to Beth Jones / ORION / TGS:ATE and @4thgrade.enthusiast / Whole Story Project is preserved.\n\n## Supporting work

NEWKIN-EPI-001 supplies candidate methods for independent assessment, adversarial challenge, evidence provenance, and disagreement preservation. It is the second experiment priority and an enabling epistemic control—not a replacement for direct RSI evaluation.

## Status vocabulary

- **PROPOSED** — design or hypothesis, not implemented.
- **IMPLEMENTED** — code or procedure exists; effectiveness not established.
- **TESTED** — a defined test was executed; scope and result must be reported.
- **REPLICATED** — an independent party reproduced the result.
- **VALIDATED** — evidence supports the stated claim within a defined scope.
- **UNRESOLVED** — evidence is insufficient, conflicting, or incomplete.
- **RETIRED** — superseded or abandoned with provenance preserved.

No status is upgraded by rhetoric, model consensus, or publication alone.

## Repository map

```
.
├── README.md
├── CHARTER.md
├── ARCHITECTURE.md
├── ROADMAP.md
├── WORKSTREAMS.md
├── RESEARCH_STANDARDS.md
├── SAFETY_CASE.md
└── experiments/
    ├── README.md
    └── RSI-EVAL-002/
        ├── PROTOCOL.md
        └── DECISION-RECORD.md
```

## Attribution and provenance

- EFMW and Monolithic LLC research contributions are attributed to Matthew Chenoweth Wright / Monolithic LLC, with AI assistance disclosed where applicable.
- NEWKIN-EPI-001 is a Monolithic/EFMW technical extension and pilot proposal; the underlying NewKin Council, Ghost Rider, Watermelon, and ECHOSpiral conceptual architectures are attributed to A. Beth Jones / TGS:ATE / ORION. No endorsement or approval is implied.
- ORION and TriSphere conceptual origins are attributed to A. Beth Jones / TGS:ATE / ORION. This programme may investigate formal and computational correspondences without claiming authorship, approval, or physical validation of those source concepts.
- Each imported method, dataset, paper, implementation, and external contribution must retain its own source, author, license, and validation status.

## Contribution rule

Every material claim must be traceable to a source, a derivation, an executable test, or a clearly labelled hypothesis. Every experiment must state what would count as failure. Safety constraints apply to research infrastructure as well as deployed systems.
