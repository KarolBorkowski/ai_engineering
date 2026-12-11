# Agentic Software Engineering — Roadmap 2.0

**12 weeks · 5 hours core + 2 optional per week · 60–84 hours total**

Learn to decide what an agent can do independently, what code should enforce and when a human should intervene. Build one feature while experimenting with how agents find evidence, use tools and coordinate changes.

## Roadmap at a glance

| Week | Focus | What you’ll build |
|---|---|---|
| 1 | Agent loops | A replayable task and three baseline traces |
| 2 | Specifications | A change contract and a structured plan |
| 3 | Retrieval | A comparison of two ways to supply evidence |
| 4 | Memory | A handoff that survives a fresh session |
| 5 | Skills | Investigation and review skills |
| 6 | Hooks | A pre-edit check and post-edit diagnostics |
| 7 | Model Context Protocol (MCP) | A local decision-record server |
| 8 | Tool design | An import preview with explicit failure modes |
| 9 | Workflow control | One worker driven by two control strategies |
| 10 | Independent agents | Two reports and a review decision |
| 11 | Parallel work | An integrated CLI and storage change |
| 12 | Recovery | A test for lost or duplicated work |

## Running project

Choose a familiar repository with working tests and a feature you could code in an afternoon. Use one coding environment and one SDK across all sessions. Work in disposable checkouts with scoped permissions and local fixtures.

The running example is a CSV importer backed by a database. The request is *“Make imports safe to rerun.”* Seed a few decision records and historical issues with these rules.

- Skip identical rows. If an existing ID has different data, reject the entire batch.
- Preserve existing records and the CLI interface.
- If the public contract promises partial success, pause for a product decision.

For the strongest acceptance check, import a new row followed by a conflict. Verify that the new row is absent and the existing values are unchanged. Row counts alone could hide an overwrite.

## How to use the plan

The five hours include reading and notes. Extensions are independent. Aim to spend roughly 60% of the course applying agents to the feature, 25% programming their behavior and 15% on evaluation and reliability.

For each experiment, record what you changed, what you expected and where the trace first diverged. Keep surprising failures as regression fixtures.

## Phase 1 — Foundations

### Week 1 — From interactive coding to a programmable loop

**Topics** · Tool calling · Structured output · Run-to-run variation

**Practice · 5h**

- Ask “What should the CLI do with conflicting records? Cite the policy and flag unresolved decisions.” Define what counts as sufficient evidence.
- Build a loop with one read-only lookup tool. Validate arguments and check the final decision, references and open questions. Let the model choose when to answer, with a five-call limit.
- Save the exact task, commit, fixtures, model ID, settings, instructions, tool definitions and limits. Run **three fresh sessions** with identical inputs. Trace calls, results, answers, elapsed time and available costs.

**Deliverable** — A replayable manifest and three traces for week 9. Three trials can reveal variation but cannot establish reliability.

**Extended · +2h** — In a separate fixture, return an empty result and then an ambiguous match. Change the tool contract and observe how the model responds. Keep the baseline intact.

