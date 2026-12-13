# Agentic coding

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

### Context window and token representations

Input and generation share a finite token budget. Tool definitions, file contents and logs consume input space. Reasoning models can also spend tokens internally before producing a visible answer.

```text
Runtime       messages + tool definitions
Tokenizer     sequence of token IDs
Transformer   one vector per position → contextual vectors → next-token scores
```

For a text input of **n** tokens and hidden width **d**, the initial embeddings form an **n × d** matrix. In causal self-attention, each head at each position weights the value vectors of accessible positions according to query–key similarity. The weighted sum is part of ordinary inference, even for short inputs.

**Overflow** means the requested token budget exceeds the window. The client can shorten the input or the request may fail. **Context degradation** can occur within the limit. A model may overlook a constraint buried in long logs. Focused retrieval can help, provided it includes dependencies such as a transaction policy defined outside the importer.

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

## 6. Reusing instructions and capabilities

### Project guidance, prompts and skills

| Mechanism | How it reaches the model | Choose it for |
|---|---|---|
| Project guidance | Runtime loads applicable instructions for the workspace | Conventions and standard test commands |
| Reusable prompt | A person or application supplies saved text, optionally filling a template | A recurring request such as reviewing a supplied diff |
| Skill | Runtime discovers a named package and loads instructions on invocation | A procedure the agent should recognize or users should be able to invoke by name |

The same Markdown can serve as a prompt or the body of a skill. **Progressive disclosure** keeps the initial cost small. The runtime exposes the name and description, loads `SKILL.md` when selected explicitly or by task match, then accesses supporting references, scripts or assets as needed.

A single skill can guide a whole tutoring session, choosing between a reading, discussion and feedback after each reply. Put required ordering in executable code and arrange for the runtime to invoke it.

### CLI and MCP integrations

Use an existing **CLI** when a local command already exposes the operation and its result is easy to parse. Use an **MCP server** when a client needs discoverable tools or resources across a standard interface. Either can fetch an issue. Check which credentials each uses and whether a read-only task also gains publishing rights.

## 7. Independent review and debugging

### Subagents · isolate an investigation

```text
Main agent → scoped task + evidence → subagent loop → findings → main agent
```

A **subagent** runs its own investigation in a separate context. Returning findings keeps exploratory logs out of the parent’s window. A fresh reviewer can also avoid inheriting the implementer’s assumptions. Delegation adds calls and can lose crucial context during handoff. Separate context alone provides no filesystem or permission isolation.

**Review against the specification.** Give the reviewer the diff, requirements, relevant architecture decisions, tests and known regressions. Leave out speculative debugging history unless needed. Ask for the violated requirement, triggering input and evidence. Exclude style when the goal is correctness. An open-ended search for improvements can bury a real defect under cosmetic suggestions.

### Regression tests · prove the fix changes behavior

```text
Reproduce → Failing test → Diagnose cause → Choose fix → Rerun test and suite
```

Capture the failing command, input, trace and whether the failure is intermittent. Find the uncovered behavior and use the project’s test conventions to exercise the relevant boundary or error path. Confirm the test fails for the expected reason before editing production code. Compare candidate fixes against that cause.

For **batch atomicity**, put a valid row before a conflicting one. Assert the conflict and compare persisted IDs and values with the pre-import state from a fresh read. A row count misses overwrites. An exception alone can pass before the fix.

Keep the command and observed result with the review. For behavior outside the suite, run the application and inspect the outcome against a fixture or expected UI.

## 8. Hooks, permissions and sandboxing

### Hooks · react to runtime events

An **event** determines when the runtime invokes a handler. A **matcher** selects occurrences, often by tool name. Choose the event according to the effect you need.

```text
Before tool    request → policy check → allow or block execution
After tool     successful edit → formatter → updated file
File change    watched path changes → handler, regardless of editor
Turn end       stop attempt → typecheck → finish or return diagnostics
```

A post-edit handler runs too late to prevent the write. A matcher for editing tools misses a shell command that changes the same file. Use a file watcher when the changed path matters more than the tool.

