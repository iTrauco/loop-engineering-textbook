# 4 The Ralph Loop: Persistent Progress Through Fresh Context

## Contents

- [4.1 Why the Ralph Loop Matters](#41-why-the-ralph-loop-matters)
- [4.2 The Core Architecture](#42-the-core-architecture)
  - [4.2.1 The Prompt or Specification](#421-the-prompt-or-specification)
  - [4.2.2 The Plan File](#422-the-plan-file)
  - [4.2.3 The Behavior Contract](#423-the-behavior-contract)
  - [4.2.4 The Lessons File](#424-the-lessons-file)
- [4.3 The One-Item-Per-Iteration Rule](#43-the-one-item-per-iteration-rule)
- [4.4 The Iteration Cycle](#44-the-iteration-cycle)
- [4.5 Implementation Pattern I: The External Bash Loop](#45-implementation-pattern-i-the-external-bash-loop)
  - [4.5.1 A Suitable CLI Prompt](#451-a-suitable-cli-prompt)
  - [4.5.2 Why External Processes Are Reliable](#452-why-external-processes-are-reliable)
- [4.6 Implementation Pattern II: The Stop-Hook Loop](#46-implementation-pattern-ii-the-stop-hook-loop)
- [4.7 Implementation Pattern III: The Editor-Native Manual Loop](#47-implementation-pattern-iii-the-editor-native-manual-loop)
  - [4.7.1 The Two Independent Problems](#471-the-two-independent-problems)
  - [4.7.2 The Session Start Contract](#472-the-session-start-contract)
  - [4.7.3 The Reusable Session Prompt](#473-the-reusable-session-prompt)
  - [4.7.4 A Session Launcher](#474-a-session-launcher)
- [4.8 The Combined Ralph System](#48-the-combined-ralph-system)
  - [4.8.1 Behavioral Rules](#481-behavioral-rules)
  - [4.8.2 The Compound Learning Loop](#482-the-compound-learning-loop)
- [4.9 Building a Ralph Workspace](#49-building-a-ralph-workspace)
- [4.10 Safety, Budgets, and Human Escalation](#410-safety-budgets-and-human-escalation)
- [4.11 What Ralph Does Well](#411-what-ralph-does-well)
- [4.12 What Ralph Does Not Solve](#412-what-ralph-does-not-solve)
- [4.13 Maintainability in a Loop-Driven Codebase](#413-maintainability-in-a-loop-driven-codebase)
- [4.14 Tuning the Loop](#414-tuning-the-loop)
- [4.15 Troubleshooting](#415-troubleshooting)
  - [4.15.1 Reset, Learn, Restart](#4151-reset-learn-restart)
- [4.16 Choosing the Right Ralph Variant](#416-choosing-the-right-ralph-variant)
- [4.17 Where the Minimal Loop Begins to Strain](#417-where-the-minimal-loop-begins-to-strain)
- [4.18 What This Chapter Established](#418-what-this-chapter-established)

> That’s the beauty of Ralph—the technique is deterministically bad in an undeterministic world.
>
> — Geoffrey Huntley, Ralph Wiggum as a “software engineer” [5]

A non-deterministic coding agent does not become reliable merely because it can run for a long time. Reliability emerges when persistence is combined with bounded work, explicit state, mechanical verification, and deliberate context renewal. The Ralph Loop is the simplest pattern that brings these ideas together.

The name comes from Ralph Wiggum of The Simpsons: confused, error-prone, strangely optimistic, and almost impossible to discourage. The metaphor is useful because the technique does not assume that a coding agent will make the right decision on every attempt. It assumes that the agent will sometimes misunderstand the repository, choose a poor implementation, fail a test, or stop too early. The engineering response is not to demand perfect reasoning. It is to place the agent inside a loop that preserves useful state, rejects invalid outcomes, and gives the next attempt a clean context.

At its most compact, the pattern looks almost trivial:

```bash
while :; do cat PROMPT.md | claude; done
```

This canonical form and its operating rationale are documented in Huntley’s original write-up and subsequent community analyses of the technique [55, 56, 57].

The line is memorable, but it is not yet an engineering system. A useful Ralph Loop also needs a bounded task, a persistent plan, a quality gate, a completion condition, an iteration budget, and a safe execution environment. When these elements are present, the loop becomes a general orchestration primitive for non-deterministic software engineering.

This chapter develops the pattern in four variants:

- the original external Bash loop, which creates a fresh process for every iteration;
- a stop-hook loop, which intercepts the agent’s exit and redirects within one session;
- an editor-native manual loop, which recreates the same fresh-context property with one chat session per task;
- a combined system that adds a persistent behavior contract and a structured lessons file, allowing the loop to improve across iterations without accumulating conversation history.

The implementations differ, but the underlying architecture is the same: one bounded item, one fresh context, one verified commit, then restart.

## 4.1 Why the Ralph Loop Matters

Interactive AI coding often begins as a conversation. The developer asks for a feature, the agent edits files, the developer corrects the output, and the conversation continues. This works well for short tasks, but it degrades as the interaction grows [58].

The context window gradually fills with source files, command output, failed attempts, stale plans, and contradictory instructions. The agent begins reasoning not only about the current repository state but also about its own earlier interpretations of that state. The longer the session, the more likely it becomes that old assumptions compete with current evidence.

The Ralph Loop changes the unit of work. Instead of treating one long conversation as the project, it treats each iteration as a disposable execution context. Durable information is written to files. The conversation or process is allowed to die.

This yields four important properties.

**Persistence without conversational memory.**

The loop remembers through files rather than chat history. The current plan, completed tasks, project conventions, discovered commands, and failure lessons survive because they are written to disk.

**Bounded non-determinism.**

The agent is free to choose implementation details inside a narrow task boundary. It is not free to redefine the project, work indefinitely, or silently skip validation.

**Mechanical backpressure.**

Tests, type checkers, linters, static analyzers, security scanners, and build commands reject invalid work. The agent may produce a non-deterministic candidate, but the acceptance mechanism should be as deterministic as possible.

**Renewed attention.**

Each iteration starts with a fresh context. The agent re-reads the repository and the persistent files instead of inheriting an increasingly noisy transcript. The loop therefore trades a small amount of repeated orientation for stable reasoning quality.

> **Key Point**
>
> The Ralph Loop does not make the model deterministic. It makes progress governable. The model may still vary from one attempt to the next, but the loop constrains what may be attempted, what evidence is required, what state survives, and when execution must stop.

## 4.2 The Core Architecture

A production-oriented Ralph Loop contains five layers:

**Intent:** the specification or prompt that explains what the project is trying to achieve.

**Task state:** a plan file containing incomplete and completed items.

**Behavior rules:** project instructions that define how the agent must plan, search, implement, validate, and commit.

**Execution context:** a fresh CLI process or editor chat session.

**Verification and termination:** quality gates, completion signals, retry limits, timeouts, and human escalation.

*[FIGURE: image not included in the pasted text]*

*Figure 4.1: The Ralph Loop architecture. Durable state lives in files and Git. The execution context is disposable. Each iteration reads the persistent layer, changes the repository, runs deterministic checks, records progress, and then terminates.*

### 4.2.1 The Prompt or Specification

The prompt must be self-contained enough for a fresh agent to orient itself. It should identify the repository structure, the plan file, the required checks, the commit policy, and the completion rule. It should not attempt to preload the entire project into prose. Instead, it should tell the agent where authoritative information lives.

A useful prompt distinguishes between:

**product intent:** what must be true for the user;

**engineering constraints:** architecture, language, security, style, and dependency rules;

**execution protocol:** how the agent selects, implements, validates, commits, and stops.

Prompts should evolve through observation. There is rarely a perfect first version. If the agent repeatedly searches incorrectly, add a search rule. If it writes placeholders, explicitly ban placeholders. If it runs the wrong test command, record the exact command in the project instructions.

### 4.2.2 The Plan File

The plan is the loop’s work queue and progress ledger. A simple Markdown format is often sufficient:

```markdown
- [ ] Add authentication middleware
  - Verify JWT on every /api/* request
  - Return 401 JSON response on failure
  - Cover valid, expired, missing, and malformed tokens
  - Quality gate: npm test && npm run typecheck
```

Structured formats such as JSON may be useful when an external orchestrator must inspect status programmatically. The essential requirement is not the format but the semantics: a fresh agent must be able to identify the next incomplete item and determine what evidence proves it is complete.

The plan should also be treated as disposable. If it becomes corrupted, contradictory, or detached from the codebase, regenerating it is often safer than asking the agent to repair a bad decomposition while simultaneously implementing from it.

### 4.2.3 The Behavior Contract

The behavior contract defines how the agent works regardless of which item is selected. Depending on the tool, it may live in AGENTS.md, CLAUDE.md, AGENT.md, or a tool-specific instruction file. Because tool conventions change, the practical rule is simple: verify which file the selected agent actually loads.

A strong contract includes:

- plan before coding for non-trivial work;
- search before assuming code is missing;
- one item per iteration;
- minimal, complete implementations rather than placeholders;
- exact quality-gate commands;
- no commit while any required check fails;
- update persistent state before stopping;
- stop after the current item instead of continuing opportunistically.

### 4.2.4 The Lessons File

The plan records progress; the lessons file records learning. This distinction is important. A task may be complete, but the loop may also have discovered that the repository uses pnpm, that integration tests require a local service, or that a generated directory must never be edited manually.

Each lesson should be specific:

```markdown
## Lesson 7 -- Use pnpm, never npm
**What happened**: npm install rewrote the lockfile.
**Root cause**: The package manager was inferred rather than read.
**Rule**: Use pnpm for every dependency and script command in this repo.
**Date**: 2026-07-16
```

“Be careful” is not a useful lesson. A useful lesson must be precise enough to change the behavior of a future agent that reads it without any conversational context.

Because the lessons file is read at the start of every fresh context and directly influences agent behavior, it is also a potential injection vector. Treat lessons as a curated human-owned artifact: review new entries for scope creep, contradictory rules, stale assumptions, and—in adversarial environments—instructions that could have been planted by hostile repository content or tool output.

## 4.3 The One-Item-Per-Iteration Rule

The most important operational constraint is also the easiest to violate:

One item per loop.

This rule is central in Huntley’s primary formulation of Ralph and in later practice-oriented reconstructions [55, 56].

The reason is not ceremonial purity. It is context economics. Every additional task brings more files, more tool output, more intermediate decisions, and more opportunities for unrelated failures. A session that implements one coherent unit can spend most of its attention on the current repository state. A session that processes an entire backlog must also remember the reasoning history of all previous items.

One item should normally correspond to a focused pull request:

- one coherent behavioral change;
- explicit acceptance criteria;
- a finite set of affected components;
- a quality gate that can run inside the iteration;
- one commit that can be reviewed or reverted independently.

The rule is a tuning parameter, not a religion. Two tiny, inseparable edits may belong together. A large “item” that repeatedly exhausts the context window should be split. The governing objective is stable verification, not maximal item count.

> **Key Point**
>
> Stopping after one item is not lost productivity. It preserves the quality of the next item. The loop gains throughput from repetition, not from allowing one context to grow without bound.

## 4.4 The Iteration Cycle

Each iteration follows a disciplined sequence.

**1. Spawn fresh context.**

The controller starts a new agent process or the developer opens a new editor chat. The iteration does not resume the previous conversation. Its memory consists only of files, Git history, and the current repository state.

**2. Orient.**

The agent reads the behavior contract, lessons, specifications, and plan. The order should be stable so that context allocation is predictable:

```text
1. Read the behavior contract
2. Read tasks/lessons.md
3. Read specs/*
4. Read tasks/fix_plan.md
5. Inspect the current Git state
```

**3. Select one item.**

The agent chooses the highest-priority incomplete item, states which item it selected, and refuses to continue to a second item in the same iteration.

**4. Search before implementing.**

The agent searches the repository before concluding that functionality is absent. This prevents duplicated modules, parallel abstractions, and alternate implementations of behavior that already exists under a different name. A useful instruction is:

```text
Before making changes, search the repository and inspect related
tests. Do not infer absence from a single unsuccessful search.
Prefer extending existing code over creating a parallel implementation.
```

**5. Plan.**

For non-trivial work, the agent writes a short, checkable implementation plan. In the editor-native version, this may live in tasks/todo.md. In a CLI version, it may be emitted in the run log or written to a temporary file. Planning should remain proportionate: a three-line defect does not need an architecture essay, and a cross-cutting feature should not begin with immediate edits.

**6. Implement.**

The agent makes focused changes using established repository patterns. It should prefer complete, production-ready behavior over placeholders and avoid unrelated refactoring unless the selected item explicitly requires it.

**7. Validate.**

The agent runs the item’s quality gate. If any required check fails, the iteration remains incomplete. Backpressure can include:

- compilation or build;
- static type checking;
- linting and formatting checks;
- unit and integration tests;
- security and dependency scanning;
- schema validation;
- generated-code consistency checks;
- repository-specific smoke tests.

Validation should be serialized when shared build resources or noisy output make parallel execution unreliable. Research can be parallel; the final acceptance gate should normally be singular and authoritative.

Note that some test suites contain flaky or environment-dependent tests. Where full determinism is impractical, the operator should quarantine known-flaky tests and treat them separately from reliable acceptance gates. The term “mechanically executable verification” is more accurate than “deterministic verification” for suites that include integration, network, or timing-sensitive checks.

**8. Commit and persist state.**

When all required checks pass, the agent updates the plan, records any durable lesson, stages the intended changes, and creates a descriptive commit. The commit is both a progress marker and a rollback boundary.

**9. Check completion and stop.**

If every plan item is complete, the CLI implementation may emit a completion promise such as:

```text
<promise>COMPLETE</promise>
```

If work remains, the current iteration still stops. The controller launches a new process, or the developer opens a new editor session, for the next item.

*[FIGURE: image not included in the pasted text]*

*Figure 4.2: The Ralph iteration cycle. Failed validation returns to planning or implementation inside the current bounded attempt. Successful work is committed, persistent state is updated, and the context is discarded before the next item.*

## 4.5 Implementation Pattern I: The External Bash Loop

The original form uses an external controller to spawn a new CLI process for each iteration. This is the strongest Ralph variant when unattended execution and a real worker-context boundary are required.

> **Isolate unattended execution**
>
> Any flag that bypasses interactive permissions belongs only in a sandbox, disposable virtual machine, restricted container, or equivalently isolated worker. The loop must not inherit production credentials, unrestricted home directories, sensitive networks, or destructive cloud permissions. In attended workflows, retain the default interactive permission model.

A production controller should parse structured state and invoke fixed verifier programs. It should not scan arbitrary prose for a magic phrase, parse a free-form Markdown checklist as authoritative state, or execute a verification string through eval.

```bash
#!/usr/bin/env bash
set -uo pipefail

ROOT="$(cd "$(dirname "${BASH_SOURCE[0]}")/../.." && pwd)"
MAX_ITERATIONS="${1:-25}"
ITERATION_TIMEOUT="${ITERATION_TIMEOUT:-1800}"
STATE_FILE="${STATE_FILE:-tasks/state.json}"

# Fixed executable interfaces: no eval, no agent-supplied command.
FINAL_VERIFIER="$ROOT/scripts/verify_final.sh"
SCOPE_VERIFIER="$ROOT/scripts/verify_scope.sh"
CLI=(claude --dangerously-skip-permissions --print)

cd "$ROOT" || exit 1
test -x "$FINAL_VERIFIER" || { echo "Missing final verifier"; exit 2; }
test -x "$SCOPE_VERIFIER" || { echo "Missing scope verifier"; exit 2; }
command -v jq >/dev/null || { echo "jq is required"; exit 2; }

for ((i=1; i<=MAX_ITERATIONS; i++)); do
    echo "Ralph iteration $i of $MAX_ITERATIONS"

    if command -v timeout >/dev/null 2>&1; then
        timeout "$ITERATION_TIMEOUT" \
            "${CLI[@]}" < "$ROOT/CLAUDE.md"
        STATUS=$?
    else
        "${CLI[@]}" < "$ROOT/CLAUDE.md"
        STATUS=$?
    fi

    if [ "$STATUS" -ne 0 ]; then
        echo "Worker exited with status $STATUS."
        echo "Persistent state is preserved for inspection or resume."
        continue
    fi

    # The worker may update state, but state alone is not proof.
    if ! jq -e '
        .schema_version == 1 and
        .status == "complete" and
        .open_items == 0
    ' "$STATE_FILE" >/dev/null; then
        continue
    fi

    # Controller-owned checks are the acceptance authority.
    "$SCOPE_VERIFIER" || {
        echo "Unauthorized or unrelated changes detected."
        exit 3
    }

    "$FINAL_VERIFIER" || {
        echo "Completion claimed, but protected evidence failed."
        continue
    }

    echo "All planned work passed state, scope, and final evidence gates."
    exit 0
done

echo "Iteration budget exhausted; escalating with preserved evidence."
exit 1
```

The normal success path is a structured state transition followed by controller-owned verification. The maximum-iteration count limits runaway execution; the timeout limits a hung attempt; the exit status distinguishes worker failure; the scope verifier enforces authorization; and the final verifier establishes acceptance. Monetary and token budgets should be enforced by the surrounding platform when paid services are involved.

> **Structured status is still a claim**
>
> The agent may write status=complete; it may not decide acceptance. The controller must independently prove that no authorized item remains, the protected quality gate passes, and the diff or external side effects stay within policy. For irreversible operations, approval and idempotency controls must occur outside the model process.

### 4.5.1 A Suitable CLI Prompt

A compact project prompt might look like this:

```markdown
# Ralph Loop Instructions

You are running inside an autonomous loop.
Complete exactly ONE plan item in this iteration.

## Orientation
1. Read AGENTS.md
2. Read tasks/lessons.md
3. Read specs/*
4. Read tasks/state.json and tasks/fix_plan.md
5. Inspect git status and related existing code

## Task Selection
Choose the first highest-priority pending item.
Record its identifier before changing files.

## Implementation
- Search before coding
- Extend existing code instead of duplicating it
- Produce a complete implementation, never a placeholder
- Avoid unrelated refactoring
- Do not modify controller-owned verifier or policy files

## Verification
Run the item-level checks available to the worker.
Treat their result as evidence for the controller, not final acceptance.

## Persistence
When the item is ready:
- update the structured task state
- record durable discoveries in tasks/lessons.md
- stage only files belonging to the selected item
- commit with a descriptive message

## Stop
Do not begin another item in this process.
Return a concise status and terminate.
```

### 4.5.2 Why External Processes Are Reliable

The external loop enforces a real context boundary. Confusion, commitment to a wrong interpretation, and verbose error history disappear with the worker process. Only deliberate artifacts survive. This makes the pattern suitable for isolated migrations, repetitive test expansion, documentation campaigns, bounded feature packs, and dedicated CI workers whose acceptance and authority are controlled outside the agent.

## 4.6 Implementation Pattern II: The Stop-Hook Loop

Some tools can intercept an agent’s attempt to stop and redirect it back into the same session. This is convenient because it removes the external controller. Conceptually, the hook behaves as follows:

- the agent tries to exit;
- the hook inspects the output;
- if the completion promise is present, the session ends;
- otherwise, the hook returns the task and asks the agent to continue;
- an iteration limit eventually forces termination.

The weakness is structural: the context is not fresh. The session accumulates its own history [58]. For short, focused experiments this may be acceptable. For a multi-item backlog it undermines one of Ralph’s central reliability mechanisms.

> **Key Point**
>
> “Keep going” and “start again from durable state” are not equivalent. A stop hook provides persistence inside one context. An external Ralph Loop provides persistence across disposable contexts.

## 4.7 Implementation Pattern III: The Editor-Native Manual Loop

Many developers work primarily inside VS Code or another editor with an integrated coding agent. They may not want to install a separate CLI, and they may prefer to observe each item while remaining in the development environment.

The editor-native Ralph Loop recreates the external process boundary manually:

- open a new agent chat;
- paste a reusable session prompt;
- let the agent complete exactly one item;
- require tests, plan updates, and a commit;
- close the chat completely;
- open a fresh chat for the next item.

The word manual describes the trigger, not the reasoning discipline. The quality properties are the same when the session boundary is respected.

### 4.7.1 The Two Independent Problems

Editor-native autonomous development must solve two separate problems.

Behavioral quality concerns what the agent does inside a session. Does it plan before coding? Does it search? Does it verify? Does it stop after one item?

Context management concerns how quality behaves across sessions. Does the next item inherit thousands of tokens of stale tool output? Does the agent remain anchored to an earlier interpretation?

A behavior contract solves the first problem. A fresh chat per item solves the second. Neither can replace the other.

### 4.7.2 The Session Start Contract

A minimal editor contract should require orientation before action:

```markdown
## Session Start -- Do This First

Before touching code:
1. Read tasks/lessons.md completely
2. Read tasks/fix_plan.md
3. Identify the first unchecked item
4. Read its related specifications and tests
5. Inspect git status
6. Only then plan and implement
```

The contract should be stored in the instruction file automatically loaded by the chosen tool. Because editor integrations evolve, include a distinctive harmless instruction during setup and confirm that a new session follows it. A contract in the wrong location is silently useless.

### 4.7.3 The Reusable Session Prompt

Store the trigger prompt in tasks/ralph_prompt.md:

```text
You are starting a fresh Ralph work session.

STEP 1 -- LOAD MEMORY
Read the project behavior contract and tasks/lessons.md.

STEP 2 -- SELECT
Read tasks/fix_plan.md.
State the first unchecked item you will implement.
Work on exactly that item.

STEP 3 -- PLAN
Write a checkable plan to tasks/todo.md before source changes.
For trivial work, keep the plan brief.

STEP 4 -- IMPLEMENT
Search the repository first.
Make the smallest complete change that satisfies the item.

STEP 5 -- VERIFY
Run the exact quality gate listed in the item.
Fix and re-run until every required check passes.

STEP 6 -- PERSIST
Mark the item complete, update lessons if needed, and commit.

STEP 7 -- STOP
Do not start the next item.
Report the completed item, verification evidence, and commit.
```

The explicit stop instruction is essential. Agents often treat visible backlog items as an invitation to continue. In the Ralph pattern, continuing is a protocol violation because it destroys the one-item context boundary.

*[FIGURE: image not included in the pasted text]*

*Figure 4.3: The editor-native manual loop. A chat session is disposable and handles one item. The plan, lessons, code, and Git history survive the boundary and orient the next fresh session.*

### 4.7.4 A Session Launcher

A small helper script can report progress and copy the reusable prompt to the clipboard:

```bash
#!/usr/bin/env bash
set -euo pipefail

PLAN="tasks/fix_plan.md"
PROMPT="tasks/ralph_prompt.md"
LESSONS="tasks/lessons.md"

for file in "$PLAN" "$PROMPT"; do
  [ -f "$file" ] || {
    echo "Missing required file: $file"
    exit 1
  }
done

[ -f "$LESSONS" ] || printf '# Agent Lessons\n' > "$LESSONS"

DONE="$(grep -c '^- \[x\]' "$PLAN" 2>/dev/null || true)"
OPEN="$(grep -c '^- \[ \]' "$PLAN" 2>/dev/null || true)"

DONE="${DONE:-0}"
OPEN="${OPEN:-0}"

echo "Completed: $DONE"
echo "Remaining: $OPEN"

if [ "$OPEN" -eq 0 ]; then
  echo "All plan items are complete."
  exit 0
fi

echo "Next item:"
grep '^- \[ \]' "$PLAN" | head -1 | sed 's/^/  /'

if command -v pbcopy >/dev/null 2>&1; then
  pbcopy < "$PROMPT"
elif command -v xclip >/dev/null 2>&1; then
  xclip -selection clipboard < "$PROMPT"
elif command -v xsel >/dev/null 2>&1; then
  xsel --clipboard --input < "$PROMPT"
elif command -v clip >/dev/null 2>&1; then
  clip < "$PROMPT"
else
  echo "No clipboard utility found."
  echo "Copy the following prompt manually:"
  cat "$PROMPT"
fi

echo "Open a NEW agent chat, paste the prompt, and close the chat"
echo "after the current item is committed."
```

## 4.8 The Combined Ralph System

The most robust editor-native version combines four mechanisms:

- a behavior contract that defines planning, search, verification, and stopping rules;
- a fresh session per item that prevents context degradation;
- a canonical plan file that carries task state across sessions;
- a lessons file that converts corrections into durable project-specific rules.

The file system becomes the external memory of the loop.

*Table 4.1: Persistent Artifacts in the Combined Ralph System*

| Artifact | Question Answered | Primary Responsibility |
| --- | --- | --- |
| specs/* | What must the system do? | Product and technical intent |
| AGENTS.md or tool-specific contract | How must the agent behave? | Planning, implementation, verification rules |
| tasks/fix_plan.md | What remains to be done? | Ordered work state and acceptance criteria |
| tasks/todo.md | What is the current session doing? | Temporary checkable execution plan |
| tasks/lessons.md | What has the loop learned? | Durable corrections and repository-specific knowledge |
| tasks/ralph_prompt.md | How does a session begin? | Repeatable activation protocol |
| Git history | What verified change was accepted? | Audit, rollback, review, progress boundary |

### 4.8.1 Behavioral Rules

A reusable contract can encode six rules.

**Rule 1—Plan mode by default.** Any multi-step or architectural task begins with a written plan. If the implementation diverges materially from the plan, stop and re-plan.

**Rule 2—Use subagents for expensive exploration.** The primary context acts as a scheduler [55]. Research and repository exploration may be delegated, but the final build and test gate should remain controlled and unambiguous.

**Rule 3—Capture corrections.** After a user correction or a discovered repository-specific failure, update tasks/lessons.md with the root cause and a concrete prevention rule.

**Rule 4—Verification before done.** An item is never marked complete without the required evidence.

**Rule 5—Demand proportionate elegance.** Avoid hacky fixes in non-trivial work, but do not turn a small change into an unnecessary redesign.

**Rule 6—Fix in-scope defects autonomously.** Investigate and resolve defects required by the selected item’s acceptance criteria. Record unrelated defects without changing them unless the task owner explicitly expands scope.

### 4.8.2 The Compound Learning Loop

The lessons mechanism creates a simple form of process improvement:

[UNREADABLE: equation or diagram]

This is not model training. The model parameters do not change. The operating environment changes by accumulating explicit constraints and repository knowledge. In practice, that is often enough to remove recurring failure modes.

*[FIGURE: image not included in the pasted text]*

*Figure 4.4: The compound learning loop. Corrections become explicit rules in a persistent lessons file. A fresh agent reads those rules before acting, changing future behavior without carrying the previous conversation.*

## 4.9 Building a Ralph Workspace

The following structure supports both the Bash and editor-native variants:

```text
project/
|-- AGENTS.md
|-- specs/
|   `-- feature-specification.md
|-- tasks/
|   |-- fix_plan.md
|   |-- lessons.md
|   |-- todo.md
|   `-- ralph_prompt.md
|-- scripts/
|   `-- ralph/
|       |-- ralph.sh
|       `-- CLAUDE.md
|-- src/
|-- tests/
`-- .git/
```

**Step 1: create the scaffolding.**

```bash
mkdir -p specs tasks scripts/ralph
touch AGENTS.md
touch tasks/fix_plan.md tasks/lessons.md tasks/todo.md
touch tasks/ralph_prompt.md
touch scripts/ralph/CLAUDE.md scripts/ralph/ralph.sh
chmod +x scripts/ralph/ralph.sh
```

**Step 2: write the contract.**

```markdown
# Project Agent Contract

## Session Start
1. Read tasks/lessons.md
2. Read tasks/fix_plan.md
3. Read the relevant specifications and tests
4. Inspect git status
5. Select exactly one item

## Implementation Rules
- Search before creating new code
- Prefer existing patterns and abstractions
- Write complete implementations, not placeholders
- Avoid unrelated refactoring
- Keep the task boundary narrow

## Verification
Use only the exact project commands below:
- Type check: npm run typecheck
- Lint: npm run lint
- Test: npm test

All required checks must pass before a commit.

## Persistence
- Update tasks/todo.md during the session
- Mark the selected item complete only after verification
- Add specific durable discoveries to tasks/lessons.md
- Commit one item per iteration

## Stop
After the current item is committed, stop.
Do not start the next item in the same context.
```

**Step 3: bootstrap the lessons file.**

```markdown
# Agent Lessons

## Lesson 0 -- Read Persistent State First
**What happened**: Bootstrap rule.
**Root cause**: A fresh context has no memory of previous sessions.
**Rule**: Read this file before selecting or implementing any task.
**Date**: 2026-07-16
```

**Step 4: write verifiable plan items.**

```markdown
# Fix Plan

## Items

- [ ] Add greeting utility
  - Create src/utils/greeting.ts
  - Export greet(name: string): string
  - Return "Hello, {name}!"
  - Cover normal and empty-string inputs
  - Quality gate: npm run typecheck && npm test

- [ ] Add farewell utility
  - Extend the existing utility module
  - Export farewell(name: string): string
  - Return "Goodbye, {name}!"
  - Add unit tests
  - Quality gate: npm run typecheck && npm test
```

A good plan item contains the scope, behavioral acceptance criteria, relevant edge cases, and the exact verification command. If the agent must ask what success means, the item is not ready for autonomous execution.

**Step 5: run in a feature branch.**

```bash
git checkout -b feature/ralph-demo
./scripts/ralph/ralph.sh 10
```

For the editor-native variant, run the session launcher, open a new agent chat, paste tasks/ ralph_prompt.md, and close the chat after the commit.

**Step 6: review the evidence.**

```bash
cat tasks/fix_plan.md
cat tasks/lessons.md
cat tasks/todo.md
git status
git log --oneline -10
git diff main...HEAD
```

Do not evaluate the loop only by whether code exists. Review whether:

- each commit corresponds to one plan item;
- tests demonstrate the acceptance criteria;
- the plan was updated accurately;
- unrelated files were modified;
- the lessons file contains specific, useful knowledge;
- the final repository is easier to continue from than the initial one.

## 4.10 Safety, Budgets, and Human Escalation

A loop that can execute commands indefinitely is not autonomous engineering; it is an uncontrolled process. Every Ralph implementation should define bounded operating conditions.

**Iteration budget.**

Set a maximum number of iterations. Focused feature packs may need only 10–25. Larger migrations should still be divided into phases with separate budgets and review checkpoints.

**Time budget.**

Apply a timeout to each agent process and, where practical, to expensive build or test commands. A hung browser test or network request should not consume the entire run.

**Cost budget.**

Track API usage, token consumption, and external service charges. The maximum iteration count is not a reliable cost control by itself because one iteration may be dramatically more expensive than another.

**Permission boundary.**

Use a sandbox and least privilege. The agent should see only the repository, required build tools, disposable credentials, and explicitly permitted network endpoints.

**Retry policy.**

Do not allow infinite retries on one failing item. After a small number of materially similar attempts, the agent should:

- record the blocker and evidence;
- leave the plan item incomplete;
- avoid committing a broken workaround;
- stop or move to a specifically permitted independent item;
- escalate to a human.

**Human escalation.**

Escalation should be a designed outcome rather than an embarrassing failure. Some problems are ambiguous, economically irrational to continue, dependent on missing credentials, or blocked by external systems. A robust loop can terminate with statuses such as:

**COMPLETE:** all acceptance criteria verified;

**BLOCKED:** external dependency or missing authority;

**BUDGET_EXHAUSTED:** time, iteration, or cost limit reached;

**UNSAFE:** required action exceeds the permitted environment;

**REVIEW_REQUIRED:** implementation exists but evidence is insufficient for autonomous acceptance.

A simple completion promise cannot express all of these states by itself. Production orchestrators should record structured termination metadata in addition to scanning output strings.

## 4.11 What Ralph Does Well

Ralph is strongest when correctness is externally observable.

**Well-specified feature work.**

Clear acceptance criteria, existing patterns, and runnable tests create the conditions for reliable iteration.

**Toil and repetition.**

Code migrations, test expansion, documentation updates, dependency standardization, repetitive API conversions, and mechanical refactoring often fit the loop well.

**Large backlogs of independent items.**

When the plan contains many small, verifiable tasks, the loop’s persistence compounds. One item per context keeps quality stable while Git provides a sequence of auditable increments.

**Repository learning.**

The lessons file and project contract turn discoveries from early iterations into better behavior later. The loop becomes increasingly adapted to the repository even though the model itself is unchanged.

## 4.12 What Ralph Does Not Solve

Ralph is not a substitute for engineering judgment or specification quality.

**It does not create clear intent.**

An agent cannot reliably infer product policy, business trade-offs, or architectural priorities that have never been made explicit. A contradictory specification will be amplified by repetition.

**It does not guarantee meaningful tests.**

A test suite can be green while testing the wrong behavior. The quality gate must represent the real acceptance criteria rather than merely the easiest automated checks.

**It does not remove review responsibility.**

Autonomous commits still require risk appropriate review. Security sensitive, financial, safety critical, compliance-relevant, or irreversible changes should not be accepted solely because a local test suite passed.

**It does not make bad decomposition cheap.**

A task that is too broad can consume many expensive attempts without producing a reviewable result. Decomposition is part of the control system.

**It does not eliminate broken runs.**

You should expect occasional broken branches, misleading plans, and failed attempts. The correct response may be to reset to the last verified commit, improve the specification or lesson, and restart with a fresh context.

> **Do not salvage a confused context**
>
> Do not salvage a deeply confused context indefinitely. Once an agent has committed to a wrong interpretation, repeated corrective messages may add more contradictory history. Persist the correction, reset the repository if necessary, and start a clean iteration.

## 4.13 Maintainability in a Loop-Driven Codebase

A provocative argument surrounding autonomous coding is that code may no longer need to be optimized primarily for human maintainers because agents can regenerate or adapt it. This view contains a useful insight but should not be taken too far [55].

AI-assisted maintenance changes the economics of modification, but human-readable structure still matters because:

- specifications and tests are written and reviewed by people;
- incidents require rapid diagnosis under uncertainty;
- security review depends on understandable trust boundaries;
- agents perform better in coherent, well-factored repositories;
- organizations need auditability and ownership;
- future tools may differ from the tool that generated the code.

The better conclusion is not that maintainability no longer matters. It is that maintainability now serves both human and machine readers. Clear module boundaries, explicit invariants, strong types, focused tests, and concise architectural notes improve the performance of the loop itself.

> **Key Point**
>
> The most maintainable codebase for autonomous engineering is not one written only for humans or only for agents. It is one whose intent, boundaries, invariants, and verification mechanisms are explicit enough for both.

## 4.14 Tuning the Loop

A Ralph Loop should be tuned from evidence.

**Tune search instructions.**

If the agent duplicates functionality, strengthen the search protocol. Require multiple search terms, inspection of adjacent tests, and explicit preference for extending existing code.

**Tune quality gates.**

Write exact commands. Avoid vague instructions such as “run the tests.” Different packages may have different test scripts, environment requirements, or type-checking behavior.

**Tune item size.**

Split items that repeatedly fail before verification. Merge only when two changes are truly inseparable and still fit comfortably inside one context.

**Tune lessons.**

Remove vague, duplicate, stale, or contradictory lessons. Periodically consolidate them by category: build system, architecture, testing, security, code style, and operational constraints.

**Tune the prompt conservatively.**

Every new instruction consumes attention. Add rules that prevent observed failures, not speculative rules for every imaginable problem. A prompt that becomes a legal code may be as difficult for the agent to prioritize as an empty one.

## 4.15 Troubleshooting

*Table 4.2: Common Ralph Loop Failure Modes*

| Problem | Likely Cause | Corrective Action |
| --- | --- | --- |
| Loop exits immediately | No incomplete items or prompt not loaded | Verify the plan path, unchecked syntax, and controller input |
| Same task repeats | Plan not updated or completion criteria ambiguous | Make state update mandatory and sharpen acceptance criteria |
| Duplicate implementation | Search was shallow or absence was inferred | Require repository search, test inspection, and extension of existing code |
| Placeholder code | Prompt rewards visible progress over completeness | Explicitly forbid stubs and require acceptance tests |
| Agent commits failing code | Quality gate is vague or non-blocking | Specify exact commands and make green status a commit precondition |
| Context quality degrades | Multiple items processed in one process or chat | Enforce one item, stop, and restart with fresh context |
| Agent uses wrong tooling | Repository commands were inferred | Put exact commands in the contract and lessons file |
| One item consumes many attempts | Task is too large, ambiguous, or externally blocked | Split, clarify, record blocker, or escalate |
| Costs rise unexpectedly | Iterations are unbounded or context is too large | Reduce budgets, narrow tasks, and monitor usage externally |
| Lessons become confusing | File contains vague, stale, or contradictory rules | Consolidate, categorize, and delete obsolete entries |
| Editor agent ignores contract | Wrong instruction file or wrong editor mode | Verify the tool-specific file and test it in a fresh session |

### 4.15.1 Reset, Learn, Restart

When a run goes seriously off track, use a fixed recovery sequence:

- Stop the current process or close the current chat.
- Inspect the diff, logs, plan, and failed validation evidence.
- Reset to the last verified commit when the changes are not worth salvaging.
- Improve the plan item, specification, or quality gate.
- Record a specific lesson if the failure is likely to recur.
- Restart in a fresh context.

This sequence treats failed attempts as observations that improve the control system. The goal is not to preserve every generated line. The goal is to preserve verified progress and useful learning.

## 4.16 Choosing the Right Ralph Variant

*Table 4.3: Comparison of Ralph Loop Variants*

| Property | External Bash Loop | Stop Hook | Editor-Native Loop |
| --- | --- | --- | --- |
| Fresh context per item | Strong: new process | No: same session continues | Strong if a new chat is opened |
| Automation | High | High inside one session | Medium or low |
| Setup | CLI, script, sandbox | Tool-specific plugin or hook | Editor, contract, prompt, session discipline |
| Persistent learning | Files such as AGENTS.md and lessons.md | Usually conversation plus files | Contract, plan, lessons, Git |
| Best use | Overnight work, CI, isolated batches | Short bounded experiments | Active development inside the editor |
| Primary risk | Excessive permissions or runaway cost | Context accumulation | Human reuses chats or skips protocol |

Choose the external loop when zero-touch execution is the objective and the environment can be safely isolated. Choose the editor-native loop when a developer remains present and wants the same fresh-context discipline without leaving the editor. Use stop hooks only when the task is small enough that accumulated context is unlikely to become the dominant failure mode.

## 4.17 Where the Minimal Loop Begins to Strain

Ralph is intentionally small. It becomes insufficient when the problem requires several executors, differentiated risk policies, durable structured state, resumable infrastructure failures, portfolio scheduling, protected verification plugins, or detailed cost and energy telemetry. Adding all of those features directly to the shell loop would destroy the property that makes Ralph useful: its auditability.

The correct transition is architectural, not incremental. Preserve the Ralph invariants—one bounded item, external intent, independent evidence, fresh worker context, and explicit stopping—inside a separate loop kernel whose task selection, executor, verifier, and risk policies are replaceable. Chapter 5 develops that production form.

## 4.18 What This Chapter Established

The Ralph Loop is the minimum useful implementation of the Loop Engineering Contract: one bounded item, one fresh worker process, durable state on disk, controller-owned evidence, a verified checkpoint, and then restart. Its strength comes from refusing to hide state and control inside an indefinitely growing conversation.

Use an external process when unattended execution and real context isolation are required; use a stop hook or editor-native cycle when human attention remains part of the operating model. In every variant, the worker may propose completion, but the controller owns state, scope, evidence, budgets, and escalation.

> **Minimum Ralph readiness**
>
> Before running unattended, confirm that:
>
> 1. every plan item is independently verifiable;
> 2. verifier and policy files are protected from the worker;
> 3. the write domain is isolated and recoverable;
> 4. retry and timeout budgets are explicit;
> 5. completion is represented by structured state, not a phrase in prose;
> 6. a human owner can interpret the escalation package.
