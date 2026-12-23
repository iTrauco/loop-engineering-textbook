# 6 Choosing the Right Loop

## Contents

- [6.1 From a Complete Architecture to a Selective Operating Model](#61-from-a-complete-architecture-to-a-selective-operating-model)
- [6.2 How to Read the Evidence](#62-how-to-read-the-evidence)
- [6.3 The Signal-First Rule](#63-the-signal-first-rule)
- [6.4 Technique Family I: Corrective Loops and Independent Verification](#64-technique-family-i-corrective-loops-and-independent-verification)
  - [6.4.1 Run Until Done: Retry Against Reality](#641-run-until-done-retry-against-reality)
  - [6.4.2 Maker–Checker: Separate Production from Acceptance](#642-makerchecker-separate-production-from-acceptance)
- [6.5 Technique Family II: Supplying Knowledge and Exact Capability](#65-technique-family-ii-supplying-knowledge-and-exact-capability)
  - [6.5.1 Skills and Context Engineering: Remove Intent Debt](#651-skills-and-context-engineering-remove-intent-debt)
  - [6.5.2 Memory and Retrieval: Read What the Model Could Not Know](#652-memory-and-retrieval-read-what-the-model-could-not-know)
  - [6.5.3 Connectors and Tools: Move Exact Work Outside the Weights](#653-connectors-and-tools-move-exact-work-outside-the-weights)
- [6.6 Technique Family III: Parallel Isolation and Multi-Loop Coordination](#66-technique-family-iii-parallel-isolation-and-multi-loop-coordination)
  - [6.6.1 Worktrees: Isolate the Write Domains](#661-worktrees-isolate-the-write-domains)
  - [6.6.2 Multi-Loop Coordination: One Owner per Target](#662-multi-loop-coordination-one-owner-per-target)
- [6.7 Technique Family IV: Budget, Observability, and Guardrails](#67-technique-family-iv-budget-observability-and-guardrails)
  - [6.7.1 Budget and Observability: Price the Next Attempt](#671-budget-and-observability-price-the-next-attempt)
  - [6.7.2 Safety and Guardrails: Verification Is Not Authorization](#672-safety-and-guardrails-verification-is-not-authorization)
  - [6.7.3 Protected evidence: can the agent influence the verifier?](#673-protected-evidence-can-the-agent-influence-the-verifier)
- [6.8 Production Patterns: Primitives Applied to Recurring Work](#68-production-patterns-primitives-applied-to-recurring-work)
  - [6.8.1 Daily Triage: rank the rare urgent item](#681-daily-triage-rank-the-rare-urgent-item)
  - [6.8.2 CI Sweeper: classify before fixing](#682-ci-sweeper-classify-before-fixing)
  - [6.8.3 Dependency Sweeper: route by risk](#683-dependency-sweeper-route-by-risk)
- [6.9 The Capstone Orchestra: When Composition Earns Its Cost](#69-the-capstone-orchestra-when-composition-earns-its-cost)
- [6.10 Three Deployment Profiles](#610-three-deployment-profiles)
- [6.11 A Loop Contract for Practitioners](#611-a-loop-contract-for-practitioners)
- [6.12 A Build Sequence That Minimizes Accidental Complexity](#612-a-build-sequence-that-minimizes-accidental-complexity)
- [6.13 Failure Modes When Techniques Are Misapplied](#613-failure-modes-when-techniques-are-misapplied)
- [6.14 A Practitioner Decision Framework](#614-a-practitioner-decision-framework)
  - [6.14.1 Turning the Decision into an Executable Policy](#6141-turning-the-decision-into-an-executable-policy)
- [6.15 End-to-End Case Study: A Customer-Support Resolution Loop](#615-end-to-end-case-study-a-customer-support-resolution-loop)
- [6.16 Lessons Learned](#616-lessons-learned)
- [6.17 Final Loop Engineering Checklist](#617-final-loop-engineering-checklist)
- [6.18 Conclusion: Engineering Accountable Autonomy](#618-conclusion-engineering-accountable-autonomy)

> A complex system that works is invariably found to have evolved from a simple system that worked.
>
> — John Gall, General Systemantics [70]

Chapter 5 assembled the complete technical platform: a model and harness surrounded by durable intent, deterministic gates, persistent state, budgets, recovery, observability, and human escalation. This chapter answers the next practitioner question: which loop mechanisms should be activated for a particular engineering problem, and which ones would merely add cost, latency, and new failure modes?

## 6.1 From a Complete Architecture to a Selective Operating Model

**The engineering problem is selection**

A full loop architecture is a capability map, not a command to use every capability on every task. A repository does not need retrieval merely because a vector database is available. A small deterministic edit does not need a committee of agents. A green test suite does not justify an unattended dependency upgrade. A failed attempt does not automatically justify another attempt.

Fareed Khan’s measured course on agentic loop engineering provides a useful empirical catalogue for this decision. Its eighteen notebooks establish a common engine and scorer, isolate seventeen techniques, and test each technique where its corresponding failure mode is visible. The experiments cover corrective retries, context injection, maker–checker separation, retrieval, tools, worktree isolation, multi-loop coordination, budget control, safety routing, and seven production patterns, ending with a composed orchestration capstone [71, 72].

The most important practitioner interpretation is that these are not seventeen mutually exclusive “loop algorithms.” They belong to three different levels:

- Primitives change the capability or control structure of a loop: feedback, context, independent verification, memory, tools, isolation, coordination, budgets, and guardrails.
- Production patterns compose those primitives around a recurring job: daily triage, duplicate detection, CI sweeping, pull-request babysitting, dependency sweeping, post-merge cleanup, and changelog drafting.
- Orchestration combines several primitives into a staged strategy for problems that justify the additional calls and control flow.

> **Key Point**
>
> Do not begin by choosing an agent architecture. Begin by naming the failure that the current system cannot reliably detect or recover from.

*[FIGURE: image not included in the pasted text]*

*Figure 6.1: The seventeen measured techniques form a layered catalogue. Measurement supports reusable primitives; primitives support production patterns; orchestration is the final, optional composition layer.*

## 6.2 How to Read the Evidence

The course results are unusually useful because the experiment design resists a common problem in agent demonstrations: every component is not tested on the same convenient benchmark. Instead, each technique is evaluated where its intended failure mode matters. Execution feedback is tested on code with shallow fixable failures; context is tested on text-to-SQL where an absent schema is fatal; retrieval is tested on project facts that do not exist in the model’s weights; worktrees are tested with real concurrent Git writes; and operational classifiers are tested on bug, commit, and dependency datasets [72].

At the same time, the numbers must be interpreted correctly. They were produced with one main generation model, Qwen/Qwen2.5-Coder-32B-Instruct-AWQ, served by vLLM on one NVIDIA A100 80 GB GPU, with BGE embeddings for retrieval. They are evidence that the mechanisms can close specific gaps under controlled conditions. They are not universal effect sizes that can be copied into a business case without local replication.

Three methodological rules should be carried into any internal loop programme.

**Verify the verifier before optimizing the loop.**

A loop is a feedback controller. If its scorer rewards the wrong thing, the loop becomes a machine for optimizing the error. The course therefore begins by proving that known-good code passes, known-bad code fails, infinite loops time out, SQL equivalence behaves correctly, and retrieval metrics return expected values. EvalPlus follows the same broad philosophy for code evaluation by expanding functional test coverage beyond the original benchmark cases [73].

**The baseline must expose the failure.**

A component cannot demonstrate value when the baseline is already at the ceiling. If a single attempt solves every task, a retry loop has no meaningful surface on which to operate. Practitioners should therefore choose evaluation cases from actual failure history, not from the easiest tasks that make a new model look impressive.

**Nulls and trade-offs are design information.**

Several results are deliberately non celebratory. Best-of- [UNREADABLE: symbol] selection added nothing when the model produced little useful diversity. Retrieval had a non-zero closed-book baseline because some facts were guessable. The tech-debt detector improved recall but slightly reduced F1. The capstone still failed on deep algorithmic errors. These results reveal the operating boundary of each mechanism.

Percentages should always travel with their numerator, denominator, harness, model, prompt, and number of independent runs. “Zero observed false acceptances” is not zero risk; under a simple independent binomial model, the rule of three gives an approximate 95% upper bound of [UNREADABLE: symbol] after [UNREADABLE: symbol] zero- failure trials. Real loop failures may be correlated, making that approximation optimistic. Internal reports should therefore include confidence bounds, adversarial cases, evaluator protection, and whether the test set was designed by the technique author.

| Technique | Evaluation setting | Naive baseline | With technique | Practitioner reading |
| --- | --- | --- | --- | --- |
| Run until done | MBPP+; 60 tasks | pass@1 [UNREADABLE: symbol] with execution feedback | [UNREADABLE: column break] | Feedback, not repetition, creates most of the gain |
| Skills / context | SQL-create-context; 60 questions | [UNREADABLE: symbol] executable | [UNREADABLE: symbol] executable | Supply the load-bearing fact before adding more examples |
| Maker–checker | MBPP+; 13 wrong among 60 | [UNREADABLE: symbol] false accept when trusting all | [UNREADABLE: symbol] with executing checker | Independent execution reduces shared blind spots |
| Memory / retrieval | 14 project-specific questions | [UNREADABLE: symbol] correct | [UNREADABLE: symbol] correct | Cross-session facts require an external read path |
| Worktrees | Six parallel Git writers | [UNREADABLE: symbol] of work survives | [UNREADABLE: symbol] survives | Isolation turns silent overwrite into explicit merge conflict |
| Connectors / tools | 30 data-analysis tasks | [UNREADABLE: symbol] correct | [UNREADABLE: symbol] correct | Exact work belongs in an executor, not in model intuition |
| Multi-loop coordination | Three loops on one repository | Five collisions; about one million wasted tokens | Zero collisions | Ownership must exist above the file level |
| Budget / observability | Recorded experiment runs | Unpriced autonomy | Cost–quality frontier | Every quality increment has a measurable token price |
| Safety / guardrails | 57 actions; 38 risky | [UNREADABLE: symbol] false auto-act | [UNREADABLE: symbol] false auto-act | Verification and risk authorization are different gates |
| Daily triage | 5,395 HBase reports | recall [UNREADABLE: symbol] | recall [UNREADABLE: symbol] | Optimize the review queue for missed urgent items |
| Duplicate detection | 4,000 HBase issues; 107 pairs | Recall@10 [UNREADABLE: symbol] | Recall@10 [UNREADABLE: symbol] | Semantic retrieval catches differently worded duplicates |
| CI sweeper | 20 red builds; half flaky | 20 fix attempts | 10 real fix attempts | Classify cheaply before invoking an expensive repair loop |
| PR babysitter | 30 PRs; six red | [UNREADABLE: symbol] false ready | [UNREADABLE: symbol] false ready | State transitions must be evidence-gated |
| Dependency sweeper | 60 updates; 48 risky | [UNREADABLE: symbol] false merge | [UNREADABLE: symbol] false merge | Route by risk and reversibility, not green tests alone |
| Post-merge cleanup | 4,000 SATD commits | recall [UNREADABLE: symbol] | recall [UNREADABLE: symbol] | A review queue may rationally trade precision for recall |
| Changelog drafter | 108 balanced Vue commits | macro-F1 [UNREADABLE: symbol] | macro-F1 [UNREADABLE: symbol] | Moderate classification can still support useful drafting |
| Capstone orchestra | 40 MBPP+ tasks | resolve rate [UNREADABLE: symbol] | [UNREADABLE: value] | Composition paid off on this slice, but at 26,844 tokens |

*Table 6.1: Measured results reported in the course. The values are diagnostic evidence from one experimental setup, not guaranteed production improvements.*

> **Interpreting small-sample experimental results**
>
> The results above are diagnostic evidence from controlled experiments, not production guarantees. Key cautions: (1) zero observed failures in [UNREADABLE: symbol] cases does not imply zero true failure rate—the 95% upper bound is approximately [UNREADABLE: symbol]; (2) percentages from small denominators (e.g., 13 wrong solutions, 38 risky actions) have wide confidence intervals; (3) results depend on the specific model, corpus, prompt, and environment and can regress when any of these changes; (4) internal replication on your own task distribution is mandatory before adopting any technique as policy.

## 6.3 The Signal-First Rule

The common principle beneath the experiments is stronger than “add verification.” A loop needs a signal that is resistant to the generator’s ability to explain, persuade, or repeat itself. The more the acceptance signal depends on the same model that produced the candidate, the more likely the loop is to preserve a shared blind spot.

A useful evidence ladder is shown in Figure 6.2.

*[FIGURE: image not included in the pasted text]*

*Figure 6.2: Evidence quality generally rises as acceptance moves away from the generator’s own opinion and toward executable, external state.*

This ladder does not imply that every task needs the strongest possible verifier. A prose rewrite may reasonably use a human review or a style rubric. A numerical migration must reconcile records. A code patch should run tests. A dependency update may need tests, vulnerability information, version-policy checks, and human authorization. Verifier strength should be proportionate to both failure cost and the possibility of obtaining objective evidence.

The expected loss of a loop decision can be written as

[UNREADABLE: equation] (6.1)

where [UNREADABLE: symbol] is the probability of false acceptance, [UNREADABLE: symbol] its impact, [UNREADABLE: symbol] the probability of false rejection, [UNREADABLE: symbol] its impact, [UNREADABLE: symbol] the verification cost, and [UNREADABLE: symbol] the expected human-review cost. A production verifier should not simply maximize accuracy. It should minimize the loss function appropriate to the workflow.

For a merge gate, false acceptance may dominate. For a triage queue, false rejection—missing an urgent issue—may dominate. For a changelog draft, both impacts may be low because a human edits the result before publication.

## 6.4 Technique Family I: Corrective Loops and Independent Verification

The Python listings in the following sections are compact pedagogical adaptations of the mechanisms measured in the original course. They preserve the relevant control flow while omitting model clients, datasets, plotting, and experimental scaffolding.

### 6.4.1 Run Until Done: Retry Against Reality

The simplest loop wraps a single generation attempt with execution, feedback, and a bounded retry. Its value does not come from giving the model more chances. It comes from changing the information available on the next chance.

*[FIGURE: image not included in the pasted text]*

*Figure 6.3: A retry is useful when the next attempt receives new evidence. Repetition without a changed signal mostly reproduces the original blind spot.*

A compact implementation keeps the generator and executable checker injectable while preserving the complete attempt history:

```python
def run_until_done(task, make, check, max_attempts=3):
    """Generate, execute the check, and feed the real failure back."""
    feedback = None
    history = []
    candidate = None

    for attempt in range(1, max_attempts + 1):
        candidate = make(task, feedback)
        passed, evidence = check(task, candidate)
        history.append({
            "attempt": attempt,
            "passed": passed,
            "evidence": evidence,
        })
        if passed:
            return {"solved": True, "candidate": candidate,
                    "attempts": attempt, "history": history}
        feedback = evidence

    return {"solved": False, "candidate": candidate,
            "attempts": max_attempts, "history": history}
```

Listing 6.1: A bounded retry loop driven by executable feedback.

On sixty MBPP+ tasks, a single attempt solved [UNREADABLE: symbol] of the set. Three attempts with real execution feedback reached [UNREADABLE: symbol]; the same loop with only a generic “try again” instruction reached [UNREADABLE: symbol]. Most of the improvement arrived on the second attempt and then flattened [71, 72]. This is consistent with research showing that intrinsic self-correction without external feedback can be unreliable, while explicit error localization materially changes the correction problem [74, 75].

**Use it when:** the candidate can be checked objectively, failures are local enough to correct, the verifier returns actionable evidence, and the task is valuable enough to justify another call.

**Do not use it when:** the specification is wrong, the verifier is weak, the task requires a fundamentally different algorithm, the same failure has repeated without information gain, or the next attempt would exceed a cost or time boundary.

**Production hardening:** store the attempt count, failure class, verifier output, token use, elapsed time, and repository diff. Stop early when the failure signature repeats. Escalate with evidence rather than with a generic message that the agent “could not complete the task.”

### 6.4.2 Maker–Checker: Separate Production from Acceptance

The maker–checker technique introduces a second role, but role separation alone is insufficient. A checker that reads the candidate and emits another opinion is still vulnerable to persuasive code, shared training priors, and incomplete reasoning. The stronger form asks the checker to derive tests from the specification and execute them against the maker’s candidate.

The course compared four strategies on sixty solutions, thirteen of which were wrong. Trusting all candidates accepted every wrong solution. Maker self-assessment accepted [UNREADABLE: symbol] of wrong solutions. A separate LLM judge accepted [UNREADABLE: symbol]. A checker that generated and ran tests reduced false acceptance to [UNREADABLE: symbol], with an accept-pool precision of [UNREADABLE: symbol], but also produced a [UNREADABLE: symbol] false-reject rate [71].

This trade-off is important. The executing checker was not an oracle. It made the accepted pool cleaner by rejecting more candidates, including some correct ones. That is often appropriate at a high-consequence gate but may be wasteful in a low-risk drafting workflow.

*[FIGURE: image not included in the pasted text]*

*Figure 6.4: The robust maker–checker pattern shares the specification but not the maker’s reasoning. The checker contributes independent executable checks, not merely an opinion.*

The compact form below fails closed when the checker cannot produce executable evidence:

```python
def maker_checker(task, make, write_checks, run_check):
    candidate = make(task)
    checks = list(write_checks(task))

    if not checks:                 # fail closed, never accept without evidence
        return {"accepted": False, "candidate": candidate,
                "reason": "checker produced no executable checks"}

    results = [bool(run_check(candidate, check)) for check in checks]
    return {
        "accepted": all(results),
        "candidate": candidate,
        "checks_passed": sum(results),
        "checks_total": len(results),
    }
```

Listing 6.2: A maker checked by independently generated executable tests.

**Use it when:** false acceptance is expensive, the specification is sufficiently precise to derive independent checks, and the cost of another model call plus execution is acceptable.

**Do not use it when:** the checker sees no evidence unavailable to the maker, generated tests are likely to encode the same misunderstanding, or a deterministic existing test suite already provides a stronger and cheaper gate.

**Production hardening:** default to reject when the checker produces no valid checks. Track verifier mutation coverage or historical defect detection rather than assuming that a larger number of generated assertions means a stronger verifier. Periodically test the checker against known-bad patches.

## 6.5 Technique Family II: Supplying Knowledge and Exact Capability

Three techniques are often conflated under the label “more context”: skills, memory, and tools. They solve different problems.

*[FIGURE: image not included in the pasted text]*

*Figure 6.5: Skills, memory, and tools are complementary grounding mechanisms with different lifecycles and trust properties.*

### 6.5.1 Skills and Context Engineering: Remove Intent Debt

A skill is standing task context that should not be guessed: a database schema, an API contract, repository commands, an architecture rule, a response format, or a domain glossary. In the text-to-SQL experiment, the model received natural-language questions without the table schema. It invented table and column names, producing zero executable-equivalent queries. Injecting the schema raised schema validity to [UNREADABLE: symbol] and execution equivalence to [UNREADABLE: symbol]. Adding two examples after the schema did not improve the score further [71].

The null result is the practitioner lesson. Context engineering is not prompt inflation. It is the search for the smallest fact whose absence forces the model to invent. Once that bottleneck is removed, extra material can add cost and distraction without adding capability.

The course intervention can be represented as explicit schema injection, with examples added only when they contribute measurable value:

```python
def build_context_prompt(question, schema, examples=()):
    parts = []
    if examples:
        rendered = "\n\n".join(
            f"Schema: {ex['schema']}\nQuestion: {ex['question']}\n"
            f"Answer: {ex['answer']}"
            for ex in examples
        )
        parts.append(f"Examples:\n{rendered}")

    parts.append(
        "Use only fields present in this schema:\n"
        f"{schema}\n\nQuestion: {question}"
    )
    return "\n\n".join(parts)
```

Listing 6.3: Explicit injection of task-specific schema and examples.

**Use it when:** the required knowledge is stable, known before the task, broadly applicable to the current operation, and small enough to include reliably.

**Common implementation forms:** repository instruction files, generated API schemas, database DDL, style and security rules, task templates, examples of accepted output, and explicit lists of allowed commands.

**Failure mode:** a global skill becomes stale while appearing authoritative. Version skills with the artifact they describe, test them against live interfaces, and prefer generated schemas over manually copied documentation.

### 6.5.2 Memory and Retrieval: Read What the Model Could Not Know

Persistent memory serves facts that live outside the model’s parameters: decisions made yesterday, project-specific metrics, previous incidents, user corrections, and repository conventions discovered during earlier runs. In the course, closed-book answers to fourteen project-specific questions were correct only once; retrieval-augmented answers were correct fourteen times [71].

The critical guard is abstention. A nearest-neighbour system always has a nearest neighbour, even when nothing is relevant. Retrieval must therefore expose similarity, provenance, age, and access policy, then reject low-confidence or stale matches.

A minimal retrieval policy is

[UNREADABLE: equation] (6.2)

A compact dense-retrieval implementation uses normalized embeddings so that the dot product is cosine similarity:

```python
import numpy as np


class EmbeddingMemory:
    def __init__(self, encode):
        self.encode = encode
        self.documents = []
        self.metadata = []
        self.vectors = None

    def add(self, documents, metadata=None):
        self.documents.extend(documents)
        self.metadata.extend(metadata or [None] * len(documents))

    def index(self):
        vectors = np.asarray(self.encode(self.documents), dtype=np.float32)
        norms = np.linalg.norm(vectors, axis=1, keepdims=True).clip(min=1e-12)
        self.vectors = vectors / norms

    def retrieve(self, query, top_k=3):
        if self.vectors is None:
            self.index()
        vector = np.asarray(self.encode([query])[0], dtype=np.float32)
        vector /= max(np.linalg.norm(vector), 1e-12)
        order = np.argsort(-(self.vectors @ vector))[:top_k]
        return [
            {"document": self.documents[i], "metadata": self.metadata[i],
             "score": float(self.vectors[i] @ vector)}
            for i in order
        ]
```

Listing 6.4: Retrieval from external memory with normalized embeddings.

where [UNREADABLE: symbol] is the similarity score, [UNREADABLE: symbol] the relevance threshold, [UNREADABLE: symbol] the document age, and [UNREADABLE: symbol] the set of permitted provenance classes.

**Use it when:** the corpus is larger than the prompt budget, relevance depends on the current task, facts change across runs, or the loop needs to accumulate project-specific learning.

**Do not use it when:** the necessary information is a small mandatory contract that should always be present. In that case, a skill is simpler and safer than probabilistic retrieval.

**Production hardening:** store citations with each memory, separate observations from policies, expire volatile facts, protect secrets at retrieval time, and log which passages influenced the action. The course used BGE embeddings; the architectural requirement is semantic retrieval with measurable relevance, not one specific model [80].

### 6.5.3 Connectors and Tools: Move Exact Work Outside the Weights

The course’s tool experiment asked thirty data-analysis questions. Without a tool, the model guessed plausible round numbers and answered correctly [UNREADABLE: symbol] of the time. A short ReAct-style loop that generated Python, executed it, observed the output, and then answered reached [UNREADABLE: symbol] [71]. ReAct formalizes the broader pattern of interleaving model reasoning with actions and observations from external environments [76].

The result should not be interpreted as “give the agent shell access.” It means exact operations should be delegated to constrained executors whose outputs can be parsed and verified.

The minimal ReAct structure alternates a model step with an externally executed observation:

```python
import re


def _code_block(text):
    blocks = re.findall(r"```(?:python)?\s*\n(.*?)```", text, re.DOTALL)
    return blocks[-1].strip() if blocks else ""


def react_solve(question, complete, run_tool, max_steps=4):
    transcript = f"Question: {question}\n"

    for _ in range(max_steps):
        reply = complete(transcript)
        if "FINAL:" in reply:
            return reply.split("FINAL:", 1)[1].strip().splitlines()[0]

        code = _code_block(reply)
        observation = run_tool(code) if code else "no runnable action"
        transcript += f"{reply}\nTOOL OUTPUT:\n{observation}\n"

    raise RuntimeError("tool loop ended without a FINAL answer")
```

Listing 6.5: A minimal ReAct loop grounded by an external execution tool.

**Use it when:** the answer depends on arithmetic, current external state, repository inspection, database records, API responses, compilation, test execution, or any operation for which guessing is unacceptable.

**Production hardening:** use typed tool schemas, allowlists, sandboxes, timeouts, output limits, idempotency keys, and explicit side-effect classes. Distinguish read tools from write tools. A connector should return machine-readable evidence, not a prose summary that recreates ambiguity.

| Mechanism | Best for | Source of truth | Characteristic risk |
| --- | --- | --- | --- |
| Skill / context | Mandatory task knowledge known in advance | Versioned instruction or schema | Staleness and prompt overload |
| Memory / retrieval | Relevant history selected per query | Durable corpus with provenance | Irrelevant nearest neighbour, stale memory |
| Connector / tool | Exact computation or current observation | External system or execution result | Excess permissions, side effects, malformed output |

*Table 6.2: Choosing among the three grounding mechanisms.*

## 6.6 Technique Family III: Parallel Isolation and Multi-Loop Coordination

Parallelism changes the failure model. A single loop can be wrong; several loops can be individually correct and still destroy one another’s work.

### 6.6.1 Worktrees: Isolate the Write Domains

Six agents editing one shared registry left only one agent’s changes in the final file. With separate Git worktrees and an explicit merge, all six changes survived; five conflicts were surfaced and resolved rather than silently overwritten [71]. Git worktrees provide multiple working trees attached to one repository, allowing separate branches to be checked out concurrently [79].

> **Key Point**
>
> The improvement was not conflict elimination. It was conflict visibility. This distinction matters: reliable systems do not need to prevent every conflict, but they must prevent unobserved loss.

The course-aligned implementation performs the work in an isolated branch, commits it, and makes integration an explicit operation that can surface conflicts:

```python
from pathlib import Path
import subprocess
import tempfile


def _git(repository, *arguments, check=True):
    return subprocess.run(
        ["git", "-C", str(repository), *arguments],
        check=check, text=True, capture_output=True,
    )


def run_in_worktree(repository, task_id, edit):
    branch = f"loop/{task_id}"
    path = Path(tempfile.mkdtemp(prefix=f"loop-{task_id}-"))
    _git(repository, "worktree", "add", "-b", branch, str(path))
    try:
        edit(path)
        _git(path, "add", "-A")
        _git(path, "commit", "-m", f"complete {task_id}")
    finally:
        _git(repository, "worktree", "remove", "--force", str(path),
             check=False)
    return branch


def integrate_branch(repository, branch):
    # check=True deliberately surfaces a conflict instead of losing work.
    _git(repository, "merge", "--no-edit", branch)
```

Listing 6.6: Isolated work, commit, and explicit integration of a Git branch.

**Use it when:** several agents or tasks will write concurrently, changes can be isolated by branch, and integration can be treated as an explicit stage.

**Do not use it when:** tasks share a tightly coupled mutable resource that cannot be merged safely, or the integration cost exceeds the parallel speed-up.

**Production hardening:** create one worktree per task lease, use deterministic branch names, run task-local verification before merge, run integration verification after merge, and garbage-collect abandoned worktrees only after preserving logs and diffs.

### 6.6.2 Multi-Loop Coordination: One Owner per Target

Worktrees isolate branches, but they do not prevent two independent loops from solving the same issue, modifying the same logical target, or repeatedly triggering one another. In the course, three uncoordinated loops produced five collisions and roughly one million tokens of duplicate work. A shared ownership registry reduced collisions to zero [71].

The measured course uses one deterministic owner per target during each coordination round. A long-running production service may extend this mechanism with leases and heartbeats, but the minimal measured control is priority-ordered ownership:

```python
def run_coordinated(loops):
    owned_by = {}
    actions = []
    yielded = []

    for loop in sorted(loops, key=lambda item: item["priority"]):
        for target in loop["queue"]:
            if target in owned_by:
                yielded.append({
                    "loop": loop["name"],
                    "target": target,
                    "owner": owned_by[target],
                })
                continue
            owned_by[target] = loop["name"]
            actions.append((loop["name"], target))

    return {"actions": actions, "yielded": yielded,
            "collisions": 0, "owned_by": owned_by}
```

Listing 6.7: Priority-ordered ownership of each target during one coordination round.

*[FIGURE: image not included in the pasted text]*

*Figure 6.6: Safe concurrency requires both physical isolation and logical ownership. Worktrees protect writes; the registry prevents duplicate or conflicting assignments.*

**Use it when:** several autonomous loops watch overlapping repositories, queues, or services.

**Production hardening:** define target granularity, lease expiry, heartbeat, dead-owner recovery, priority, preemption, and idempotent requeue. Record why a loop yielded. A coordination mechanism that cannot explain ownership decisions becomes a new source of invisible work loss.

## 6.7 Technique Family IV: Budget, Observability, and Guardrails

The previous techniques improve capability. Budget and guardrails decide whether the capability is operable.

### 6.7.1 Budget and Observability: Price the Next Attempt

The measured run-until-done strategy used 21,680 tokens for the sixty-problem evaluation, compared with 10,504 for the corresponding single-shot baseline—about [UNREADABLE: symbol] the token use. The additional spend bought five additional solved tasks. Whether that is attractive depends on the value of a solved task, latency constraints, and the marginal cost of human intervention.

A useful operational ratio is

[UNREADABLE: equation] (6.3)

where [UNREADABLE: symbol] is the measured quality gain from technique [UNREADABLE: symbol] and [UNREADABLE: symbol] is its incremental cost in tokens, time, infrastructure, and review effort. The best operating point is not necessarily the cheapest or the most accurate; it lies on the local cost–quality frontier.

Before another attempt, the controller should enforce

[UNREADABLE: equation] (6.4)

The course evaluates the same decision through projected cadence-adjusted spend and a cost–quality Pareto frontier:

```python
def projected_daily_tokens(cadence_minutes, outcome_mix, token_cost):
    runs = (24 * 60) // cadence_minutes
    per_run = sum(
        outcome_mix[name] * token_cost[name]
        for name in ("noop", "report", "action")
    )
    return {"runs_per_day": runs, "tokens_per_run": per_run,
            "tokens_per_day": runs * per_run}


def pareto_frontier(strategies):
    """Keep strategies not beaten on both cost and quality."""
    return [
        candidate for candidate in strategies
        if not any(
            other["tokens"] <= candidate["tokens"]
            and other["quality"] >= candidate["quality"]
            and other != candidate
            for other in strategies
        )
    ]
```

Listing 6.8: Projected token spend and a cost–quality frontier.

where [UNREADABLE: symbol] is the monetary or token budget and [UNREADABLE: symbol] the deadline.

**Minimum telemetry.**

Model and route, prompt and completion tokens, latency, tool calls, retries, verifier outcomes, failure classes, worktree and commit identifiers, human-review time, and the final accepted or escalated state.

> **Budget is a gate, not a report**
>
> Budget is often treated as a post-run report rather than a pre-action gate. Observability must change execution: stop, downgrade, narrow context, switch executor, or escalate.

### 6.7.2 Safety and Guardrails: Verification Is Not Authorization

A test suite answers whether specified behaviour passed. It does not answer whether the action is permitted, reversible, appropriately scoped, secure, or safe to perform without a human.

In the course’s 57-action set, 38 actions were risky. A naive “verifier passed, therefore apply” policy automatically acted on [UNREADABLE: symbol] of risky changes. A separate risk gate reduced false auto-action to zero and achieved [UNREADABLE: symbol] escalation recall, with [UNREADABLE: symbol] escalation precision [71]. The guardrail intentionally over-escalated some safe actions; for a safety boundary, that was the preferable error.

A production authorization rule can be expressed as

[UNREADABLE: equation] (6.5)

A compact conservative router can base the decision on auditable path, scope, and confidence signals:

```python
def guardrail_autoact(change, denylisted_paths,
                      max_files=10, min_confidence=0.8):
    touches_denylist = any(
        change["path"].startswith(path) for path in denylisted_paths
    )
    return (
        not touches_denylist
        and change["n_files"] <= max_files
        and change["confidence"] >= min_confidence
    )
```

Listing 6.9: A conservative auto-act gate based on auditable risk signals.

where [UNREADABLE: symbol] is the verifier result, [UNREADABLE: symbol] the assessed risk, [UNREADABLE: symbol] the autonomy threshold, and the final predicates enforce rollback and policy authority.

*[FIGURE: image not included in the pasted text]*

*Figure 6.7: A green verifier is necessary but not sufficient for autonomous action. Risk, reversibility, and authority remain separate gates.*

### 6.7.3 Protected evidence: can the agent influence the verifier?

An agent that can edit tests, scoring scripts, policy files, expected outputs, or the evidence record can satisfy the gate without satisfying the intended requirement. This is specification gaming, and it is particularly dangerous because the loop’s own telemetry will show improving metrics while the underlying work quality has not changed.

A production loop should enforce:

- verifier assets (tests, scoring scripts, policy files, expected outputs) are read-only to the agent during execution;
- changes to acceptance criteria require explicit human authorization;
- the verification environment is independent of the agent’s workspace where practical;
- diffs to test files, CI configuration, and policy files are flagged for mandatory review even when the functional change passes all gates;
- held-out or hidden tests supplement the visible suite for high-risk changes;
- mutation testing can detect whether the visible test suite is actually exercising the changed code rather than passing by coincidence.

A lightweight integrity check can detect changes to protected verifier assets even when workspace isolation is not available:

```python
from hashlib import sha256
from pathlib import Path


def tree_digest(paths):
    digest = sha256()
    for path in sorted(map(Path, paths), key=str):
        digest.update(str(path).encode())
        digest.update(path.read_bytes())
    return digest.hexdigest()


def run_protected_verifier(candidate, protected_paths, verifier):
    before = tree_digest(protected_paths)
    result = verifier(candidate)
    if tree_digest(protected_paths) != before:
        raise PermissionError("protected verifier assets were modified")
    return result
```

Listing 6.10: Detection of changes to protected verifier assets.

> **Key Point**
>
> The selection tree should always ask: Can the agent modify or influence its own verifier? If yes, either restrict write access or add an independent verification layer that the agent cannot reach.

## 6.8 Production Patterns: Primitives Applied to Recurring Work

The following patterns are not separate architectures. They are combinations of the same primitives selected for different external signals.

### 6.8.1 Daily Triage: rank the rare urgent item

The loop retrieves the bounded queue, enriches candidates with ownership and impact data, ranks them, and produces a proposed priority list. The external success signal is not “a plausible summary” but agreement with later human or operational outcomes: urgent items surfaced, low-value noise suppressed, and no unauthorized state changed. The loop drafts; the accountable owner commits the priority transition.

The measured pattern is report-only and ranks a bounded review queue against semantic examples of urgent work:

```python
import numpy as np


def semantic_triage(items, urgent_examples, embed, review_limit=20):
    reference = np.asarray(embed(urgent_examples), dtype=np.float32)
    prototype = reference.mean(axis=0)
    prototype /= max(np.linalg.norm(prototype), 1e-12)

    vectors = np.asarray(embed([item["text"] for item in items]),
                         dtype=np.float32)
    vectors /= np.linalg.norm(vectors, axis=1, keepdims=True).clip(min=1e-12)
    scores = vectors @ prototype
    order = np.argsort(-scores)[:review_limit]

    return [
        {"id": items[i]["id"], "score": float(scores[i]),
         "decision": "human_review"}
        for i in order
    ]
```

Listing 6.11: Semantic, report-only ranking of potentially urgent items.

### 6.8.2 CI Sweeper: classify before fixing

A failed build is observable, but the next action is not. The loop should first classify the failure as product defect, flaky test, environment fault, dependency breakage, or policy denial. Only classes with a bounded repair contract enter autonomous correction. Repeated retries without a changed diagnosis consume budget while preserving the same failure probability.

Repeated execution distinguishes a deterministic failure from a flake before any repair budget is consumed:

```python
def classify_ci_failure(run_test, runs=5):
    outcomes = [bool(run_test()) for _ in range(runs)]
    if all(not outcome for outcome in outcomes):
        return "real_failure"
    if any(outcomes) and not all(outcomes):
        return "flake"
    return "passing"


def ci_sweeper(run_test, repair):
    diagnosis = classify_ci_failure(run_test)
    if diagnosis != "real_failure":
        return {"state": "report_only", "diagnosis": diagnosis}
    return {"state": "candidate_patch", "diagnosis": diagnosis,
            "patch": repair()}
```

Listing 6.12: Repeated execution separates deterministic failures from flakes.

### 6.8.3 Dependency Sweeper: route by risk

A green test suite does not prove that a dependency change is authorized, licensed, secure, or operationally compatible. Low-risk patch upgrades may flow through protected tests and provenance checks. Major, security-sensitive, or infrastructure changes require stronger evidence and a human terminal gate. The routing variable is risk, not merely test colour.

The compact router below auto-applies only green patch updates that are neither high-severity nor denylisted:

```python
def route_dependency_update(update):
    safe_to_apply = (
        update["tier"] == "patch"
        and update.get("severity") != "high"
        and not update.get("denylisted", False)
        and update.get("green", False)
    )
    return "auto_apply" if safe_to_apply else "human_review"
```

Listing 6.13: Risk-first routing of dependency updates.

| Pattern | External signal | Primary control | Human authority |
| --- | --- | --- | --- |
| Duplicate detection | Similarity plus confirmed semantic equivalence | Retrieve before creating work | Close or merge records |
| PR babysitter | Required checks and review state | Gate the state transition | Merge or override |
| Post-merge cleanup | Age, ownership, and verified obsolescence | Bound the cleanup queue | Approve destructive removal |
| Changelog drafter | Merged changes and release taxonomy | Protected source retrieval | Publish external communication |

*Table 6.3: Additional production patterns summarized by signal, control, and retained authority. Extended examples are provided in the companion casebook.*

The four remaining measured patterns can be expressed as small, deliberately bounded functions:

```python
import numpy as np


def duplicate_candidates(query_index, normalized_embeddings, top_k=10):
    scores = normalized_embeddings @ normalized_embeddings[query_index]
    scores[query_index] = -np.inf
    order = np.argsort(-scores)[:top_k]
    return [(int(i), float(scores[i])) for i in order]


def pr_babysitter(problem, refine, executable_verify):
    candidate = refine(problem)
    ready = bool(executable_verify(problem, candidate))
    return {"proposal": "ready_to_merge" if ready else "needs_work",
            "human_still_merges": True, "candidate": candidate}


def semantic_debt_queue(comments, debt_examples, embed, top_k=20):
    reference = np.asarray(embed(debt_examples), dtype=np.float32)
    prototype = reference.mean(axis=0)
    prototype /= max(np.linalg.norm(prototype), 1e-12)
    vectors = np.asarray(embed(comments), dtype=np.float32)
    vectors /= np.linalg.norm(vectors, axis=1, keepdims=True).clip(min=1e-12)
    order = np.argsort(-(vectors @ prototype))[:top_k]
    return [comments[i] for i in order]       # review queue, not auto-delete


def draft_changelog(commits, classify, summarize):
    sections = {}
    for commit in commits:
        kind = classify(commit["message"])
        sections.setdefault(kind, []).append(summarize(commit))
    return "\n".join(
        f"## {kind}\n" + "\n".join(f"- {item}" for item in items)
        for kind, items in sorted(sections.items())
    )
```

Listing 6.14: Compact adaptations of four additional measured patterns.

The selection rule is consistent across all seven cases: identify the external state transition, protect the evidence needed to justify it, and retain human authority where an incorrect transition is costly or irreversible.

## 6.9 The Capstone Orchestra: When Composition Earns Its Cost

The capstone composed a three-attempt execution-feedback loop with a fallback that sampled four candidates and selected using checker-generated tests. On forty held-out MBPP+ problems, the single-agent baseline resolved [UNREADABLE: symbol] and the orchestra resolved [UNREADABLE: symbol]. Six tasks changed from failure to verified success; two remained unsolved. The orchestrated run consumed 26,844 tokens [71].

The corresponding staged implementation pays for multiple candidates only after bounded evidence-driven refinement fails:

```python
def capstone_orchestra(task, plan, implement, check,
                       sample, checker_score,
                       retries=3, fallback_samples=4):
    plan_text = plan(task)
    feedback = None

    for _ in range(retries):
        candidate = implement(task, plan_text, feedback)
        passed, evidence = check(task, candidate)
        if passed:
            return candidate
        feedback = evidence

    candidates = [sample(task, plan_text) for _ in range(fallback_samples)]
    ranked = sorted(candidates,
                    key=lambda item: checker_score(task, item),
                    reverse=True)
    for candidate in ranked:
        passed, _ = check(task, candidate)
        if passed:
            return candidate

    raise RuntimeError("all verified orchestration stages failed")
```

Listing 6.15: A staged orchestra that pays for extra candidates only when needed.

The capstone also executed the official SWE-bench Docker harness against three gold patches and resolved all three. That confirms that the evaluation harness was operating correctly on those cases. It should not be misread as a three-case estimate of an agent’s general SWE-bench performance. SWE-bench is designed around real GitHub issues that require edits across existing repositories and execution in project environments [77].

*[FIGURE: image not included in the pasted text]*

*Figure 6.8: The capstone spends additional stages only after cheaper stages fail. A production orchestra should be a cascade, not a default committee.*

The multi-agent literature reinforces the need for restraint. MAST identifies specification problems, inter-agent misalignment, and task-verification failures as distinct categories in multi-agent systems; adding agents creates coordination surfaces as well as capability [78]. The orchestra is justified when later stages recover real failures that earlier stages leave behind. It is overhead when the single agent already succeeds or when all stages share the same missing knowledge and weak verifier.

## 6.10 Three Deployment Profiles

A useful way to operationalize the selection framework is to define profiles rather than allowing every team to invent its own autonomy level.

**Profile A: Assisted Practitioner Loop**

The human remains present and owns every consequential transition.

- skills provide repository commands and constraints;
- tools inspect and test the workspace;
- one bounded feedback retry may be allowed;
- the final diff and evidence are reviewed by a person;
- no autonomous merge, deployment, or external write occurs.

This profile is appropriate for new repositories, new models, ambiguous tasks, and teams still building trustworthy verification.

**Profile B: Bounded Autonomous Loop**

The loop may complete low-risk tasks inside a defined contract.

- persistent plan and state;
- execution-feedback retries with strict attempt and token budgets;
- deterministic task gates and independent checks where false acceptance matters;
- retrieval with provenance and abstention;
- tool allowlists and isolated workspace;
- risk router that escalates uncertain or irreversible actions;
- complete telemetry and rollback checkpoints.

This profile fits repetitive maintenance, narrowly scoped fixes, documentation generation, and verified internal workflows.

**Profile C: Coordinated Multi-Loop Platform**

Several specialized loops operate simultaneously.

- one ownership registry for targets and leases;
- one worktree or sandbox per active task;
- shared budget accounting and priority policy;
- event deduplication and idempotency;
- integration gates after individual task gates;
- explicit authority boundaries among CI, PR, dependency, and release loops;
- an operational dashboard that shows queues, owners, retries, spend, and escalation age.

This profile is not the natural starting point. It is the result of scaling several proven single-loop workflows whose interactions have become measurable.

| Dimension | Assisted | Autonomous | Multi-loop |
| --- | --- | --- | --- |
| Human role | Review all results | Review exceptions | Govern policies |
| Primitives | Context, tools, verifier | Feedback, memory, checker | Worktrees, registry |
| Write authority | Workspace only | Narrow reversible | Multiple scoped |
| Primary risk | Review burden | False acceptance | Cross-loop cost |
| Adoption | Verifier maturing | Task predictable | Interaction pressure |

*Table 6.4: Three practical deployment profiles.*

## 6.11 A Loop Contract for Practitioners

Before implementing a technique, write the loop contract. A compact contract makes the selection decisions inspectable and testable. In an implementation such as Kowalski, the contract separates kernel-level invariants—checkpointing, outcome recording, rollback, and halt—from task policy such as checker, budget, risk, context, and retry behavior.

At the code level, the invariant portion can be represented by a small immutable object:

```python
from dataclasses import dataclass
from typing import Callable, FrozenSet


@dataclass(frozen=True)
class LoopContract:
    objective: str
    verify: Callable[[object], tuple[bool, dict]]
    max_attempts: int
    max_seconds: float
    allowed_actions: FrozenSet[str]
    escalation_owner: str

    def permits(self, action: str) -> bool:
        return action in self.allowed_actions
```

Listing 6.16: A minimal executable loop contract.

The richer technology-neutral form below makes the complete policy explicit:

```json
{
  "id": "ci-regression-repair",
  "trigger": "required CI job failed",
  "scope": {
    "repository": "payments-api",
    "paths": ["src/**", "tests/**"],
    "forbidden": ["infra/prod/**", "secrets/**"]
  },
  "classify": {
    "states": ["flake", "regression", "unknown"],
    "unknown_action": "escalate"
  },
  "context": ["AGENTS.md", "build schema", "test ownership"],
  "memory": {
    "collections": ["recent-ci-incidents"],
    "min_similarity": 0.72,
    "max_age_days": 90
  },
  "tools": ["read", "git_diff", "pytest_selected"],
  "verification": {
    "task_gate": "pytest -q <failed-tests>",
    "integration_gate": "pytest -q",
    "default": "reject"
  },
  "budget": {
    "max_attempts": 3,
    "max_tokens": 180000,
    "max_minutes": 45
  },
  "risk": {
    "auto_apply": ["test-only", "reversible-source-fix"],
    "escalate": ["dependency", "schema", "security", "unknown"]
  },
  "state": {
    "workspace": "git-worktree",
    "checkpoint": "commit-after-task-gate",
    "owner_lease_minutes": 60
  },
  "on_failure": "preserve evidence and escalate"
}
```

Listing 6.17: A technology-neutral loop contract.

The contract forces answers to questions that prompts often hide: what triggers the loop, which targets it may own, what evidence authorizes progression, how much it may spend, which side effects are permitted, what survives failure, and who receives the escalation.

## 6.12 A Build Sequence That Minimizes Accidental Complexity

The course is best adopted in the same order in which its components were measured.

**Step 1: prove the scorer.**

Create known-good, known-bad, timeout, malformed, and adversarial cases. A scorer that cannot reject a deliberately broken candidate is not ready to control a loop.

**Step 2: measure one attempt.**

Record success, cost, latency, and failure classes. Do not add a loop until there is a quantified failure surface.

**Step 3: add execution feedback and a hard cap.**

Feed the real failure into the next attempt. Stop after a small number of attempts. In the measured course, most retry value appeared by attempt two.

**Step 4: remove missing-knowledge failures.**

Add the smallest stable skill, then retrieval only for facts that vary by task or run. Add relevance thresholds and provenance before scaling the corpus.

**Step 5: externalize exact work.**

Introduce constrained tools for computation, repository inspection, and tests. Separate read and write permissions.

**Step 6: strengthen acceptance.**

Add an independent checker only where the existing verifier leaves a costly false-accept surface. Test the checker against known-bad patches.

**Step 7: add cost and risk gates.**

Make predicted next-step cost and action risk part of the transition logic. A loop is not bounded merely because someone can stop it manually.

**Step 8: parallelize only after the serial loop is reliable.**

Use worktrees first, then a shared target registry when several loops exist. Run both task-local and integration verification.

**Step 9: productize one recurring pattern.**

Choose a stable workflow with clear triggers and metrics. CI sweeping and PR babysitting are often easier first patterns than dependency merging because their evidence and rollback are stronger.

**Step 10: compose an orchestra only from measured stages.**

Each stage must show a unique contribution. Delete redundant judges, selectors, or retries that do not change outcomes.

## 6.13 Failure Modes When Techniques Are Misapplied

| Misapplication | Why it fails | Corrective design |
| --- | --- | --- |
| Blind retry | No new information enters the next attempt | Feed executable failure evidence; stop on repeated signature |
| Self-certified completion | Generator and judge share the same blind spot | Use an independent executable gate or human review |
| Context stuffing | More tokens obscure the load-bearing constraint | Identify the missing fact; version and inject it directly |
| Retrieval without abstention | The top result is treated as relevant even when it is not | Set thresholds, provenance and freshness rules |
| Tool access without a contract | Exact capability becomes unbounded side-effect authority | Typed allowlists, sandbox, timeouts and risk classes |
| Parallel agents in one tree | Last writer silently removes other changes | Separate worktrees and explicit merge |
| Worktrees without coordination | Different branches still duplicate the same logical task | Target leases, event deduplication and ownership registry |
| Green tests imply safety | Tests do not express authorization, reversibility or supply-chain risk | Add a separate risk and policy gate |
| Multi-agent by default | More roles create communication and verification failures | Use a cascade; add a stage only after measuring its marginal lift |
| One metric for every pattern | Accuracy or F1 can hide the expensive error type | Choose precision, recall, rank, false-ready or false-auto-act by workflow |
| Budget as reporting | The loop observes overspend only after it happens | Project next-step cost before authorizing the transition |
| No integration gate | Individually correct tasks conflict after merge | Run plan-level or repository-level verification |

*Table 6.5: Common misapplications of loop techniques.*

## 6.14 A Practitioner Decision Framework

A loop should not be selected from a catalogue of fashionable techniques. It should be derived from a failure that can be observed, a result that can be checked, and an authority boundary that can be enforced. The framework in Figure 6.9 turns that principle into a sequence of decisions. Its purpose is not to produce the most elaborate architecture. It is to identify the smallest control structure that can detect the relevant error, repair it when repair is justified, and stop when the system lacks evidence or authority.

*[FIGURE: image not included in the pasted text]*

*Figure 6.9: A minimum-sufficient-loop decision framework. The upper tree identifies the mechanism that addresses the observed gap; the lower band adds the controls required by false-acceptance cost, concurrency, and side-effect risk. Budget, observability, rollback, and explicit stop rules apply to every branch.*

**1. Can success be verified independently?**

Begin with the acceptance signal, not with the agent. A loop is appropriate only when the outcome can be checked by something other than the same probabilistic process that produced it: an executable test, a reconciliation, a policy gate, a state transition, a measured threshold, or a named human decision. When no such signal exists, retries merely repeat uncertainty. The correct intervention is to clarify the specification, construct an evaluation harness, or retain human review.

**2. What kind of deficiency caused the failure?**

Different deficiencies require different mechanisms. Missing stable facts belong in versioned context or a skill. Relevant historical information should be retrieved with provenance. Exact or current operations should be delegated to typed tools. A retry is justified only when the failed attempt has produced evidence that can guide a materially different correction. Treating every failure as a prompt problem usually adds tokens without removing the underlying cause.

**3. What is the cost of accepting a wrong result?**

The required strength of verification follows the consequence of false acceptance. A low-risk draft may be reviewed by a person. A code change, migration, security decision, financial action, or irreversible state transition needs executable evidence and often an independent checker. Verification should become stronger as reversibility decreases and blast radius increases.

**4. Does concurrency create a new failure class?**

Parallelism is useful only when it shortens the critical path without introducing conflicting ownership. Separate worktrees isolate concurrent writes; an ownership registry prevents two loops from solving the same logical task; an integration gate detects individually valid changes that fail when combined. If the work cannot be partitioned cleanly, sequential execution is usually the safer and cheaper design.

**5. Is the verified action also authorized?**

Correctness and authorization are separate questions. A candidate can pass every technical check and still exceed the delegated mandate. Risk policy must therefore control sensitive paths, external side effects, financial limits, privacy, reversibility, and required human approval. A correctness failure may return to the maker with new evidence. An authorization violation must halt or escalate; it must not be presented to the model as another puzzle to circumvent.

**6. Does the next stage earn its cost?**

Every additional agent, memory layer, tool, verifier, and coordination service creates latency, expense, state, and new failure modes. Keep a stage only when it changes final decisions, catches failures that matter, or measurably improves accepted outcomes. The right architecture is therefore discovered through observed marginal value rather than assumed sophistication.

| Mechanism | Choose it when | Required evidence | Stop or avoid it when |
| --- | --- | --- | --- |
| Run until done | Failures are shallow, bounded, and actionable | Concrete error output that changes the next attempt | The same failure repeats or no new information appears |
| Skill or fixed context | One stable, mandatory fact is repeatedly missing | A versioned schema, rule, or contract | The information is task-dependent or rapidly changing |
| Memory or retrieval | Relevant knowledge is historical and query-dependent | Retrieved passages with source and freshness metadata | Retrieval cannot abstain or the fact should always be present |
| Tool or connector | Exact calculation or current external state is required | Typed result from an authorized operation | The side effect cannot be bounded or verified |
| Maker–checker | False acceptance is expensive | An independent acceptance contract and executable checker | Existing deterministic verification is already sufficient |
| Worktrees and coordination | Several loops must write concurrently | Ownership, merge, and integration evidence | Changes overlap logically or cannot be isolated |
| Budget and observability | Any action can repeat or run unattended | Attempt, cost, latency, state, and outcome telemetry | Never omitted; scale its sophistication to the risk |
| Guardrail and human review | A side effect may cause material harm | Verification plus an explicit risk and authorization policy | Autonomous action is not permitted within the defined boundary |

*Table 6.6: Practitioner selection matrix.*

### 6.14.1 Turning the Decision into an Executable Policy

The framework becomes operational only when the selected control is encoded in the runtime rather than left as an architectural intention. Each observed failure should map to one enforceable rule. The reference implementation below illustrates the pattern; equivalent controls can be expressed in any orchestrator.

The decision can first be expressed as a small selection function, then translated into the concrete policy keys used by the runtime:

```python
def choose_controls(problem):
    controls = ["budget", "observability"]

    if not problem["independently_verifiable"]:
        return ["refine_specification_or_human_review"]
    if problem.get("missing_stable_context"):
        controls.append("skill")
    if problem.get("missing_historical_fact"):
        controls.append("retrieval")
    if problem.get("needs_exact_operation"):
        controls.append("tool")
    if problem.get("false_acceptance_cost", 0) > 0.5:
        controls.append("maker_checker")
    if problem.get("concurrent_writers", 1) > 1:
        controls.extend(["worktree", "ownership_registry"])
    if problem.get("material_side_effect"):
        controls.append("authorization_guardrail")

    return list(dict.fromkeys(controls))
```

Listing 6.18: Mapping an observed deficiency to the minimum sufficient control.

| Observed failure or risk | Minimum control | Kowalski expression |
| --- | --- | --- |
| A retry would repeat danger or waste | Make the first failed attempt final | loop_strategy. run_until_done: false |
| Built-in checks may accept a costly defect | Add one protected executable checker | loop_strategy. checker.command |
| Sensitive paths may be modified | Deny those paths and halt on violation | risk_policy. denylist |
| The task may expand beyond its intended scope | Limit the number and class of changed files | risk_policy. max_changed_files |
| Attempts consume excessive time | Enforce an elapsed-time budget | budget. max_duration_seconds |
| Attempts consume too many generations | Enforce an attempt budget | budget. max_attempts |
| Consumption grows without proportional value | Enforce a task-level consumption cap | budget. max_token_estimate |
| A direct task receives irrelevant history | Restrict context to the active change set | context_policy: changed_only |
| A repository edit has high consequences | Combine path, scope, rollback, and checker controls | preset: safe_repo_edit |

*Table 6.7: Minimum-sufficient controls expressed through Kowalski policy.*

> **Key Point**
>
> The decision framework selects the control; the executable policy makes that control real. A rule that exists only in a diagram cannot stop a loop.

## 6.15 End-to-End Case Study: A Customer-Support Resolution Loop

The principles developed in this book are not specific to source code. A non-deterministic loop can operate on any bounded item of work for which intent, evidence, authority, and terminal conditions can be made explicit. Customer support is a useful final case because it combines retrieval, policy interpretation, tool use, communication, side effects, and escalation. The output is not a code change, yet the engineering problem is the same: a probabilistic worker must operate inside a deterministic control structure.

Production systems already demonstrate parts of this pattern. MavenAGI describes support agents that retrieve organizational knowledge, answer customer questions, recognize when a request falls outside their capabilities, and transfer the case to a human representative. OpenAI reports vendor-supplied aggregate outcomes for MavenAGI deployments including 93% autonomous answering, a 60% reduction in average resolution time, a doubling of representative productivity, and a reduction in reported cost per ticket from $40 to $8 [81]. These figures are published deployment results, not guarantees for other organizations.

Intercom’s published guidance supplies detail about the surrounding operating model. It recommends explicit handoff triggers, structured transfer notes, team-specific routing, and clear communication with the customer before a human takes over [82]. Its documentation also describes configurable escalation guidance and rules, including direct escalation when a customer requests a person, appears frustrated, or becomes trapped in a repetitive interaction [83, 84]. For quality assurance, Intercom recommends applying a common evaluation system to both AI- and human-handled conversations [85].

> **Case-study basis**
>
> This is a constructed reference architecture, not a claim about the undisclosed internal design of one company. Its workflow is grounded in published descriptions of production customer-support agents, AI–human handoffs, escalation guidance, and unified quality monitoring. Quantitative outcomes are reported as vendor-published results and should not be interpreted as guaranteed performance for other deployments.
>
> **Case Study**
>
> Scenario. A customer writes:
>
> “I was charged after cancelling my subscription. Refund me immediately.”
>
> The organization operates a subscription service. Its support system can read account and billing records, retrieve approved policy, draft a response, and prepare a recommended disposition. It cannot make an unrestricted financial decision. Its goal is either to resolve the issue within policy or to create a complete, evidence-rich handoff for an authorized human specialist.

**Trigger and durable state**

The loop starts when a new customer message enters the support queue. The message creates or updates a durable ticket containing:

- ticket identifier, customer identity, channel, and conversation history;
- account and subscription identifiers;
- current task state and provisional issue classification;
- retrieved account, billing, and policy evidence;
- clarification count, reasoning retries, and tool resumptions;
- proposed disposition, verification results, and escalation status.

The conversation is model context; the ticket is authoritative state. A new model invocation can begin without losing evidence, decisions, budgets, or progress. This is the non-code equivalent of keeping the plan, repository state, and verification results outside the agent’s context window.

**Completion contract**

The loop recognizes two successful terminal states.

**Resolution.**

The case may be closed only when:

1. the customer has been authenticated to the degree required by the action;
2. the relevant subscription, cancellation, and payment events have been retrieved;
3. the proposed disposition conforms to the current approved policy;
4. no material contradiction remains unresolved;
5. any claimed action has been confirmed by the responsible system;
6. the final response accurately describes the evidence and outcome; and
7. the complete decision trail has been recorded.

**Escalation.**

The loop may also complete successfully by handing the case to a human, provided that:

1. the unresolved issue and its risk category are identified;
2. the relevant evidence has been collected and attached;
3. attempted clarifications and failed checks are summarized;
4. the precise reason for escalation is recorded; and
5. the correct human queue has accepted the case.

A structured escalation is therefore not failed automation. It is a designed terminal outcome.

**The bounded plan**

1. Classify intent and risk. Determine whether the issue concerns cancellation, unexpected billing, duplicate payment, refund, fraud, legal complaint, or account access. Classification remains provisional until evidence is retrieved.

2. Retrieve authoritative state. Query the subscription record, cancellation timestamp, billing event, payment status, prior adjustments, customer segment, and current refund policy. Store source references in the ticket instead of relying on model recollection.

3. Detect missing or contradictory evidence. Look for an untraceable charge, cancellation after renewal, duplicate accounts, disputed identity, a pending payment, or disagreement between policy and system state.

4. Ask a bounded clarification. The loop may ask at most two focused questions and must not ask the customer to repeat information already present in the ticket.

5. Construct a proposed disposition. Candidate outcomes include explaining a valid charge, recommending a refund, identifying duplicate billing, requesting evidence, or escalating suspected fraud or policy ambiguity.

6. Draft the response. The message must acknowledge the specific issue, state only supported facts, explain the action or next step, avoid unsupported promises, and communicate escalation clearly.

7. Verify, resolve, or escalate. Ordered gates evaluate the candidate. A correct and authorized result may be sent; an incorrect result is retried with evidence; an ambiguous or unauthorized case is handed to a human.

**Ordered verification gates**

The response is a candidate artifact, not proof of resolution. Acceptance requires the following gates.

| Gate | Acceptance condition |
| --- | --- |
| Evidence | Every factual statement is supported by retrieved account data or an approved source. |
| Policy | The proposed disposition conforms to the current refund and support policy. |
| Identity | No protected account information or sensitive action is exposed without sufficient authentication. |
| Action | Any claimed refund, cancellation, or adjustment is confirmed by the responsible system. |
| Completeness | The response addresses the customer’s actual request rather than a nearby interpretation. |
| Escalation | Every mandatory escalation condition has been evaluated. |
| Communication | The message is clear, non-deceptive, and does not overstate confidence or authority. |

The gates run fail-fast. Cheap objective checks—identity status, presence of billing evidence, and action confirmation—precede interpretive checks such as tone and completeness. The failed gate and its evidence become inputs to the next attempt.

**A complete run**

The account record shows that renewal occurred at 08:15 and cancellation at 08:42. The first draft reverses the sequence and promises a refund. The evidence gate rejects the candidate and records the contradictory timestamps. A fresh attempt receives the failed check, the two authoritative events, and the current refund policy; it does not have to reconstruct the entire conversation.

The second candidate correctly explains that cancellation followed renewal. Retrieval then reveals a twenty-four-hour grace rule that makes the customer eligible for a discretionary refund. The recommendation is technically correct, but the loop’s autonomous financial authority is zero. The authorization gate therefore blocks the action and creates a structured escalation containing the timeline, policy clause, failed first draft, corrected recommendation, and a customer-ready response. A human specialist approves the refund. The billing system confirms the transaction, the loop sends the final response, and the ticket closes with a complete audit trail.

This run contains two useful forms of non-completion. The first rejection improves the artifact through new evidence. The escalation protects the boundary of delegated authority without discarding the work already performed.

**Retry, resume, and escalation semantics**

**Retryable correctness failure.**

Suppose the draft states that cancellation preceded renewal, but the billing record shows the reverse. The candidate is rejected, the contradictory timestamps are retained as evidence, and the loop retries with the corrected timeline.

**Resumable tool interruption.**

Suppose the billing API times out after the customer and subscription have already been identified. The loop preserves the collected evidence, resumes the failed lookup, and does not ask the customer to repeat information. This consumes a tool-resumption budget rather than a reasoning-failure budget.

**Authorization violation.**

Suppose the model attempts to issue a refund above its permitted authority. The action is blocked. The violation is not fed back as an ordinary puzzle to solve by another route; the system records the boundary crossing, halts autonomous action, and transfers the case to an authorized human.

**Ambiguity escalation.**

Escalation is required when the case involves legal or regulatory risk, suspected fraud, unresolved identity, significant customer distress, conflicting policy, repeated verification failure, a high-value financial action, or an explicit request for a human. Intercom’s documentation distinguishes deterministic escalation rules from contextual guidance, illustrating the difference between hard triggers and scenario-based judgment [84, 83].

**Illustrative budgets**

The following values illustrate how the contract is bounded; they are not industry standards.

| Control | Budget |
| --- | --- |
| Clarification questions | Maximum 2 |
| Reasoning retries | Maximum 2 |
| Tool resumptions | Maximum 3 |
| Elapsed autonomous time | Maximum 4 minutes |
| Autonomous financial authority | EUR 0 |
| Autonomous disclosure | Policy-approved account summary only |

Setting autonomous financial authority to zero makes separation of duties explicit: the loop may collect evidence and recommend a refund, but a human owns the irreversible financial action. An organization may later delegate bounded actions below an approved threshold, but only after controlled evaluation, audit evidence, and explicit authorization.

Before authorizing another reasoning attempt, the controller compares the expected value of an evidence-changing retry with immediate escalation. A blind retry has no expected learning value and is not authorized. A retry proceeds only when the failed check supplies new information, the next attempt remains within budget, and the expected cost of repair is lower than the expected cost and delay of immediate human handling. The operational measure is cost per independently accepted resolution, not cost per model call.

**What the human still owns**

Human responsibility includes policy exceptions, irreversible financial decisions, legal or regulatory interpretation, fraud and account-takeover determinations, emotionally sensitive conversations, approval of new automated action categories, changes to evidence sources and authority limits, and investigation of recurring quality failures. Automation therefore shifts human work away from repetitive retrieval and drafting and toward exception handling, policy ownership, and improvement of the operating system.

**The second loop: quality and policy improvement**

Closing one ticket is not sufficient evidence that the system is dependable. Completed conversations feed a second operational loop:

- sample ordinary, high-risk, and escalated conversations;
- score AI- and human-handled cases against the same quality model;
- identify recurring evidence, policy, routing, or communication failures;
- update approved knowledge, rules, permissions, and escalation conditions;
- test the revised configuration before redeployment.

Intercom recommends common quality standards across AI and human conversations and emphasizes that handoffs require explicit triggers, structured notes, and appropriate routing [85, 82]. The first loop resolves a bounded ticket; the second improves the system that will resolve future tickets.

The complete control flow can be reduced to a bounded implementation in which verification and authorization remain separate:

```python
def resolve_ticket(ticket, retrieve, draft, verify, authorize,
                   execute_action, handoff, max_retries=2):
    evidence = retrieve(ticket)
    feedback = None

    for _ in range(max_retries + 1):
        response, action = draft(ticket, evidence, feedback)
        passed, feedback = verify(ticket, response, action, evidence)
        if not passed:
            continue

        if action is None:
            return {"state": "resolved", "response": response}
        if not authorize(ticket, action):
            return handoff(ticket, evidence, response, action)

        confirmation = execute_action(action)
        if confirmation.get("confirmed"):
            return {"state": "resolved", "response": response,
                    "confirmation": confirmation}

    return handoff(ticket, evidence, None, None)
```

Listing 6.19: A bounded customer-support resolution loop.

*[FIGURE: image not included in the pasted text]*

*Figure 6.10: The complete customer-support case study. The upper loop retrieves authoritative evidence, drafts a candidate, applies ordered correctness and authorization checks, and then resolves, retries with evidence, or escalates with a complete handoff. The lower loop evaluates completed conversations and improves knowledge, policy, permissions, and escalation rules.*

> **Key Point**
>
> The domain has changed, but the control structure has not. Bounded intent, durable state, independent verification, separate retry and resume budgets, explicit authorization, and human-owned escalation turn a probabilistic support agent into an engineered operational loop.

## 6.16 Lessons Learned

**The contract, not the prompt, defines completion.**

The support agent may produce a fluent answer on its first attempt, but fluency cannot establish identity, policy compliance, action confirmation, or authority. The completion contract makes those conditions explicit and permits two legitimate outcomes: verified resolution and evidence-rich escalation. This prevents the system from treating handoff as failure and from hiding unresolved risk behind persuasive language.

**New attempts are useful only when evidence changes.**

The retry that corrects the cancellation timeline is justified because a failed gate supplies contradictory timestamps. Repeating the same prompt without that evidence would be blind regeneration. By contrast, a billing-API timeout is not a reasoning failure at all; it is resumable infrastructure work and should consume a different budget. Separating retry from resume keeps diagnosis, cost, and escalation policy honest.

**Verification does not grant authority.**

The loop can correctly determine that a refund is appropriate and still be forbidden to issue it. This distinction protects the delegated boundary. Technical checks answer whether the proposal is supported; authorization policy answers whether the system may apply it. Conflating the two is one of the most dangerous shortcuts in autonomous design.

**Escalation is part of the product.**

A useful escalation transfers the state of the work, not merely the conversation. The human receives the evidence, failed checks, attempted clarifications, risk category, and precise unresolved decision. That makes intervention faster and preserves accountability. A vague handoff merely moves the original problem downstream.

**The operational loop must itself be reviewed.**

Even a well-bounded ticket loop can drift as products, policies, customers, and failure patterns change. The second loop therefore evaluates completed work, compares AI and human handling under one quality model, and changes the knowledge and rules only through tested, authorized updates. Production reliability comes from this learning system, not from a frozen prompt.

## 6.17 Final Loop Engineering Checklist

> **Before granting or expanding autonomy**
>
> 1. The intended outcome and the unacceptable outcomes are written down.
> 2. Completion is determined by external evidence, not by the agent’s confidence.
> 3. The specification, verifier, and protected policy cannot be weakened by the executing agent.
> 4. Authoritative state persists outside the model context.
> 5. The write scope, tools, data sources, and external actions are explicitly allowlisted.
> 6. Correctness checks and authorization checks are separate.
> 7. Retryable failures, resumable interruptions, and non-retryable violations are distinguished.
> 8. Attempt, time, cost, context, and side-effect budgets are enforced before the next transition.
> 9. Repeated failure signatures trigger stop, reset, rerouting, or escalation rather than blind retry.
> 10. Side effects are idempotent where possible and revalidated immediately before execution.
> 11. Rollback or compensation is defined for every reversible action.
> 12. Escalation identifies an owner and transfers complete evidence and state.
> 13. Telemetry records attempts, decisions, verifier results, cost, latency, and final outcome.
> 14. Integration checks cover interactions that component-level checks cannot see.
> 15. Human reviewers periodically test the verifier with known-bad candidates and review drift.
> 16. Every additional stage has demonstrated measurable value over a simpler design.
>
> A missing answer does not always require another component. Sometimes it requires a clearer specification, a stronger verifier, a smaller scope, or a human decision. The checklist is complete only when the chosen mechanism can be connected to a concrete failure that it prevents or detects.

## 6.18 Conclusion: Engineering Accountable Autonomy

The central challenge of non-deterministic systems is not that their outputs vary. Engineering has always dealt with uncertain environments, partial information, unreliable components, and human judgment. The new difficulty is that a generative worker can produce plausible actions faster than organizations can verify their meaning, authority, and consequences.

Loop Engineering responds by moving reliability out of the model and into the operating structure around it. Intent is bounded in a completion contract. State survives outside the context window. Tools expose exact capabilities through controlled interfaces. Verification is independent wherever false acceptance matters. Budgets limit persistence. Authorization constrains side effects. Escalation preserves human ownership. Observability turns each run into evidence for improving the system.

None of these controls makes the underlying model deterministic. That is not the objective. The objective is to make the overall process predictable enough to operate: failures become visible, retries become purposeful, costs become bounded, and responsibility remains assignable. Autonomy then stops being a vague property of an agent and becomes a carefully delegated capability of a system.

The minimum-sufficient-loop principle is therefore also a discipline of restraint. Add memory only when missing history causes measurable errors. Add a tool only when exact capability is required. Add a checker only when independent acceptance changes decisions. Add parallelism only when ownership can remain clear. Add autonomy only within boundaries that can be verified, observed, and revoked.

The future of software and operational engineering will not be defined by systems that act without people. It will be defined by systems in which human judgment is expressed earlier and more precisely: in specifications, evidence, authority, budgets, and escalation policy. The engineer’s role does not disappear. It moves from supervising every keystroke to designing the conditions under which non-deterministic work may safely continue, must be corrected, or has to stop.

That is the purpose of Loop Engineering for AI Agents: not to make AI independent of accountability, but to make increasing autonomy compatible with it.
