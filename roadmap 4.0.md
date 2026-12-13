# Agentic Software Engineering — Roadmap 4.0

**8 stages · 12–16 weeks · 20–40 minutes per session**

Use one small feature at work or in a local repository. The examples follow a CSV importer that skips identical rows and rejects the whole batch on conflicting IDs.

| Weeks | Stage | Decision |
|---|---|---|
| 1–2 | Agentic coding | What can I use out of the box? |
| 3 | Context | Which evidence matters? |
| 4 | Specifications | What must a human decide? |
| 5 | Verification | How could a passing patch be wrong? |
| 6–7 | Skills, hooks and MCP | Where should a capability live? |
| 8–9 | Workflows | Who controls each step and what can it see? |
| 10 | Multiple agents | What can run independently? |
| 11–12 | Harnesses | How do we enforce constraints and recover from failures? |

**Essential** — Read the named sections closely. Split longer readings across sessions.  
**Recommended** — Pick a second perspective when curious.  
**Optional** — Follow a specific interest. These links never block progress.

Check off **Explain** when you can answer without notes. Allow **about 60 hours** for Essential readings and selected exercises, or **80–100 hours** for the full program with all eight **Build** tasks. The 12 numbered weeks are study units. Spread heavier units over extra weeks as needed.

## 1. Agentic coding

### Week 1 — Inside the agent loop

**Goal** — Separate model decisions, runtime controls and observable effects in a tool trace.

