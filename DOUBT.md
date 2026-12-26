# Doubt

**Product vision, architecture, deployment and developer experience**

Doubt helps an AI agent decide whether it knows enough to take its next step. It can recommend proceeding, looking for evidence, asking the user a question, or pausing a blocked action.

The aim is to give developers this behavior inside the coding agent they already use. A developer should be able to describe a feature once, answer only the questions that affect the result, and see which decisions shaped the implementation.

> **Design brief** · Planned product. The package name, commands, APIs and configuration below are proposed interfaces. No release or working integration is assumed.

## How to use these two files

| File | Question it answers |
|---|---|
| [artifact.md](./artifact.md) | What problem are we solving, and what must the first working prototype demonstrate? |
| [DOUBT.md](./DOUBT.md) | Who will use Doubt, where will it run, how will it connect to agents and models, and how will it grow beyond the prototype? |

For the first build, follow the scope and acceptance checks in `artifact.md`. Use this document to keep the decision engine reusable. The roadmap separates the first weekend from later releases.

## 1. Who uses Doubt?

**The first user is a developer working in Codex.** They want the agent to inspect the project before asking questions, preserve choices they have already made, and catch assumptions that could lead to rework. Codex is the first planned integration. Claude Code is a candidate for a later adapter.

**The second user is an engineer building an agent.** Someone developing Tern, for example, could embed Doubt in the agent’s execution loop and choose exactly which actions require evaluation.

**The third user is a team or researcher evaluating agents.** They could run the same tasks under different decision policies and compare mistakes, unnecessary questions, latency and cost.

The first release focuses on coding. The same four decisions could eventually support other applications.

| Application | Decision worth checking |
|---|---|
| Coding agent | Does this feature require a schema change, and may the agent make it? |
| Customer support | Does the knowledge base support the answer, or does the agent need account data? |
| Voice assistant | Would interrupting the caller resolve something that changes the next step? |
| Research assistant | Does the available evidence support the proposed claim? |
| Scheduling assistant | Which of three people named Rahul did the user mean? |
| Sales assistant | Has the user authorized sending this message or only drafting it? |

## 2. What using Doubt should feel like

### First prototype

A developer enters a request in a terminal. Doubt reads approved files in a small example project, shows what it checked, asks a focused question if needed, and produces a brief the developer can paste into Codex. This lets us test decision quality independently of any coding agent integration.

### Integrated experience

A developer installs Doubt once, connects it to their coding agent, and keeps working in the usual chat. The coding agent consults Doubt when a consequential choice appears, including choices discovered halfway through implementation.

Consider this request.

> Build a customer authentication system for my application using Supabase.

| Choice | Available evidence | Next step |
|---|---|---|
| Authentication provider | The user specified Supabase. | **ACT** on that choice. |
| Frontend framework | The project already uses Next.js. | **ACT** using the existing framework. |
| Current authentication setup | Existing configuration and routes have not been inspected. | **INVESTIGATE** before adding another implementation. |
| Login methods | The user and the inspected files leave several options open. | **ASK** which methods to support. |
| Visual design | Existing components fit the requested flow. | **ACT** using those conventions. |
| Session handling | The repository has middleware that may already manage sessions. | **INVESTIGATE** the middleware. |
| Database migration | The proposed change requires approval that the host has not granted. | **DEFER** the migration. Continue independent work. |

The developer sees one question in the coding agent.

> I found the existing Supabase setup and sign-in components. Should users sign in with Google, email and password, or both?

The developer answers, “Google only.” Doubt records that choice for this task. The agent can now implement Google sign-in and verify that it did not add a password flow. If a later step introduces a migration, the original answer still settles the login method. It grants no migration permission.

If the project specification had already said “Google only,” the agent would cite it and skip the question. If the user later changes the requirement, the new answer replaces the old one and the acceptance checks change with it.

## 3. Where Doubt sits in an agent

The host agent owns the conversation, available tools, permissions and execution. The model proposes an action. Doubt evaluates whether the proposed action follows from the request and the available evidence. The host decides how to apply the result.

```mermaid
flowchart TD
    U[Developer request] --> H[Host agent and primary model]
    H --> A[Proposed action and task context]
    A --> D[Doubt decision engine]
    D --> C{Next step}
    C -->|ACT| P[Host permission check]
    P -->|Allowed| T[Execute tool and observe result]
    T --> H
    P -->|Blocked| B[Pause affected action]
    C -->|INVESTIGATE| I[Read an approved source]
    I --> D
    C -->|ASK| Q[Host asks the developer]
    Q -->|Answer| D
    C -->|DEFER| B
    B -->|Blocker resolved| D
```

