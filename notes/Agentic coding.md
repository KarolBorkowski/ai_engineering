# Agentic coding

*Week 1 · Agent loop, context and architecture patterns*

**Control flow** determines who chooses the next action. **Capabilities** determine what actions are available. **State** determines what the next decision can use.

## 1. Control flow

| Design | Who chooses the next step? | Code review example |
|---|---|---|
| Deterministic code | Explicit rules | Extract changed function signatures from the syntax tree |
| Single LLM call | The caller supplies one task and consumes the answer | Explain a supplied diff |
| Workflow | Code defines the paths and gates | Classify a change, select a predefined suite, summarize failures |
| Agent | The model chooses actions from observations within runtime limits | Investigate a failure, follow dependencies and select tests as evidence emerges |

**A loop alone proves nothing.** A fixed retry loop is a workflow. A workflow can also delegate one step to an agent, then require independent checks before accepting its patch.

**Choosing the abstraction** — Start with the simplest design that handles the uncertainty. Extra calls add latency and cost. Before adopting a framework, inspect the prompts, tool schemas and retry logic it generates.

### Augmented LLM

- **Retrieval** brings relevant evidence into the current decision.
- **Tools** let the model request operations such as reading code or running tests.
- **Memory** retains information for later decisions or sessions.

One tool can serve several roles. A search tool retrieves evidence. A notebook tool can persist a finding. MCP provides a common protocol for exposing tools and resources. It does not decide when to use them.

**Tool contracts** — Specify argument formats, side effects and errors. Returning an empty list for both “no matches” and “lookup failed” makes the next decision unreliable.

## 2. Anatomy of a turn

A **turn** starts with a user message and can span many **inferences** (model calls). The runtime builds the input for each one.

```mermaid
flowchart TD
    A[Runtime assembles context] --> B[Model inference]
    B -->|Answer or clarification| C[Return control to user]
    B -->|Tool request| D{Runtime permission check}
    D -->|Allowed| E[Tool runs in environment]
    D -->|Denied| F[Record denial]
    E -->|Result or error| G[Record request and observation]
    F --> A
    G --> A
```

**Gather context → act → verify** describes a common strategy. The model can return to investigation after a failed check or answer a question without editing anything.

### Reading a tool trace

| Event | What it establishes |
|---|---|
| Model requests a write | Intent only |
| Runtime denies it before execution | This request made no write |
| Tool starts and fails | Partial effects are possible |
| Tool reports success | The operation met the tool’s own success criteria |
| Independent check passes | The specific property checked holds under the tested conditions |

**Example.** An importer raises the expected conflict exception after committing the first row. The exception test passes. To verify atomicity, compare persisted values before and after the rejected batch.

## 3. Where state lives

| Layer | Contents | Failure mode |
|---|---|---|
| Environment | Files, running processes, database | A file changes after the agent reads it |
| Session history | Messages, tool requests and observations | An earlier observation is mistaken for current state |
| Active context | Instructions, tools and selected history supplied to one inference | A relevant constraint is omitted or compressed away |
| Durable memory | Project rules, decisions, checkpoints | A saved assumption outlives its source |

A new session can inherit a modified checkout. Resuming an old session can restore a conversation about files that have since changed. **Re-read mutable evidence before acting on it.**

### Context window, caching and compaction

The **context window** limits the tokens available for input and generation in one call. Three mechanisms address different constraints.

- **Append-only history** preserves a stable prefix by adding new observations at the end. Multiple versions of a file can coexist.
- **Prompt caching** reuses computation for an eligible exact prefix. A hit can lower input cost and latency. Cached tokens still occupy the window.
- **Compaction** replaces older material with a shorter representation. It frees space but can lose detail and disrupt prefix reuse. Persist critical decisions separately.

```text
Call 1   [instructions][tools][task][observation A]
Call 2   [instructions][tools][task][observation A][observation B]
         └────────── reusable prefix ─────────────┘
```

Keep changing metadata near the end. A new timestamp at the start breaks prefix reuse for everything after it. A cache hit cannot refresh a stale file read.

**Token accounting.** If the input grows by 1,000 tokens per call from 1,000 to 5,000, the fifth call uses 5,000 input tokens. Across five calls the total is **15,000**. With fixed growth and no truncation, cumulative input grows quadratically. Billed cost depends on cache hits and pricing.

## 4. Five workflow patterns

| Pattern | Control mechanism | Good fit |
|---|---|---|
| Prompt chaining | Pass intermediate results through ordered steps and checks | Extract an API, validate signatures, generate docs |
| Routing | Select a predefined path with rules or a classifier | Send a ticket to a specialist |
| Parallelization | Run predefined tasks or repeated trials concurrently | Review several independent concerns |
| Orchestrator–workers | A model discovers subtasks, workers execute them, results are synthesized | Investigate an unfamiliar change across modules |
| Evaluator–optimizer | Evaluate a draft and feed actionable feedback into revision | Repair code against an independent test suite |

### Decomposition vs. concurrency

**Sectioning** splits work by concern, such as security and performance. **Voting** repeats the same task and aggregates findings. Both can use separate model calls without full agents.

An orchestrator can also run workers in parallel. The distinguishing feature is **who defines the subtasks**. Code may still own the outer sequence of planning, dispatch and synthesis.

### Aggregating repeated reviews

- **Union** keeps every reported issue for verification. Useful when missing one defect is expensive.
- **Majority** favors agreement. A rare but correct finding can disappear.
- **Unanimity** filters isolated reports aggressively and can lose real defects.

**Recall** measures the fraction of real defects found. **Precision** measures the fraction of reported defects that are real. Repeating the same prompt cannot reliably correct a shared false premise. Independent evidence matters more than the number of votes.

### Feedback and termination

Use evaluator–optimizer when success criteria are clear and feedback can improve the next attempt. Keep the acceptance criteria independent of the implementation. Weakening an assertion can improve the score while leaving the defect intact.

```text
Pseudocode
previous_feedback = []
for attempt in 1..limit:
    agent.edit(workspace, task, previous_feedback)
    result = independent_checks(workspace)
    if result.passed: return accepted
    if result.needs_decision: return escalate
    if no_progress() or budget_exhausted(): return stopped
    previous_feedback = result.failures
return limit_reached
```

Only the acceptance branch signals success. An outer loop limits attempts. Bound the agent’s tool calls and runtime inside each attempt as well.

## 5. Diagnosing divergent runs

Compare the **first divergence** across three fresh runs of one read-only task. Save the exact request, commit, uncommitted changes, model, tools, settings, limits and traces.

- **Different first actions** → compare assembled instructions, history and tool definitions before attributing variation to sampling.
- **Same action, different permission decision** → compare runtime policies.
- **Same read, different result** → compare the environment and working directory.

Three traces can reveal a failure mechanism. They cannot establish a dependable success rate.

## Appendix · Claude Code and Codex

| Concern | Claude Code | Codex |
|---|---|---|
| Project guidance | `CLAUDE.md` supplies project conventions. Auto memory can retain learned details. | `AGENTS.md` supplies repository guidance. Check the path from the project root to the launch directory for more specific instructions. |
| Steering an active task | A queued correction can be read after active tool calls finish. Esc interrupts execution. | The CLI supports steering the active turn. Distinguish a correction to ongoing work from a follow-up task. |

Project instructions guide the model. Enforce mandatory checks in the runtime or CI.
