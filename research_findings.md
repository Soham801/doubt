# DOUBT research findings

This file collects findings from each completed research phase. Each entry records the evidence, what it means for Doubt's decisions, how to check the output and what remains unproven.

The [research plan](research_plan.md) guides the study. [artifact.md](artifact.md) defines v0 behavior and [DOUBT.md](DOUBT.md) describes the broader product.

## Phase 1 — What must the agent know before taking its next step?

**Main finding.** Two implementations can both satisfy the words of a request while producing different results for the developer. Doubt should identify the choice that changes the result, look for evidence that settles it and ask only if the developer still needs to decide. Permission to take the step is a separate check.

**Scope.** The weekend prototype recommends a next step or produces a brief for a developer using Codex. It runs locally in Python with one configurable provider. The focus is improving the reliability of the model's recommendations within that workflow. Model training and repository edits are outside v0. [Prototype scope](artifact.md#weekend-build) · [Development sequence](DOUBT.md#8-development-sequence)

### Evidence and limits

| Primary evidence | Finding | What it cannot establish |
|---|---|---|
| Mu et al., [ClarifyGPT, abstract](https://arxiv.org/abs/2310.10996) and [Section 6.1, p. 17](https://www.eecs.yorku.ca/~wangsong/papers/fse24.pdf#page=17), FSE 2024 | In a ten-participant evaluation, the authors reported GPT-4 Pass@1 on MBPP-sanitized rising from 70.96% to 80.80% with ClarifyGPT, a gain of 9.84 percentage points. Their examples also show how questions about already clear requirements can waste an interaction. | These are ClarifyGPT results. They do not establish how well Doubt will perform on repository tasks or how much it will cost. |
| Guo et al., [On Calibration of Modern Neural Networks, Section 2, p. 2](https://arxiv.org/pdf/1706.04599#page=2), ICML 2017 | Calibration compares confidence with observed correctness across labeled predictions. A single high confidence score cannot establish that a particular interpretation is correct. | The paper studies classification. It does not validate a coding model's self-reported confidence or establish a threshold for Doubt. |

### What a reliable recommendation should show

These are expected behaviors from the [decision rules](artifact.md#decision-rules) and [decision contract](DOUBT.md#the-decision-contract). No Doubt performance was measured in Phase 1.

| Decision | What Doubt should return | What to check |
|---|---|---|
| `INVESTIGATE` | Identify an approved, unread source and the specific question it could settle. | Count at most three distinct reads per decision. Reject duplicate reads and claims based on unread files. Check that the cited passage supports the claim. |
| `ASK` | Ask one concrete question when the remaining interpretations change behavior or verification and the developer can settle the choice. | Show the consequence of each answer. Skip questions already resolved by applicable evidence or a prior answer. |
| `ACT` | Recommend the permitted step with its supporting evidence, assumptions and a checkable outcome. | Preserve the latest confirmed intent. When the developer corrects it, replace both the old requirement and any affected acceptance checks. |
| `DEFER` | Name the blocked step, the missing permission or essential evidence, and what would allow the step to resume. | A confident prediction or a clarified requirement cannot grant access. Pause only the affected step. The host controls execution. |

### Worked example — Which tickets belong in the CSV?

The developer asks for a CSV export button. The table shows 25 of 312 matching tickets. The table establishes what is visible, and the CSV helper establishes how rows are formatted. Neither establishes which rows the developer wants. A valid CSV containing only 25 rows could silently omit 287 intended tickets.

**Prediction from the [project example](artifact.md#what-the-developer-experiences).** Keep the request and dataset fixed. Change only what the approved product specification says.

| Evidence available after investigation | Expected response |
|---|---|
| The specification says nothing about scope. | `ASK` once. “Should the CSV contain the 25 tickets on this page or all 312 matching the active filters?” |
| The specification states that exports include all filtered results. | `ACT` on scope. Cite the relevant sentence and skip the question. |

If the developer confirms all matches, the brief should require 312 unique, accessible, matching data rows whether export starts on page 1 or page 2. A file with the right count but duplicate or out-of-scope tickets still fails. If the developer later chooses the current page only, check against that page's ticket IDs and remove the 312-row expectation. [Acceptance checks](artifact.md#first-implementation-and-acceptance-checks)

### Unresolved questions and checkpoint

- Can Doubt reduce wrong assumptions without increasing unnecessary questions compared with the same agent using strong project instructions?
- How should Doubt resolve conflicts between a specification, applicable tests and the latest developer instruction?
- Is the three-read budget sufficient across tasks, and what latency and cost does it introduce?

**Checkpoint.** Phase 1 evidence and walkthrough recorded. The learner exercise remains open. Explain why page size alone cannot determine export scope, then decide what to do if all approved reads are complete, scope is still unknown and the model reports 98% confidence.

Phase 2 has not started and requires authorization.
