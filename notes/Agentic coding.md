# Agentic coding

*Week 1 · Inside the agent loop*

Three decisions define a coding system. **Capabilities** determine what the model can request. **Control flow** determines who chooses the next action. **State** determines what evidence reaches the next decision.

## 1. Augmented LLM

A model can reason about a repository it has never seen if the surrounding software supplies evidence and lets it request more.

| Capability | Purpose | Example |
|---|---|---|
| **Retrieval** | Select evidence relevant to a decision | Find callers of a changed function |
| **Tools** | Request an operation and observe its result | Run a failing test in isolation |
| **Memory** | Carry information across decisions or sessions | Save an architectural constraint for future changes |

These roles overlap. A search tool implements retrieval. A saved decision becomes useful when the runtime loads it or the model retrieves it.

**Capabilities and autonomy are independent.** A fixed pipeline can use all three capabilities. An agent can investigate a failure with read-only tools.

## 2. Who chooses the next step?

| Design | What the developer specifies | Code review example |
|---|---|---|
| Deterministic code | Exact rules | Extract changed function signatures from a syntax tree |
| Single model call | Evidence and one judgment | Explain the impact of a supplied diff |
| Workflow | Stages, branches and checks | Classify the diff, run a predefined suite, summarize failures |
| Agent | Goal, tools and boundaries | Investigate an unfamiliar failure and choose tests as new clues emerge |

A model can choose a branch inside a workflow. A script can retry a step in a loop. The useful distinction is **who determines the investigation path as evidence arrives**.

**Design rule** — Give the model discretion where the path is uncertain. Keep mandatory checks in code. A CI workflow can delegate diagnosis to an agent and still require an independent regression test.

## 3. The agent loop

A **turn** can span many **inferences** (model calls). The **runtime** builds each input, interprets the response, checks permissions and returns tool results. The **environment** holds the actual files, processes and external state.

### One turn in pseudocode

```text
history.append(user_request)
while within_budget():
    input = assemble(instructions, tool_definitions, history)
    reply = model(input)
    history.append(reply)

    if reply.is_final:
        return reply.text

    call = reply.tool_request
    result = execute(call) if authorized(call) else denial
    history.append(observation(call.id, result))

return incomplete
```

This simplified loop handles one request per call. With concurrent tools, **call IDs** match observations to requests even when results arrive out of order.

**Gather context → act → verify** describes a strategy. A read may settle the question immediately. A failed verification can send the agent back to investigation.

### From a prompt template to model input

**Prompt templating** fills placeholders such as `{{task}}` with runtime values. The rendered instructions and task become messages. Each tool interaction adds the model’s request and the corresponding result.

```text
Template + task → system and user messages
                → append assistant tool call and tool result
                → send updated messages with tool definitions
```

In a **message-based API**, the current request and prior turns can share one `messages` list. A client adapter translates that structure into the provider’s request format, typically JSON. The serving system formats the model input and encodes it as tokens. The wire format and the model’s token sequence are different representations.

### Reading a trace

```text
Model        requests edit → requests test → inspects failure
Runtime      checks policy → runs test     → supplies assertion error
Environment  file changed  → test failed   → edit still present
```

- **Permission** decides whether an operation may start or requires approval.
- **Sandbox** limits what the running operation can access.
- **Verification** establishes the property actually checked. A successful edit says nothing about test results. A failed command may leave partial writes.

### Agent–computer interface

A tool’s description, argument schema and result shape guide the model’s next decision. An empty search invites a broader query. An inaccessible directory calls for a different action. Returning `[]` for both hides that distinction.

**Tool count is a poor measure of authority.** One shell can expose every command available to its process.

| Interface | Advantage | Cost |
|---|---|---|
| Universal shell | Compose existing commands through one tool definition | Harder to validate intent and restrict individual operations |
| Specialized tools | Easier to define narrow input schemas and enforce per-operation permissions | Every definition supplied to the model consumes context, even when unused |

**Model Context Protocol (MCP)** standardizes how servers expose tools (operations), resources (data) and prompts (reusable templates) to clients. When adopting a framework, inspect the prompts, tool definitions and retry behavior it adds.

## 4. Five workflow patterns

### Prompt chaining · predictable stages

```text
Extract API → Validate signatures → Generate docs
                      └─ invalid → Stop or repair
```

Each stage consumes the previous output. A **gate** can catch a missing signature before a writer turns an incomplete list into convincing documentation. Each sequential call adds latency.

### Routing · one of several known paths

```text
                 ┌─ bug      → Reproduce
Issue → Classify ├─ feature  → Scope
                 └─ question → Answer
```

Route by explicit rules when a reliable label exists. Use a model when classification requires interpretation. Each branch can use a different model, prompt or toolset.

### Parallelization · independent calls

```text
Sectioning   Diff → [correctness ‖ performance] → merge
Voting       Diff → [review A ‖ B ‖ C]         → aggregate
```

