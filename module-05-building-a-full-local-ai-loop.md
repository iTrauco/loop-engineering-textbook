# 5 Building a Full Local AI Loop

## Contents

- [5.1 The Decisive Shift: From Local Inference to Local Engineering](#51-the-decisive-shift-from-local-inference-to-local-engineering)
  - [5.1.1 The local agent baseline](#511-the-local-agent-baseline)
- [5.2 The Reference Architecture](#52-the-reference-architecture)
  - [5.2.1 The invariant loop kernel](#521-the-invariant-loop-kernel)
  - [5.2.2 What each layer is responsible for](#522-what-each-layer-is-responsible-for)
  - [5.2.3 An architectural evolution worth preserving](#523-an-architectural-evolution-worth-preserving)
- [5.3 Step Zero: Define the Trust Boundary](#53-step-zero-define-the-trust-boundary)
  - [5.3.1 Prompt injection and untrusted context](#531-prompt-injection-and-untrusted-context)
- [5.4 Hardware Sizing and Backend Selection](#54-hardware-sizing-and-backend-selection)
  - [5.4.1 Three backend families](#541-three-backend-families)
  - [5.4.2 A practical memory policy](#542-a-practical-memory-policy)
- [5.5 Energy and Total Cost of Local Execution](#55-energy-and-total-cost-of-local-execution)
  - [5.5.1 Measured workload](#551-measured-workload)
  - [5.5.2 Amortization and idle capacity](#552-amortization-and-idle-capacity)
  - [5.5.3 Thermal behaviour under sustained load](#553-thermal-behaviour-under-sustained-load)
  - [5.5.4 Local-versus-cloud break-even](#554-local-versus-cloud-break-even)
  - [5.5.5 Cooling and carbon implications](#555-cooling-and-carbon-implications)
  - [5.5.6 Practical acquisition rule](#556-practical-acquisition-rule)
- [5.6 Installation as a Reproducible Supply Chain](#56-installation-as-a-reproducible-supply-chain)
- [5.7 Installation: Build a Controlled Local Runtime](#57-installation-build-a-controlled-local-runtime)
  - [5.7.1 Install the system prerequisites](#571-install-the-system-prerequisites)
  - [5.7.2 Clone the framework and create the project environment](#572-clone-the-framework-and-create-the-project-environment)
  - [5.7.3 Create an isolated Headroom environment](#573-create-an-isolated-headroom-environment)
  - [5.7.4 Authenticate and download model artifacts](#574-authenticate-and-download-model-artifacts)
- [5.8 Start and Verify the Local Services](#58-start-and-verify-the-local-services)
  - [5.8.1 Wrapper-first workflow](#581-wrapper-first-workflow)
  - [5.8.2 Pre-flight checks](#582-pre-flight-checks)
- [5.9 Configuration as a Control Plane](#59-configuration-as-a-control-plane)
  - [5.9.1 One timeout policy, not three competing clocks](#591-one-timeout-policy-not-three-competing-clocks)
  - [5.9.2 Stability profiles](#592-stability-profiles)
- [5.10 Start and Verify the Local Services](#510-start-and-verify-the-local-services)
- [5.11 The Plan Is the Durable Source of Intent](#511-the-plan-is-the-durable-source-of-intent)
  - [5.11.1 Atomicity is a performance feature](#5111-atomicity-is-a-performance-feature)
  - [5.11.2 Generate, then review, the plan](#5112-generate-then-review-the-plan)
- [5.12 Choose the Executor per Task](#512-choose-the-executor-per-task)
  - [5.12.1 The actual precedence rule](#5121-the-actual-precedence-rule)
  - [5.12.2 Direct mode](#5122-direct-mode)
  - [5.12.3 Agent mode](#5123-agent-mode)
  - [5.12.4 Fallback is part of the policy](#5124-fallback-is-part-of-the-policy)
- [5.13 Verification Is the Loop](#513-verification-is-the-loop)
  - [5.13.1 A fail-fast ordered evidence pipeline](#5131-a-fail-fast-ordered-evidence-pipeline)
  - [5.13.2 Already done is a claim, not an exemption](#5132-already-done-is-a-claim-not-an-exemption)
  - [5.13.3 Verification is not authorization](#5133-verification-is-not-authorization)
  - [5.13.4 Advisory model review](#5134-advisory-model-review)
  - [5.13.5 Verification plugins](#5135-verification-plugins)
- [5.14 Retries, Resumes, Rollback, and Escalation](#514-retries-resumes-rollback-and-escalation)
  - [5.14.1 A retry without new evidence is waste](#5141-a-retry-without-new-evidence-is-waste)
  - [5.14.2 Outcome semantics determine the next state](#5142-outcome-semantics-determine-the-next-state)
  - [5.14.3 Separate retry and resume budgets](#5143-separate-retry-and-resume-budgets)
  - [5.14.4 Git as the transaction manager of a non-deterministic worker](#5144-git-as-the-transaction-manager-of-a-non-deterministic-worker)
- [5.15 Production Controls Beyond Repository Edits](#515-production-controls-beyond-repository-edits)
  - [5.15.1 Idempotency and irreversible side effects](#5151-idempotency-and-irreversible-side-effects)
  - [5.15.2 Time-of-check/time-of-use](#5152-time-of-checktime-of-use)
  - [5.15.3 Protected evaluators and evaluator drift](#5153-protected-evaluators-and-evaluator-drift)
  - [5.15.4 Secrets, provenance, and evidence retention](#5154-secrets-provenance-and-evidence-retention)
  - [5.15.5 Incident response and escalation capacity](#5155-incident-response-and-escalation-capacity)
- [5.16 Loop Modes and Human Authority](#516-loop-modes-and-human-authority)
- [5.17 loop_strategy: The Pluggable Policy Layer](#517-loop_strategy-the-pluggable-policy-layer)
- [5.18 Observability: The Second Loop](#518-observability-the-second-loop)
  - [5.18.1 Two observability planes](#5181-two-observability-planes)
  - [5.18.2 Measure the stages separately](#5182-measure-the-stages-separately)
  - [5.18.3 The minimum metric set](#5183-the-minimum-metric-set)
  - [5.18.4 Important threshold effects](#5184-important-threshold-effects)
- [5.19 Validation: From a Fast Demo to an Engineering Claim](#519-validation-from-a-fast-demo-to-an-engineering-claim)
- [5.20 The Life of One Task](#520-the-life-of-one-task)
- [5.21 An End-to-End Operating Procedure](#521-an-end-to-end-operating-procedure)
- [5.22 Failure Modes and Their Design Responses](#522-failure-modes-and-their-design-responses)
- [5.23 Managing Model, Harness, and Policy Drift](#523-managing-model-harness-and-policy-drift)
- [5.24 The Durable Engineering Principles](#524-the-durable-engineering-principles)
- [5.25 What This Chapter Established](#525-what-this-chapter-established)

> The price of reliability is the pursuit of the utmost simplicity.
>
> — C. A. R. Hoare, The Emperor’s Old Clothes [63]

This chapter provides a complete reference architecture for building a full local AI loop on consumer hardware. It covers model serving, prompt compression, task planning, executor selection, deterministic verification, retry and recovery, observability, and human escalation—demonstrating that the engineering principles developed throughout this book can be implemented end to end.

## 5.1 The Decisive Shift: From Local Inference to Local Engineering

A local coding agent begins with a simple and attractive picture: an open-weight model is loaded on a workstation, an inference server exposes an OpenAI-compatible endpoint, and a coding harness is pointed at that endpoint. The harness can read files, edit source code, execute commands, and report the result. Sebastian Raschka’s introductory work on local coding agents is valuable precisely because it makes this baseline concrete: the model is the reasoning and generation engine, while the harness is the operating environment that turns model output into actions on a real repository [59].

That baseline is necessary, but it is not sufficient for a dependable loop.

A model connected to a harness can act. A loop must also decide whether the action was acceptable, preserve what was proven, recover from what was not, and expose enough telemetry for an operator to understand why it is becoming slow or unsafe. The step from a local agent to a local AI loop is therefore not primarily a model upgrade. It is an architectural upgrade.

> **Key Point**
>
> The model proposes changes. The loop decides whether those changes count.
>
> **Why penguins?**
>
> The Kowalski Loop name is a light reference to the analytical penguin from Madagascar: observe, calculate, propose a plan, and recalculate when reality disagrees. The mascot is memorable; the architecture is the point. A local system cannot assume that a frontier service will rescue a weak plan. It must coordinate bounded resources, preserve evidence, and stop safely. The accompanying article series documents the progression from practical local inference to unattended execution, a configurable framework, measurement, and deliberate problem construction [64, 61, 60, 66, 68].

### 5.1.1 The local agent baseline

The smallest useful local coding stack contains three elements:

- a model with enough coding and tool-use capability;
- a serving runtime that can sustain long prompts without exhausting memory;
- a coding harness that can translate model decisions into file and shell operations.

Raschka correctly emphasizes that model selection cannot be separated from harness selection. A model may be trained or tuned around a particular tool-call format, and the same model can behave differently when placed inside different harnesses. He also recommends measuring both speed and task capability, auditing the harness before granting it access to local files, and curating a personal evaluation set rather than relying only on generic benchmarks [59].

The full loop keeps all of those recommendations and adds the missing control system around them.

*[FIGURE: image not included in the pasted text]*

*Figure 5.1: A local coding agent becomes a full loop only when evidence, durable state, bounded recovery, and operational control surround the model–harness path.*

## 5.2 The Reference Architecture

The current Kowalski Loop architecture separates the request path from the control plane. This separation is one of its most important design decisions. The inference path should remain replaceable; the supervisor should not be fused to one model, one runtime, or one harness.

The primary request path is:

Claude Code [UNREADABLE: symbol] Claude Code Router [UNREADABLE: symbol] Headroom [UNREADABLE: symbol] local inference server [UNREADABLE: symbol] Apple GPU

The supervisor sits beside that path. It starts and health-checks services, loads the plan, chooses an executor for each task, limits permissions, evaluates evidence, writes checkpoints, retries with feedback, resumes valid partial work, and stops when the budget or policy requires it [60].

*[FIGURE: image not included in the pasted text]*

*Figure 5.2: The request path and control plane are deliberately separate. The stable API boundary allows the loop to replace inference backends without rewriting orchestration policy.*

### 5.2.1 The invariant loop kernel

The infrastructure diagram explains where requests travel. The more important software-design question is what remains invariant when the operating mode changes. In Kowalski, the generic supervisor is the loop kernel. It executes attempts, invokes gates, manages Git state, applies budgets, records outcomes, and escalates. The object that selects and interprets work can change without duplicating those mechanisms [62].

Every loop mode implements a compact contract:

```python
class LoopMode(ABC):
    def next_task(self):
        """Return the next task, or None when no work is available."""

    def on_result(self, task, outcome, state):
        """Interpret OK, VERIFY_FAILED, TIMEOUT, AGENT_ERROR, and policy outcomes."""

    def on_incomplete(self, task, executor_type):
        """Handle a task that has exhausted its permitted recovery path."""
```

Listing 5.1: The minimal contract implemented by each loop mode.

The supervisor can therefore be understood as one invariant state machine:

```python
task = mode.next_task()
while task is not None:
    executor = choose_executor(task)
    strategy = resolve_loop_strategy(plan, task)

    while strategy.permits_another_attempt():
        outcome = execute(task, executor)
        if outcome == "OK":
            outcome = verify_then_authorize(task, strategy)
        decision = mode.on_result(task, outcome, current_state())
        if decision.done:
            break

    if not decision.done:
        mode.on_incomplete(task, executor)
        log_run(task, decision)
        halt_for_human_review()

    log_run(task, decision)
    task = mode.next_task()
```

Listing 5.2: Technology-neutral pseudocode for the invariant loop kernel.

| Decision | Policy owner | Mechanism that remains invariant |
| --- | --- | --- |
| Which task runs next? | Loop mode | Executor, gates, Git, budgets, and logging |
| Who performs the work? | Executor router | Completion contract and acceptance evidence |
| Is the candidate correct? | Verification pipeline | Repository checkpoint and outcome handling |
| May the candidate be applied? | Risk and authority policy | Rollback and escalation machinery |
| Should another attempt occur? | Mode plus budget policy | Failure evidence and audit record |

*Table 5.1: Task selection and authorization are policies around a shared loop kernel.*

> **Key Point**
>
> Task selection is policy; execution and acceptance are shared infrastructure.

### 5.2.2 What each layer is responsible for

| Layer | Primary responsibility | Failure it prevents or contains |
| --- | --- | --- |
| Model | Generate code, explanations, plans, and tool-call arguments | Inability to perform the task at all |
| Inference backend | Load weights, manage KV state, prefill, decode, expose an API | Excessive latency, memory exhaustion, unstable serving |
| Router | Translate a cloud-oriented harness to a local provider | Accidental dependence on one vendor endpoint |
| Compression proxy | Reduce redundant prompt material before inference | Avoidable prefill and memory pressure |
| Coding harness | Read, edit, run commands, maintain a tool conversation | Model output that cannot affect a real repository |
| Supervisor | Decompose, dispatch, budget, recover, and checkpoint | Unbounded autonomous execution and fragile sessions |
| Verifier | Demand deterministic evidence of completion | Accepting narration or plausible-but-wrong code |
| Repository state | Preserve intent, verified changes, and audit history | Context-window amnesia and unrecoverable partial work |
| Telemetry | Measure latency, memory, cache, compression, and outcomes | Operating by intuition until a crash occurs |
| Human escalation | Resolve ambiguity, policy exceptions, and repeated failure | Infinite retries and unsafe autonomous decisions |

*Table 5.2: Responsibilities in a full local loop. Reliability comes from the composition, not from expecting one component to do everything.*

### 5.2.3 An architectural evolution worth preserving

An early prototype of the stack used two request paths: agentic tasks passed through Claude Code, CCR, and Headroom, while direct file-generation tasks called DFlash on port 8787 without the proxy. That reduced overhead for simple tasks. The current framework routes direct traffic through the configured Headroom endpoint as well, making compression and telemetry consistent across execution modes. This is a useful example of the difference between a prototype optimization and an operable platform: once observability and policy consistency become important, a single controlled ingress is often more valuable than a small bypass [61, 62].

## 5.3 Step Zero: Define the Trust Boundary

Installing packages is not the first step. The first step is deciding what the agent is allowed to see and do.

A local model does not automatically create a local-only system. The harness may still collect telemetry, propagate trace identifiers, check for updates, use plugins, call MCP servers, inherit cloud API keys, or connect to a provider that the operator did not intend. Raschka recommends auditing the harness source and configuration before granting it file and shell access, and running experimental agents on a separate machine, virtual machine, sandbox, or dedicated operating-system account when practical [59].

A robust local loop should begin with the following boundary decisions:

**Workspace boundary.** The agent can read and write only inside a dedicated project root.

**Command boundary.** Shell access is allowlisted or approval-gated; destructive commands are excluded by policy.

**Network boundary.** Cloud model credentials are removed from the process environment, telemetry is disabled where supported, and outbound connections are monitored or blocked.

**Secret boundary.** Secret files, credential stores, SSH material, browser profiles, and unrelated home directories are outside the workspace.

**Update boundary.** Runtime and harness updates are deliberate changes, not silent modifications during a long unattended run.

**Human authority.** The loop has explicit conditions for approval, escalation, and halt.

> **Key Point**
>
> Privacy is not a property of the model. It is a property of the entire route from intent to action.

For a local-only Claude Code route, the launcher should unset cloud credentials before starting the harness:

```bash
unset ANTHROPIC_AUTH_TOKEN
unset ANTHROPIC_API_KEY
```

The operational rule is stricter than “the endpoint is localhost.” The correct test is: Can any component in the execution path transmit prompts, files, logs, identifiers, or metadata outside the intended boundary?

### 5.3.1 Prompt injection and untrusted context

A local loop reads repository files, issue descriptions, documentation, test output, tool responses, retrieved memories, and MCP server results. Any of these can contain adversarial instructions. This is indirect prompt injection: the adversary cannot modify the system prompt, but can influence the data the agent consumes.

> **The repository is untrusted input**
>
> A coding loop must assume that content it reads—including source comments, README files, issue descriptions, package metadata, retrieved documents, log output, and MCP responses—may contain instructions intended to override the agent’s behavior. Data should never be interpreted as commands that can override the control policy.

Defensive measures include:

**Instruction–data separation.** The harness should distinguish between authoritative instructions (system prompt, behavior contract) and data to be processed (file contents, tool output). Data must not be interpreted as commands.

**Output validation.** Verifiers should check that the agent’s actions remain within the declared task boundary. An unexpected change to security-sensitive files, credential stores, or the agent’s own instruction files is a red flag.

**Protected verifier assets.** Tests, scoring scripts, policy files, and expected outputs must not be modifiable by the agent during execution. If the agent can weaken its own acceptance criteria, verification becomes ceremonial.

**Egress monitoring.** Monitor for attempts to exfiltrate data through tool calls, network requests, commit messages, or file names.

**Anomaly detection.** Flag unusual patterns: changes to .``gitignore, modifications to CI configuration, new outbound URLs, or edits to files outside the declared task scope.

**Least-privilege tool access.** Read tools and write tools have different risk profiles. Destructive or network-reaching tools require explicit authorization per invocation.

> **Key Point**
>
> Trust the system prompt and behavior contract. Treat everything the agent reads from the environment as potentially adversarial input that must not override the control policy.

## 5.4 Hardware Sizing and Backend Selection

Local agent workloads are different from casual chat. A coding harness repeatedly sends system instructions, tool schemas, repository context, file contents, and command output. Consequently, the user-visible delay is frequently dominated by prefill—processing the input—rather than by decode speed—generating the answer.

The published installation guide for the stack makes this distinction central. Speculative decoding can make output generation dramatically faster, but it does not remove the cost of reading a large new prompt. A memory-rich machine can absorb a dense model, larger snapshots, and a prefix cache. A memory-constrained machine needs a smaller or sparse model, tighter context limits, and aggressive KV-cache control [64].

### 5.4.1 Three backend families

The framework supports three broad operating strategies:

**DFlash**

A draft model proposes blocks of tokens and a target model verifies them. It is attractive when decode throughput and prefix reuse are important. The output distribution remains governed by the target model.

**MLX**

Apple’s native array and machine-learning framework provides a direct, comparatively simple serving path on Apple Silicon. It is useful as a baseline and for models without a compatible speculative draft.

**TurboQuant**

Quantized KV-cache techniques reduce memory pressure in long contexts. This path is particularly relevant when unified memory is the dominant constraint.

The framework hides these choices behind a model registry and a stable endpoint. The loop should select a logical model profile, not contain hardcoded launch commands for one specific model artifact.

*[FIGURE: image not included in the pasted text]*

*Figure 5.3: Backend and model selection should begin with the memory envelope, then account for workload shape. Model size alone does not predict runtime peak memory.*

### 5.4.2 A practical memory policy

The repository telemetry on a 64 GB Apple Silicon system observed instability around a practical peak near 52 GB, with repeated peaks around 48 GB treated as an early warning. These numbers are empirical heuristics from one environment, not universal macOS constants. They are still useful because they express the correct operational pattern: the loop should react before the crash boundary, not after it [65, 66].

A conservative starting table is shown in Table 5.3.

| Unified RAM | Suggested peak target | Starting profile | Initial model strategy |
| --- | --- | --- | --- |
| 16 GB | [UNREADABLE: symbol] – [UNREADABLE: symbol] GB | safest | 4B–8B 4-bit; short contexts; avoid broad agent sessions |
| 24 GB | [UNREADABLE: symbol] – [UNREADABLE: symbol] GB | safest | 8B–12B 4-bit; strict snapshot and cache caps |
| 36 GB | [UNREADABLE: symbol] – [UNREADABLE: symbol] GB | stable | 12B–27B with care; monitor long prefill misses |
| 48 GB | [UNREADABLE: symbol] – [UNREADABLE: symbol] GB | stable | 27B comfortable; 35B MoE only with caps and evidence |
| 64 GB | [UNREADABLE: symbol] – [UNREADABLE: symbol] GB | balanced | 35B MoE or 27B dense; DFlash and a bounded prefix cache |

*Table 5.3: Conservative starting policy adapted from the repository’s operational memory analysis. Recalibrate on the actual machine and workload.*

The three most important levers are:

- model and quantization choice;
- maximum prefix-cache allocation;
- maximum prompt snapshot or retained-context size.

A useful mental model is

(5.1)

This explains why a nominally smaller model can show a higher observed runtime peak in a heterogeneous log: prompt trajectory, cache state, allocator behavior, and session history also matter.

## 5.5 Energy and Total Cost of Local Execution

Chapter 3 introduced the distinction between cost per token, cost per attempt, and cost per accepted outcome. This section applies that framework to measurements collected while operating a local inference stack.

Local inference removes the visible API charge but does not eliminate cost. It replaces a variable per-token bill with hardware amortization, electricity, idle-capacity risk, maintenance, thermal constraints, and operational ownership. The relevant question is therefore not whether local tokens are free, but under which utilization and acceptance conditions local execution produces a lower total cost per accepted outcome.

### 5.5.1 Measured workload

Power data collected during local loop execution are documented in the project measurement notes [69]. The observed workload used a quantized Qwen3.6-27B model through MLX on Apple Silicon and recorded:

- 4,936 power samples over approximately 2.95 hours;
- 0.0245 kWh of measured energy;
- a peak total-system draw of 54.04 W;
- 421,025,723 accounted token events, including repeated and cache-accounted input;
- 186,646 accepted output tokens;
- no thermal throttling observed in the measured burst-and-idle workload.

The accounted-token value is not a count of unique generated tokens. It includes context replay and cache-accounted activity. The measurement therefore characterizes the behaviour of the complete inference path rather than only decoded output.

The run-average power implied by the measured energy and duration is approximately [UNREADABLE: symbol] kW, or 8.3 W. This average is not in conflict with the 54.04 W peak: the workload alternated between bursts and idle periods. “Accounted token events” is a project-specific telemetry measure and must not be compared directly with API-billed tokens or unique input/output tokens. Any external comparison should report the counting algorithm and, where available, unique input and accepted output separately.

At an electricity price [UNREADABLE: symbol], the run cost is:

[UNREADABLE: equation] (5.2)

For the measured 0.0245 kWh, electricity remains a very small part of total local TCO. Hardware amortization is normally the dominant monthly component.

### 5.5.2 Amortization and idle capacity

For a workstation purchased primarily for local inference, a simplified monthly fixed cost is:

[UNREADABLE: equation] (5.3)

where [UNREADABLE: symbol] is the purchase price, [UNREADABLE: symbol] the expected residual value, [UNREADABLE: symbol] the economic life of the machine, and [UNREADABLE: symbol] the cost of energy and capacity that produce no useful inference output.

A $2,500 workstation amortized linearly over 36 months with no residual value contributes approximately:

[UNREADABLE: equation]

That cost exists whether the loop runs continuously or only occasionally. Utilization therefore determines the effective capital cost per million tokens and per accepted outcome. When the workstation also supports compilation, testing, data processing, or interactive development, only the portion attributable to inference should be charged to the loop. The allocation rule must nevertheless be explicit.

### 5.5.3 Thermal behaviour under sustained load

No thermal throttling was detected in the measured workload. This result should not be generalized into a claim that Apple Silicon never throttles during local inference. The measured run alternated short inference bursts with periods near idle, and the peak draw was not sustained continuously.

Long uncached prompts, continuous prefill and decode, concurrent agents, warm ambient conditions, or a laptop enclosure may produce a different thermal regime. A claim that throttling appears after a fixed number of minutes should be treated as a hypothesis until it is reproduced on the target machine.

A sustained-load validation should record:

- tokens per second over time, not only the initial peak;
- CPU, GPU, and package power;
- available temperature and fan telemetry;
- throughput after 15, 30, and 60 minutes;
- ambient temperature and device form factor;
- recovery time after the load is removed.

For an unattended loop, the relevant capacity is sustained verified throughput, not the fastest short benchmark.

### 5.5.4 Local-versus-cloud break-even

Let [UNREADABLE: symbol] be monthly volume in millions of accounted tokens, [UNREADABLE: symbol] the effective cloud price per million tokens, and [UNREADABLE: symbol] the local variable cost per million tokens. A simplified comparison is:

(5.4)

(5.5)

The token-volume break-even point is:

[UNREADABLE: equation] (5.6)

This is only the infrastructure break-even. The economically relevant comparison must also adjust for the acceptance probability introduced in Section 3.3.2:

[UNREADABLE: equation] (5.7)

If the deployed local model requires more retries than the cloud model, the break-even volume moves upward. If task routing assigns the local model only work for which it has a high measured acceptance rate, the break-even point can move downward.

| Metric | Local 64 GB workstation | Frontier cloud API | Mid-tier cloud API |
| --- | --- | --- | --- |
| Hardware amortization | Fixed monthly cost | None | None |
| Electricity | Paid locally | Included in API price | Included in API price |
| API charge | None | Per input, cache, and output token | Per input, cache, and output token |
| Idle-capacity exposure | High when dedicated and underused | Low, except contractual commitments | Low, except contractual commitments |
| Thermal risk | Owned and measured locally | Hidden behind provider service | Hidden behind provider service |
| Privacy and data residency | High when all data remain local | Depends on region and contract | Depends on region and contract |
| Capability adjustment | Use measured local acceptance rate | Use measured cloud acceptance rate | Use measured cloud acceptance rate |

*Table 5.4: The local-versus-cloud decision combines infrastructure cost, utilization, operational responsibility, privacy value, and measured acceptance probability.*

### 5.5.5 Cooling and carbon implications

Operational emissions can be estimated as:

[UNREADABLE: equation] (5.8)

where [UNREADABLE: symbol] is the location- and time-dependent grid carbon intensity in kilograms of [UNREADABLE: symbol] per kWh.

A fair sustainability comparison must use the same system boundary. A wall-plug meter includes power-supply losses and attached devices that component telemetry may omit. Team-scale installations should also include networking and cooling. Cloud providers may benefit from specialized accelerators, higher utilization, efficient cooling, renewable procurement, and carbon-aware scheduling; local execution may reduce data movement and provide privacy but suffer from low utilization. Neither side is automatically greener.

> **Measure energy per accepted outcome**
>
> A configuration that minimizes joules per token can still waste energy when its outputs fail verification. Track energy per accepted outcome together with retry count and human rework.

### 5.5.6 Practical acquisition rule

Local capacity is economically attractive when monthly utilization is high enough to spread amortization, the deployed model achieves an acceptable task-specific success rate, sustained throughput remains stable, and privacy or offline availability has material value. Cloud execution remains attractive for intermittent demand, highly variable workloads, or difficult tasks where greater model capability materially reduces failure and rework.

A hybrid architecture is often the strongest economic design: route routine, privacy-sensitive, or repetitive work to the local model and escalate difficult or high-risk tasks to a frontier cloud model. In that architecture, routing policy becomes both a capability control and an economic control.

> **Key Point**
>
> Buy local capacity for a measured workload, not for an assumed token discount. The decision should be based on utilization, sustained performance, measured acceptance, privacy value, and the full cost of owning the system.

## 5.6 Installation as a Reproducible Supply Chain

The production requirement is a reproducible supply chain:

- pin operating-system, language-runtime, package, model, and quantization versions;
- verify artifact hashes and licenses before use;
- isolate inference, proxy, router, and supervisor environments;
- record the source and build procedure for native components;
- keep secrets outside repositories and worker-visible prompts;
- define a rollback image or lockfile set before upgrades;
- execute a clean-machine installation test in CI or a disposable host.

The installation is acceptable only when another operator can reproduce the stack from versioned inputs and obtain the same health checks. A workstation that works because of undocumented manual repair is not a local platform; it is an unrecoverable experiment.

> **Kowalski v0.2.0 July 2026 reference stack**
>
> These commands describe the reference stack tested in July 2026. Package names, model artifacts, ports, command-line options, and service interfaces may change. Revalidate every step against the current project repository before execution.

## 5.7 Installation: Build a Controlled Local Runtime

The commands in this section follow the repository installation guide as of July 16, 2026. Model names, package versions, and compatibility patches are version-sensitive. Pin a known-good release for a book, team, or regulated environment, and treat upgrades as engineering changes with regression tests.

### 5.7.1 Install the system prerequisites

On Apple Silicon, the reference workspace currently separates the project runtime from the Headroom runtime and uses a recent Node.js for Claude Code:

```bash
/bin/bash -c "$(curl -fsSL \
  https://raw.githubusercontent.com/Homebrew/install/HEAD/install.sh)"

brew install python@3.14 python@3.13 node@22 hf
brew update
brew reinstall node@22
brew link --overwrite node@22
node --version
```

Install Claude Code and Claude Code Router globally:

```bash
npm config set allow-scripts=@anthropic-ai/claude-code --location=user
npm install -g @anthropic-ai/claude-code
npm install -g @musistudio/claude-code-router
```

### 5.7.2 Clone the framework and create the project environment

```bash
mkdir -p ~/local-llm-workspace
git clone https://github.com/popoloni/kowalski_loop.git \
  ~/local-llm-workspace
cd ~/local-llm-workspace

python3.14 -m venv env
source env/bin/activate
python -m pip install -U pip setuptools wheel
pip install -e .

pip install -U dflash-mlx
pip install -U mlx-lm transformers
pip install -U turboquant-mlx-full
python bin/patch_dflash_mlx.py
```

The editable install is important. The operator is not merely installing a black-box application; the local loop is an engineering workspace whose configuration, policies, and verification plugins are expected to evolve.

### 5.7.3 Create an isolated Headroom environment

Headroom should not inherit the project’s Python environment. The repository currently recommends a separate Python 3.13 virtual environment:

```bash
python3.13 -m venv ~/headroom-env
~/headroom-env/bin/pip install -U pip "headroom-ai[all]"
~/headroom-env/bin/headroom --version
```

The package name matters: headroom-ai exposes the headroom executable; an unrelated package named headroom is not the required proxy.

### 5.7.4 Authenticate and download model artifacts

No model weights are included in the repository. Authenticate with Hugging Face and accept any required model licenses:

```bash
cd ~/local-llm-workspace
source env/bin/activate
hf auth login
```

A DFlash entry requires both a target model and a compatible draft model. Pre-downloading both avoids first-start timeouts:

```bash
hf download mlx-community/Qwen3.6-35B-A3B-4bit
hf download z-lab/Qwen3.6-35B-A3B-DFlash
```

The names above are examples from the July 2026 registry. The durable rule is: every configured target, and every DFlash draft, must exist, be licensed for the intended use, and be locally accessible before the unattended loop begins.

## 5.8 Start and Verify the Local Services

The framework offers both wrapper scripts and a direct CLI. Wrappers are preferable for routine operation because they include health checks, watchdog behavior, stale-process cleanup, logging, and safe defaults.

### 5.8.1 Wrapper-first workflow

```bash
cd ~/local-llm-workspace

# Terminal 1: one inference backend
bash bin/start_dflash_server.bash
# Alternatives:
# bash bin/start_mlx_server.bash
# bash bin/start_turboquant_server.bash

# Terminal 2: context-compression proxy
bash bin/start_headroom_server.bash

# Terminal 3: attended local coding session
bash bin/launch_ccr.bash

# Terminal 4: optional live dashboard
bash bin/launch_dashboard.bash
```

The equivalent explicit CLI is:

```bash
python -m llmstack.cli serve dflash-qwen35b-moe --watchdog
python -m llmstack.cli proxy
python -m llmstack.cli interactive
python -m llmstack.cli dashboard
```

Only one inference backend should own the configured inference port at a time.

### 5.8.2 Pre-flight checks

Do not begin an unattended run because a process exists. Begin because the end-to-end route is healthy:

```bash
curl -fsS http://127.0.0.1:8787/health
curl -fsS http://127.0.0.1:8789/health

cd ~/local-llm-workspace
env/bin/python -m llmstack.cli model list
env/bin/python -m llmstack.cli doctor
```

The pre-flight should verify at least:

- the active model resolves to the intended backend and artifacts;
- the inference health endpoint answers;
- Headroom answers and points to the inference endpoint;
- the router points to Headroom, not to a cloud provider;
- the project root is correct and is a git repository;
- the plan exists and is parseable;
- cloud credentials are absent from the launched environment;
- sufficient free disk and unified-memory headroom exist.

## 5.9 Configuration as a Control Plane

The framework’s single most important maintainability feature is that model and backend choice live in configuration rather than in operational scripts. A minimal registry shape is:

```json
{
  "active_model": "dflash-qwen35b-moe",
  "models": {
    "dflash-qwen35b-moe": {
      "type": "dflash",
      "target": "mlx-community/Qwen3.6-35B-A3B-4bit",
      "draft": "z-lab/Qwen3.6-35B-A3B-DFlash",
      "cache_max_bytes": "12GB",
      "max_snapshot_tokens": 32000
    },
    "mlx-gemma4-12b": {
      "type": "mlx",
      "target": "mlx-community/gemma-4-12b-coder-4bit"
    },
    "turboquant-qwen35b-moe": {
      "type": "turboquant",
      "target": "example/Qwen3.6-35B-A3B-tq3"
    }
  }
}
```

Listing 5.3: Minimal model registry pattern.

The full configuration also contains the project root, plan path, ports, logs, permission mode, retry budgets, executor thresholds, tools, and stability profile:

```json
{
  "dev_root": "./prj/my_project",
  "plan_file": "./prj/my_project/.claude/plans/plan.json",
  "local_host": "127.0.0.1",
  "inference_port": 8787,
  "headroom_port": 8789,

  "permission_mode": "acceptEdits",
  "agent_tools": ["Read", "Edit"],
  "max_turns": 150,
  "timeout_seconds": 3600,
  "max_retries": 3,
  "max_resumes": 8,
  "size_threshold_bytes": 12000,

  "backend_stability_profile": "balanced"
}
```

Listing 5.4: Core loop controls.

### 5.9.1 One timeout policy, not three competing clocks

A local request can be timed independently by the harness, router, proxy, server, and supervisor. If each layer has a different timeout, a lower layer may still be making valid progress when an upper layer declares failure. The prototype learned this through phantom timeouts. The correct design is a single authoritative deadline propagated as coherent nested timeouts, where each inner layer expires slightly before the outer layer so that it can report its failure before being killed:

(5.9)

Timeouts are not merely performance settings. They define whether partial work becomes a retry, a resumable checkpoint, or a false failure. Coordinating them as nested deadlines is therefore part of state correctness.

### 5.9.2 Stability profiles

The framework provides a global stability profile—for example performance, balanced, stable, or safest—with optional backend-specific overrides. This is superior to manually changing many low-level parameters because it creates an operational language that can be used in procedures and alerts:

```bash
python -m llmstack.cli model preset stable
python -m llmstack.cli model preset safest --restart
```

A safe progression is to begin with balanced, move to stable when long sessions show pressure, and use safest for critical unattended execution. The performance profile belongs in controlled benchmarks or workloads with bounded prompts.

## 5.10 Start and Verify the Local Services

Startup is a controlled state transition, not a sequence of optimistic shell commands. The wrapper should start dependencies in order, record process identity and configuration version, and fail closed when a required health check does not pass.

A pre-flight gate should prove:

- model artifacts and available memory match the selected profile;
- inference responds with the expected model identity;
- proxy and router expose compatible health and completion interfaces;
- credentials are present only for the services that require them;
- logs, run-state storage, and Git workspaces are writable and isolated;
- verifier and policy files match their protected hashes;
- timeout nesting leaves the supervisor longer than every child operation.

The first end-to-end request should be a disposable diagnostic task. Do not enter the autonomous loop until the diagnostic produces a trace that can be correlated across inference, routing, executor, verifier, and supervisor. Version-specific startup commands remain in the companion installation guide.

## 5.11 The Plan Is the Durable Source of Intent

A local loop should never depend on conversational memory as the sole representation of the goal. Context windows are volatile, prompts are compressed, sessions are cleared, servers restart, and models forget. Intent must survive all of those events.

In Kowalski Loop, the plan is a persistent JSON document composed of atomic tasks. A task should describe what to change, where to change it, what context is relevant, and how completion will be proven.

```json
{
  "id": "task_02",
  "prompt": "Fix tokenize() so repeated separators do not emit empty tokens.",
  "file": "src/tokenizer.py",
  "mode": "agent",
  "context": ["tests/test_tokenizer.py"],
  "verify": "pytest -q tests/test_tokenizer.py",
  "expect": ["def tokenize"],
  "require_change": true,
  "status": "pending"
}
```

Listing 5.5: An atomic, verifiable task contract.

### 5.11.1 Atomicity is a performance feature

Atomic tasks are usually introduced as a project-management discipline. On local hardware, they are also a systems optimization:

- smaller tasks require fewer files in context;
- fewer tokens reduce cold prefill time;
- shorter prompts reduce KV and snapshot pressure;
- focused output reduces truncation and degeneration risk;
- verification can be precise rather than generic;
- failure can be rolled back without discarding unrelated progress.

The earlier rule to force atomic steps becomes infrastructure in the later framework. A vague request such as “build the application” must be decomposed into ordered, testable units before autonomous execution begins [64, 61].

### 5.11.2 Generate, then review, the plan

A model may propose the decomposition, but the plan remains a human-owned contract. The bootstrap wizard can create a starter configuration and plan:

```bash
cd ~/local-llm-workspace
python -m llmstack.cli init
```

For critical work, review the generated plan for:

- hidden cross-task dependencies;
- tasks that touch too many files;
- verification commands that can false-pass;
- destructive operations;
- missing integration or migration steps;
- absent rollback or compatibility requirements;
- a final plan-level test suite.

> **Key Point**
>
> Kowalski does not automate a vague intention. It automates a written, bounded, testable task plan.

## 5.12 Choose the Executor per Task

A common mistake is to use a full multi-turn coding agent for every change. The opposite mistake is to let a heuristic silently downgrade a task to one-shot generation. Kowalski therefore makes direct execution an explicit task decision and uses file size and strategy only to refine that decision [62].

### 5.12.1 The actual precedence rule

```python
def choose_executor(task):
    if task.get("mode") != "direct":
        return "agent"              # unset mode and mode="agent"

    if task.get("strategy") == "edit":
        return "agent"              # explicit escape hatch
    if task.get("strategy") == "rewrite":
        return "direct"

    if task["file"] in task.get("context", []):
        if current_size(task["file"]) > size_threshold_bytes:
            return "agent"          # avoid unsafe one-shot regeneration

    return "direct"
```

Listing 5.6: Executor-selection precedence.

The crucial rule is that mode: direct must be requested explicitly. A small file does not automatically cause an ordinary task to be routed to the less adaptive executor. This makes capability reduction intentional and auditable.

### 5.12.2 Direct mode

Direct mode produces one declared target in a single generation call. It is appropriate when:

- the output is self-contained;
- the target is new or sufficiently small for safe regeneration;
- the required context can be enumerated explicitly;
- verification can reject an incomplete or degenerate whole-file result immediately.

Direct mode avoids a large tool schema, repeated turns, and repository narration. Its lower cost comes with a stricter contract: there is no intra-attempt course correction. A failed result becomes a new bounded attempt or is promoted to agent mode.

### 5.12.3 Agent mode

Agent mode launches the coding harness with a narrow tool allowlist. It is appropriate when:

- the task requires navigation across several files;
- an existing large file should be edited rather than regenerated;
- diagnosis depends on running tests and interpreting failures;
- integration, refactoring, or wiring requires iterative action.

The size threshold does not independently select direct execution. It protects an explicitly direct task from an unsafe whole-file rewrite by promoting that task back to the agent when the existing target is large and supplied as its own context.

*[FIGURE: image not included in the pasted text]*

*Figure 5.4: Direct execution requires explicit selection. Strategy and target size refine that choice, while both executors remain subject to the same evidence contract.*

### 5.12.4 Fallback is part of the policy

Repeated agent-format failures on a self-contained file may justify an explicitly configured direct-context fallback. Conversely, a direct rewrite that degenerates, truncates, or repeatedly fails verification should be promoted to a targeted agent edit. The policy should change only when the failure evidence identifies a mismatch between executor and task shape.

> **Key Point**
>
> Executor choice changes the cost and recovery path, not the definition of done.

## 5.13 Verification Is the Loop

> **Key Point**
>
> The most dangerous statement in autonomous coding is “the model says it is done.” A completion claim is not evidence.

The verifier should be structurally independent of the generator. Deterministic checks are the strongest first layer because they do not share the model’s preferences or hallucinations. A separate model can add design feedback, but it should not be confused with an executable acceptance boundary.

### 5.13.1 A fail-fast ordered evidence pipeline

Kowalski runs the inexpensive deterministic checks before broader or more probabilistic checks. A robust order is:

**Shell verification.** Does the declared command parse, compile, or succeed?

**Feature markers.** Are promised interfaces, symbols, strings, or configuration keys present?

**Change gate.** Did the declared target actually change when a change was required?

**Wiring gate.** Is the artifact referenced, imported, registered, or reachable?

**Behavioral smoke.** Do focused runtime assertions pass?

**Task-level plugins.** Lint, type checks, security scans, schema checks, or domain-specific commands.

**Independent executable checker.** When configured, an additional command must pass after the built-in gates.

**Authorization guardrail.** Changed paths and blast radius must remain inside the risk policy.

**Plan-level verification.** The complete suite evaluates interactions among individually accepted tasks.

The pipeline is fail-fast: the first failed gate stops acceptance for that attempt and its exact evidence becomes input to the next permitted attempt. Ordering is also an economic decision. If gate [UNREADABLE: symbol] costs [UNREADABLE: symbol], the expected verification cost is

(5.10)

Cheap, deterministic, highly discriminating checks should therefore precede expensive integration suites or model review.

*[FIGURE: image not included in the pasted text]*

*Figure 5.5: The pipeline rejects cheaply before it judges expensively. Correctness gates and authorization guardrails are consecutive but semantically distinct.*

### 5.13.2 Already done is a claim, not an exemption

An agent may report that the requested state already exists.

When allow_already_done_if_verified is enabled, Kowalski relaxes only the requirement that a new diff must be produced for that attempt. Every other deterministic gate still runs. The reusable rule is:

> **Key Point**
>
> Relax the change requirement, not the correctness requirement.

This supports idempotent plans without allowing the model to skip proof by narrating that the repository is already correct.

### 5.13.3 Verification is not authorization

A failed test means that the candidate is incorrect and may be retried with evidence. A risk-policy violation means that the candidate changed something it was not authorized to change. The correct response is rollback and halt for human review, not another attempt that teaches the model how to approach the forbidden boundary differently.

| Control event | Meaning | Response |
| --- | --- | --- |
| Verification failure | Candidate does not satisfy the completion contract | Roll back, inject exact evidence, retry if budget permits |
| Infrastructure failure | Attempt could not finish reliably | Resume from usable checkpoint or restart service |
| Budget exhaustion | Another attempt is uneconomic or outside policy | Preserve evidence and escalate |
| Authorization violation | Candidate crossed a permitted path or blast-radius boundary | Roll back, halt the entire run, require human review |

*Table 5.5: Correctness failures and authorization violations require different transitions.*

### 5.13.4 Advisory model review

A model-based review can identify naming, readability, architecture, or maintainability concerns that are difficult to encode as commands. However, when review infrastructure is configured to fail open on timeout or provider error, that review is advisory evidence rather than a decisive gate. The book therefore uses three explicit categories:

- mandatory acceptance evidence: deterministic commands that must pass;
- independent executable evidence: an additional checker command for costly false-accept surfaces;
- advisory review evidence: model or human observations that inform judgment but cannot silently substitute for proof.

### 5.13.5 Verification plugins

Language- and project-specific evidence should be configured rather than hardcoded into the loop kernel:

```json
{
  "verification_plugins": {
    "python_lint": {
      "command": "ruff check {file}",
      "when": "task",
      "languages": [".py"],
      "on_failure": "fail"
    },
    "typecheck": {
      "command": "mypy src",
      "when": "plan_complete",
      "on_failure": "fail"
    },
    "suite": {
      "command": "pytest -x",
      "when": "plan_complete",
      "on_failure": "fail"
    }
  }
}
```

Listing 5.7: Task-level and plan-level verification plugins.

The plan-level suite is essential. Task-level tests can all pass while the sequence of changes breaks an integration contract that no individual task owned.

## 5.14 Retries, Resumes, Rollback, and Escalation

A loop should assume that model calls, tool calls, and infrastructure will fail. Reliability is achieved by making those failures bounded and reversible.

### 5.14.1 A retry without new evidence is waste

When a gate fails, the next attempt should receive the failure output: the exact command, exit code, relevant stderr, missing marker, unexpected diff, or policy violation. Repeating the original prompt unchanged is not a recovery strategy.

*[FIGURE: image not included in the pasted text]*

*Figure 5.6: A resilient task state machine distinguishes resumable progress from a hard failure and assigns separate budgets to each.*

### 5.14.2 Outcome semantics determine the next state

The loop should not compress every unsuccessful attempt into one “failure” label. The outcome determines repository state, which budget is consumed, and whether another machine attempt is even authorized.

| Outcome | Repository action | Counter | Next transition |
| --- | --- | --- | --- |
| OK and authorized | Commit verified change | None | Advance to the next task |
| VERIFY_FAILED | Restore accepted checkpoint | Hard failure | Retry with exact gate evidence |
| TIMEOUT with usable progress | Create provisional WIP commit | Resume | Continue from checkpoint |
| AGENT_ERROR with usable progress | Preserve WIP if state is valid | Resume | Resume or change executor |
| Failure without usable progress | Clean and reset repository | Hard failure | Retry if permitted |
| Risk-policy violation | Roll back all candidate changes | None | Halt the run for human review |
| Attempt or duration budget exhausted | Preserve diagnostics and safe baseline | Final | Escalate |
| Retry or resume budget exhausted | Restore or retain declared safe state | Final | Mark incomplete and halt |

*Table 5.6: Outcome taxonomy for one task attempt.*

A timeout after most of a valid change has been written is not economically or operationally equivalent to a syntax error produced immediately. Separate outcomes prevent slow genuine progress from being treated like repeated wrong answers.

### 5.14.3 Separate retry and resume budgets

A timeout may leave a valid, parseable partial file. Throwing it away can be more harmful than continuing it. The prototype therefore separated:

**Retry budget**

Attempts after invalid, incorrect, or non-progressing output. The repository is restored before the next attempt.

**Resume budget**

Attempts that continue valid partial progress from a WIP checkpoint.

This distinction prevents slow but genuine progress from consuming the same budget as repeated wrong answers.

### 5.14.4 Git as the transaction manager of a non-deterministic worker

Every attempt is bracketed by Git operations. Before execution, the supervisor records a safe baseline. On acceptance it commits; on an invalid candidate it resets and removes untracked artifacts; on a resumable timeout it can preserve useful partial work in a WIP commit. Git therefore acts as the transaction manager around a non-deterministic worker:

- a candidate change is provisional;
- verification decides whether it can commit;
- failure rolls back to the last accepted state;
- interruption resumes from a known checkpoint;
- audit history shows which task introduced each accepted change.

> **Protect the loop’s own memory**
>
> Plan files, logs, and supervisor state must be located or ignored so that a rollback does not erase the loop’s own memory. This is an easy but serious footgun: if the plan status is tracked inside the same reset boundary without protection, restoring the code may also restore the task to an earlier state.
>
> **Watchdogs do not replace state recovery**
>
> An inference watchdog should restart a crashed server and avoid charging an infrastructure failure against the model’s retry budget. However, automatic restart is safe only because task and repository state are durable. A watchdog without checkpoints merely repeats an unknown action after a crash.

## 5.15 Production Controls Beyond Repository Edits

Git provides a useful transaction boundary for files, but many agentic actions are not repository edits. Sending a message, issuing a refund, provisioning a resource, changing an entitlement, or updating a customer record may create an external effect that a reset cannot erase.

### 5.15.1 Idempotency and irreversible side effects

Every external action should carry a stable operation identifier and explicit preconditions. Repeating the same authorized operation identifier must either return the previously recorded result or prove that no additional effect was created. When the target system does not support idempotency, the loop should stage a proposal and require an external executor or human approval for the commit step.

Compensating actions are not equivalent to rollback. A refund may compensate a charge, but both events remain real. The risk policy must therefore classify side effects as reversible, compensatable, or irreversible and set autonomy accordingly.

### 5.15.2 Time-of-check/time-of-use

Evidence can become stale between verification and action. Tests may pass before another branch changes; inventory may exist before purchase; an account may be eligible before its status changes. High-impact transitions should carry versioned preconditions, optimistic-lock values, leases, or equivalent tokens, and the controller should revalidate them immediately before the side effect. A failed precondition is a new state requiring re-planning, not a reason to force the old action.

### 5.15.3 Protected evaluators and evaluator drift

The verifier has its own lifecycle. Changes to tests, policies, datasets, model reviewers, thresholds, or harness routing can alter false-pass and false-fail rates even when the worker is unchanged. Maintain a calibration set containing known-good, known-bad, adversarial, and policy-violating cases. Run it after verifier changes and periodically in production. A checker that was independent when introduced is not permanently trustworthy.

### 5.15.4 Secrets, provenance, and evidence retention

Secrets should be short-lived, task-scoped, revocable, and unavailable to untrusted retrieved content. Logs must redact credentials and personal data without destroying the evidence needed for audit and incident response. Dependency and generated-code gates should check artifact origin, hashes, licenses, known vulnerabilities, and package existence. Retention policy must state who may read model inputs, tool outputs, and execution traces, for how long, and how deletion obligations interact with audit requirements.

### 5.15.5 Incident response and escalation capacity

A loop incident procedure should be executable:

- stop the scheduler and revoke worker credentials;
- preserve runlogs, configuration, model, policy, and verifier versions;
- identify all external effects and affected states;
- restore, compensate, or contain them according to their class;
- determine why acceptance, authorization, or monitoring failed;
- add a regression case and update the relevant contract;
- require explicit approval before re-enablement.

Escalation itself has a capacity limit. Track exception arrival rate, age, severity, and available reviewer time. When the queue exceeds its service objective, reduce autonomous scope or improve the contract. More retries do not repair an exhausted human control plane.

## 5.16 Loop Modes and Human Authority

The four modes do not change how correctness is determined. They classify how intent enters the system and where human authority is exercised before execution.

| Mode | Work-arrival model | Human authority | Natural stop condition |
| --- | --- | --- | --- |
| plan | Known finite queue from a plan file | Scope approved before the run | All tasks resolved |
| continuous | Tasks arrive over time through a re-read queue | External producer controls admission | Operator or policy stop |
| watch | Filesystem changes create validation or repair work | Human edits trigger the reaction | Operator or watch policy |
| supervised | Known finite queue with per-task admission | Human approves, skips, or halts each task | All tasks resolved or operator halt |

*Table 5.7: Loop modes change the source and approval of work, not the evidence or recovery machinery.*

All modes reuse the same executor router, fail-fast verification pipeline, Git manager, retry/resume semantics, and runlog. Task priority is also shared: higher-priority unresolved tasks run first, with stable file order used to break ties. This is why a queue, a file event, or a human approval should not weaken the completion contract.

Supervised mode is often the best transition from interactive use to unattended operation. The human approves the bounded task, while the system handles execution, deterministic verification, retries, and checkpoints. This preserves judgment at the point where intent is accepted without forcing a person to watch every token and command.

An explicit human escalation path should trigger on at least:

- exhausted retry, resume, attempt, duration, or token budgets;
- ambiguous or contradictory task requirements;
- a requested command outside the allowlist;
- repeated high-memory warnings or backend instability;
- a verifier disagreement that cannot be reduced to executable evidence;
- a change affecting security boundaries, data migration, credentials, payments, or irreversible operations;
- a risk-policy violation or unexpected blast radius;
- a plan-level suite failure after all task-level gates passed.

## 5.17 loop_strategy: The Pluggable Policy Layer

The invariant kernel provides safe default mechanics. loop_strategy adds only the controls justified by the task’s observed failure surface. It can be defined at plan level and shallow-merged with task-level overrides, so one high-risk task can receive stronger controls without forcing every task through the same expensive route [62].

| Field | Mechanism added | Important semantics |
| --- | --- | --- |
| run_until_done | Permit evidence-driven retries | Set false when the first failed attempt should be final |
| checker.command | Independent executable maker–checker gate | Runs after built-in gates; failure becomes retry evidence |
| risk_policy | Denied paths and maximum changed-file count | Violation rolls back and halts the entire run |
| budget | Attempt, duration, and coarse token-estimate caps | Stops before the generic retry limit when marginal cost is too high |
| context_policy | Reduced declared context for direct mode | changed_only has no effect on an agent that gathers context through tools |

*Table 5.8: Optional policies layered around the invariant supervisor.*

Ready-made presets encode recurring intents:

**simple_direct**

Adds no behavior; useful only to make an intentionally minimal strategy explicit.

**agent_run_until_done**

Makes the default bounded retry policy visible in the plan.

**verified_maker_checker**

Formalizes repeated execution plus an independently supplied checker command.

**safe_repo_edit**

Denies sensitive paths and limits changed-file count, converting an unexpected blast radius into rollback and human escalation.

> **Key Point**
>
> The loop kernel stays generic. Risk, budget, checker, and context controls are selected as task policy.

## 5.18 Observability: The Second Loop

A local AI loop has two coupled feedback systems.

The first is the engineering loop:

plan [UNREADABLE: symbol] execute [UNREADABLE: symbol] verify [UNREADABLE: symbol] retry or advance

The second is the operational loop:

observe [UNREADABLE: symbol] quantify [UNREADABLE: symbol] decide [UNREADABLE: symbol] reconfigure

Without the second loop, the system may continue producing tokens while silently moving toward a multi-minute prefill, memory failure, or ineffective compression regime. Metrics are therefore not decorative reporting. They are inputs to control policy [66].

*[FIGURE: image not included in the pasted text]*

*Figure 5.7: The engineering loop produces changes; the operational loop changes how the engineering loop is run.*

### 5.18.1 Two observability planes

The operational loop needs two different kinds of evidence.

**Inference-plane evidence**

Prompt size, uncached suffix, compression, prefill, decode throughput, cache reuse, speculative acceptance, and unified memory. These explain how efficiently the model route ran.

**Control-plane evidence**

Task identifier, active strategy, executor, attempts, hard failures, resumptions, final outcome, escalation status and reason, duration, and estimated consumption. These explain why the loop changed state.

Kowalski appends one control-plane record per completed or halted task to logs/``kowalski_runlog.jsonl. The runlog is deliberately append-only and observational: failure to write it emits a warning but does not alter the control decision. It is useful for debugging, economics, governance, and post-run analysis because it reconstructs the policy path that led to acceptance or escalation.

```json
{
  "task_id": "task_09",
  "strategy": "preset=safe_repo_edit",
  "executor_type": "direct",
  "attempts": 1,
  "hard_fails": 0,
  "resumes": 0,
  "outcome": "OK",
  "escalated": false,
  "escalation_reason": "",
  "duration_s": 12.4,
  "token_estimate": 310
}
```

Listing 5.8: Illustrative control-plane runlog record.

> **Key Point**
>
> The inference logs explain resource behavior. The runlog explains control behavior. A production loop needs both.

### 5.18.2 Measure the stages separately

A useful decomposition of one model turn is

(5.11)

The repository uses logs such as:

logs/dflash_timings.csv for request timing, tokens, cache behavior, and memory;

logs/``headroom_traffic.jsonl for prompt compression and request-level savings;

logs/dflash_server.log for server phases, crashes, and backend events;

logs/``kowalski_runlog.jsonl for strategy, executor, attempts, outcomes, and escalation;

the git history and plan state for accepted repository changes and durable intent.

The dashboard exposes request phase, prefill progress, decode throughput, speculative acceptance, cache hit, Headroom savings, and MLX memory.

### 5.18.3 The minimum metric set

Infrastructure metrics alone are not enough. A production-like loop should combine system and engineering outcomes:

| Metric | What it reveals | Policy example |
| --- | --- | --- |
| Prompt tokens and uncached suffix | Actual prefill work, not just nominal context size | Clear or segment context when suffix growth persists |
| Prefill median and p90 | User-visible cold-read latency and tail risk | Change backend or snapshot cap when p90 breaches target |
| Decode tokens/s | Generation throughput | Prefer a decode-optimized route for long code output |
| Prefix-cache reuse | Whether repeated context is being reused | Preserve stable prefixes; investigate prompt-shape churn |
| Compression savings | Whether redundant context exists | Keep Headroom for long repetitive sessions; do not assume uniform gain |
| Peak unified memory | Proximity to the failure boundary | Soft warning, safer profile, smaller cache, model downgrade |
| First-pass verification rate | Generator effectiveness under current task contract | Improve task decomposition or model routing |
| Retries per accepted task | Hidden cost and instability | Escalate repeated failures or change executor |
| Executor and strategy mix | Which policy routes actually produce accepted work | Change defaults by task class rather than globally |
| Time to verified task | End-to-end productivity, not token speed | Compare models and harnesses on completed work |
| Rollback and resume rate | Failure shape and recovery effectiveness | Tune timeouts and output-size thresholds |
| Human interventions | Degree of safe autonomy | Identify task classes that need supervised mode |
| Escalation reason | Whether limits, ambiguity, risk, or infrastructure ended the run | Improve the specific policy seam instead of merely raising budgets |
| Plan-level suite pass | Integrity of the complete change set | Block release even if all task gates passed |

*Table 5.9: A loop is successful when it produces verified engineering outcomes within reliability and resource constraints.*

### 5.18.4 Important threshold effects

The telemetry analysis reports three patterns that should influence architecture:

**Memory is a hard boundary.** Large uncached prefills, not decode alone, produced the observed crash pattern.

**Compression is conditional.** Headroom creates larger savings when the session contains meaningful redundancy; early or compact prompts may show little benefit.

**Cache speed is a threshold effect.** A high average hit rate is not enough. The fast regime appears when the uncached suffix is very small and reuse approaches the upper end of the range.

The practical implication is that the loop should not optimize one metric in isolation. Compressing a prompt changes cache shape. Cache configuration changes memory pressure. Model choice changes both prefill and decode behavior. The unit of optimization is the whole request path.

## 5.19 Validation: From a Fast Demo to an Engineering Claim

A local stack should be evaluated in three layers.

**Layer 1: serving feasibility.**

Confirm that the model loads, remains within the memory envelope, handles the intended context size, and produces acceptable throughput. Raschka’s speed-and-memory benchmark is an example of this layer. It is necessary, but it does not prove that an agent can diagnose and repair a repository.

**Layer 2: agent task effectiveness.**

Use realistic tasks that require file navigation, diagnosis, edits, command execution, and test verification. The Agent Problem Pack used in the validation study of the series includes regression handling, shell-injection remediation, cross-platform path repair, compatibility after refactoring, and mutable-default-state bugs [67, 68]. The important methodological rule is that pass or fail should be determined by the repository’s tests, not by a model’s explanation.

**Layer 3: multi-turn operational stability.**

Measure complete task runs rather than isolated generations. Multi-turn workloads reveal:

- whether prefix reuse compounds across turns;
- whether prompt growth creates a memory cliff;
- whether compression helps at the actual session length;
- whether the watchdog and checkpoints recover from server faults;
- whether harness formatting remains stable;
- whether task success survives changes in backend or model.

The published benchmarks report that selected 35B-class routes achieved full success on the five-task pack in the tested environment and that DFlash-based multi-turn runs materially reduced prefill and wall-clock time compared with uncached routes. Those results are evidence for that hardware, traffic, model artifact, and harness version. They should be reproduced locally before becoming policy [68].

> **Key Point**
>
> A benchmark result is not a deployment guarantee. It is a starting hypothesis for your own workload.

A team should maintain an internal problem pack containing examples from its actual failure history: framework migrations, dependency conflicts, security defects, generated-code regressions, test isolation problems, build-system errors, and organization-specific architecture rules. Every model, harness, router, and backend upgrade should run that pack before it becomes the default route.

## 5.20 The Life of One Task

A component inventory can still leave the system feeling abstract. The following trace shows how one task moves through the complete control plane.

- The active loop mode selects the highest-priority unresolved task.
- The executor router observes that direct mode was not explicitly requested and selects the agent.
- Plan-level and task-level loop_strategy fields are resolved into one effective policy.
- Git records the accepted repository baseline before the attempt begins.
- The agent edits the repository and reports completion.
- The shell verification command fails and returns a concrete error.
- The candidate is rolled back because the failure left no usable progress; the hard-failure counter increases.
- The exact command, exit status, and relevant stderr are injected into the next attempt.
- The second attempt passes the built-in gates and the independent checker.
- The risk policy confirms that the changed paths and blast radius are authorized.
- Git commits the verified change, making it the baseline for the next task.
- The runlog records executor, strategy, attempts, failure count, duration, outcome, and escalation status.
- The loop mode is asked for the next task; if none exists, plan-level verification decides whether the run may finish.

The trace reveals why planning, inference, verification, authorization, recovery, and observability cannot be designed as unrelated features. They are transitions in one evidence-driven state machine.

## 5.21 An End-to-End Operating Procedure

The following procedure turns the architecture into a repeatable local workflow.

**Step 1: prepare the repository.**

```bash
cd ~/local-llm-workspace
mkdir -p prj/my_project
cd prj/my_project
git init
mkdir -p .claude/plans
```

Add a .``gitignore that protects the loop’s transient state, logs, dependency directories, and local secrets. Make an initial human-reviewed commit before allowing the agent to act.

**Step 2: define the task plan.**

Create or generate an ordered plan. Every task should have a narrow target and executable evidence. Add a final integration task whose verification command runs the full relevant suite.

**Step 3: bind configuration to the project.**

Set dev_root, plan_file, active_model, permissions, budgets, and verification plugins. Prefer relative paths inside a portable workspace; avoid user specific absolute paths in versioned configuration.

**Step 4: run the pre-flight.**

Check model artifacts, ports, service health, router destination, cloud-key absence, repository cleanliness, test baseline, free disk, and memory headroom. Abort on ambiguity rather than silently choosing a different provider.

**Step 5: start in supervised mode.**

For a new repository, model, or policy, approve tasks one at a time. Observe whether task boundaries and verification commands are strong enough. Move to unattended plan mode only after the same class of work behaves predictably.

**Step 6: launch the loop.**

```bash
cd ~/local-llm-workspace
bash bin/launch_kowalski.bash

# Equivalent explicit command:
# env/bin/python -m llmstack.cli run
```

Run the dashboard in another terminal and treat warnings as control inputs, not as post-mortem decoration.

**Step 7: review the output at three levels.**

**Task evidence:** inspect gate output and the task commit.

**Plan evidence:** run the complete suite and review cross-task integration.

**Engineering judgment:** examine architecture, readability, security, and maintainability that executable tests may not capture.

**Step 8: preserve the telemetry and decision record.**

Record the model artifact, backend, stability profile, harness version, plan revision, test result, and relevant performance metrics. A reproducible local loop is not merely able to rerun the model. It is able to reconstruct the conditions under which a change was accepted.

## 5.22 Failure Modes and Their Design Responses

| Failure mode | Observable symptom | Engineering response |
| --- | --- | --- |
| Cold prefill cliff | Minutes before the first token; cache hit collapses | Reduce uncached suffix, stabilize prompt prefix, split task, lower snapshot cap |
| Unified-memory exhaustion | Metal command-buffer failure or server abort during prefill | Apply safer profile, reduce cache/snapshot, downgrade model, restart through watchdog |
| Narration instead of action | Agent reports success without a changed file | Require change gate and target-file diff |
| Valid but incomplete output | Syntax passes but required behavior is absent | Add feature markers and focused behavior tests |
| Orphan artifact | New file exists but application never imports or references it | Add wiring gate and project graph checks |
| Truncated large file | Parser error or missing tail after long generation | Roll back invalid output; resume only from a valid checkpoint or switch to targeted agent edit |
| Whole-file regression | A rewrite restores one feature but removes another | Prefer edit strategy for large files; strengthen regression suite |
| Agent-format failure | Tool or content-block translation errors repeat | Retry with captured evidence; route self-contained work to direct mode |
| Timeout disagreement | One layer aborts while another is still processing | Propagate one timeout policy through the stack |
| Retry loop with no learning | Same error repeats with nearly identical output | Inject exact verifier failure and change executor or task boundary |
| Plan state rolled back | Completed status disappears after git reset | Keep loop state outside rollback boundary or explicitly ignore it |
| Risk-policy violation | Candidate passes tests but touches denied paths or too many files | Roll back and halt for human review; do not retry as a correctness problem |
| Advisory review unavailable | Model review times out or provider fails | Preserve mandatory deterministic evidence; record the missing advisory signal explicitly |
| Accidental cloud routing | Requests leave localhost despite local intent | Unset keys, render router config, verify destination, monitor egress |
| Telemetry leakage | Prompts stay local but metadata leaves the machine | Disable statistics, tracing, hooks, plugins, and unwanted updates |
| False confidence from speed | High tokens/s but low task success | Optimize time-to-verified-task and internal problem-pack pass rate |
| Overfitted benchmark | Excellent public score, poor repository performance | Maintain a domain-specific evaluation pack and regression history |

*Table 5.10: Common local-loop failure modes and the architectural mechanisms that contain them.*

## 5.23 Managing Model, Harness, and Policy Drift

Long-lived loops change when a hosted model is silently updated, a model ID is retired, tool behaviour changes, a skill file evolves, an evaluator prompt is modified, repository architecture shifts, or a retrieval corpus becomes stale. A responsible lifecycle includes:

**Pin.** Record the exact model artifact, harness version, tool versions, and policy files that produced verified results. Treat this configuration as the known-good baseline.

**Evaluate.** Run the internal problem pack against any proposed change before deploying it.

**Shadow.** Run the new configuration in parallel without acting on its output. Compare pass rates, retry distributions, and cost.

**Canary.** Route a small fraction of real work to the new configuration and observe production evidence.

**Promote.** Replace the production route only after canary evidence meets acceptance criteria.

**Monitor.** Track verification pass rate, retry distribution, cost, and escalation frequency after promotion.

**Roll back.** Revert to the pinned configuration if post-promotion metrics degrade beyond a defined threshold.

**Recertify.** Periodically re-evaluate pinned configurations against the current problem pack and updated repository state.

> **Version-sensitive content**
>
> The architectural principles in this chapter are stable. The specific package names, model artifacts, version numbers, ports, and compatibility patches are current as of July 2026 and will age. Consult the online repository for the latest supported versions and configuration instructions.

## 5.24 The Durable Engineering Principles

The reference stack is an implementation, not the definition of a local loop. Its durable principles are the Loop Engineering Contract from Chapter 1 plus four local-runtime obligations:

**The executor is replaceable.** Model, backend, compression layer, and routing strategy may change without changing the task and evidence contracts.

**Task selection is policy.** The kernel executes state transitions; a pluggable strategy decides which authorized work enters the kernel.

**Failure preserves knowledge.** Checkpoints, runlogs, verifier evidence, and curated lessons survive worker termination and support a changed next attempt.

**Locality changes economics and control, not correctness.** Owning the hardware may reduce marginal cost and improve data control, but it does not remove the need for protected verification, authorization, incident response, or task-specific acceptance measurement.

The model is therefore the most visible component and often the least durable one. The operable asset is the contract connecting intent, state, policy, evidence, side effects, budgets, and human authority.

## 5.25 What This Chapter Established

A full local loop is a control system around a replaceable probabilistic executor. Its kernel selects one authorized task, creates an isolated attempt, collects evidence, interprets the outcome, preserves a checkpoint, applies retry or resume budgets, records telemetry, and either accepts or escalates. Local inference becomes engineering only when this lifecycle is reproducible and observable.

> **Production admission gate**
>
> Do not admit a task class to unattended execution until:
>
> 1. the installation and configuration can be reproduced from pinned inputs;
> 2. the task, evidence, authority, and side-effect contracts are versioned;
> 3. protected verification has a calibrated known-good and known-bad set;
> 4. retry, resume, timeout, cost, and escalation budgets are enforced;
> 5. external actions have idempotency or an explicit approval/compensation design;
> 6. incident response has been exercised on a disposable run;
> 7. task-specific acceptance and total cost per accepted outcome are measured.

The complete stack is not the default answer for every workflow. Chapter 6 uses observed failure modes to decide which parts of this architecture are justified and which would add only latency, cost, and new failure classes.