- [ ] **Concepts** — Trace model → tool request → runtime permission check → environment → observation. Identify where files, conversation history and context limits live.
- [ ] **Essential** — [How Claude Code Works](https://code.claude.com/docs/en/how-claude-code-works). Follow one complete turn.
- [ ] **Essential** — [Unrolling the Codex Agent Loop](https://openai.com/en-US/index/unrolling-the-codex-agent-loop/). Compare how a second runtime constructs model input.
- [ ] **Essential** — [Building Effective Agents](https://www.anthropic.com/research/building-effective-agents). Focus on the distinction between workflows and agents.
- [ ] **Explain** — Why might identical prompts lead to different actions? Separate sampling variability from changes in context or environment.

**Recommended** — [Model basics](https://platform.openai.com/docs/concepts) for tokens and reasoning models · [Codex documentation](https://developers.openai.com/codex/cli/) for the CLI.

**Recommended** — [mini-SWE-agent](https://mini-swe-agent.com/latest/). Trace one iteration in the source code. Find where the agent requests an action, records the observation and decides to stop.

**Baseline for week 9** — Run one read-only investigation in three fresh sessions. Save the traces, exact task, commit, model, tools, settings and limits.

### Week 2 — Built-in agent capabilities

**Goal** — Choose between native features, headless execution and an SDK for automated review.

- [ ] **Concepts** — Match each requirement to an existing capability.

| Need | Start with |
|---|---|
| Repeat a procedure | Prompt or skill |
| React to an edit | Hook |
| Investigate in isolated context | Subagent |
| Access an issue tracker | Existing CLI or MCP integration |
| Limit actions and accessible files | Permissions and sandbox |
| Run unattended | Headless CLI |
| Branch, pause or resume under application control | SDK |

- [ ] **Essential** — [Claude Code Best Practices](https://code.claude.com/docs/en/best-practices) and [Claude Code Common Workflows](https://code.claude.com/docs/en/common-workflows). Pick the review and debugging sections.
- [ ] **Essential** — [The Lethal Trifecta](https://simonwillison.net/2025/Jun/16/the-lethal-trifecta/). Consider private files, untrusted issue text and outbound communication together.
- [ ] **Explain** — Which capability would you restrict first? What requirement would justify introducing an SDK?

**Recommended** — [Extend Claude Code](https://code.claude.com/docs/en/features-overview) · [permissions](https://code.claude.com/docs/en/permissions) · [programmatic execution](https://code.claude.com/docs/en/headless).

- [ ] **Build** — Write a script that replays the week 1 investigation headlessly. Verify the starting revision and capture the tool trace and answer.

## 2. Context engineering

### Week 3 — Retrieval, memory and context isolation

**Goal** — Select evidence for a task and keep session handoffs accurate as the repository changes.

- [ ] **Concepts** — Separate standing instructions, evidence fetched on demand and compact session handoffs. Give persistent claims a source and an expiry condition.
- [ ] **Essential** — [Effective Context Engineering](https://www.anthropic.com/research/effective-context-engineering-for-ai-agents). Look for context budgets, progressive disclosure and compression.
- [ ] **Essential** — [Claude Code Memory](https://code.claude.com/docs/en/memory) and [AGENTS.md](https://agents.md/). Compare instruction scope and persistence.
- [ ] **Explain** — An old decision says “overwrite” and a current test says “reject.” How would you distinguish missing the test from misjudging its authority?

**Recommended** — [Claude Code in Large Codebases](https://claude.com/resources/articles/how-claude-code-works-in-large-codebases-best-practices-and-where-to-start). Compare symbol search for precise references with semantic search for unfamiliar vocabulary.

**Optional** — [Graphify](https://github.com/Graphify-Labs/graphify). Trace one dependency across modules. Compare a graph query with symbol search. Which relationships does the graph reveal, and which still need verification in code?

**Optional** — [Aider Repository Map](https://aider.chat/docs/repomap.html). Compare how Aider ranks symbols for a limited context budget with how Graphify answers a dependency query.

- [ ] **Build** — Add a repository instruction file linking to the current import policy and tests. Change the policy in a disposable checkout. Verify that a fresh session cites the updated source.

## 3. Spec-driven development

### Week 4 — Specifications and decision boundaries

**Goal** — Translate a product rule into a contract that leaves implementation choices open.

- [ ] **Concepts** — Separate product decisions, observable invariants and implementation freedom. Assume a conflict must reject the entire batch.
- [ ] **Essential** — [GitHub’s SDD introduction](https://github.blog/ai-and-ml/generative-ai/spec-driven-development-with-ai-get-started-with-a-new-open-source-toolkit/) and [GitHub Spec Kit](https://github.com/github/spec-kit). Trace one requirement from specification through plan to tasks.
- [ ] **Explain** — If partial success becomes mandatory, which decisions, tasks and tests become obsolete? Which implementation details could the spec have omitted?

**Recommended** — [Böckeler’s comparison of three SDD tools](https://martinfowler.com/articles/exploring-gen-ai/sdd-3-tools.html) · [OpenSpec](https://github.com/Fission-AI/OpenSpec) for evolving systems.

- [ ] **Build** — Write a short import contract and implement conflict handling from it. Demonstrate that identical rows are skipped and a conflicting ID rejects the batch.

## 4. Testing and verification

### Week 5 — Independent verification

**Goal** — Detect shared assumptions in generated code, tests and reviews.

- [ ] **Concepts** — Compare patch correctness, agent reliability across trials and the quality of the grader itself.
- [ ] **Essential** — [Agentic Engineering Patterns](https://simonwillison.net/guides/agentic-engineering-patterns/). Choose the sections on TDD and reviewing generated code.
- [ ] **Essential** — [Demystifying Evals for AI Agents](https://www.anthropic.com/research/demystifying-evals-for-ai-agents). Focus on independent graders, repeated trials and traces.
- [ ] **Explain** — Import a new row followed by a conflict. Why check both the absence of the new row and the original stored values? How could a reviewer inherit the author’s mistake?

**Recommended** — [Harness Engineering](https://openai.com/en-US/index/harness-engineering/) on enforcing architecture with automated checks.

- [ ] **Build** — Add an independent regression test with a new row followed by a conflict. Confirm it catches a deliberately introduced overwrite and passes after restoring the fix.

## 5. Reusable prompts, skills, hooks and MCP

### Week 6 — Reusable skills and lifecycle hooks

**Goal** — Decide which parts of a review belong in a skill, a hook or CI.

- [ ] **Concepts** — A prompt supplies the request. A skill describes a procedure. A script performs an exact check. A hook reacts to an event. CI can enforce a merge requirement independently.
- [ ] **Reusable prompts** — Save a prompt when only the review target changes. Use a skill when the reviewer also needs a shared procedure, reference files or scripts.
- [ ] **Essential** — [Agent Skills](https://agentskills.io/) and [Claude Code Skills](https://code.claude.com/docs/en/skills). Compare discovery, activation criteria, references and scripts.
- [ ] **Essential** — [Hooks reference](https://code.claude.com/docs/en/hooks). Trace one pre-edit and one post-edit event, including timeout behavior.
- [ ] **Explain** — How would you distinguish a skill that never activated, a faulty procedure and an edit path the hook never observed?

**Recommended** — [Using Skills to Accelerate OSS Maintenance](https://developers.openai.com/blog/skills-agents-sdk). Identify what the authors automated outside the model. Compare skill discovery and invocation with [Codex Skills](https://developers.openai.com/codex/skills/).

**Recommended** — [Superpowers](https://github.com/obra/superpowers/tree/main/skills). Read the brainstorming and writing-plans skills side by side. Trace how an approved design becomes a plan. Identify which steps rely on the model following instructions and which a hook could enforce.

**Recommended** — [Evaluating Skill Output Quality](https://agentskills.io/skill-creation/evaluating-skills). Use the same readings to generate notes with and without `chapter-notes`. Compare concept coverage, factual accuracy and ease of navigation.

### Week 7 — MCP and tool design

**Goal** — Design an import preview tool with bounded results and distinct failure modes.

- [ ] **Concepts** — Trace host → client → server. Distinguish resources, prompts and tools. Which returned information actually reaches the model?
- [ ] **Essential** — [MCP documentation](https://modelcontextprotocol.io/). Read architecture, capability negotiation and tool discovery.
- [ ] **Essential** — [Writing Effective Tools for Agents](https://www.anthropic.com/engineering/writing-tools-for-agents). Compare naming, schemas, bounded responses and actionable errors.
- [ ] **Explain** — Why should “no conflicts,” “ambiguous ID” and “service unavailable” lead to different actions? When would a CLI suffice?

**Recommended** — [MCP Python SDK](https://github.com/modelcontextprotocol/python-sdk). Follow one request from input validation to output. Compare how Claude Code and [Codex](https://developers.openai.com/codex/mcp/) connect to the same MCP server.

- [ ] **Build** — Create an import review skill that calls a read-only MCP preview tool on fixture data. Attach a post-edit hook to run the regression test. Verify both a clean and a conflicting batch.

## 6. Programmable workflow orchestration

### Week 8 — Prompts as functions, workflows as programs

**Goal** — Define an LLM function contract and validate the evidence behind its output.

- [ ] **Concepts** — An **LLM function contract** defines typed inputs, instructions, context, allowed tools, output schema, failure behavior and resource limits.
- [ ] **Prompt templates** — Separate stable instructions from parameters such as the diff and review criteria. Compose each prompt from the parts its function needs and version the template alongside the function.
- [ ] **Essential** — [Structured Outputs](https://developers.openai.com/api/docs/guides/structured-outputs/). Map a typed result to JSON Schema. Separate structural validation from semantic checks. Handle refusals and incomplete responses explicitly.
- [ ] **Example** — A review cites a nonexistent file. The result satisfies the schema. Check the path against the target revision, return validation feedback for one retry, then report insufficient evidence if the citation still fails.
- [ ] **Essential** — Revisit [Building Effective Agents](https://www.anthropic.com/research/building-effective-agents). Match each pattern to a problem.

| Pattern | Example | Failure to watch |
|---|---|---|
| Chaining | Specification → plan → tasks | Early mistakes propagate |
| Routing | Classify issues by subsystem | Wrong specialist |
| Parallelization | Review independent modules | Conflicting assumptions |
| Orchestrator–workers | Discover affected modules dynamically | Unbounded scope |
| Evaluator–optimizer | Revise a patch against a test | Weak grader rewards a shortcut |

#### Required exercise · Two model calls in plain Python (60–90 min)

- [ ] **One call** — Send a small sample diff over HTTP with a JSON Schema for `Analysis` containing changed paths and risk flags. Inspect the raw request and response before introducing an SDK.
- [ ] **Two calls** — Wrap the first call in `analyze_diff`. Validate its output with Pydantic and check each path against the diff. Pass the original diff and validated analysis to a second structured call returning `Review` with findings and evidence.

```python
analysis: Analysis = analyze_diff(diff)
review: Review = review_changes(diff, analysis)
```

- [ ] **Failure case** — Inject a well-formed analysis containing a nonexistent path. Verify that the program reports the bad reference and skips the second call.
- [ ] **Essential** — Compare your script with the [Claude Agent SDK](https://platform.claude.com/docs/en/agent-sdk/overview). A model SDK can simplify individual requests. Trace how an agent SDK manages repeated calls, tool execution and stopping. Which checks must your application still enforce?
- [ ] **Explain** — Which guarantees come from the schema, the repository and a human decision respectively?

**Recommended** — [Pydantic AI — Output](https://ai.pydantic.dev/output/) for typed results and validation · [Codex SDK](https://developers.openai.com/codex/sdk/) for comparison.

### Week 9 — Control flow and programmable context management

**Goal** — Control both the next action and the information available to each model call.

- [ ] **Concepts** — Compare open exploration with an explicit path through retrieval, evidence checking and escalation. Distinguish invalid output, transient failure and product ambiguity.
- [ ] **Essential** — [Context engineering in agents](https://docs.langchain.com/oss/python/langchain/context-engineering). Focus on constructing inputs from workflow state. Filter history, inject relevant evidence, select tools dynamically and budget tokens per step.
- [ ] **Example** — Give the investigator search tools and the issue. Give the reviewer the approved contract, diff and source references. Withhold the investigator’s conclusion to preserve independent judgment.
- [ ] **Essential** — Revisit [Claude Agent SDK](https://platform.claude.com/docs/en/agent-sdk/overview) with one question. Where can the caller bound retries, tool access and execution time?
- [ ] **Explain** — Where would you allow a cheaper model, spend more reasoning time or cache stable context? Which changes could alter correctness as well as latency?

**Recommended** — [LangGraph overview](https://docs.langchain.com/oss/python/langgraph/overview). Compare durable state and branching with what a short script can express.

**Optional** — [Tool-Prune](https://arxiv.org/abs/2612.12523) and [jev](https://unoblox.ai/docs/systemone). Compare shortlisting tools for the LLM with routing directly to a predefined operation. When should low confidence trigger a fallback? Weigh token savings against missed tools and extra latency.

- [ ] **Build** — Wrap the week 1 investigation in a state machine using one SDK. Build each step’s input from explicit state. Log the evidence, tool selection and token budget. Check cited files, allow one retry and escalate conflicts. Alternate three fresh runs per mode using the same context policy to isolate control flow. Compare traces with each other and the original baseline.

## 7. Multi-agent orchestration

### Week 10 — Delegation, parallelism and independent review

**Goal** — Divide work across isolated contexts and reconcile findings against shared interfaces.

- [ ] **Concepts** — Separate delegation, context isolation and independent judgment. Give the investigator policy records and the reviewer the approved contract and diff.
- [ ] **Essential** — [Claude Code Subagents](https://code.claude.com/docs/en/sub-agents). Look for control over tools, context and handoffs.
- [ ] **Essential** — [How We Built Our Multi-Agent Research System](https://www.anthropic.com/engineering/multi-agent-research-system). Identify what depends on research being easy to divide.
- [ ] **Explain** — Which disagreements can a coordinator resolve from primary sources? Which require a product owner?

**Recommended** — [Why Do Multi-Agent LLM Systems Fail?](https://arxiv.org/abs/2503.13657). Compare observed failures with the success story.

**Recommended** — [Building a C Compiler with Parallel Claudes](https://www.anthropic.com/engineering/building-c-compiler). Compare parallel writers with two investigators and one writer. Include integration time in the comparison.

- [ ] **Build** — Run two isolated agents in parallel to review storage and CLI behavior. Reconcile their reports and implement one shared contract test that catches inconsistent counts.

## 8. Harness engineering and production integration

### Week 11 — Repository design and CI

**Goal** — Make project constraints discoverable to agents and enforce them independently in CI.

- [ ] **Concepts** — Map repository instructions, setup scripts, scoped permissions, feedback loops and required checks to the failure each prevents.
- [ ] **Essential** — [Harness Engineering](https://openai.com/en-US/index/harness-engineering/). Study repository legibility, executable boundaries and fast feedback.
- [ ] **Explain** — Storage counts only identical rows as skipped. The CLI includes conflicts. Both local suites pass. Which end-to-end check would catch this disagreement before merge?

**Recommended** — [OWASP GenAI Security Project](https://genai.owasp.org/). Review permissions for agents processing untrusted issues in CI. Compare project and user settings in [Codex Configuration](https://developers.openai.com/codex/config-basic/).

### Week 12 — Recovery and observability

**Goal** — Resume interrupted work without duplicating committed effects.

- [ ] **Concepts** — Distinguish checkpointing, idempotency and recovery after partial failure.

| Crash point | Recovery |
|---|---|
| After saving the completed result | Validate input identity and skip the step. |
| Before the write | Resume the pending operation. |
| After commit, before saving the result | Check the destination using a stable operation ID before retrying. |

- [ ] **Essential** — Revisit [Demystifying Evals for AI Agents](https://www.anthropic.com/research/demystifying-evals-for-ai-agents) on evaluating outcomes and inspecting traces.
- [ ] **Essential** — [Effective Harnesses for Long-Running Agents](https://www.anthropic.com/research/effective-harnesses-for-long-running-agents). Follow progress records across sessions.
- [ ] **Explain** — How could two invocations produce one committed effect? Which trace, check or repository change would prevent a repeat failure?

**Recommended** — [Harness Design for Long-Running Applications](https://www.anthropic.com/research/harness-design-long-running-apps) · [Tracing](https://openai.github.io/openai-agents-python/tracing/).

- [ ] **Build** — In week 11, wire the contract test into CI and demonstrate a failing patch. In week 12, add a durable step result to the week 9 workflow. Interrupt immediately after saving, resume and verify one invocation. Then simulate a crash between a local write and its checkpoint. Use a unique operation ID to prevent duplicate writes.

## Optional deep dives

- **Workflow optimization** — [DSPy’s declarative programming model](https://arxiv.org/abs/2310.03714) for composing and optimizing model calls.
- **Packaging** — [Claude Code Plugins](https://code.claude.com/docs/en/plugins) for distributing shared capabilities.
- **Parallel work** — [Git worktrees](https://git-scm.com/docs/git-worktree) for isolated checkouts.

## Additional practice

Use [Roadmap 2.0](./roadmap%202.0.md) as a lab manual. Match labs by topic. The week numbers differ between editions.

| Week in 4.0 | Week in 2.0 | Related exercise |
|---|---|---|
| 1–2 | 1 | Trace the agent loop and save a baseline |
| 3 | 3–4 | Compare retrieval strategies and session handoffs |
| 4 | 2 | Turn a requirement into a contract and plan |
| 5 | 2, 11 | Derive acceptance checks and expose an integration defect |
| 6 | 5–6 | Test skill activation and lifecycle hooks |
| 7 | 7–8 | Connect an MCP server and handle tool failures |
| 8–9 | 1, 9 | Compare an open loop with a state machine |
| 10 | 10–11 | Delegate reviews and integrate parallel changes |
| 11 | 11, 12 (extension) | Run integration and recovery checks in CI |
| 12 | 12 | Interrupt a step and verify safe recovery |

**Final question** — Pick a real task. Would you use a built-in feature, a scripted workflow or multiple agents? What evidence would change your mind?