**Reading** — [Building Effective Agents](https://www.anthropic.com/research/building-effective-agents) and your SDK’s tool-calling examples

### Week 2 — Specifications as executable inputs

**Topics** · Invariants · Decision rights · Plan dependencies

**Practice · 5h**

- Write a compact contract covering examples, invariants, non-goals and decisions reserved for humans.
- Generate a plan with dependencies, affected interfaces and evidence for each step. Check references against the repository.
- Change one requirement. Compare the revised plan with a fresh one. Which steps should survive?

**Deliverable** — A contract, plan schema and an example of a plausible but incorrect plan.

**Extended · +2h** — Validate dependencies in code and reject cycles. Feed an invalid plan back for one targeted repair.

**Reading** — [Spec Kit](https://github.com/github/spec-kit)

## Phase 2 — Context engineering

### Week 3 — Context selection and retrieval

**Topics** · Progressive disclosure · Context budgets · Source authority

**Practice · 5h**

- Put a navigation guide in the repository instructions. Separate always-loaded context from evidence retrieved on demand.
- Prepare three questions with known sources. Make one require both code and an architectural decision.
- Add an obsolete decision. Compare a fixed context bundle with agent-directed symbol and text search under the same budget. Did the agent miss evidence or misinterpret it?

**Deliverable** — A reusable search procedure and expected versus retrieved evidence.

**Extended · +2h** — Build a small index mapping domain concepts to files and decisions. Repeat the three queries under the same context budget.

**Reading** — [Effective Context Engineering](https://www.anthropic.com/research/effective-context-engineering-for-ai-agents)

### Week 4 — Context lifecycle, memory and isolation

**Topics** · Session continuity · Context compression · Memory invalidation

**Practice · 5h**

- Separate durable facts, temporary state and hypotheses. Give each fact a source and an expiry condition.
- Write a handoff with the revision, decisions, open questions, failed attempts and evidence links. Leave bulky output behind.
- Change a source file. Compare full history, the handoff in a fresh session and a fresh search. Check for stale claims and lost constraints.

**Deliverable** — A handoff with rules for retaining, refreshing and discarding claims.

**Extended · +2h** — Delegate a narrow investigation to an isolated session. Merge only evidence-backed findings and test whether a conflicting claim survives the handoff.

**Reading** — [Effective Harnesses for Long-Running Agents](https://www.anthropic.com/research/effective-harnesses-for-long-running-agents)

## Phase 3 — Extending agents

### Week 5 — Design and test skills

**Topics** · Skill activation · Reference loading · Composition

**Practice · 5h**

- Create one skill to investigate changes and another to review diffs against a contract. In each `SKILL.md`, specify triggers, exclusions, inputs, steps, outputs and escalation rules.
- Move long examples into references and deterministic checks into scripts.
- Try two clear requests, two near misses and one ambiguous case. Inspect activation, loaded references and output quality separately. Revise overlapping descriptions and replay.

**Deliverable** — Two versioned skills and five test cases with separate activation and execution scores.

**Extended · +2h** — Compose the skills through a shared artifact. Give the reviewer the approved contract and diff without the implementer’s justification. Check whether it detects an unsupported assumption.

**Reading** — [Agent Skills](https://agentskills.io/) and [Claude Code Skills](https://code.claude.com/docs/en/skills)

### Week 6 — Hooks and event-driven control

**Topics** · Lifecycle events · Enforcement boundaries · Handler failures

**Practice · 5h**

- Map which events your runtime can observe, modify or block. Identify bypasses. Keep permissions in the environment and required checks in CI.
- Use structured events to reject edits to a protected fixture before execution and report diagnostics after permitted edits.
- Bound runtime, prevent recursion and define failure behavior. Replay allowed, denied, malformed and repeated events.

**Deliverable** — Two hooks, replayable fixtures and a list of coverage gaps.

**Extended · +2h** — Exercise a second edit path on a disposable fixture. Simulate a timeout and inspect whether the runtime blocks, continues or retries.

**Reading** — [Hooks](https://code.claude.com/docs/en/hooks) or your runtime’s lifecycle reference

### Week 7 — MCP as an integration boundary

**Topics** · Hosts and clients · Capability negotiation · Resources and tools

**Practice · 5h**

- Wrap week 1’s lookup in a local MCP server over stdio. Expose one decision record as a resource and a search tool with typed inputs, bounded results and stable IDs.
- Trace initialization, capability negotiation, discovery and invocation. Distinguish tools, resources and prompt templates. Use an SDK client if needed.
- Compare the server response with what reaches the model.

**Deliverable** — A server, secret-free client configuration and one annotated exchange.

**Extended · +2h** — Compare explicit resource selection with model-directed search. Trace how each client action changes the context.

**Reading** — [MCP documentation](https://modelcontextprotocol.io/) and [Python SDK](https://github.com/modelcontextprotocol/python-sdk)

### Week 8 — Tool design and failure handling

**Topics** · Tool schemas · Domain outcomes · Error recovery

**Practice · 5h**

- Add an import preview over fixture data. Return a short summary with references. Distinguish missing records, ambiguous matches, invalid arguments and temporary failures from protocol errors.
- Preserve source information for retrieved text. Reserve write authorization for the host.
- Run the investigation skill on a valid request, an ambiguous match and a temporary failure. Inspect tool selection and recovery.

**Deliverable** — A working MCP integration and a trace explaining one recovery decision.

**Extended · +2h** — Give the agent two similar tools and revise their descriptions and schemas. Replay the requests with irrelevant instructions embedded in a record.

**Reading** — [Writing Effective Tools for Agents](https://www.anthropic.com/engineering/writing-tools-for-agents)

## Phase 4 — Orchestration and reliability

### Week 9 — One worker, two control strategies

**Topics** · Model-directed control · State machines · Bounded retries

**Practice · 5h**

- Restore week 1’s task, revision and fixtures. Wrap the same worker in a state machine that retrieves evidence, checks it, then answers or escalates. Allow one retry within budget for missing evidence. Escalate conflicts.
- Alternate **three open-loop and three state-machine runs** in fresh sessions. Hold model, settings, tools, initial context and limits constant. Record any differences from week 1.
- Compare the two current groups for unsupported claims, unnecessary calls and missed stops. Use the original traces only to examine drift.

**Deliverable** — Six traces and one justified choice about who controls a step.

**Extended · +2h** — Persist the current state and artifact references after each transition. Resume a paused investigation.

**Reading** — [Building Effective Agents](https://www.anthropic.com/research/building-effective-agents) — routing and chaining

### Week 10 — Independent investigation and review

**Topics** · Delegation · Context isolation · Independent judgment

**Practice · 5h**

- Reuse week 5’s skills on a small patch. Give the investigator the issue and MCP access to policy records. Request a rule and supporting evidence.
- Give a separate reviewer the issue, approved contract and diff. Withhold prior conclusions. Request a counterexample or evidence of correctness.
- Reconcile both reports against primary sources. If they agree, alter one assumption in the patch and repeat the review.

**Deliverable** — Two reports and a decision to accept, revise or clarify the change.

**Extended · +2h** — Let a coordinator decide when a second investigation is warranted. Give it a delegation budget and one conflicting source.

**Reading** — [Multi-Agent Research System](https://www.anthropic.com/engineering/multi-agent-research-system) and [Subagents](https://code.claude.com/docs/en/sub-agents)

### Week 11 — Integrate two changes

**Topics** · Workspace isolation · Interface contracts · Semantic conflicts

**Practice · 5h**

- Define the import result shared by storage and the CLI. Give two agents separate checkouts of the same revision and distinct file scopes.
- Start both manually. Allow 30 minutes for concurrent edits, then finish any missing piece yourself.
- Integrate the patches. Does “skipped” include conflicting rows? If both sides agree, inject a mismatch in a test copy. Expose it end to end and refine the contract.

**Deliverable** — Two integrated patches and a regression test for the mismatch.

**Extended · +2h** — Automate parallel execution in Git worktrees, collect worker results and retry only the affected branch after an integration failure.

**Reading** — [Git worktrees](https://git-scm.com/docs/git-worktree)

### Week 12 — Interrupt, resume and verify

**Topics** · Checkpointing · Idempotency · Delivery semantics

**Practice · 5h**

1. Log step invocations durably. Save one result atomically under a stable task and step ID. **Terminate immediately after saving**, before the next step. A single file is enough.
2. Resume with identical input. Verify the next step uses the saved result and the invocation count stays at **one**. Change the input and verify stale results are rejected.
3. Repeat with a disposable database write. Count invocations and committed effects separately.

| Interrupt… | Verify after restart |
|---|---|
| Before the write | The pending write completes once. |
| After commit, before saving the result | Reproduce a duplicate. Then enforce a unique operation ID within the write transaction and retry. |
| After saving the result | The workflow skips the completed step. |

A checkpoint alone cannot guarantee exactly-once external effects. An idempotent write can leave one committed change even when the step runs twice.

**Deliverable** — A recovery test with expected and observed counts at each interruption point.

**Extended · +2h** — Run the recovery test in existing CI or interrupt a worker during integration and reconstruct its state from saved artifacts.

**Reading** — [Harness Engineering](https://openai.com/index/harness-engineering/) and [Demystifying Evals for AI Agents](https://www.anthropic.com/research/demystifying-evals-for-ai-agents)

## Advanced extensions after week 12

- **Hybrid retrieval** — Combine symbol search, embeddings and a dependency graph. Inspect which missing evidence each method recovers.
- **Remote MCP** — Explore transport, authorization and per-user access boundaries in a test environment.
- **Durable orchestration** — Port the state machine to a workflow framework and test recovery across process restarts.
- **Model routing and optimization** — Route tasks by complexity and tune skill descriptions against a larger set of held-out requests.
- **Portability** — Run the same skills and server from a second coding environment. Document differences in context loading, permissions and lifecycle events.

## Final outcome

Keep a versioned toolkit with the task manifest, specifications, context guide, skills, hooks, MCP server, workflow and recovery tests.

**Optional graduation exercise** — Choose an issue in another component. Sketch the context, tools, worker responsibilities and approval points. Predict a failure, run the workflow and use the trace to improve one design decision.