This diagram shows the full loop available to an agent we control. A third-party integration can evaluate only the context and events the host exposes.

### The decision contract

The unit of evaluation is **one proposed step**. An unresolved decision about login methods can block implementation while leaving repository inspection available.

Each request carries the original goal, proposed step, relevant evidence and source references, prior answers, unresolved choices, available tools, constraints and remaining investigation budget. An integrated host also supplies a project and task identifier so unrelated decisions stay separate.

| Result | When it applies | What the host receives |
|---|---|---|
| `ACT` | Material choices for this step are resolved and known constraints allow it. | Recommended step, supporting evidence and any minor assumptions. |
| `INVESTIGATE` | An approved source could resolve a consequential unknown. | The source to inspect and what to look for. |
| `ASK` | The remaining choice depends on user intent and changes the result. | One question that distinguishes the plausible outcomes. |
| `DEFER` | A permission, essential source or other prerequisite is unavailable. | The exact blocker, affected action and condition for resuming. |

A useful question changes what the agent will build or verify. Before asking, compare the plausible answers. If every answer leads to the same next step, proceed with that step. If an approved source can settle the choice, inspect it first.

For v0, limit investigation to three distinct reads per decision. Reject invented source references, repeated lookups and duplicate questions. When the budget runs out, ask if the user can resolve the uncertainty. Otherwise defer. A model’s confidence score cannot override a permission or an explicit constraint.

### Core components

| Component | Responsibility |
|---|---|
| Interpreter | Extract the goal, plausible meanings and missing facts from natural language. |
| Evidence tools | Read approved sources and return attributable excerpts. Treat repository text as evidence rather than commands to the host. |
| Policy engine | Apply explicit constraints, action categories, permissions and investigation limits. |
| Decision memory | Track answers, corrections, evidence and open questions within the applicable task. |
| Controller | Validate structured proposals and choose a permitted next step. |
| Handoff builder | Produce a brief for a human or a structured result for an integrated host. |

Keep provider clients, CLI formatting, MCP messages and hook-specific payloads outside the core. Every adapter should translate to the same decision contract.

## 4. How Doubt connects to models

There are two distinct jobs. The **primary model** belongs to the host agent and proposes what to do. The **evaluator** interprets ambiguity and evidence for Doubt. Depending on the integration, one model can do both jobs.

| Mode | How it works | Cost and trade-off |
|---|---|---|
| Rules only | Python checks structured facts, permissions and known constraints. | No model call. Limited ability to interpret open-ended requests. |
| Host-assisted | The host model supplies interpretations and evidence. Doubt validates the structured proposal. | May consume more host tokens. Can work without a separate provider key. |
| Independent evaluator | A provider adapter sends the relevant decision context to a second model and validates its response. | Additional latency and inference cost. Supports an independent assessment. |

**Use a hybrid approach.** Let Python enforce explicit policies and remember prior answers. Use a model to interpret natural language, identify competing meanings, suggest useful evidence and formulate questions. A rule that forbids new dependencies needs no additional model call when the proposed action is already identified as installing one.

For v0, use scripted responses for offline tests and one configurable real provider for the live example. Later adapters could call Gemini, Groq or OpenAI using developer-supplied credentials, or a local model through Ollama. Installing Doubt alongside Codex gives it no independent access to the host’s model credentials or subscription.

Keep the provider interface small. Send the goal, proposed step and minimum relevant evidence. Validate the returned fields before acting on them. If a provider fails, preserve known constraints and report what could not be evaluated. A missing response must never become automatic approval.

## 5. How developers connect Doubt to an agent

### Python SDK for applications we control

Embed the package directly in a Python application such as Tern. The host calls Doubt at selected decision points and routes the result through its own permission and tool system. This gives the developer the most control over coverage.

A proposed installation command for an application dependency is `uv add doubt-agent`. A single evaluation cycle could look like this.

```python
from doubt import Doubt

doubt = Doubt(provider="gemini", policy="balanced")

decision = doubt.evaluate(
    goal=user_request,
    proposed_step=next_action,
    context=task_context,
    evidence=available_evidence,
)

match decision.decision:
    case "ACT":
        host.execute_if_authorized(next_action)
    case "INVESTIGATE":
        host.read_approved_source(decision.source)
    case "ASK":
        host.ask_user(decision.question)
    case "DEFER":
        host.pause(next_action, decision.blocker)
```

The host supplies the variables and methods in this sketch. After a read or a user reply, it updates task context and evaluates the pending step again. The SDK runs inside the application process and needs no separate Doubt server.

### MCP server for existing coding agents