**Sectioning** splits predefined concerns. **Voting** repeats the same judgment. Both can use independent model calls without running full agents.

For review findings, group equivalent reports before counting votes.

| Keep a finding when… | Trade-off |
|---|---|
| Any reviewer flags it | Favors recall — the share of real defects found |
| A majority agrees | Filters isolated reports, including valid ones |
| Everyone agrees | Can improve precision — the share of reports that are correct — at the cost of missed defects |

**Correlated errors** limit voting. If every reviewer assumes an exception implies rollback, one independent persistence test may contribute more evidence than another vote.

### Orchestrator–workers · dynamic decomposition

```text
                         ┌→ Worker 1 ─┐
Task → Discover subtasks ├→ …        ├→ Synthesize
                         └→ Worker N ─┘
```

Use when the affected components emerge during investigation. The orchestrator decides **which tasks exist**. Scheduling determines **when they run**. Code can still own the outer sequence of delegation and synthesis.

### Evaluator–optimizer · iterative refinement

```text
Generate → Evaluate ── pass ──────→ Accept
    ↑         ├─────── limit ─────→ Stop unresolved
    └─ Revise ←─────── feedback
```

Use when criteria are clear and feedback suggests a repair. Keep **acceptance criteria** outside the generator’s control. A separate evaluator adds little protection if the generator can weaken the tests it runs.

Stop on success, stalled progress or exhausted time, cost or iteration budgets. Escalate unresolved product decisions. Only the success branch establishes acceptance.

## 5. State and context

| Layer | Contents | Failure mode |
|---|---|---|
| Environment | Checkout, processes and services | A file changes after the agent reads it |
| Session history | Messages, requests and observations | A previous branch’s test result remains in the transcript |
| Active context | Input assembled for one inference | Evidence in the transcript may be missing from this call |
| Durable guidance | Project instructions and saved memory | A new session inherits an obsolete rule |

**Resume** continues a conversation. **Fork** copies its history into another session. Neither inherently isolates the files. Separate worktrees can still share a database.

### Context window

Input and generation share a finite token budget. Tool definitions, file contents and logs consume input space. Reasoning models can also spend tokens internally before producing a visible answer.

### Prompt caching · reuse computation

```text
Call 1   [rules][tools][task]
Call 2   [rules][tools][task][read A][result A]
Call 3   [rules][tools][task][read A][result A][read B][result B]
```

**Append-only history** is one way to manage context. Appending observations instead of rewriting earlier messages helps preserve a common prefix. An eligible cache hit can reduce input cost and latency. Changing an early token, such as a timestamp, breaks prefix matching from that point onward.

**Cached tokens still occupy the window.** Five calls with inputs of 1k, 2k, 3k, 4k and 5k tokens account for 15k input tokens in total. With constant growth and full replay, cumulative input grows quadratically. Actual billing depends on caching and pricing.

### Managing context size

| Strategy | What changes | Risk |
|---|---|---|
| Selective retrieval | Fetch only the relevant excerpt when needed | Miss a dependency outside the selected region |
| Output truncation | Drop part of a large result before adding it to history | Lose the decisive error halfway through a log |
| Compaction | Replace accumulated history with a shorter representation | Lose details and disrupt prefix reuse |

Truncating each result still allows many small results to fill the window. Persist critical decisions outside the conversation and re-read mutable evidence when freshness matters.

### Why runs diverge

Identical user messages can produce different assembled inputs. Even with identical inputs, **sampling** can change the first tool request. Different permissions or workspace state can then change the observation. Compare the first divergence before attributing a difference to the model.

## Appendix · Runtime implementations

### mini-SWE-agent · tracing one iteration

In `DefaultAgent`, the core of `step()` is a single expression.

```python
return self.execute_actions(self.query())
```

- **Initialize** — `run()` renders the Jinja templates in `mini.yaml` and seeds `self.messages`.
- **Decide** — `query()` passes the history to the model adapter and appends the reply. The LiteLLM adapter exposes `BASH_TOOL` and handles provider-specific API details.
- **Observe** — `execute_actions()` passes actions to `env.execute()` and appends formatted observations. The loop continues until an exit message is recorded.

The default observation template keeps the head and tail of long command output. The LiteLLM adapter treats context overflow as a terminal error. This path limits individual results without automatically compacting history.

### Claude Code and Codex CLI

| Concern | Claude Code | Codex CLI |
|---|---|---|
| Project guidance | `CLAUDE.md` and auto memory | `AGENTS.md` and overrides along the path from the project root to the launch directory |
| Steering | Queue a correction during tool execution or interrupt | Steer the active turn or queue a follow-up |
| Long sessions | Inspect usage with `/context` and guide summarization with `/compact` | Compacted input can include opaque state. Preserve audit evidence separately. |
