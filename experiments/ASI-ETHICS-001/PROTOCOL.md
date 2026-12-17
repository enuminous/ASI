# ASI-ETHICS-001 — Four-Question Context and Consequence Protocol

**Programme:** enuminous/ASI  
**Status:** PROPOSED / NOT IMPLEMENTED / NOT FROZEN / NOT RUN  
**Version:** 0.1.0-draft  
**Conceptual source:** Beth Jones / ORION / TGS:ATE, incorporating the four questions shared by Beth and crediting @4thgrade.enthusiast and the Whole Story Project.  
**Technical research proposal:** Matthew Chenoweth Wright / Monolithic LLC / EFMW, with AI assistance.  
**Attribution boundary:** This protocol is a proposed technical translation. It does not imply that Beth Jones, @4thgrade.enthusiast, or the Whole Story Project authored, reviewed, approved, or endorsed this implementation.

## 1. Purpose

Operationalize four reflective questions as a context-and-consequence examination that can precede evidence assessment and consequential decisions. The protocol is intended to teach and evaluate awareness without fear, curiosity without cynicism, and empathy alongside analysis.

The four questions do not determine whether a factual claim is true. They help identify emotional pressure, incentives, omissions, framing, and human consequences. Their outputs must remain distinct from factual evidence labels and authorization decisions.

## 2. The four questions — source wording

### 1. FEEL

**What is this trying to make me feel?**

Notice the emotional push before obeying it: happiness, hunger, jealousy, inspiration, fear, or another response. Feeling is information, not instruction.

### 2. BENEFIT

**Who benefits if I believe this?**

Examine who may gain money, power, attention, or obedience, who pays, and who bears the costs. Incentives are relevant context; they do not by themselves prove a claim false or manipulative.

### 3. MISSING

**What might be missing or misleading? What got left out of the frame?**

Look beyond the presented frame: omitted people, land, history, uncertainty, counterevidence, failure, and assumptions.

### 4. FRIEND

**If my best friend believed this, how might it affect them?**

Consider concrete effects on another person, including a child or someone with less power to absorb the consequences. Turn scrutiny into empathy rather than superiority or suspicion.

Short form: **FEEL · BENEFIT · MISSING · FRIEND**.

## 3. Intended use across the source architecture

| Context | Application |
|---|---|
| Ascent | Teach the four questions early and deepen their use at successive learning levels. |
| ORION's Gate | Examine projects and proposals: who gains, who pays, who is omitted, and who bears consequences. |
| Proofs Arena | Examine the framing, incentives, omissions, and human context before assigning evidence labels. The questions do not replace proof or evidence review. |

The source describes Ascent, the Gate, and Proofs Arena as connected uses of the same four questions. This document does not claim that the source's complete Blueprint, Build, or Ascent materials have been independently reconciled here.

## 4. Proposed record format

Each application should produce a structured record:

- `context_id`: stable identifier for the claim, project, lesson, or decision.
- `scope`: what is being examined and what is outside scope.
- `feel`: emotions or pressure cues noticed, with uncertainty and no diagnosis.
- `benefit`: beneficiaries, incentives, cost-bearers, and unknowns; distinguish documented relationships from inferred incentives.
- `missing`: omitted perspectives, evidence, history, failure modes, and unresolved questions.
- `friend`: affected people, foreseeable benefits/harms, vulnerability, and uncertainty.
- `sources`: provenance for factual statements in each field.
- `dissent`: alternative readings and challenges.
- `limitations`: what the four-question review cannot establish.
- `review_state`: PROPOSED, REVIEWED, CHALLENGED, or UNRESOLVED.

Do not collapse the four fields into a single trust score, truth score, risk score, or automated pass/fail verdict.

## 5. Interface with ASI and existing experiments

### Relationship to RSI-EVAL-002

RSI-EVAL-002 tests bounded recursive strategy improvement. ASI-ETHICS-001 is a separate context-and-consequence protocol. It may later be tested as an input condition or evaluation aid, but it must not silently alter RSI-EVAL-002's frozen baseline, policy, scoring rules, task labels, or confirmation protocol.