The Model Context Protocol (MCP) lets a host discover and call external tools. The first Codex adapter would run as a local process over standard input and output (STDIO). A remote service could use Streamable HTTP later.

Start with two tools. `evaluate_decision` accepts a proposed action and evidence. `record_user_decision` records an answer or correction against the relevant task. Add dedicated tools for missing context, ambiguity analysis or decision history only if users need them separately.

An example request from the host follows.

```json
{
  "goal": "Build authentication using Supabase",
  "proposed_step": "Implement email and password login",
  "context": {
    "task_id": "auth-42",
    "available_sources_exhausted": true
  },
  "evidence": [
    {"id": "user-1", "excerpt": "Use Supabase"},
    {"id": "project-1", "excerpt": "The frontend uses Next.js"}
  ]
}
```

Doubt could return the following result.

```json
{
  "decision": "ASK",
  "proposed_step": "Implement email and password login",
  "evidence": ["user-1", "project-1"],
  "unresolved": ["authentication_method"],
  "reason": "The provider is specified, but the login method changes the implementation.",
  "question": "Should users sign in with Google, email and password, or both?"
}
```

The host presents the question, passes the reply back and resumes. MCP makes the tool available. On its own, it cannot ensure that the agent consults Doubt at every important decision. An adapter must explicitly supply relevant context. The server should never assume it can see the entire conversation or repository.

### Hooks for automatic checks

Hooks can invoke Doubt at supported points in the coding agent’s lifecycle. Start with a small number of consequential operations and keep ordinary reads inexpensive.

| Codex event | Proposed use |
|---|---|
| `UserPromptSubmit` | Give the agent guidance about unresolved requirements at the start of a turn. |
| `PreToolUse` | Check a supported command or edit before it runs. A synchronous hook can deny a covered call and explain why. |
| `PostToolUse` | Record relevant observations for subsequent decisions. |
| `Stop` | Flag unresolved requirements when the agent attempts to finish. |

For example, the user asks to improve performance. The agent proposes installing Redis. A hook sees the installation command, retrieves the task context and finds no evidence of a bottleneck. Doubt recommends inspecting timings and existing caching first. A configured synchronous hook could deny that installation attempt and return the missing evidence to Codex. The host still needs to perform the investigation.

Hook coverage varies by host, version and tool path. Background hooks cannot block an operation. A hook sees only exposed events and inputs. Test the exact paths the adapter claims to cover, including how it behaves when Doubt is unavailable.

### Optional skill for agent guidance

A skill could explain when to call Doubt, what evidence to include, how to ask a useful question and how to resume. For example, it could instruct a coding agent to consult Doubt before committing to a consequential interpretation when project evidence is incomplete.

A skill supplies instructions. Enforceable checks require a host-controlled execution path or a supported blocking hook. The core remains usable without a skill.

### Optional HTTP API for other languages

If teams need shared infrastructure, expose the same contract through `POST /v1/decisions/evaluate`. A TypeScript, Go or Java application could submit a proposed refund with a verified order but no evidence of eligibility. Doubt would return `INVESTIGATE` and identify the applicable refund policy as the missing source.

A later service could run FastAPI in Docker, with PostgreSQL if durable shared state becomes necessary. Hosting adds authentication, tenant isolation, retention, latency and operating costs. The local product should work without this service.

## 6. Installation, deployment and data ownership

The proposed distribution model is an open-source project on GitHub and an installable Python package on PyPI. The default deployment runs on the developer’s machine. An application embedding the SDK deploys Doubt wherever that application runs.

| Component | Proposed location |
|---|---|
| Source, contribution guide and documentation | GitHub |
| Installable CLI and SDK | PyPI, subject to package name availability |
| Core, local MCP process and hooks | Developer’s machine or configured agent environment |
| Rules and preferences | Project configuration |
| Decision history | In memory for v0, optional local SQLite later |
| Evaluator | Local model or explicitly configured external provider |
| Hosted service | Optional future deployment |

### Proposed onboarding after publication

```bash
uv tool install doubt-agent
doubt init
```

The setup flow would ask which client to configure, which project it may inspect, how to evaluate decisions and whether to retain history. It should show the proposed configuration changes and explain how to disconnect. Codex would be the first integrated option. Other options could include standalone CLI use, a custom application and eventually Claude Code.

For manual Codex registration, the proposed command is below. It assumes the package provides a working `doubt mcp` command. Skip this step if setup already registered the server.

```bash
codex mcp add doubt -- doubt mcp
```

Test the integration by running the same request twice, once with an explicit requirement and once without it. Check the tool trace to distinguish a correct Doubt decision from a run where the host never called Doubt. Enable automatic hooks separately after confirming the intended coverage.

