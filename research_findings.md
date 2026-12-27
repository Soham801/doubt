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

## Phase 2 — What happens between a request and a result?

**Main finding.** A tool can succeed without helping the agent decide. Reading the same pagination rule three times still gives Doubt only one source, and it leaves export scope open. A limit on model turns, a limit on retries after errors and a limit on distinct evidence reads count different things.

**Method.** Static review of the non-streaming Python paths and upstream tests, following the [Phase 2 trace instructions](research_plan.md#phase-2--trace-existing-implementations). QRSPI Create Research was read as guidance for tracing existing behavior. The comparison uses [OpenAI Agents SDK at `9df8233`](https://github.com/openai/openai-agents-python/tree/9df823344a055f074ff9758cf97e3887b0f0c586) and [Pydantic AI at `4d81a9c`](https://github.com/pydantic/pydantic-ai/tree/4d81a9c27e31ff48037cf78c0077e225a358781b). The tests below describe expected behavior. We did not run either framework, call a model or measure cost or accuracy.

### One request, two possible outcomes

A developer asks for CSV export. Assume the host provides a file reader and the model requests `product.md`. **Predict** whether both frameworks would stop if the reader kept returning the same valid sentence about page size.

**Success.** The approved read returns a rule covering all filtered results. The model can use it in the next response. Under [Doubt's acceptance checks](artifact.md#first-implementation-and-acceptance-checks), the expected output is `ACT` with the source and a brief checking 312 unique, accessible matching tickets from either page. The developer can skip the scope question.

**Failure.** The file only describes pagination. The model keeps requesting the same successful read. In the paths below, a configured turn or request limit can stop the run, but reaching it supplies no evidence about export scope. Doubt's expected behavior is to reject the repeat, inspect another relevant approved source if available within the three-read budget, then `ASK` if only intent remains unresolved. If a required permission or essential source is missing and no authorized alternative exists, `DEFER` the affected step. [Doubt decision contract](DOUBT.md#the-decision-contract)

### Side-by-side trace

The CSV example illustrates the source paths. The upstream tests use their own scripted tools and inputs.

| Step and change in state | OpenAI Agents SDK | Pydantic AI |
|---|---|---|
| 1. The request becomes model input. | [run_single_turn](https://github.com/openai/openai-agents-python/blob/9df823344a055f074ff9758cf97e3887b0f0c586/src/agents/run_internal/run_loop.py#L3883-L3929) collects instructions, input, prior items and tools. [get_new_response](https://github.com/openai/openai-agents-python/blob/9df823344a055f074ff9758cf97e3887b0f0c586/src/agents/run_internal/run_loop.py#L4147-L4179) calls the model. | [ModelRequestNode](https://github.com/pydantic/pydantic-ai/blob/4d81a9c27e31ff48037cf78c0077e225a358781b/pydantic_ai_slim/pydantic_ai/_agent_graph.py#L5561-L5573) resolves instructions with the message history. The [model request](https://github.com/pydantic/pydantic-ai/blob/4d81a9c27e31ff48037cf78c0077e225a358781b/pydantic_ai_slim/pydantic_ai/_agent_graph.py#L3672-L3679) sends messages and request settings. |
| 2. The model returns a tool call. | [process_model_response](https://github.com/openai/openai-agents-python/blob/9df823344a055f074ff9758cf97e3887b0f0c586/src/agents/run_internal/turn_resolution.py#L3670-L3696) classifies the response against available tools. | [CallToolsNode](https://github.com/pydantic/pydantic-ai/blob/4d81a9c27e31ff48037cf78c0077e225a358781b/pydantic_ai_slim/pydantic_ai/_agent_graph.py#L7617-L7639) routes tool calls for handling or sends a response without calls to output processing. |
| 3. A configured approval is missing. | The [approval check](https://github.com/openai/openai-agents-python/blob/9df823344a055f074ff9758cf97e3887b0f0c586/src/agents/run_internal/tool_execution.py#L2119-L2136) consults the call's status. The [approval test](https://github.com/openai/openai-agents-python/blob/9df823344a055f074ff9758cf97e3887b0f0c586/tests/test_function_tool_approval_arguments.py#L59-L84) expects no invocation before approval and one after resuming. | [ApprovalRequiredToolset](https://github.com/pydantic/pydantic-ai/blob/4d81a9c27e31ff48037cf78c0077e225a358781b/pydantic_ai_slim/pydantic_ai/toolsets/approval_required.py#L16-L30) can raise an approval request. The [resume test](https://github.com/pydantic/pydantic-ai/blob/4d81a9c27e31ff48037cf78c0077e225a358781b/tests/test_deferred_validated_args.py#L157-L196) returns pending calls, then supplies history and approval to resume. |
| 4. A tool returns evidence. | [Tool results](https://github.com/openai/openai-agents-python/blob/9df823344a055f074ff9758cf97e3887b0f0c586/src/agents/run_internal/turn_resolution.py#L1330-L1379) become step items. The [runner](https://github.com/openai/openai-agents-python/blob/9df823344a055f074ff9758cf97e3887b0f0c586/src/agents/run.py#L2284-L2293) carries them into later model input. | The [message trace test](https://github.com/pydantic/pydantic-ai/blob/4d81a9c27e31ff48037cf78c0077e225a358781b/tests/test_usage_limits.py#L1078-L1135) shows a prompt, tool call, tool result and answer. One tool call takes two model requests in this example. |
| 5. A recoverable error occurs. | A [configured retry policy](https://github.com/openai/openai-agents-python/blob/9df823344a055f074ff9758cf97e3887b0f0c586/src/agents/run_internal/model_retry.py#L853-L887) can repeat a model request. The [timeout test](https://github.com/openai/openai-agents-python/blob/9df823344a055f074ff9758cf97e3887b0f0c586/tests/models/test_model_retry.py#L159-L188) expects a second attempt after a stateless timeout. | The [tool manager](https://github.com/pydantic/pydantic-ai/blob/4d81a9c27e31ff48037cf78c0077e225a358781b/pydantic_ai_slim/pydantic_ai/tool_manager.py#L741-L771) counts failures that request a retry. The [retry tests](https://github.com/pydantic/pydantic-ai/blob/4d81a9c27e31ff48037cf78c0077e225a358781b/tests/test_agent.py#L1136-L1187) distinguish another tool succeeding from the failing tool itself recovering. |
| 6. The model returns an accepted answer. | The [runner](https://github.com/openai/openai-agents-python/blob/9df823344a055f074ff9758cf97e3887b0f0c586/src/agents/run.py#L2438-L2456) handles final output and [builds the result](https://github.com/openai/openai-agents-python/blob/9df823344a055f074ff9758cf97e3887b0f0c586/src/agents/run.py#L2584-L2605). | [The final-result handler](https://github.com/pydantic/pydantic-ai/blob/4d81a9c27e31ff48037cf78c0077e225a358781b/pydantic_ai_slim/pydantic_ai/_agent_graph.py#L8008-L8023) records any remaining tool responses and ends the graph. |
| 7. Instead, the model keeps calling a successful tool. | The [turn check](https://github.com/openai/openai-agents-python/blob/9df823344a055f074ff9758cf97e3887b0f0c586/src/agents/run.py#L1815-L1842) limits the loop. A [scripted test](https://github.com/openai/openai-agents-python/blob/9df823344a055f074ff9758cf97e3887b0f0c586/tests/test_max_turns.py#L39-L59) expects `MaxTurnsExceeded` with a three-turn cap. | The [request check](https://github.com/pydantic/pydantic-ai/blob/4d81a9c27e31ff48037cf78c0077e225a358781b/pydantic_ai_slim/pydantic_ai/usage.py#L652-L656) limits model requests. A [repeated ping test](https://github.com/pydantic/pydantic-ai/blob/4d81a9c27e31ff48037cf78c0077e225a358781b/tests/test_usage_limits.py#L255-L291) expects 44 identical tool returns followed by an answer to succeed, and a longer loop to hit `UsageLimitExceeded` at the 50-request limit. |

### What the evidence settles

- **Approval and intent answer different questions.** Permission to read a specification lets the tool run. Only the applicable passage or a developer's answer can settle the missing scope in this example. We found no automatic check for the meaning of the CSV requirement in the paths reviewed.
- **An error retry differs from another successful read.** The retry examples cover different failures. Neither establishes that repeated, uninformative successes consume a failure budget. The repeated-call tests above demonstrate why counting attempts alone cannot measure progress.
- **Issue checked against source.** [Pydantic AI issue #6581](https://github.com/pydantic/pydantic-ai/issues/6581) reported that calling a different tool erased the first tool's retry count. The reviewed [for_run_step](https://github.com/pydantic/pydantic-ai/blob/4d81a9c27e31ff48037cf78c0077e225a358781b/pydantic_ai_slim/pydantic_ai/tool_manager.py#L623-L655) carries prior counts forward, and the [regression test](https://github.com/pydantic/pydantic-ai/blob/4d81a9c27e31ff48037cf78c0077e225a358781b/tests/test_agent.py#L1136-L1163) expects counts of 0, 1 and 2 despite intervening calls. The report is historical evidence, not a confirmed defect in this revision.

**What the comparison teaches.** A small local exercise could track which sources were read and what choice remains open. The libraries handle provider requests, tool-call identifiers, approval resumption and retry mechanics. This comparison establishes no need to adopt either framework. The implementation choice remains open.

**Exercise.** The model asks for `product.md` three times and receives the same page-size rule each time. Which component stops each framework's loop if requests continue? How many distinct sources has Doubt seen, and what should happen if only the developer can settle the scope?

**Checkpoint.** Phase 2 source comparison and issue check recorded. Resume with the exercise. Phase 3 design discussion awaits authorization.