**Control and feedback** serve different purposes. A blocking result keeps the loop running. Diagnostics tell the model what to repair. A model-evaluated goal can judge progress against a broad condition. Prefer an executable check for a precise invariant and enforce release criteria independently in CI.

### Permissions · authorize actions

An **allowlist** grants selected operations under a restrictive default. A **deny rule** blocks matching requests. An **approval prompt** defers a decision to a person. Match the scope to the requirement. Denying one editor access to a file can leave other writers available.

### Sandbox · restrict resources

Apply **least privilege** to the process and its descendants. Limit writable directories, exclude secrets from readable paths and restrict network access. Read-only access protects integrity while leaving contents visible. Check remote tools separately because a local sandbox may have no control over their credentials or network access.

## 9. Prompt injection and the lethal trifecta

**Indirect prompt injection** occurs when a model treats instructions embedded in retrieved content as directions for the task. An issue, document or tool result can carry such instructions even when the user’s request is benign.

```text
Untrusted content ─┐
                   ├→ agent with outbound access → possible disclosure
Private data ──────┘
```

The **lethal trifecta** combines exposure to untrusted content, access to private data and a way to communicate externally. Assess the combined system. A single integration can supply all three, or separate tools can complete the path together.

**Break the path** by removing the capability the task can spare. If review requires both public issues and private code, keep the draft local for human approval. Cover alternative outbound channels such as shell networking and external resource requests. A second model screening drafts can miss the same manipulation.

### Privilege separation for automated publication

```text
Private reviewer → strict validator → fixed template → restricted publisher
```

Give the reviewer no direct outbound access. Keep publication credentials with a small program. Accept only required fields such as a Boolean and a closed category enum, reject extra properties and choose the destination in trusted code. Free text can carry secrets even in valid JSON. A narrow schema reduces channel capacity, yet the choice among allowed values can still convey information. Publish only fields whose disclosure is acceptable.

## 10. Headless CLI or agent SDK?

```text
Headless CLI   CI job → agent process → structured report → CI decision
Agent SDK      application ↔ session events and callbacks ↔ agent loop
```

Use a **headless CLI** when a script can launch the task, capture output and handle the exit status. A CI reviewer can stream events and return schema-constrained JSON. Check for a missing report separately from a report with zero findings.

Use an **agent SDK** when the application needs to participate during execution. For example, route a permission request to an approver, persist session identity and resume the correct investigation when a decision arrives. Some CLIs also support streaming and resumption. The SDK earns its cost when managing that interaction through subprocesses becomes the harder part of the application.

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

### Tool events and permissions

| Concern | Claude Code | Codex | Cursor |
|---|---|---|---|
| Project instructions | `CLAUDE.md` | `AGENTS.md` | `.cursor/rules/*.mdc` or `AGENTS.md` in the editor |
| Before and after tools | `PreToolUse`, `PostToolUse` | `PreToolUse`, `PostToolUse` | `preToolUse`, `postToolUse` |
| React to edits | Match `Edit` or `Write`, or watch paths with `FileChanged` | Match `apply_patch` on tool events | `afterFileEdit` |
| Turn completion | `Stop` | `Stop` | `stop` |
| Access controls | Tool and path rules plus sandbox | Command prefix rules and sandbox or permission profiles | CLI tool filters and sandbox |

**Claude Code review.** Use `/code-review` for a fresh review of the diff or supply a focused spec review prompt to a subagent. Use `/goal` for a model-judged completion condition and `/verify` to exercise the application.

**Claude Code matchers.** In a hook, `Edit|Write` matches tool names. In permissions, `Edit(path)` covers built-in editing tools including Write. `Read(path)` also applies to searches such as Grep and Glob on a best-effort basis. Use OS-level isolation for sensitive files.

**Claude Code completion checks.** A `Stop` handler can run `pnpm tsc --noEmit 1>&2 || exit 2`. The redirect sends compiler output to stderr. Exit code 2 blocks the stop and feeds stderr back to the model. Repeated blocks have limits. Other runtimes can use different hook response formats.

**Claude Code structured output.** In headless mode, `claude -p` supports `--output-format json` with `--json-schema`. Read the validated payload from `structured_output` when present.