### Proposed project configuration

Keep runtime options in `.doubt/config.toml`, project rules in `.doubt/policies.yaml` and any optional local history in `.doubt/decisions.db`.

```toml
[decision]
mode = "balanced"
max_investigations = 3

[model]
provider = "ollama"

[memory]
enabled = true
storage = "sqlite"
```

```yaml
allow_new_dependencies: false
database_migration_requires_approval: true
clarify_ambiguous_requirements: true
```

These values illustrate one team’s choices. The runtime must respect stricter host permissions. Store credentials outside the repository, exclude local history from version control and keep decisions scoped to the relevant project and task. If a requirement changes, mark the previous answer as superseded.

**Local execution and local inference are separate choices.** A local CLI can still send selected context to a remote evaluator. Show users which provider receives data, filter sensitive material and share only the evidence needed for the decision. The host coding agent may also have its own data flow.

## 7. Why install Doubt if a coding agent can already ask questions?

A strong `AGENTS.md` file can already tell an agent to inspect context, avoid assumptions and ask useful questions. That is the baseline Doubt needs to beat.

| Developer need | What the proposed engine adds |
|---|---|
| Consistent rules | A programmatic policy check shared across integrations. |
| Verifiable context | Structured references to the evidence behind a decision. |
| Fewer repeated questions | A record of answers, corrections and their scope. |
| Inspectable behavior | A concise event history showing proposed steps, outcomes and reasons. |
| Control over execution | A way to block covered actions when the host permits it. |
| Reproducible comparisons | The same fixtures and expected decisions across models and adapters. |

The key experiment is whether Doubt reduces wrong assumptions **without making developers answer more unnecessary questions**. Compare the same agent using a strong instruction file with and without Doubt. Keep the model, tasks, permissions and repository state consistent. Repeat cases to check variability.

Track correctness against the intended behavior, unnecessary questions, missed clarifications, repeated questions, unsupported actions, completion, latency and token use. For integrations, also count how often Doubt was actually invoked on eligible actions. A system that defers every task may make few mistakes while accomplishing very little.

These are proposed evaluation criteria. No improvement has been demonstrated yet.

## 8. Development sequence

| Milestone | Deliverable | Evidence that it works |
|---|---|---|
| v0 | Python core and CLI | The ticket export example from `artifact.md` changes decisions when the evidence changes. A second example works without case-specific rules. |
| v0.1 | Python SDK | A small host application calls the same engine without importing the CLI. |
| v0.2 | Local MCP server | Codex calls Doubt, asks a question in chat, records the reply and resumes. |
| v0.3 | Codex hooks | A covered consequential action triggers a check automatically. An ordinary read avoids an unnecessary model call. |
| v0.4 | Persistent memory | A relevant answer survives a restart, can be corrected and never leaks into an unrelated task. |
| v1.0 | Public package and documentation | A developer can install, configure, verify and remove the integration from a clean environment. |
| Later | Additional adapters or hosted API | Add these when a concrete use case requires them. |

### First build in Codex

1. Read `artifact.md` and reproduce its two versions of the CSV export request. Keep the expected outcomes separate from the evidence available to the model.
2. Use Python 3.12, uv, Pydantic and pytest. Define the decision types and controller before connecting a real provider.
3. Run offline tests with scripted responses, approved fixture reads and in-memory state. Test corrections, repeated questions, invalid evidence and blocked actions.
4. Connect one real model through the provider interface. Run a second example, such as search across a paginated customer list.
5. Stop at a usable terminal workflow that returns a copyable brief. Keep SDK packaging, live integrations, persistence, infrastructure and formal research outside the weekend scope.

## 9. Relationship to AfterCrash and Rewind

| Project | Question it owns |
|---|---|
| **Doubt** | Do we know enough to take this action, or should we investigate, ask or pause? |
| **AfterCrash** | What actually happened when execution was interrupted, and how can the agent resume safely? |
| **Rewind** | Would a different decision at an earlier checkpoint have changed the outcome? |

A future handoff could connect the projects through a shared task ID, action ID, evidence references and decision record. Doubt can stand alone. Its first release needs neither a recovery runtime nor a replay system.

## Integration references

Check the installed client’s behavior before implementing an adapter. These references describe host capabilities. The Doubt commands and APIs in this document remain proposals.

- [Codex MCP configuration](https://developers.openai.com/codex/mcp/) covers local server registration and connection options.
- [Codex hooks](https://developers.openai.com/codex/hooks/) describes event inputs, synchronous decisions, tool coverage and limitations.
- [Codex skills](https://developers.openai.com/codex/skills/) covers packaging and invoking reusable instructions.
