# 1 Loop Engineering for AI Agents: A Critical Assessment

## Contents

- [1.1 Introduction: The Epistemological Transition in Software Development](#11-introduction-the-epistemological-transition-in-software-development)
- [1.2 Genealogy: From Prompt to Loop](#12-genealogy-from-prompt-to-loop)
  - [1.2.1 The Ralph Wiggum precedent](#121-the-ralph-wiggum-precedent)
  - [1.2.2 The architecture of brute-force persistence](#122-the-architecture-of-brute-force-persistence)
  - [1.2.3 Context engineering as the deeper discipline](#123-context-engineering-as-the-deeper-discipline)
  - [1.2.4 Harness engineering as the missing middle layer](#124-harness-engineering-as-the-missing-middle-layer)
- [1.3 Anatomy of a Loop](#13-anatomy-of-a-loop)
  - [1.3.1 Open exploration and closed engineering](#131-open-exploration-and-closed-engineering)
  - [1.3.2 Primitive mapping across harnesses](#132-primitive-mapping-across-harnesses)
  - [1.3.3 Automation, triggering, and filesystem isolation](#133-automation-triggering-and-filesystem-isolation)
  - [1.3.4 Skills and the eradication of intent debt](#134-skills-and-the-eradication-of-intent-debt)
  - [1.3.5 Connectors, sub-agents, and durable memory](#135-connectors-sub-agents-and-durable-memory)
  - [1.3.6 The Loop Engineering Contract](#136-the-loop-engineering-contract)
- [1.4 Context Engineering: Architecting the Flow of Information](#14-context-engineering-architecting-the-flow-of-information)
  - [1.4.1 The four pillars of agentic context](#141-the-four-pillars-of-agentic-context)
  - [1.4.2 Context rot and the Dumb Zone](#142-context-rot-and-the-dumb-zone)
  - [1.4.3 The compaction trap versus intentional compaction](#143-the-compaction-trap-versus-intentional-compaction)
- [1.5 Scheduling and /goal: Managed Loop Primitives](#15-scheduling-and-goal-managed-loop-primitives)
  - [1.5.1 Managed scheduling and automations](#151-managed-scheduling-and-automations)
  - [1.5.2 The completion primitive: /goal](#152-the-completion-primitive-goal)
  - [1.5.3 Completion contracts](#153-completion-contracts)
  - [1.5.4 Convergent rollout](#154-convergent-rollout)
- [1.6 Verification and the Worker–Evaluator Split](#16-verification-and-the-workerevaluator-split)
  - [1.6.1 Maker/checker separation](#161-makerchecker-separation)
  - [1.6.2 Loop driver versus quality gate](#162-loop-driver-versus-quality-gate)
  - [1.6.3 From deterministic failure to compound learning](#163-from-deterministic-failure-to-compound-learning)
  - [1.6.4 Adversarial review and skeptical agents](#164-adversarial-review-and-skeptical-agents)
  - [1.6.5 Fail-open semantics and process parking](#165-fail-open-semantics-and-process-parking)
- [1.7 Closed-Loop Design and the Ralph Engine: Complementary Views](#17-closed-loop-design-and-the-ralph-engine-complementary-views)
- [1.8 The Four Levels of Autonomy Handover](#18-the-four-levels-of-autonomy-handover)
- [1.9 Empirical Landscape: What Practitioners Actually Report](#19-empirical-landscape-what-practitioners-actually-report)
- [1.10 The Non-Determinism Problem](#110-the-non-determinism-problem)
  - [1.10.1 Deterministic control, non-deterministic inference](#1101-deterministic-control-non-deterministic-inference)
  - [1.10.2 Context depth, duration, and reliability](#1102-context-depth-duration-and-reliability)
  - [1.10.3 Compounding drift across iterations](#1103-compounding-drift-across-iterations)
- [1.11 Critical Assessment](#111-critical-assessment)
  - [1.11.1 Disillusionment: trust, drift, and the success-criteria problem](#1111-disillusionment-trust-drift-and-the-success-criteria-problem)
  - [1.11.2 Tokenmaxxing and incentive misalignment](#1112-tokenmaxxing-and-incentive-misalignment)
  - [1.11.3 Was Loop Engineering a temporary hack?](#1113-was-loop-engineering-a-temporary-hack)
  - [1.11.4 Hype-cycle placement](#1114-hype-cycle-placement)
  - [1.11.5 The discourse pollution problem](#1115-the-discourse-pollution-problem)
- [1.12 Systemic Risks and Structural Degeneration](#112-systemic-risks-and-structural-degeneration)
  - [1.12.1 The decay problem: rotting loops and runaway subscriptions](#1121-the-decay-problem-rotting-loops-and-runaway-subscriptions)
  - [1.12.2 Token economics and the limits of brute-force persistence](#1122-token-economics-and-the-limits-of-brute-force-persistence)
  - [1.12.3 Security false positives and restricted autonomy](#1123-security-false-positives-and-restricted-autonomy)
  - [1.12.4 Comprehension debt, intent debt, and the Reps Problem](#1124-comprehension-debt-intent-debt-and-the-reps-problem)
  - [1.12.5 Cognitive surrender](#1125-cognitive-surrender)
  - [1.12.6 Security, auditability, and governance](#1126-security-auditability-and-governance)
- [1.13 The Joint System: Context, Harness, Evidence, and Policy](#113-the-joint-system-context-harness-evidence-and-policy)
- [1.14 What This Chapter Established](#114-what-this-chapter-established)

> Loop engineering is replacing yourself as the person who prompts the agent. You design the system that does it instead.
>
> — Addy Osmani, Loop Engineering [2]

This chapter establishes the foundational framework for the book: the shift from one-shot prompting to persistent, autonomous loops that plan, execute, verify, retry, and escalate. It traces the genealogy from prompt engineering through context and harness engineering to loop engineering, analyzes the architectural primitives, and offers a critical assessment of whether the pattern is genuinely new or a renaming of older automation practices.

## 1.1 Introduction: The Epistemological Transition in Software Development

Software engineering is undergoing a material change in its unit of design. The center of gravity is moving away from the deterministic production of code and toward the orchestration of non-deterministic artificial-intelligence agents. For the first phase of LLM-assisted development, the dominant interaction model was prompt engineering: a human wrote a detailed instruction, the model generated an answer, and the human reviewed, corrected, and integrated the result. That model remains useful, but it scales poorly when tasks exceed a single context window, when verification requires repeated tool use, or when human attention becomes the bottleneck.

Loop engineering changes the unit of design. Instead of optimizing one instruction, the engineer designs an autonomous, recursive system that selects work, invokes an agent, observes the result, evaluates evidence, updates durable state, and repeats until a success, budget, or escalation condition is reached. The human is abstracted away from the minutiae of every model turn and moved toward the design of the surrounding control system.

This shift is often described as part of “Software 3.0”: software behavior is no longer specified only through source code and configuration, but also through natural-language intent, learned model behavior, tool permissions, evaluators, and runtime policies. The consequence is not that classical software engineering becomes irrelevant. On the contrary, agent autonomy makes deterministic tests, configuration management, observability, security boundaries, and operational ownership more important because the internal reasoning process is probabilistic and only partially inspectable.

In June and July 2026, practitioners and engineering writers converged on a shared description of an emerging workflow: engineers were spending less time directing each model turn and more time building the control system that generated, evaluated, and repeated those turns. Geoffrey Huntley’s earlier Ralph technique supplied a concrete precedent; Gergely Orosz documented the wider practitioner discussion; and Addy Osmani gave the pattern a name and taxonomy: loop engineering [5, 1, 2].

This chapter asks four questions. First, what precisely is being proposed? Second, how does it relate to prompt, context, and harness engineering? Third, is it genuinely new or a renaming of older automation and control-system patterns? Fourth, what new technical, economic, organizational, and cognitive risks appear when agent loops become persistent and unattended?

> **Central thesis**
>
> The visible loop is only the outermost layer. Its reliability depends on the less visible disciplines underneath it: context curation, externalized state, deterministic verification, budget enforcement, and accountable human ownership.

Both the strategic Loop Engineering perspective and the minimal Ralph Loop share a useful starting point: both are attempts to remove the human operator from the critical path without removing human ownership of the outcome. In a manual workflow, the agent waits for a person to read every result, choose the next action, and issue the next prompt. In a looped workflow, that decision sequence is wired once as a repeatable control structure.

The shared operating cycle is shown in Figure 1.1. Discovery identifies the next bounded unit of work; planning selects a path; execution changes the environment; verification compares the result with explicit evidence; and iteration re-enters the cycle only when the bar has not been cleared. The point is not to eliminate human judgment but to move it upward, from turn-by-turn prompting to the definition of goals, constraints, gates, budgets, and escalation rules.

*[FIGURE: image not included in the pasted text]*

*Figure 1.1: The canonical five-stage loop shared by strategic loop-engineering frameworks and minimal Ralph-style implementations: discover, plan, execute, verify, and iterate.*

## 1.2 Genealogy: From Prompt to Loop

The rhetorical move made by Cherny, Steinberger, and Osmani presents Loop Engineering as the successor to prompt engineering [2, 1]. In practice it is better understood as the fourth layer in a stack that also includes context engineering [11] and harness engineering [3], each addressing a distinct failure mode of the layer below it. Figure 1.2 summarizes this layered relationship and shows that Loop Engineering wraps rather than replaces the prompt, context, and harness layers beneath it.

*[FIGURE: image not included in the pasted text]*

*Figure 1.2: The AI-assisted engineering stack. Each layer does not replace the one below it but wraps it: a loop still issues prompts, inside a harness, over a curated context. Loop engineering is the outermost, most recently named layer.*

### 1.2.1 The Ralph Wiggum precedent

The technique that made persistent fresh-context loops visible to a broad engineering audience was published before the June 2026 discourse [5]. Huntley’s original description is disarmingly simple:

“Ralph is a technique. In its purest form, Ralph is a Bash loop.”

```bash
while :; do cat PROMPT.md | claude-code ; done
```

Huntley was explicit that the loop’s crudeness was the point, not a limitation to be engineered away [5, 6]. Ralph Wiggum, the naively persistent Simpsons character, stands in for an agent that is not necessarily brilliant but is relentless, retried until a completion signal appears in the filesystem rather than in the model’s own self-report [8]. The resulting read–act–verify–retry cycle is shown in Figure 1.3.

*[FIGURE: image not included in the pasted text]*

*Figure 1.3: The Ralph loop. The agent’s own reasoning is never trusted as the stopping signal; the filesystem (TODO list, AGENTS.md, git log) is the only durable state, and each iteration starts from a deliberately fresh context window to avoid context-compaction failure.*

In a 2026 interview, Huntley summarized this failure mode bluntly: “Compaction is the devil” [9].

### 1.2.2 The architecture of brute-force persistence

The Ralph technique deliberately avoided sophisticated multi-agent orchestrators. It relied on an infinite shell loop that repeatedly piped a stable prompt into an LLM command-line interface. The construction solved a foundational problem in early agent engineering: it decoupled progress from the model’s ephemeral context window. Instead of trusting short-term model memory to preserve an architectural plan across a long conversation, the loop stored state on the filesystem and treated the model as a stateless processing unit.

A minimal Ralph-style implementation contains five artifacts:

- a stable prompt or goal file containing the overall objective and behavioral constraints;
- a state tracker, usually JSON or Markdown, containing tasks and completion indicators;
- an execution interface that triggers non-deterministic inference;
- a deterministic verifier, such as tests, static analysis, or a benchmark; and
- the orchestration loop that reads, executes, verifies, records, and retries.

This architecture replaces conversational memory with persistent evidence. The model may forget, hallucinate, or be restarted, but the repository, task board, test results, and Git history remain.

Two operational constraints make Ralph more reliable than a naive infinite prompt loop. First, each pass should implement exactly one item. This keeps the diff inspectable, makes failed work cheap to discard, and prevents unrelated partial changes from becoming entangled. Second, completion should be represented by an explicit promise or machine-readable state, not by a vague narrative claim that the task “looks done.” Iteration limits and wall-clock budgets remain necessary even when such a completion signal exists.

The pattern can be operated in several practical forms. A Bash driver provides genuinely fresh context and is suitable for unattended runs. A stop-hook or harness plugin is more convenient but may accumulate hidden context between turns. An editor-native manual discipline—one item, one chat, one commit—can imitate the fresh-context property without a dedicated orchestrator. These forms differ in convenience, but all rely on the same filesystem-backed state shown in Figure 1.3.

> **Case Study**
>
> A proving ground: large-scale database migration
>
> One frequently cited proving ground for this pattern was a multi-stage migration from Cosmos DB to Azure SQL [7]. The task required the creation of Entity Framework Core entities, entity-to-domain mappings, repository-pattern classes, data-migration utilities, dependency-injection updates, and the preservation of a working unit-test suite. A single-shot prompt attempted to hold the entire migration plan in one context window and was vulnerable to saturation, omission, and logical drift.
>
> A loop decomposed the migration into externally tracked work. During each iteration, the agent inspected the current codebase, selected the next incomplete item, implemented the change, ran tests, committed the result, updated the progress file, and terminated. The next iteration began with a clean context and reconstructed the local task from durable state. The significant insight was not that the model became more intelligent; it was that the system became more persistent and less dependent on fragile conversational continuity.

### 1.2.3 Context engineering as the deeper discipline

Parallel to Ralph’s popularization, Dex Horthy and others argued that the central bottleneck in agentic coding was not the loop’s control flow but the information fed into each turn [10, 11]. Context engineering is the discipline of deciding what the model sees, in what form, and at what moment. It includes system instructions, tool definitions, retrieved documents, memory files, repository fragments, recent actions, and compacted state.

The finite context window must therefore be treated as scarce computational memory rather than as an unlimited transcript. A loop is, in one important sense, a policy for deciding when to stop adding information, externalize what matters, discard the degraded context, and start again.

### 1.2.4 Harness engineering as the missing middle layer

Harness engineering supplies the layer between context and loop: hooks, sandboxes, tool permissions, repository instructions, planner/executor separation, and verifier routing [3]. Harness quality often explains more variance in outcomes than the underlying model because it determines what actions are possible, what evidence is collected, and what failures are visible. Loop engineering is harness engineering one level higher: the same scaffolding, but persistent, triggered, budgeted, and self-reentering.

## 1.3 Anatomy of a Loop

### 1.3.1 Open exploration and closed engineering

A central architectural distinction is between open-ended exploratory and bounded engineering loops. Open-ended loops are exploratory: they search broadly, consume large token budgets, and use soft standards that are difficult to evaluate consistently. Bounded engineering loops operate inside a constrained task space with explicit steps, verification at each stage, retry limits, and a human-owned terminal gate. Figure 1.4 contrasts the two operating envelopes.

A task is a strong candidate for a bounded engineering loop when three conditions hold: it recurs often enough to justify automation, “done” can be checked automatically, and a failed attempt is cheap to isolate and discard. When any of these conditions is absent—especially when the work is exploratory, visual, politically sensitive, or architecture-defining—manual interaction or a tightly supervised workflow remains more appropriate.

*[FIGURE: image not included in the pasted text]*

*Figure 1.4: Open-ended versus bounded loops. Exploration maximizes search freedom; bounded engineering closes the task around explicit boundaries, evidence, budgets, stop rules, and accountable merge decisions.*

Strip away the branding and a loop decomposes into six recurring primitives, one of which is externalized state (the persistence mechanism that allows progress to survive context resets). The primitives are not individually novel. Their significance lies in their composition around a non-deterministic decision engine. Figure 1.5 maps the six recurring primitives around the loop core and makes their interdependence visible before each component is examined in detail.

*[FIGURE: image not included in the pasted text]*

*Figure 1.5: Six capability categories commonly used in loop designs: automation, filesystem isolation, skills, connectors, sub-agents, and externalized state. As of July 2026, Codex and Claude Code expose native or ecosystem-supported equivalents for these categories, but the lifecycle and trust semantics are not identical.*

### 1.3.2 Primitive mapping across harnesses

The dominant commercial harnesses differ in naming but increasingly converge in capability.

| Primitive | Role in the loop | OpenAI Codex | Anthropic Claude Code |
| --- | --- | --- | --- |
| Automations | Discovery and triage on a schedule | Automations, goals, project environments, triage flows | Scheduled tasks, cron, hooks, GitHub Actions, loop/goal primitives |
| Worktrees | Isolate parallel work | Built-in worktree per thread | Git worktree support and worktree isolation |
| Skills | Codify project knowledge | Agent Skills (SKILL.md) | Agent Skills (SKILL.md) |
| Connectors | Reach real tools | Connectors, MCP, plugins | MCP servers and plugins |
| Sub-agents | Ideate and verify | Configured agents and role-specific workers | Task sub-agents and agent teams |
| State/memory | Track what is done | Markdown, repository state, external trackers | AGENTS.md, progress files, repository state, external trackers |

*Table 1.1: Architectural convergence between the two dominant AI coding harnesses, as of mid-2026. The naming differs; the underlying capability categories are similar, though some entries combine native features with external tooling (e.g., GitHub Actions, cron, third-party plugins).*

### 1.3.3 Automation, triggering, and filesystem isolation

Automation transforms the agent from a reactive assistant into a proactive worker. A nightly task can inspect recent CI failures, rank open vulnerabilities, or prepare candidate pull requests before the engineering team begins work. Event-driven triggers can react to a new issue, alert, failed deployment, or support ticket.

Persistent autonomy also creates concurrency risk. If several agents modify the same working tree, non-deterministic edits collide at machine speed. Git worktrees and equivalent sandboxes isolate each thread in a separate directory while preserving shared repository history. Changes remain confined until deterministic checks pass and an authorized actor merges them.

### 1.3.4 Skills and the eradication of intent debt

Agents begin each fresh execution with little situational awareness. Where project intent is not explicit, they infer conventions from pretraining and local code patterns. Repeated small guesses accumulate into architectural drift. This accumulated ambiguity can be called intent debt.

Skills, repository instructions, and modular Markdown playbooks externalize conventions, build procedures, security rules, architectural decisions, and lessons from postmortems [4]. Rather than injecting an enormous monolithic system prompt into every turn, the harness loads only the skills relevant to the current task. This reduces repetition, improves consistency, and makes organizational knowledge auditable and versionable.

### 1.3.5 Connectors, sub-agents, and durable memory

MCP servers, plugins, and connectors give loops access to enterprise systems such as issue trackers, observability tools, chat platforms, databases, and deployment services. This reach is what turns a coding assistant into an operational agent, but it also expands the security boundary. Tool permissions must therefore be explicit, least-privileged, and revocable.

Sub-agents provide specialization and separation of duties. One agent may research, another implement, a third verify security properties, and a fourth summarize evidence. Durable memory remains outside all of them: Git commits, task-state files, test logs, and external boards survive process termination and allow fresh agents to resume without trusting a compressed narrative of prior reasoning.

Durable memory is not merely an archive of previous turns. Its engineering value appears when verification failures are converted into reusable rules and executable checks. Because that mechanism depends on the quality gate introduced later, the full compound-learning cycle is developed in Section 1.6.3.

### 1.3.6 The Loop Engineering Contract

The preceding primitives can be reduced to one reusable contract. A production loop is not defined by the number of agents or by the sophistication of its orchestration. It is defined by whether the surrounding system provides all eight controls:

**Durable intent:** the desired outcome and invariants live outside the model session.

**External state:** progress, accepted evidence, failures, and pending work survive process termination.

**Bounded work:** each attempt has an explicit scope and a reversible write domain.

**Protected evidence:** acceptance depends on checks the candidate-producing agent cannot silently weaken.

**Explicit authority:** allowed files, tools, data, and external side effects are stated and enforced.

**Resource budgets:** attempts, resumptions, tokens, time, and monetary exposure are limited.

**Recoverable checkpoints:** interruption and failure preserve a known state and useful evidence.

**Terminal escalation:** the loop can stop without success and transfer a structured exception to a human owner.

Later chapters apply this contract to organizational design, economics, the Ralph pattern, a full local stack, and technique selection. The vocabulary may change across products; the control obligations do not.

## 1.4 Context Engineering: Architecting the Flow of Information

A loop is only as reliable as the context provided to each iteration. Context does not mean only the user’s immediate request. It includes system instructions, tool schemas, memory files, conversation history, code fragments, retrieved documentation, test output, runtime data, and prior decisions. Context engineering manages this information as a finite and contended resource.

### 1.4.1 The four pillars of agentic context

A production loop must orchestrate four distinct categories of context.

| Context Category | Architectural Function and Composition |
| --- | --- |
| Instructions and constraints | Define the role, behavioral boundaries, ethical requirements, output format, architectural rules, and task-specific acceptance criteria. |
| Tool infrastructure | Describes available functions, parameter schemas, examples, authorization limits, and dependencies between tools. |
| State memory and logs | Captures the temporal state of the current run: recent actions, tool results, decisions, errors, and local progress. |
| Foundational knowledge | Supplies factual material retrieved from code, documentation, knowledge bases, APIs, and approved historical preferences. |

*Table 1.2: The four pillars of agentic context.*

These categories have different lifetimes and trust levels. Instructions should be stable and authoritative. Tool results may be current but noisy. Memory may be useful but stale. Retrieved knowledge may be relevant but incomplete. The harness must therefore decide not only what to include but also how to label provenance, freshness, authority, and uncertainty.

### 1.4.2 Context rot and the Dumb Zone

As context accumulates, model performance can degrade before the nominal token limit is reached. Long transcripts contain obsolete plans, repeated corrections, verbose tool output, and accidental distractors. The model becomes increasingly likely to repeat errors, accept the user’s latest framing uncritically, or lose track of constraints established earlier. Practitioners often describe the degraded region as the Dumb Zone.

The exact threshold varies with model, task, and harness. The engineering implication is more important than the percentage: context utilization must be observed and reset by policy, not allowed to grow indefinitely. A robust loop terminates individual runs early, persists only high-signal state, and starts the next iteration cleanly.

### 1.4.3 The compaction trap versus intentional compaction

Early agent systems commonly relied on automatic summarization near the context limit. The same model operating inside an already degraded context was asked to compress the entire history before the transcript was cleared. This creates a compaction trap: a low-quality state representation is produced at precisely the moment when the model is least able to distinguish critical detail from noise. Missing edge cases and incorrect causal summaries then compound across subsequent iterations.

Intentional compaction is different. It extracts a small, structured handover containing only the error signature, confirmed root cause, affected files, architectural decisions, verification status, unresolved questions, and immediate next actions. The degraded session is then terminated. A fresh agent receives the compact artifact, not the full conversation.

One disciplined implementation is a Research–Planning–Implementation workflow. Research produces a factual, compressed description of the codebase and problem. Planning converts that description into a staged implementation document with file-level changes and explicit tests. Implementation proceeds in short loops, often one bounded change per iteration. This architecture is essential for repositories too large to fit into any context window. The agent must navigate through compressed maps, targeted retrieval, and sub-agent research rather than pretending to “know” the entire codebase at once.

## 1.5 Scheduling and /goal: Managed Loop Primitives

As the Ralph pattern and context-engineering practices matured, vendors abstracted shell scripts, state cleanup, and retry logic behind native commands [12, 13]. Two concepts should be kept distinct: a scheduler decides when to run; a goal decides what state must become true before the run is complete.

*[FIGURE: image not included in the pasted text]*

*Figure 1.6: Prompt versus Loop. A one-shot prompt executes once and returns control to the human. A managed loop or automation primitive (the exact command syntax varies by product and version) attaches the task to a schedule or event trigger, allowing the agent to wake, run, inspect state, and sleep until the next activation or a stopping condition is reached.*

### 1.5.1 Managed scheduling and automations

A native loop or automation primitive replaces an unstable infinite shell process with a managed lifecycle. It can execute a prompt on a defined cadence or in response to events, connect to approved tools, handle transient failures, and expose explicit pause, resume, and shutdown controls. The scheduler alone does not know whether the task succeeded. It only knows when another invocation is due. Figure 1.6 contrasts this scheduled lifecycle with a one-shot prompt that ends as soon as its first result is returned.

### 1.5.2 The completion primitive: /goal

The /goal primitive changes an imperative interaction — “do this next thing” — into a declarative objective — “continue until this outcome is evidenced.” The goal is attached to the thread or workspace. After each generation, the harness inspects available evidence, decides whether the objective has been satisfied, and either completes, retries, waits, or escalates within a defined budget. Figure 1.7 shows the structural difference: the active goal feeds completion evidence back into the next execution step.

A product-level goal must not be confused with an external fresh-context controller. In a session-scoped implementation, the evaluator may be a separate lightweight context while the worker session continues to accumulate history. The evaluator is fresh; the worker is not. Durable state, context-reset policy, protected verification, and authorization remain responsibilities of the surrounding harness.

*[FIGURE: image not included in the pasted text]*

*Figure 1.7: Prompt versus Goal, redrawn from OpenAI’s Codex documentation. The structural change is small: a completion condition is attached to the thread, and the harness and its evaluator, not the human, decide whether to re-enter the loop.*

Long specifications should normally live in versioned external files rather than in the goal string itself. The persistent goal remains concise while the detailed contract, acceptance tests, architecture constraints, and execution plan remain inspectable in the repository.

### 1.5.3 Completion contracts

A vague objective such as “fix this difficult bug” produces unstable completion judgments. A completion contract makes “done” an engineering object.

| Contract Field | Specification and Function |
| --- | --- |
| Outcome | The unambiguous final state that must be true, such as “checkout latency remains below 120 ms.” |
| Verification | The deterministic test, shell command, benchmark, or artifact that proves the result. |
| Constraints | Architectural properties that must not regress or be altered during implementation. |
| Boundaries | The authorized files, directories, systems, tools, and network scopes. |
| Stop_when | Conditions that force the loop to halt and request human intervention. |

*Table 1.3: Fields of a completion contract.*

Contract-oriented design changes the developer’s role. The engineer writes fewer low-level instructions and more explicit invariants, testable outcomes, boundaries, and escalation rules. This is not a disappearance of engineering work; it is a migration of effort from syntax production to specification and control.

### 1.5.4 Convergent rollout

The rapid appearance of similar goal primitives across multiple harnesses is evidence that the pattern became obvious once agent runtimes were mature enough to support persistent state, budgets, and verification. The vocabulary of Loop Engineering became widely debated only after much of the underlying capability had already been productized. The sequence of releases and the later emergence of the terminology are summarized in Figure 1.8.

*[FIGURE: image not included in the pasted text]*

*Figure 1.8: Timeline of the /goal rollout. The vocabulary of “loop engineering” appears after the underlying capability was already standardized across three independent harnesses.*

## 1.6 Verification and the Worker–Evaluator Split

LLMs are poor final judges of their own work. A model that reasoned itself into an incorrect implementation often reproduces the same assumptions when asked to review it. Alignment training also encourages confident, helpful closure. Advanced loop architectures therefore separate the worker that produces the change from the evaluator that decides whether the evidence is sufficient.

### 1.6.1 Maker/checker separation

The evaluator should receive the completion contract, the diff, and the verification evidence, but not necessarily the maker’s full reasoning transcript. It should be calibrated for skepticism and may use a different model, tool set, or reasoning-effort tier. Wherever possible, deterministic checks remain superior to model judgment; the evaluator’s role is to interpret evidence and identify missing tests, not to replace the tests. Figure 1.9 presents this separation as a feedback loop: failed evidence returns concrete notes to the maker, whereas satisfied evidence permits completion.

*[FIGURE: image not included in the pasted text]*

*Figure 1.9: The maker/checker split, the structural pattern underlying both Claude Code’s /goal (a separate fast model grades completion) and Codex’s Goals (evidence-based completion checked against tests, logs, and benchmarks).*

### 1.6.2 Loop driver versus quality gate

Goal modes, schedulers, and evaluator agents are valuable loop drivers: they decide whether another turn should be attempted and what work should happen next. They are not, by themselves, quality gates. A model can misread a transcript, accept weak evidence, or conclude that an objective has been met without independently exercising the system.

A quality gate must therefore be grounded in mechanisms the agent cannot negotiate away: compilation, type checking, tests, linters, security policies, benchmarks, and CI. As shown in Figure 1.10, the loop may propose and interpret, but only deterministic evidence opens the path to shipping. A failure should return the exact command output or violated constraint, not a polite general review comment.

*[FIGURE: image not included in the pasted text]*

*Figure 1.10: The deterministic quality gate. A loop driver decides whether execution continues; the gate decides whether the resulting work is allowed to ship.*

### 1.6.3 From deterministic failure to compound learning

A deterministic gate does more than reject defective work. It produces the precise evidence from which a loop can improve: a compiler diagnostic, a failing assertion, a security-policy violation, a benchmark regression, or a missing artifact. The correct narrative order is therefore verification first and learning second. A lesson should be captured only after the system has observed a concrete failure, not because the model merely suspects that something might be wrong.

Durable memory becomes valuable only when it compounds rather than merely accumulates. A loop without an external lesson store can rediscover the same failure on every run. A disciplined loop records the failure signature, the violated rule, and the deterministic evidence, then promotes recurring lessons into tests, linters, or policy checks. Figure 1.11 illustrates this progression: each captured failure adds a new barrier that subsequent runs do not need to relearn from scratch.

The human remains the curator of this memory. Agents may draft entries for RULES.md, AGENTS.md, or a lessons file, but permanent rules should be reviewed for scope, duplication, staleness, and unintended side effects. Whenever possible, a prose lesson should eventually be converted into executable verification.

*[FIGURE: image not included in the pasted text]*

*Figure 1.11: Compound learning through external memory. Without durable rules the same defect can return indefinitely; with curated lessons, each run can add a new deterministic check.*

The sequence in Figure 1.11 makes this relationship explicit. Without durable memory, every fresh agent can rediscover the same defect. With curated memory, each verified failure becomes a candidate rule; when the rule is stable and general enough, it should be promoted from prose into a test, linter, policy, or other executable barrier. This is how a closed loop compounds rather than simply repeats.

### 1.6.4 Adversarial review and skeptical agents

The checker is intentionally conservative. It should refuse completion unless the evidence is explicit: test output, benchmark data, static-analysis reports, or artifacts produced in the authorized workspace. When verification fails, the checker returns concrete defects and missing evidence to the maker. This imports an adversarial security mindset into routine software development.

A well-designed evaluator distinguishes at least three outcomes: passed, retryable failure, and blocked. A blocked result is essential when the task requires a forbidden tool, an architectural decision outside the contract, unavailable credentials, or a human judgment that cannot be safely delegated.

### 1.6.5 Fail-open semantics and process parking

Verifier infrastructure can itself fail. A judge model may time out or return malformed structured output. Some systems use fail-open semantics to avoid stopping an entire pipeline because the evaluator service is unavailable. This choice must be treated carefully: fail open may preserve throughput but weaken safety. For high-impact actions, fail closed or escalate is generally the more defensible policy.

Long deterministic processes create another lifecycle problem. If an integration suite runs for fifteen minutes, repeatedly polling it with model turns wastes tokens and consumes interaction budgets. Process parking suspends agent execution while the external process runs, preserving the goal and state. The loop resumes only when the process terminates or a timeout occurs.

## 1.7 Closed-Loop Design and the Ralph Engine: Complementary Views

With the operating cycle, bounded-loop distinction, deterministic gate, and compound memory now established, the two principal perspectives can be combined. The strategic Loop Engineering and the Ralph Loop can be seen as two views of the same machine rather than as competing methodologies. The strategic view asks whether a workflow should be looped at all, how its search space is bounded, which agents are separated, and where the human merge gate remains. The Ralph view supplies a deliberately minimal execution engine: fresh context, one item per pass, filesystem-backed state, and cheap retries.

| Dimension | Closed-loop design | Ralph-style execution |
| --- | --- | --- |
| Primary concern | Decide when and how autonomy is justified | Provide a concrete loop that can run now |
| Core invariant | Bounded scope, evidence, budget, human gate | Fresh context and one item per iteration |
| Failure stance | Prevent drift through staged verification | Expect failure, make it cheap, retry |
| Memory | Vision, rules, contracts, operational state | AGENTS.md, task files, Git history |
| Scaling | Specialized agents or fleets when necessary | Parallel isolated loops when throughput matters |
| Stop mechanism | Contract satisfied or escalation threshold reached | Completion promise plus iteration/time limits |
| Best fit | Curated, governed production workflows | High-throughput, mechanically checkable work |

*Table 1.4: Two complementary views of the same agentic control system: strategic closed-loop design and the minimalist Ralph execution engine.*

*[FIGURE: image not included in the pasted text]*

*Figure 1.12: The unified model. Strategic Loop Engineering defines the outer contract and human boundary; the Ralph engine supplies fresh-context, one-item execution inside it.*

The synthesis is shown in Figure 1.12. The outer system owns durable intent, permissions, independent review, deterministic verification, and the final human decision. Inside that boundary, a fresh maker instance implements one bounded item. If the gate fails, concrete evidence and a candidate lesson return to durable state; if it passes, the loop produces a reviewable pull request rather than silently modifying the main branch.

## 1.8 The Four Levels of Autonomy Handover

Loop adoption is not binary. It can be described as a progressive handover of control from human to system.

**Verification handover.** The human still assigns individual tasks, but the definition of correctness is encoded in tests, linters, benchmarks, or checklists rather than determined by visual inspection alone.

**Stop-condition handover.** The human defines an outcome, budget, and escalation rule, while the loop chooses how many attempts to make and when the evidence is sufficient.

**Trigger handover.** The loop is started by a schedule or system event rather than by the physical presence of the operator. It can investigate alerts, tickets, or regressions and notify a human only when action or approval is required.

**Full-prompt handover.** The system monitors enterprise tools, identifies candidate work, formulates a task, executes it, invokes independent review, and proposes integration. Human responsibility narrows to strategic policy, high-impact approval, exception handling, and final accountability.

**Each level requires stronger governance.** The transition from verification handover to full-prompt handover is not merely a productivity upgrade; it is a redistribution of decision rights, operational risk, and organizational responsibility.

## 1.9 Empirical Landscape: What Practitioners Actually Report

With the conceptual model, operating primitives, verification pattern, and autonomy levels now defined, the analysis can be compared with actual practice. Orosz’s informal survey of roughly 210 developers provides a corrective to the lab-driven framing of Loop Engineering [1]. Most concrete use cases fall into two long-standing automation categories: event-driven triggers and time-driven cron jobs, now with an LLM call inserted at one or more decision points.

| Category | Representative examples reported by practitioners |
| --- | --- |
| Bug/issue triage | Open a PR automatically when a new Sentry issue appears; ping Slack if the PR sits unreviewed. |
| Test hygiene | Pull the next flaky test, reproduce locally, open a fix PR; babysit nightly end-to-end runs and escalate only real regressions. |
| Incident response | Investigate a new alert before a human is paged; triage customer tickets and locate likely root causes. |
| Plan/spec review | Re-run design review until successive passes produce no new major issues. |
| Migrations | Convert a codebase incrementally through scheduled, bounded tasks rather than one monolithic epic. |
| Telemetry/infra | Execute a query, verify correctness, and iterate on the plan until the output contract is accepted. |
| Product operations | Perform CRM triage, SLA monitoring, decision-log summaries, or periodic survey synthesis. |

*Table 1.5: Categorized practitioner-reported “loops.” Nearly all map cleanly onto pre-LLM automation patterns with an agent call substituted for a scripted decision.*

The skeptical interpretation is substantially correct: many reported loops are webhooks, cron jobs, workflow engines, or queue consumers with a probabilistic function inserted in the middle. Yet that insertion is not trivial. A deterministic script fails in a bounded and usually legible way; an LLM can continue operating while misunderstanding the task, changing its strategy, or producing plausible but false explanations. The novelty lies less in the scheduler than in the governance required around a non-deterministic decision function.

## 1.10 The Non-Determinism Problem

The preceding sections established what Loop Engineering is, how it is implemented, and where it is already being used. The discussion now turns from presentation to critique. The first challenge is intrinsic to the paradigm itself: deterministic control flow is being used to govern a probabilistic decision process whose errors can drift and compound across iterations.

### 1.10.1 Deterministic control, non-deterministic inference

Formally, a loop can be represented as

[UNREADABLE: equation] (1.1)

where [UNREADABLE: symbol] is the persistent goal or prompt, [UNREADABLE: symbol] is externalized state, [UNREADABLE: symbol] is a verification function, [UNREADABLE: symbol] is a resource budget, and [UNREADABLE: symbol] is an escalation policy. The control structure around [UNREADABLE: symbol] can be deterministic and auditable. The function invoked inside each iteration is not: the model chooses actions probabilistically from the current context.

This is what makes loops both powerful and dangerous. They can recover from an unsuccessful attempt because the next iteration may choose a different strategy. They can also drift because failures are not merely retried; they are reinterpreted by another probabilistic execution.

### 1.10.2 Context depth, duration, and reliability

The mechanism that makes iteration count a first-class design variable is context rot. As a single run grows, more tokens are consumed by history, tool output, discarded plans, and corrections. Reliability does not necessarily increase with more transcript. Figure 1.13 frames the three-way tension among context depth, run duration, and reliability.

*[FIGURE: image not included in the pasted text]*

*Figure 1.13: The qualitative triangle of trade-offs sketched in the source newsletter.*

The reliability curve in Figure 1.14 isolates the same problem along a single dimension: once context utilization crosses the degradation threshold, additional history can reduce rather than improve the quality of the agent’s decisions.

*[FIGURE: image not included in the pasted text]*

*Figure 1.14: A stylized reliability curve against context utilization. The onset and shape of degradation are model-, task-, and harness-dependent. The informal “Dumb Zone” label describes the region in which accumulated context has become an operational liability. A loop should measure degradation signals and reset context by policy rather than rely on a universal percentage.*

### 1.10.3 Compounding drift across iterations

If a single unattended iteration has probability [UNREADABLE: symbol]  of introducing an undetected error, then [UNREADABLE: symbol]  unchecked iterations succeed cleanly only with probability

[UNREADABLE: equation] (1.2)

This model assumes independent, identically distributed per-iteration error probability. In practice, iterations are often correlated: the same specification weakness, model blind spot, or missing tool can produce systematic rather than independent failures. The independent calculation is therefore illustrative only. Shared specifications, repeated model blind spots, and common verifier weaknesses create dependent failures whose tail risk cannot be inferred from this expression alone.

> **Key Point**
>
> Even a small error probability compounds rapidly. Mechanically executable verification after each bounded change, independent evaluation, and short context lifetimes are therefore not optional embellishments. They are the mechanisms that prevent multiplicative risk from becoming an uncontrolled trajectory.

## 1.11 Critical Assessment

The technical failure modes above lead to a broader question: whether Loop Engineering is a durable discipline, a temporary tooling layer, or a rebranding of familiar automation patterns. This section evaluates the paradigm at the level of trust, incentives, specification effort, and the maturity cycle of the surrounding discourse.

### 1.11.1 Disillusionment: trust, drift, and the success-criteria problem

The most consistent complaint from practitioners who tried loop-style workflows and reverted is a trust deficit. Agents drift off course, and a human in the loop often outperforms an unattended agent on visual, subjective, architectural, or rapidly changing work. The deeper objection concerns success criteria: complicated work rarely has a complete definition of success that can be specified in advance. The labor of writing that specification is often underreported in loop-engineering success stories.

The /goal primitive shifts effort from prompting to specifying, but does not remove the specification problem. It relocates the work into acceptance criteria, invariants, boundaries, budgets, and escalation rules. That relocation is valuable because it makes intent more explicit and testable, but it is still engineering labor.

### 1.11.2 Tokenmaxxing and incentive misalignment

Loops can consume orders of magnitude more tokens than a single prompt [1]. They repeatedly inspect code, invoke tools, spawn sub-agents, re-read state, and generate evaluator output. This is more attractive inside organizations where token cost is subsidized or treated as an internal research expense than it is for teams paying marginal API prices.

The incentive critique should not be overstated. It is not necessary to assume that vendors promote loops solely to maximize token revenue. A simpler explanation is that engineers inside model laboratories explore resource-intensive workflows because their local economic constraints differ from those of customers. The resulting practices can appear efficient in the laboratory and uneconomic in production unless explicit budgets and ROI measurements are imposed.

### 1.11.3 Was Loop Engineering a temporary hack?

The strongest argument against Loop Engineering’s durability as a distinct discipline is the obviation thesis: validated workarounds are absorbed into products. The architecture of a hand-rolled Ralph loop — state tracking, stop conditions, sub-agent spawning, budgets, and retries — was quickly packaged behind native commands. Once that happens, the residual skill resembles systems integration more than a new branch of software engineering.

The counterargument is that abstraction does not eliminate design. Cloud platforms did not eliminate distributed-systems engineering, and native CI/CD products did not eliminate release engineering. A command can hide mechanics without deciding the correct goal, evidence, boundaries, ownership, or escalation policy. The enduring part of loop engineering, if the term survives, will therefore be architectural and organizational rather than syntactic.

### 1.11.4 Hype-cycle placement

The hype-cycle lens is useful here not as a forecast of adoption, but as a way to separate public visibility from durable engineering value. Loop engineering began with a low-visibility technical trigger: the Ralph Wiggum experiments [5, 8] demonstrated that a simple deterministic controller, externalized state, and repeated fresh contexts could make a non-deterministic coding agent persist beyond a single interaction. Visibility rose sharply only later, when prominent practitioners framed the method as a successor to prompt engineering [14, 15]. Significantly, this rhetorical peak occurred after several of the underlying mechanics had already begun to appear as native harness features.

Figure 1.15 therefore depicts a highly compressed hype cycle. Practitioner concerns about trust, drift, vague success criteria, and uncontrolled token consumption push the concept toward a trough of disillusionment. Native abstractions such as /goal, scheduled automations, isolated worktrees, and built-in verification do not make the underlying pattern disappear; instead, they move it toward a slope of enlightenment by turning bespoke loop mechanics into ordinary platform capabilities. The eventual plateau is unlikely to consist of engineers manually writing infinite shell loops. It is more plausibly a mature practice of designing bounded, observable, evidence-driven agent workflows in which context, verification, budgets, ownership, and human escalation are treated as first-class system properties.

*[FIGURE: image not included in the pasted text]*

*Figure 1.15: Provisional placement of Loop Engineering on a Gartner-style hype curve. The technique itself (Ralph loop) predates the term by roughly a year; the term’s own peak of visibility appears to have been immediately followed by both practitioner disillusionment and native-feature absorption, compressing the usual multi-year cycle into a matter of weeks.*

### 1.11.5 The discourse pollution problem

Public discussion of fast-moving AI trends can become self-referential. Fluent but specifics-free posts repeat the language of a paradigm shift without exposing a concrete workflow, measured result, or failure case. Some may be produced or amplified by automation. Discourse volume should therefore not be mistaken for engineering significance. Evidence of a durable practice should come from reproducible workflows, explicit cost, measurable quality, and maintained systems rather than from the frequency of the phrase.

## 1.12 Systemic Risks and Structural Degeneration

The preceding critique concerns whether the pattern is reliable and economically justified at the task level. Persistent loops also create slower, organization-wide risks that may remain hidden while individual runs appear successful. These include operational decay, uncontrolled recurring cost, security friction, weakened auditability, and erosion of human understanding.

The most serious risks of persistent loops are not ordinary syntax errors. They arise in system dynamics, economics, security controls, organizational ownership, and long-term human capability.

### 1.12.1 The decay problem: rotting loops and runaway subscriptions

Loops are often deployed to solve an acute problem: support-ticket triage, overnight test monitoring, vulnerability classification, or operational reporting. Once the immediate crisis passes, the loop can remain active in the background. Its data sources, schemas, owners, and assumptions change, but its schedule continues.

Unlike a traditional script that may crash loudly, an LLM-backed loop can degrade plausibly. It may continue producing well-formed but meaningless reports, repeatedly tag the wrong engineers, or confidently reinterpret missing data as healthy system behavior. The result is a decay problem: the loop remains operational while its usefulness and correctness decline.

> **An outage with a subscription**
>
> Because every inference, tool choice, and evaluation consumes compute, a decayed loop can become an “outage with a subscription.” Preventing this requires named ownership, expiration dates, cost and quality dashboards, periodic recertification, and explicit retirement. Persistent loops should be managed more like digital employees or production services than like disposable scripts.

### 1.12.2 Token economics and the limits of brute-force persistence

The economics of iteration determine whether a loop is rational. A medium-complexity issue may trigger many turns, multiple sub-agents, repeated repository scans, and several verification cycles. An infinite or poorly bounded loop resembles the infinite-monkey strategy: persistence may eventually find a solution, but it may also exhaust the budget before producing one.

Cost controls must therefore exist at several levels: per turn, per iteration, per goal, per repository, and per organization. The correct comparison is not only agent cost versus human labor cost. It must include review time, infrastructure, failed attempts, duplicated work, security monitoring, and the cost of maintaining the loop itself.

### 1.12.3 Security false positives and restricted autonomy

Autonomous exploration can collide with defensive classifiers and enterprise security controls. A coding agent researching hosting infrastructure may inspect documentation that contains terms such as DNS, SSH, or robots.txt. Even passive investigation can resemble exploit preparation to heuristic security systems. False positives interrupt work, while overly permissive exceptions increase real risk.

The solution is not unlimited agent freedom. Loops need declared intent, scoped credentials, approved domains, tool allowlists, auditable commands, and differentiated policies for research, testing, staging, and production. Security boundaries must be designed into the harness rather than handled as an afterthought when an autonomous action is blocked.

### 1.12.4 Comprehension debt, intent debt, and the Reps Problem

High-throughput loops create two debts that scale with success. Intent debt appears when agents repeatedly infer missing architectural intent. Comprehension debt appears when the repository changes faster than responsible humans can understand it.

Software expertise is not acquired only by reading polished code. Architectural judgment is formed through repeated encounters with small failures: tracing logs, isolating causes, resolving dependencies, weighing trade-offs, and living with the consequences of earlier decisions. These repetitions are the practical training through which engineers develop “taste.”

> **The Reps Problem**
>
> A loop can remove precisely this formative friction. It traverses the codebase, makes many small design decisions, resolves dependency conflicts, and presents a polished pull request. The human sees the result after the difficult reasoning has already occurred. Review can confirm that the diff looks reasonable without recreating the chain of understanding that would allow the engineer to maintain or redesign the system later. This is the Reps Problem: productivity rises while opportunities for deliberate practice decline.

The risk is greatest for junior engineers. Senior staff can use automation to accelerate work they already understand; novices may use it to avoid acquiring the underlying mental models. An organization can therefore consume the accumulated architectural judgment of its experienced engineers to design agent harnesses while weakening the pipeline through which the next generation would acquire equivalent judgment.

### 1.12.5 Cognitive surrender

The same loop can produce opposite outcomes depending on how it is used. It can amplify an engineer who understands the work and has encoded strong evidence, or it can become a way to avoid understanding the work. The loop cannot distinguish these cases. Only organizational practice can: mandatory design explanations, targeted manual exercises, review ownership, rotation through debugging and operations, and explicit learning objectives for less experienced engineers.

### 1.12.6 Security, auditability, and governance

Unattended loops raise governance questions orthogonal to productivity: which actions require human approval; how reasoning and tool traces are retained; who owns a generated change; how secrets are protected; how destructive commands are blocked; and how incidents are investigated. Native goal implementations provide lifecycle and budget controls, but they do not define an organization’s decision rights.

A governed loop should have at least:

- a named owner and business purpose;
- an explicit task boundary and tool permission set;
- deterministic evidence requirements;
- token, time, and retry budgets;
- a durable state location and audit trail;
- escalation conditions and a human approval path;
- review dates, service-level expectations, and a retirement process.

A practical operating envelope should be evaluated with production metrics rather than demo impressions. Useful measures include iterations to green, token cost per merged pull request, percentage of defects caught by deterministic checks, human intervention rate, reset frequency, blocked-action frequency, and the age or staleness of the durable rules file. These metrics reveal whether the loop is becoming more reliable or merely consuming more resources.

> **Key Point**
>
> The strongest permission model is still simple: isolated execution, no direct writes to main, explicit approval for destructive operations, durable logs, and a human-owned merge. The loop may work while the team sleeps; accountability must not.

## 1.13 The Joint System: Context, Harness, Evidence, and Policy

No single layer is “more important” in the abstract. Context engineering determines what the model can see; harness engineering determines how one run is constrained; loop engineering determines when another attempt occurs; verification and authorization determine whether the resulting state may be accepted. Weakness in any one of these layers can dominate the whole system.

For most application teams, native product features will absorb part of the scheduling and re-entry mechanics. The durable engineering work remains explicit:

- choose tasks whose outcomes can be observed;
- bound one attempt tightly enough that failure is cheap and reversible;
- store intent and execution state outside the context window;
- define protected, mechanically executable evidence;
- separate acceptance from authorization;
- limit attempts, time, compute, and external effects;
- make blocked and escalated states first-class outcomes;
- assign an owner, review cadence, and retirement path;
- protect human understanding through explanation, review, and deliberate practice.

A native command can automate another turn. It cannot create architectural intent, organizational accountability, or a trustworthy definition of success. Those remain design responsibilities.

## 1.14 What This Chapter Established

Loop engineering is a useful name for the systems discipline that surrounds a probabilistic worker with durable state, evidence, budgets, permissions, and escalation. Its component ideas predate the term: schedulers, state machines, transaction boundaries, independent checks, and retry policies are established engineering mechanisms. What changes is the worker. An LLM can interpret ambiguous intent and select actions, but it can also drift, misread context, game a weak specification, or claim success without proof.

The practical dividing line is therefore not whether a workflow contains a loop. It is whether the workflow satisfies the Loop Engineering Contract introduced in this chapter.

> **Should This Task Be Looped?**
>
> 1. Does the work recur or contain enough bounded items to justify automation design?
> 2. Can the desired state be checked independently through tests, measurements, or protected review?
> 3. Is a failed attempt cheap to isolate, discard, resume, or compensate?
> 4. Can the authorized write and side-effect boundaries be stated precisely?
> 5. Are retry, time, compute, and escalation budgets explicit?
> 6. Does a named human owner retain authority over irreversible or high-risk transitions?
>
> Several negative answers do not call for a more sophisticated loop. They usually call for direct human work, better instrumentation, or a tightly supervised workflow.

Chapter 2 now asks what happens when these contracts become units of production and the organization must govern portfolios of loops rather than individual model turns.
