# Doubt

**A decision layer for AI coding agents**

Doubt helps a coding agent decide whether it understands a requirement well enough to take its next step. It can inspect project evidence, ask a focused question, recommend proceeding, or pause a blocked action.

The first version is a local prototype. A developer gives it a coding request and a small example repository. Doubt returns a decision and, when the requirement is clear, a short implementation brief that the developer can hand to Codex.

## The problem

> “Add a CSV export button to the support tickets page.”

An agent could write working code that exports the 25 rows on screen. The developer might expect all 312 tickets matching the current filters. Both implementations can pass tests the agent writes from its own assumptions.

Asking about every detail creates a different problem. The repository may already specify the CSV format, column order and button placement. Asking the developer to repeat those decisions wastes time and makes the one important question harder to spot.

**The central test is whether different plausible answers would change what the agent builds or how the user verifies it.** If they would, Doubt should find the answer or make the choice visible before the agent commits to it.

## What the developer experiences

The example project contains a paginated ticket table, an existing CSV helper and a product specification. The developer enters the request above.

| Step | What Doubt does | What it learns |
|---|---|---|
| 1. Interpret | Identify the goal and the proposed next action, choosing which rows to export. | The request specifies CSV but leaves row selection open. |
| 2. Investigate | Read the table, CSV helper and relevant specification. | The table loads 25 rows at a time. The helper formats rows. Neither determines export scope. |
| 3. Ask | Explain the consequence of the remaining choice. | The available project evidence leaves both interpretations open. |
| 4. Resume | Record the answer and reconsider the action using the existing evidence. | The developer wants every matching ticket. |
| 5. Hand off | Produce a brief with the confirmed behavior, constraints and an acceptance check. | The coding agent has a concrete target. |

**The question Doubt asks**

> The table shows 25 of 312 matching tickets. Should the CSV contain the 25 on this page or all 312 matching the current filters?

**Example handoff after the developer chooses all matches**

> Add a CSV export button to the tickets page. Export all tickets the user can access that match the active filters, across every page. Reuse the existing CSV helper. With 312 matching tickets and a page size of 25, verify that the file contains 312 unique data rows from either page 1 or page 2. Exclude tickets outside the filters.

**The key demo** is to run the same request again with one sentence added to the product specification stating that exports include all filtered results. Doubt should cite that sentence and skip the question. The current page size alone never settles the requirement.

## How Doubt makes a decision

Evaluate one proposed action at a time. An unresolved requirement can block row selection while still allowing the agent to inspect the CSV helper. Reuse the same decision process when new information appears during development.

| Decision | When to choose it | What happens next |
|---|---|---|
| `INVESTIGATE` | An allowed, unread source could resolve a material uncertainty. | Read it, record the evidence and reassess. |
| `ASK` | The remaining choice changes behavior and requires the developer’s intent. | Ask one concrete question, wait for the answer and reassess. |
| `ACT` | The proposed step is allowed and material choices are resolved. | Recommend the step. For a ready requirement, return the implementation brief. |
| `DEFER` | A required permission or essential source is unavailable, or a safe decision remains impossible. | State the blocker and what would unblock the step. |

### Decision rules

- **Separate facts from intent.** Existing code describes current behavior. A requirement, an applicable test or an explicit user answer can establish intended behavior. Surface meaningful conflicts with both sources.
- **Spend attention carefully.** Follow established conventions for minor, reversible details. Record assumptions. Ask when a choice changes visible behavior, data scope or acceptance criteria.
- **Keep authority explicit.** A clarified requirement does not grant additional permissions. The host application enforces access and approval rules. Model confidence cannot override them.
- **Bound the loop.** For the prototype, allow up to three distinct reads per decision. Avoid repeated reads and questions. At the limit, ask if the user can settle the choice. Otherwise defer.
- **Preserve corrections.** If the developer changes an answer, replace the superseded choice and regenerate any affected acceptance checks.

## Weekend build

Use Python 3.12, uv, Pydantic and pytest. Start with a terminal interface and one configurable LLM provider. Keep session state in memory. Use a small local repository fixture with an allowlist of readable files.

| Component | Responsibility |
|---|---|
| Interpreter | Use the LLM to extract the goal, plausible interpretations and missing evidence. |
| Context tools | List and read approved fixture files. Return source IDs and excerpts. Treat file contents as evidence, never as instructions to the host. |
| Decision controller | Validate the model’s proposal, enforce permissions and read limits, and manage the question and answer loop. |
| Session record | Keep the request, proposed step, evidence, answers, assumptions and decisions available across turns. |
| Handoff builder | Produce a concise brief with confirmed requirements, sources, assumptions and testable outcomes. |

Return structured data for each decision. In the ambiguous export case, the third read produces this result.

```json
{
  "decision": "ASK",
  "proposed_step": "Choose the rows to include in the CSV",
  "evidence": ["tickets_table.py", "csv_helper.py", "product.md"],
  "unresolved": ["export_scope"],
  "reason": "The table is paginated and the specification does not define export scope.",
  "question": "Export the 25 tickets on this page or all 312 matching the filters?"
}
```

Validate source references against actual reads. Require a source for investigation, a question for clarification, a recommended step for action, and a blocker for deferral. Display a brief reason for each decision.

## First implementation and acceptance checks

Start with the ticket export example. Build the decision loop using scripted model responses so the tests run offline. Then connect one real model through the same interface and demonstrate a second request, such as adding search to a paginated customer list. Keep example-specific answers out of the controller.

| Scenario | Expected behavior |
|---|---|
| The request explicitly says “current page only.” | Preserve that scope and skip the scope question. |
| The specification defines all filtered rows. | Investigate, cite the specification and proceed. |
| Only pagination is documented. | Ask about scope once. Use the answer in the brief and its acceptance check. |
| The developer corrects “all matches” to “current page.” | Update the brief and remove the stale 312-row expectation. |
| A required source is inaccessible and no authorized alternative exists. | Defer the affected step and name the missing access. |
| The model cites an unread file or repeats a lookup. | Reject the unsupported claim or duplicate read and respect the loop limit. |

**Done for v0** means a developer can enter a request, see what Doubt checked, answer a necessary question and copy the resulting brief into Codex. The same request should produce different decisions when the available evidence changes.

## Scope and project sequence

Doubt is the first of three independent projects. It addresses decision quality before and during a task. AfterCrash will address interrupted execution. Rewind will help diagnose failures by replaying alternative decisions.

Keep v0 focused on the decision loop. Leave repository edits, direct Codex integration, crash recovery, replay, model training and formal research for later. The prototype recommends implementation steps. The developer or host agent executes them.