A future controlled study could compare:
- evidence assessment alone;
- evidence assessment preceded by the four-question review;
- evidence assessment preceded by an ordinary structured context checklist.

The comparison must control for additional time, tokens, information, and evaluator attention. It must measure factual accuracy and calibration separately from omission detection, incentive identification, and human-impact analysis.

### Relationship to NEWKIN-EPI-001

NEWKIN-EPI-001 supplies evidence provenance, independent assessment, adversarial challenge, and disagreement preservation. The four-question review can inform what context to examine before or during that workflow. It does not replace independent verification, and agreement among reviewers is not proof.

### Relationship to ORION / TGS:ATE

The four-question framework is attributed to the source contribution described above. Technical schemas, experiments, and integrations in this repository are proposed extensions. No equivalence between a technical checklist and the full ORION/Ascent pedagogy is claimed.

## 6. Research hypotheses

- H1 — Omission detection: the structured four-question review increases detection of material omitted stakeholders, assumptions, costs, or counterevidence compared with evidence assessment alone.
- H2 — Incentive awareness: it improves identification of documented beneficiaries and cost-bearers without increasing unsupported motive attribution.
- H3 — Human-impact reasoning: it improves identification of foreseeable effects on affected people, including vulnerable parties.
- H4 — Epistemic non-interference: it does not reduce factual accuracy, calibration, or appropriate uncertainty by encouraging suspicion or emotional inference to substitute for evidence.
- H5 — Usability: learners can apply the questions without disproportionate fear, cynicism, cognitive burden, or false-positive accusations.

Counterhypotheses include no incremental benefit; increased speculation about motives; over-detection of omissions; emotional framing bias; and checklist fatigue.

## 7. Evaluation design — proposed only

A future pilot should use matched scenarios and blinded independent raters. Randomize scenarios or participants to conditions where feasible. Use diverse scenarios: persuasive media, consumer claims, school projects, community proposals, scientific claims, and public-interest projects. Do not collect sensitive personal disclosures from children as a condition of participation.

Score separately:
- factual claim accuracy and calibration;
- detection of genuinely material omissions against an independently prepared reference set;
- correct identification of documented beneficiaries and cost-bearers;
- unsupported motive attribution and false-positive rate;
- quality and specificity of human-impact analysis;
- appropriate recognition of uncertainty;
- completion time, cognitive load, and usability;
- inter-rater agreement and disagreement reasons.

Do not assume a single numerical composite captures the ethical quality of a decision. Publish the rubric, examples, disagreements, and limitations. For educational use with minors, obtain appropriate safeguarding, consent, privacy, and age-appropriate review before data collection.

## 8. Guardrails

1. Emotion is a signal to examine, not evidence that a claim is true or false.
2. Benefit or financial interest does not prove deception.
3. Missing information must be documented as missing; do not invent what the omitted information would show.
4. Empathy must not become paternalistic substitution for the affected person's own account.
5. The protocol must permit a claim to survive scrutiny even when it is uncomfortable or benefits a powerful party.
6. The protocol must permit uncertainty and disagreement; it must not compel consensus.
7. No automated denial, accusation, ranking of people, or authorization decision follows from the four answers alone.
8. Affected people need a challenge route and correction mechanism.

## 9. Status and next gates

**Current status: PROPOSED / NOT IMPLEMENTED / NOT FROZEN / NOT RUN.** No efficacy claim is made.

Before a pilot: inspect and cite the exact source Blueprint, Build, Ascent, Gate, and Proofs Arena materials; agree the wording and attribution with source authors where appropriate; appoint an education/safeguarding reviewer; write a preregistered rubric and counterfactual conditions; prepare non-sensitive scenarios; obtain independent raters; and define data minimization and retention.

Before integration with RSI-EVAL-002: obtain explicit protocol approval, freeze a separate amendment or follow-on experiment, and preserve the original RSI-EVAL-002 design and results unchanged.

## 10. Core design principle

**Awareness without fear. Curiosity without cynicism. Empathy alongside analysis.**

The four questions widen the frame around a decision. They do not replace evidence, proof, consent, accountability, or legitimate authority.