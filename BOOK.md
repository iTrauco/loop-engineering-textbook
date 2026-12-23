# Loop Engineering for AI Agents: A Critical Assessment

> ⟦?⟧ marks a symbol, number or equation missing from the source text. Figures are missing too; their captions are kept.

## Contents

- [1 Loop Engineering for AI Agents: A Critical Assessment](#1-loop-engineering-for-ai-agents-a-critical-assessment)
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
- [2 The Organization Becomes a Loop](#2-the-organization-becomes-a-loop)
  - [2.1 From a New Tool to a New Institution](#21-from-a-new-tool-to-a-new-institution)
  - [2.2 The Loop Becomes the Unit of Production](#22-the-loop-becomes-the-unit-of-production)
  - [2.3 Five Organizational Laws of Loop Engineering](#23-five-organizational-laws-of-loop-engineering)
  - [2.4 The Loop-Native Development Team](#24-the-loop-native-development-team)
    - [2.4.1 Intent Owner](#241-intent-owner)
    - [2.4.2 Loop Engineer or Loop Operator](#242-loop-engineer-or-loop-operator)
    - [2.4.3 Domain Builder](#243-domain-builder)
    - [2.4.4 Independent Verifier](#244-independent-verifier)
    - [2.4.5 Platform and Governance Steward](#245-platform-and-governance-steward)
    - [2.4.6 Human Escalation Owner](#246-human-escalation-owner)
  - [2.5 What Happens to Hierarchy and Management?](#25-what-happens-to-hierarchy-and-management)
    - [2.5.1 Managers Stop Being Human Message Buses](#251-managers-stop-being-human-message-buses)
    - [2.5.2 Span of Leverage Increases, but So Does Risk](#252-span-of-leverage-increases-but-so-does-risk)
    - [2.5.3 Decision Rights Must Be Redesigned](#253-decision-rights-must-be-redesigned)
  - [2.6 Three Enterprise Operating Models](#26-three-enterprise-operating-models)
    - [2.6.1 The Centralized AI Factory](#261-the-centralized-ai-factory)
    - [2.6.2 The Fully Embedded Model](#262-the-fully-embedded-model)
    - [2.6.3 The Federated Loop Platform](#263-the-federated-loop-platform)
  - [2.7 The New Management System: From Activity to Evidence](#27-the-new-management-system-from-activity-to-evidence)
    - [2.7.1 Outcome Metrics](#271-outcome-metrics)
    - [2.7.2 Flow Metrics](#272-flow-metrics)
    - [2.7.3 Loop Control Metrics](#273-loop-control-metrics)
    - [2.7.4 Economic Metrics](#274-economic-metrics)
    - [2.7.5 Human-System Metrics](#275-human-system-metrics)
  - [2.8 Governance Moves into the Runtime](#28-governance-moves-into-the-runtime)
    - [2.8.1 A Minimal Evidence Record](#281-a-minimal-evidence-record)
  - [2.9 Data and Context Become Organizational Infrastructure](#29-data-and-context-become-organizational-infrastructure)
    - [2.9.1 From Tribal Knowledge to Versioned Context](#291-from-tribal-knowledge-to-versioned-context)
    - [2.9.2 Context Has a Supply Chain](#292-context-has-a-supply-chain)
  - [2.10 The Workforce Impact: Rebundling, Not Simple Replacement](#210-the-workforce-impact-rebundling-not-simple-replacement)
    - [2.10.1 AI as a Cybernetic Teammate](#2101-ai-as-a-cybernetic-teammate)
    - [2.10.2 The Apprenticeship Problem](#2102-the-apprenticeship-problem)
    - [2.10.3 The Senior Engineer Becomes an Institutional Designer](#2103-the-senior-engineer-becomes-an-institutional-designer)
    - [2.10.4 Trust Must Be Calibrated, Not Maximized](#2104-trust-must-be-calibrated-not-maximized)
  - [2.11 Failure Modes of the Loop-Native Organization](#211-failure-modes-of-the-loop-native-organization)
    - [2.11.1 Shadow Loops](#2111-shadow-loops)
    - [2.11.2 Output Inflation](#2112-output-inflation)
    - [2.11.3 Verifier Monoculture](#2113-verifier-monoculture)
    - [2.11.4 Accountability Diffusion](#2114-accountability-diffusion)
    - [2.11.5 Knowledge Hollowing](#2115-knowledge-hollowing)
    - [2.11.6 Cost Opacity](#2116-cost-opacity)
    - [2.11.7 Automation Theatre](#2117-automation-theatre)
    - [2.11.8 Escalation Saturation](#2118-escalation-saturation)
  - [2.12 A Transition Roadmap](#212-a-transition-roadmap)
  - [2.13 A Practical Design Method for Leaders](#213-a-practical-design-method-for-leaders)
  - [2.14 What Changes for the Company as a Whole](#214-what-changes-for-the-company-as-a-whole)
  - [2.15 The Leadership Paradox](#215-the-leadership-paradox)
  - [2.16 What This Chapter Established](#216-what-this-chapter-established)
- [3 The Economics of Loop Engineering](#3-the-economics-of-loop-engineering)
  - [3.1 Introduction: From Cheap Assistance to Variable-Cost Production](#31-introduction-from-cheap-assistance-to-variable-cost-production)
  - [3.2 The Unit of Account Has Changed](#32-the-unit-of-account-has-changed)
  - [3.3 The Cost Structure of a Loop](#33-the-cost-structure-of-a-loop)
    - [3.3.1 Context accumulation and execution cost](#331-context-accumulation-and-execution-cost)
    - [3.3.2 Cost per accepted outcome](#332-cost-per-accepted-outcome)
      - [3.3.2.1 Benchmarks are priors, not production acceptance rates](#3321-benchmarks-are-priors-not-production-acceptance-rates)
    - [3.3.3 Retries, correlation, and escalation](#333-retries-correlation-and-escalation)
  - [3.4 The Individual Contributor: Productivity Is Heterogeneous](#34-the-individual-contributor-productivity-is-heterogeneous)
    - [3.4.1 A contributor-level value scorecard](#341-a-contributor-level-value-scorecard)
    - [3.4.2 The productivity ratchet](#342-the-productivity-ratchet)
    - [3.4.3 Skill compression and the apprenticeship problem](#343-skill-compression-and-the-apprenticeship-problem)
  - [3.5 The Organization: Local Speed Is Not System Throughput](#35-the-organization-local-speed-is-not-system-throughput)
    - [3.5.1 The bottleneck migrates](#351-the-bottleneck-migrates)
    - [3.5.2 The organizational production function](#352-the-organizational-production-function)
    - [3.5.3 From fixed labor to hybrid variable production](#353-from-fixed-labor-to-hybrid-variable-production)
  - [3.6 Who Captures the Surplus?](#36-who-captures-the-surplus)
  - [3.7 Organizational Design Under Loop Engineering](#37-organizational-design-under-loop-engineering)
    - [3.7.1 The team does not disappear; its shape changes](#371-the-team-does-not-disappear-its-shape-changes)
    - [3.7.2 A new internal platform function](#372-a-new-internal-platform-function)
    - [3.7.3 Verification becomes a first-class economic capability](#373-verification-becomes-a-first-class-economic-capability)
    - [3.7.4 The economic control loop](#374-the-economic-control-loop)
  - [3.8 Metrics: Measure Verified Flow, Not Adoption](#38-metrics-measure-verified-flow-not-adoption)
  - [3.9 Four Economic Failure Modes](#39-four-economic-failure-modes)
  - [3.10 An Operating Model for Sustainable Loop Economics](#310-an-operating-model-for-sustainable-loop-economics)
  - [3.11 Three Organizational Scenarios](#311-three-organizational-scenarios)
  - [3.12 Management Principles](#312-management-principles)
  - [3.13 End-to-End Case Study: A Regulated Maintenance Loop](#313-end-to-end-case-study-a-regulated-maintenance-loop)
  - [3.14 What This Chapter Established](#314-what-this-chapter-established)
- [4 The Ralph Loop: Persistent Progress Through Fresh Context](#4-the-ralph-loop-persistent-progress-through-fresh-context)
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
- [5 Building a Full Local AI Loop](#5-building-a-full-local-ai-loop)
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
- [6 Choosing the Right Loop](#6-choosing-the-right-loop)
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

---

# 1 Loop Engineering for AI Agents: A Critical Assessment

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

⟦missing equation⟧ (1.1)

where ⟦?⟧ is the persistent goal or prompt, ⟦?⟧ is externalized state, ⟦?⟧ is a verification function, ⟦?⟧ is a resource budget, and ⟦?⟧ is an escalation policy. The control structure around ⟦?⟧ can be deterministic and auditable. The function invoked inside each iteration is not: the model chooses actions probabilistically from the current context.

This is what makes loops both powerful and dangerous. They can recover from an unsuccessful attempt because the next iteration may choose a different strategy. They can also drift because failures are not merely retried; they are reinterpreted by another probabilistic execution.

### 1.10.2 Context depth, duration, and reliability

The mechanism that makes iteration count a first-class design variable is context rot. As a single run grows, more tokens are consumed by history, tool output, discarded plans, and corrections. Reliability does not necessarily increase with more transcript. Figure 1.13 frames the three-way tension among context depth, run duration, and reliability.

*[FIGURE: image not included in the pasted text]*

*Figure 1.13: The qualitative triangle of trade-offs sketched in the source newsletter.*

The reliability curve in Figure 1.14 isolates the same problem along a single dimension: once context utilization crosses the degradation threshold, additional history can reduce rather than improve the quality of the agent’s decisions.

*[FIGURE: image not included in the pasted text]*

*Figure 1.14: A stylized reliability curve against context utilization. The onset and shape of degradation are model-, task-, and harness-dependent. The informal “Dumb Zone” label describes the region in which accumulated context has become an operational liability. A loop should measure degradation signals and reset context by policy rather than rely on a universal percentage.*

### 1.10.3 Compounding drift across iterations

If a single unattended iteration has probability ⟦?⟧  of introducing an undetected error, then ⟦?⟧  unchecked iterations succeed cleanly only with probability

⟦missing equation⟧ (1.2)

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


---

# 2 The Organization Becomes a Loop

> Organizations which design systems (in the broad sense used here) are constrained to produce designs which are copies of the communication structures of these organizations.
>
> — Melvin E. Conway, How Do Committees Invent? [16]

This chapter examines the organizational transformation that follows when autonomous loops become the unit of production. It develops five organizational laws, defines the roles in a loop-native team, analyzes three enterprise operating models, proposes a balanced measurement system, and traces the transition from assisted individuals to institutional loop networks.

The introduction of Loop Engineering for AI Agents is not merely a tooling upgrade for software developers. It changes the unit of work, the shape of teams, the meaning of management, the location of governance, the economics of delivery, and the way accountability is exercised. Once an AI agent can plan, write, test, inspect, retry, and escalate, the organization is no longer deciding only how people should execute tasks. It is deciding how intent is converted into action by a mixed human–machine system.

That is an institutional question.

An earlier essay, From Turing Machines to Turing Institutions, argued that AI transformation unfolds in three broad movements: substitution, reinvention, and institution-building [17]. The first movement inserts AI into existing work. The second redesigns the workflow around AI. The third creates new rules of coordination, decision rights, trust, and value. Loop Engineering belongs to the transition between the second and third movements. A loop is a technical mechanism, but a population of loops—connected to repositories, data, deployment systems, budgets, policies, and people—becomes an organizational operating model.

This chapter explains that operating model. Its central claim is simple:

> **Central thesis**
>
> The organizational value of AI does not come from generating more code. It comes from redesigning the socio-technical system so that intent can flow through bounded autonomous loops, while evidence, accountability, and control remain explicit.

The distinction matters because current evidence is already warning leaders against a tool-first interpretation. DORA’s 2025 research describes AI as an amplifier: it magnifies both strong organizational capabilities and existing dysfunctions [18]. Individual gains can disappear into testing queues, security reviews, architecture bottlenecks, unclear priorities, and fragile deployment processes. Earlier DORA research found that higher AI adoption was associated with improved individual experience but also with lower delivery throughput and stability when teams allowed larger batches and downstream bottlenecks to grow [19]. The lesson is not that AI fails. The lesson is that optimizing the coder while leaving the delivery system unchanged is a local optimization.

## 2.1 From a New Tool to a New Institution

The history of industrial transformation repeatedly shows a delay between adopting a technology and redesigning the organization around it. Electricity initially replaced steam while factories preserved the same layout. Computers initially digitized paper processes while organizations preserved the same approvals. Cloud initially moved servers while preserving data-centre assumptions. AI coding assistants are repeating the pattern: they are being inserted into teams whose planning, review, risk, budgeting, staffing, and governance models were designed for human execution speed.

Loop Engineering breaks that assumption. In a conventional software organization, work is decomposed because humans have limited time, attention, and specialization. A requirement is translated into tickets; tickets are assigned to individuals; individuals coordinate through meetings; changes move through handoffs; reviewers inspect the result; operations deploy and monitor it. In a loop-native organization, a bounded objective can be delegated to a persistent execution system that consumes machine time, context, tools, and verification rather than only human hours.

The result is not simply “faster development”. It is a different production function.

*[FIGURE: image not included in the pasted text]*

*Figure 2.1: The organizational transition from tool adoption to loop-native institution-building.*

The first organizational error is therefore to treat Loop Engineering as a developer productivity programme. It is closer to the introduction of a new operating system for the enterprise. It changes:

- what counts as a unit of work;
- where decisions are made;
- which constraints must be encoded rather than remembered;
- how quality is demonstrated;
- how capacity is budgeted;
- how teams learn;
- and who remains accountable when execution is delegated.

## 2.2 The Loop Becomes the Unit of Production

Traditional organizations manage people, projects, and tickets. Loop-native organizations increasingly manage intent, boundaries, evidence, and exceptions.

A loop receives an objective and a bounded environment. It gathers context, plans, acts through permitted tools, validates its output, retries within a budget, and either completes with evidence or escalates. The loop may last minutes or days. It may produce code, tests, documentation, infrastructure, analysis, migration plans, incident remediation, or a combination of these. What matters is that the loop is not a single model call. It is a controlled production process.

This changes the managerial object. Managers no longer need to ask only, “Who is doing this task?” They must ask:

- What intent has been delegated?
- What is the task boundary?
- Which tools, repositories, data, and environments are available?
- What evidence constitutes completion?
- Which verifier is independent enough to challenge the maker?
- What budget limits retries, tokens, elapsed time, and external cost?
- Which conditions require human escalation?
- Who is accountable for accepting the result?

The fundamental shift is shown in Figure 2.2.

*[FIGURE: image not included in the pasted text]*

*Figure 2.2: The unit of management moves from assigning human activity to governing a bounded production loop.*

This does not eliminate people. It relocates human value. Humans become more important at the points where context is ambiguous, objectives conflict, trade-offs are political, evidence is incomplete, or accountability cannot be automated. The organization should not aim for human absence. It should aim for human leverage: people spend less time transporting information and more time shaping intent, resolving exceptions, and improving the system.

## 2.3 Five Organizational Laws of Loop Engineering

The introduction of loops reveals several recurring laws. They are not laws of physics, but they are strong enough to guide organizational design.

### Law 1: AI Amplifies the Existing System

AI does not enter a neutral organization. It enters a system with existing architecture, incentives, documentation, trust, debt, and bottlenecks. DORA’s central finding is that AI amplifies this substrate [18]. McKinsey’s 2025 Superagency research reinforces the point: 92 percent of companies plan to increase AI investments, yet only 1 percent of leaders call their organizations mature, because the barrier is leadership and organizational design rather than technology [37]. A team with clear priorities, healthy data, small batches, robust version control, and a reliable platform can convert generation speed into business outcomes. A team with unclear ownership and fragile delivery simply creates ambiguity and rework faster.

Therefore, the readiness question is not, “Which model should we buy?” It is, “Which parts of our operating system will be amplified?”

### Law 2: The Bottleneck Moves Downstream

When generation becomes cheaper, scarcity moves elsewhere. Review capacity becomes scarce. Test environments become scarce. Product decisions become scarce. Security approval becomes scarce. Domain expertise becomes scarce. Production confidence becomes scarce.

DORA’s findings describe a downstream bottleneck pattern: local coding gains are absorbed by slower stages in the value stream [20]. This is why the first visible effect of AI may be a larger pull-request queue rather than a shorter lead time. Faster code generation can create larger batches, more review load, and greater instability if the rest of the system is not redesigned [19, 21].

*[FIGURE: image not included in the pasted text]*

*Figure 2.3: Local acceleration moves the constraint rather than removing it.*

### Law 3: Accountability Cannot Be Delegated to the Model

An agent may execute a task, but it cannot carry fiduciary, legal, managerial, or professional accountability in the human sense. The organization remains responsible for the system it designs, the authority it grants, the data it exposes, the decisions it accepts, and the harm it fails to prevent.

This has an immediate design consequence: every loop needs an explicit accountability owner. That person or role may not inspect every line, but must own the decision to delegate, the adequacy of controls, and the acceptance criteria. A vague “human in the loop” is not enough. The organization must specify which human, at which decision point, with what information, and with what authority.

NIST’s AI Risk Management Framework places governance across the full lifecycle and organizes risk work around govern, map, measure, and manage [22, 23]. ISO/IEC 42001 similarly treats AI governance as an organization-wide management system rather than a property of a single application [24]. Loop Engineering operationalizes these principles by attaching responsibility and evidence to each execution boundary.

### Law 4: Verification Becomes a First-Class Production Capability

In deterministic software engineering, verification is often treated as a stage: code is written, then reviewed and tested. In Loop Engineering, verification is part of the production mechanism itself. The maker and checker form a coupled system. The verifier decides whether the loop advances, retries, blocks, or escalates.

This turns verification into organizational capacity. Test strategy, evidence design, evaluation datasets, policy checks, observability, and adversarial review are no longer support activities. They are throughput-enabling assets. The organization that can verify cheaply and reliably can delegate more work safely. The organization that cannot verify remains trapped in manual supervision.

The strategic scarce resource may therefore shift from people who can produce an answer to systems and people who can determine whether the answer is acceptable.

### Law 5: Effective Governance Must Be Executable

A policy in a document is useful, but a loop does not read organizational intent the way an experienced employee does. Rules must be translated into machine-actionable constraints: allowed tools, protected branches, data classifications, approval thresholds, budget ceilings, mandatory tests, evidence schemas, and escalation paths.

This is the difference between policy as prose and policy as runtime control. The former explains expected behaviour. The latter shapes possible behaviour.

A mature organization needs both. Prose communicates purpose and judgment. Executable controls prevent predictable violations and produce evidence. The combination creates a governed path that is easier to follow than the shadow path.

## 2.4 The Loop-Native Development Team

The common prediction that AI will simply make development teams smaller is too crude. Some teams may shrink. Others may deliver more scope with the same headcount. New platform, verification, governance, and product-discovery responsibilities may grow. The more reliable conclusion is that roles will be rebundled around intent and control rather than around manual task execution.

A loop-native team does not require a new job title for every responsibility. In a small organization, one person may carry several roles. In a regulated enterprise, they may be separated for independence. The essential roles are functional, not bureaucratic.

| Setting | Typical allocation | Independence requirement |
| --- | --- | --- |
| Small team | Product lead, senior engineer, and platform owner combine the six functions | The person accepting high-risk work should not rely only on the maker’s judgment |
| Product organization | Product owner holds intent; engineers operate loops; a platform team supplies identity, policy, and evidence services | Verification ownership is separated for material changes |
| Regulated enterprise | Intent, operation, verification, platform governance, and escalation are assigned explicitly | Control functions and irreversible approvals remain organizationally independent |

*Table 2.1: The loop-native roles are accountability domains, not six mandatory job titles.*

### 2.4.1 Intent Owner

The Intent Owner defines the problem, desired outcome, constraints, and acceptance evidence. This is an evolution of product ownership. Instead of feeding a backlog of implementation tasks, the Intent Owner creates bounded missions that a human–agent system can execute.

Good intent is not a longer prompt. It is a structured contract containing:

- the user or business outcome;
- scope and non-scope;
- architectural and policy constraints;
- examples and counterexamples;
- required evidence;
- risk classification;
- and escalation conditions.

As execution becomes cheaper, intent quality becomes more economically important. A poor specification can consume thousands of automated actions before anyone notices that the loop is solving the wrong problem.

### 2.4.2 Loop Engineer or Loop Operator

The Loop Engineer designs and operates the autonomous process. This role selects models, assembles context, configures tools, defines retry logic, manages state, and tunes the boundary between autonomous action and human intervention.

The role is not equivalent to prompt engineering. Prompting is one component. The deeper work is systems engineering: designing a process that remains useful despite probabilistic outputs, partial context, model drift, tool failure, and ambiguous evidence.

### 2.4.3 Domain Builder

The Domain Builder contributes architecture, domain knowledge, and implementation judgment. In many cases this is the evolved software engineer. The builder writes less routine code and spends more time creating reusable constraints, reference implementations, tests, interfaces, migration patterns, and domain models that make future loops safer.

The best engineers become force multipliers not because they personally produce every change, but because they encode high-quality decisions into the environment used by many loops.

### 2.4.4 Independent Verifier

The Verifier owns the evidence model and challenges the output. Independence can be achieved through a different model, a different context, deterministic tests, policy engines, human review, or a combination. The verifier must not merely repeat the maker’s reasoning.

In high-risk contexts, separation of duties becomes crucial. The same person or agent should not define the acceptance criterion, generate the implementation, and waive the failed control. A loop-native organization needs an explicit answer to the old governance question: who watches the watcher?

### 2.4.5 Platform and Governance Steward

The Platform Steward provides the paved road: approved models, identity, secrets, environments, logging, cost controls, artifact storage, test harnesses, policy checks, and observability. DORA’s platform research argues that an internal platform becomes the distribution and governance layer that converts AI speed into systemic improvement [20].

Without this role, each team builds a private agent stack. The result is duplicated cost, inconsistent controls, inaccessible evidence, and shadow automation.

### 2.4.6 Human Escalation Owner

The Escalation Owner resolves situations that exceed the loop’s authority or confidence. This role may be a senior engineer, product leader, security officer, legal expert, operations lead, or incident commander depending on the issue. The essential property is not seniority but decision authority.

A loop that can stop is safer than a loop that must always answer. An organization that can absorb escalations is more autonomous than one that pretends exceptions do not exist.

*[FIGURE: image not included in the pasted text]*

*Figure 2.4: Functional roles in a loop-native team. Roles may be combined, but responsibilities must remain explicit.*

## 2.5 What Happens to Hierarchy and Management?

AI can reduce the cost of coordination. Agents can summarize, route, track, compare, schedule, and maintain state. This puts pressure on management layers whose primary function is information transport. But it does not follow that middle management disappears. It means management must justify itself through judgment, system design, coaching, prioritization, and exception handling rather than through status aggregation.

The likely organizational change is not simple flattening. It is a compression and re-specialization of hierarchy.

### 2.5.1 Managers Stop Being Human Message Buses

In many organizations, managers spend substantial time collecting updates, translating strategy into tasks, reconciling reports, and transmitting decisions between layers. A well-designed loop platform can automate much of this information movement. Persistent state and evidence make progress observable without another meeting.

Managers who were primarily message buses will feel threatened because the coordination function is being automated. Managers who create clarity, resolve trade-offs, develop people, protect focus, and improve the operating system become more valuable.

### 2.5.2 Span of Leverage Increases, but So Does Risk

One leader may supervise more concurrent work because each loop can progress independently. Yet supervising ten autonomous loops is not the same as managing ten people. Machine work can scale faster than human attention, and errors can propagate before a leader notices. The manager’s new constraint becomes exception bandwidth.

This suggests a new capacity measure:

⟦missing equation⟧ (2.1)

The formula is conceptual rather than predictive—its units depend on a defined time period and an assumed escalation-service rate—but it captures a real design principle. Organizations should not maximize the number of active loops. They should maximize useful autonomous work while keeping escalation demand within the capacity of qualified humans.

### 2.5.3 Decision Rights Must Be Redesigned

Traditional approval matrices are built around monetary amounts, job grades, and project stages. Loop-native systems require additional dimensions:

- data sensitivity;
- production impact;
- reversibility;
- blast radius;
- novelty;
- confidence and evidence quality;
- external communication;
- and legal or regulatory classification.

A low-cost code change may deserve senior review if it touches identity or market calculations. A high-token documentation task may be safely autonomous. Authority should follow risk, not only cost.

## 2.6 Three Enterprise Operating Models

Companies will organize Loop Engineering in different ways. Three patterns are likely to recur.

### 2.6.1 The Centralized AI Factory

A central team owns models, agents, prompts, integrations, and delivery. This offers strong control and rapid standardization, but it creates a queue and separates automation experts from domain context. The central team becomes another dependency.

This model is useful during early experimentation or in highly constrained environments, but it rarely scales as the final operating model.

### 2.6.2 The Fully Embedded Model

Every product team builds and operates its own loops. Domain fit is high and experimentation is fast, but duplication and risk grow. Teams select different models, invent incompatible evidence formats, and create inconsistent access paths. Costs become opaque and controls drift.

This is the natural outcome when central governance says only “no” and offers no usable alternative.

### 2.6.3 The Federated Loop Platform

A central platform provides identity, approved models, policy, observability, cost management, secure tools, evaluation infrastructure, and reusable loop components. Product teams own intent, domain context, local verification, and business outcomes. A cross-functional governance group defines risk tiers and exceptions.

This federated design is usually the most sustainable. It preserves local autonomy while creating a common institutional layer.

*[FIGURE: image not included in the pasted text]*

*Figure 2.5: A federated enterprise model: central platform and governance, distributed domain ownership, shared evidence.*

The key design choice is that the platform must be a product, not a control tower. DORA recommends a user-centric, product-oriented approach to internal platforms because adoption depends on whether the paved road actually reduces developer friction [20]. This is consistent with Westrum’s organisational-culture typology: generative cultures—characterized by high cooperation, shared risks, and active information seeking—produce better safety outcomes and higher performance than pathological or bureaucratic alternatives [38]. Governance succeeds when the compliant path is easier, faster, and more observable than the unmanaged path.

## 2.7 The New Management System: From Activity to Evidence

The arrival of AI makes traditional software productivity metrics even more dangerous. Lines of code, commits, tickets closed, story points, and prompt volume can all rise while customer value and reliability decline. The SPACE framework already warned that developer productivity cannot be represented by one dimension; it spans satisfaction, performance, activity, communication, and efficiency [25]. Loop Engineering requires an equally multidimensional scorecard.

The objective is not to measure how much the machine did. It is to measure whether the socio-technical system produced valuable, trustworthy outcomes at acceptable cost.

### 2.7.1 Outcome Metrics

These connect the loop to the reason it exists:

- adoption, retention, customer satisfaction, or task success;
- business cycle time reduced;
- incident or operational burden removed;
- revenue protected or enabled;
- and time from validated intent to observed user value.

DORA emphasizes that a user-centric focus prevents AI from turning teams into faster feature factories; teams with strong user focus show higher organizational performance [26]. The loop must be steered by outcomes, not output volume.

### 2.7.2 Flow Metrics

These reveal whether the whole value stream improved:

- change lead time;
- deployment frequency;
- queue time at verification and approval stages;
- failed deployment recovery time;
- change failure rate;
- deployment rework rate;
- and batch size.

The five DORA software delivery metrics remain useful because they focus on throughput and instability at team or service level rather than individual activity [27].

### 2.7.3 Loop Control Metrics

Loop-native systems add a new class of observability:

- first-pass verification rate;
- retry distribution;
- human intervention rate;
- blocked / escalated ratio;
- evidence completeness;
- rollback and recovery frequency;
- policy-denial rate;
- context retrieval failure rate;
- and time to safe stop.

A falling intervention rate is not automatically good. It may indicate better autonomy, or it may indicate that humans have stopped looking. Control metrics must be interpreted with quality and outcome measures.

### 2.7.4 Economic Metrics

At organizational level, management needs only enough economic visibility to connect control quality with resource allocation: cost per accepted outcome, human review cost by risk tier, abandoned-compute cost, and expected failure exposure. Token spend is an input, not a result. Chapter 3 develops the full cost model and the conditions under which local speed does or does not become system value.

### 2.7.5 Human-System Metrics

The operating model must remain sustainable for people:

- developer satisfaction and trust;
- cognitive load;
- uninterrupted focus time;
- escalation burden;
- confidence in understanding generated changes;
- learning and skill progression;
- and psychological safety when challenging or stopping a loop.

> **Case Study**
>
> METR’s 2025 randomized study found experienced open-source developers took longer with early-2025 AI tools in its specific setting, while participants believed they had become faster [28]. METR later warned that those results were outdated and that early-2026 measurement was complicated by selection effects, providing only weak evidence about the size of newer speedups [29]. The organizational lesson is durable: perceived acceleration and measured system performance can diverge. Leaders need telemetry, experiments, and comparison groups rather than enthusiasm alone.

*[FIGURE: image not included in the pasted text]*

*Figure 2.6: A balanced scorecard for Loop Engineering. No single activity metric can represent organizational productivity.*

## 2.8 Governance Moves into the Runtime

Loop Engineering converts governance from periodic review into continuous execution. This is necessary because autonomous systems act faster and more frequently than committees can meet.

The governance chain should connect four layers:

**Policy:** what the organization permits, prohibits, requires, and values.

**Controls:** executable restrictions and checks applied before, during, and after a loop.

**Evidence:** machine- and human-readable records showing what happened and why the result was accepted.

**Assurance:** independent evaluation, audit, incident learning, and management review.

*[FIGURE: image not included in the pasted text]*

*Figure 2.7: Governance as a closed management loop rather than a static policy document.*

This structure aligns naturally with NIST’s continuous govern–map–measure–manage cycle [23], with ISO/IEC 42001’s management-system approach and continual improvement model [24], and with ISO/IEC 42005’s emphasis on impact assessment across the AI lifecycle [30]. The standards do not prescribe a software loop architecture, but they reinforce the same organizational principle: AI governance must be embedded into lifecycle processes, monitored, and improved.

For European organizations, AI literacy is also an operating requirement, not a communication campaign. The EU AI Act’s Article 4 provisions on AI literacy have applied since February 2025, and official guidance stresses role- and risk-sensitive skills, including the ability to understand opportunities, limitations, and harms [31, 32]. For Loop Engineering, literacy must extend beyond knowing how to prompt. Staff need to understand delegation boundaries, evidence, automation bias, data exposure, model limitations, escalation, and the consequences of accepting machine-produced work.

### 2.8.1 A Minimal Evidence Record

Every material loop should produce a durable record containing at least:

- identity of the accountable owner;
- original intent and task boundary;
- risk tier and authority granted;
- model, tool, and policy versions;
- context sources and access decisions;
- actions performed and artifacts changed;
- verification criteria and results;
- retries, failures, and feedback;
- human interventions and waivers;
- final disposition: accepted, rejected, rolled back, or escalated.

The purpose is not surveillance. It is reconstructability. A trustworthy organization can explain not only what changed, but how the mixed human–machine process reached the decision.

## 2.9 Data and Context Become Organizational Infrastructure

In manual development, missing documentation slows people. In Loop Engineering, missing or misleading context can systematically corrupt automated work. Context therefore becomes infrastructure.

DORA distinguishes healthy data ecosystems and AI-accessible internal data as capabilities that amplify AI effectiveness [33, 34]. The implication is organizational: documentation, code ownership, service catalogs, architecture decisions, policy metadata, and operational telemetry can no longer be treated as optional housekeeping. They are the memory on which the loop depends.

### 2.9.1 From Tribal Knowledge to Versioned Context

A team relying on oral history may function while experienced people remain available. An autonomous loop cannot reliably infer that history. Organizations must convert critical tacit knowledge into versioned, retrievable, permission-aware context.

This includes:

- architecture decision records;
- service ownership and dependency maps;
- domain glossaries;
- coding and security standards;
- examples of approved implementations;
- known anti-patterns and deprecated components;
- runbooks and incident history;
- test data contracts;
- and explicit business invariants.

The act of preparing context for AI often exposes an older organizational problem: the company did not know what it knew, who owned it, or whether it was still true.

### 2.9.2 Context Has a Supply Chain

Context should be managed like a supply chain. Sources have provenance, freshness, owners, access rules, and quality. A retrieval result should not be trusted merely because it is internal. Deprecated code, stale wiki pages, and contradictory policy documents can produce confident but institutionally wrong output.

Useful context metrics include source freshness, ownership coverage, retrieval success, denied access, contradiction rates, and the proportion of critical services with curated reference material. DORA recommends least-privilege access and curated “gold-standard” sources rather than connecting agents through a universal service account [34].

## 2.10 The Workforce Impact: Rebundling, Not Simple Replacement

Loop Engineering will affect roles unevenly. Tasks that are explicit, reversible, testable, and context-rich are easier to delegate. Tasks involving contested objectives, political trade-offs, embodied knowledge, social trust, or ambiguous accountability remain human-intensive. Most jobs contain both.

The likely transformation is therefore rebundling. Work is decomposed and recombined around new comparative advantages.

### 2.10.1 AI as a Cybernetic Teammate

A large field experiment involving 776 professionals at Procter & Gamble found that individuals using generative AI could match the performance of two-person teams without AI on product innovation tasks; AI also reduced functional differences between technical and commercial participants [35]. The authors describe AI as a “cybernetic teammate” because it reproduced some benefits of collaboration and expertise integration.

For software organizations, this suggests that a developer supported by a loop may cover a broader problem space than a traditional specialist. Product, architecture, code, test, documentation, and operations boundaries can become more permeable. This supports the organizational-mitosis intuition introduced in the earlier article: smaller units may become capable of owning larger outcomes [17].

But broader capability does not mean infinite competence. The same interface can create the impression of expertise without the underlying mental model. Organizations should distinguish expanded reach from earned mastery.

### 2.10.2 The Apprenticeship Problem

Junior engineers historically learn by performing low-risk tasks, reading existing code, receiving review, and gradually building judgment. If AI absorbs the entry-level work, organizations may gain short-term throughput while destroying the pipeline that creates future experts.

A loop-native company must redesign apprenticeship deliberately. Junior staff should not merely approve generated code they do not understand. They should rotate through specification, verifier design, failure analysis, debugging, incident review, and model comparison. The learning objective shifts from producing boilerplate to understanding systems and evaluating evidence.

A useful rule is:

> **Learning rule**
>
> Never automate away a developmental task without replacing the learning mechanism it provided.

### 2.10.3 The Senior Engineer Becomes an Institutional Designer

Senior engineers increasingly create the environment in which others—human and machine—work. Their leverage comes from encoding architecture, constraints, test oracles, migration patterns, and escalation logic. They design the grammar of acceptable change.

This may increase the value of deep domain expertise. Models make generic implementation cheaper, but organization-specific judgment remains scarce. The senior engineer who understands why the system is the way it is can turn that knowledge into reusable context and controls.

### 2.10.4 Trust Must Be Calibrated, Not Maximized

High trust encourages use, but blind trust creates automation bias. Low trust forces people to redo all work, eliminating leverage. The target is calibrated trust: users understand when the loop is reliable, which evidence matters, and when to challenge it.

DORA reports that trust affects acceptance and productivity, while a substantial share of developers still report limited trust in AI outputs [19]. The organizational response should not be a campaign telling people to trust AI. It should be better grounding, smaller batches, transparent evidence, independent verification, and visible failure handling.

## 2.11 Failure Modes of the Loop-Native Organization

The most dangerous failures are not spectacular model hallucinations. They are organizational patterns that make weak automation appear normal.

### 2.11.1 Shadow Loops

Employees use unapproved tools because official processes are slow or absent. Sensitive context leaves the organization, evidence is lost, and management underestimates adoption. A prohibition-only strategy intensifies this failure mode. The remedy is a credible paved road, a clear AI stance, and proportionate controls. DORA identifies clarity about allowed tools and organizational support as an enabling capability [36].

### 2.11.2 Output Inflation

AI increases code, documents, tests, and tickets without increasing value. Reviewers drown, repositories grow, and maintenance cost rises. The organization celebrates activity metrics while outcomes stagnate.

The remedy is small batches, user outcomes, deletion incentives, and cost per accepted result rather than volume generated.

### 2.11.3 Verifier Monoculture

The maker and verifier share the same model, context, assumptions, and failure modes. The verification step becomes ceremonial. Independence requires diversity: deterministic checks, separate models, adversarial prompts, human sampling, and production telemetry.

### 2.11.4 Accountability Diffusion

The product owner believes engineering approved the change; engineering believes the agent followed policy; security believes the platform blocked unsafe actions; management believes a human was in the loop. Everyone participated, but no one owned acceptance.

The remedy is explicit decision rights and a named accountability owner in the evidence record.

### 2.11.5 Knowledge Hollowing

The organization ships more while fewer people understand the system. Generated code is accepted because tests pass, but architecture becomes opaque. When a novel incident occurs, the team lacks the mental model to recover.

The remedy is explanation requirements for critical changes, human-led incident analysis, architecture fitness functions, rotations, and deliberate learning work.

### 2.11.6 Cost Opacity

Local teams consume models, tools, and environments without visibility into total cost. A cheap demonstration becomes an expensive operating model. The remedy is budgets attached to value streams, model routing, reusable context, caching, stop conditions, and cost per verified outcome.

### 2.11.7 Automation Theatre

A company announces agents, but humans secretly repair every output. The loop appears autonomous because correction work is not measured. The remedy is to record intervention, rework, and exception burden explicitly.

> **A critical anti-pattern**
>
> Do not use autonomy percentage as a prestige metric. A loop that escalates appropriately may be safer and more valuable than one that completes everything by silently lowering quality.

*[FIGURE: image not included in the pasted text]*

*Figure 2.8: Authority should grow only as verification, governance, context, and human capability mature.*

### 2.11.8 Escalation Saturation

Escalation is safe only while humans can absorb it. A loop portfolio that generates more exceptions than owners can classify creates alert fatigue, delayed decisions, rubber stamping, and queue starvation. Organizations should measure exception arrival rate, age, severity, and reviewer capacity. When the queue exceeds its service objective, the correct response is to reduce autonomous scope or improve the acceptance contract—not to hide the alerts or increase retry depth.

## 2.12 A Transition Roadmap

Organizations should not attempt to jump directly from personal assistants to autonomous enterprise operation. The transition should expand authority only as evidence and institutional capability improve.

**Stage 1: assisted individuals.**

AI supports search, explanation, code completion, tests, and documentation. The organization establishes an acceptable-use stance, data rules, basic literacy, and approved tools. Measurement focuses on developer experience and local task outcomes. The principal risk is shadow use and misplaced confidence.

**Stage 2: bounded team loops.**

Teams delegate small, reversible tasks with explicit tests and human acceptance. State, logs, budgets, and retry limits are introduced. Work remains in small batches. The team learns which tasks are verifiable enough for delegation. The principal risk is bottleneck migration into review and integration.

**Stage 3: loop-native product teams.**

Intent, context, verification, and escalation are designed together. Product teams own outcomes, not only backlogs. The platform provides governed tools and evidence. Humans focus on ambiguity, architecture, and exceptions. Metrics cover value, flow, quality, control, economics, and learning. The principal risk is knowledge hollowing and accountability diffusion.

**Stage 4: institutional loop networks.**

Multiple loops coordinate across products, operations, procurement, risk, and customer processes. Policies are executable, impact assessments are continuous, and portfolio decisions include machine capacity. The organization becomes a network of bounded autonomous systems under human governance. The principal risk is systemic interaction: individually safe loops may create unstable collective behaviour—for example, loops triggering one another in positive feedback cycles, retry storms that exhaust shared infrastructure, conflicting incentives between loops that make locally rational but globally incompatible changes, cascading false escalations that overwhelm human exception capacity, and shared-resource exhaustion when multiple loops scale concurrently.

## 2.13 A Practical Design Method for Leaders

Leaders introducing Loop Engineering can use the following sequence.

**1. Map the value stream, not the org chart.**

Select one business outcome and map the path from intent to production evidence. Identify queues, rework, approvals, missing context, and failure recovery. Do not start by asking where to place an agent. Start by asking where information and decisions lose time or quality.

**2. Select a bounded, verifiable mission.**

Choose work that is reversible, testable, and valuable. Avoid both trivial demonstrations and existential production changes. Define completion evidence before selecting the model.

**3. Name the accountability owner.**

One role must own delegation and acceptance. Supporting reviewers may contribute, but accountability should not dissolve into a committee.

**4. Design the verifier before the maker.**

Ask how the organization will know the result is acceptable. If the answer is “a senior engineer will read everything”, the loop has not yet created scalable autonomy.

**5. Provide a paved road.**

Use approved identity, repositories, data access, environments, logging, and cost controls. Make the safe path convenient enough that teams do not bypass it.

**6. Measure the whole system.**

Compare outcome, lead time, quality, review burden, cost, and human experience before and after. Do not declare success because the model generated quickly.

**7. Convert failures into institutional memory.**

Every failed or escalated loop should improve a specification template, context source, test, policy, tool, or training module. A self-improving organization is not one whose model retrains itself. It is one whose operating system learns from execution.

> **The minimum viable organizational loop**
>
> A company has reached the minimum viable form of Loop Engineering when it can delegate one meaningful task with a named owner, bounded authority, persistent state, independent verification, measurable cost, durable evidence, and a functioning escalation path.

## 2.14 What Changes for the Company as a Whole

The loop becomes a new object of planning and assurance across the enterprise. Finance must plan hybrid capacity—people, model consumption, infrastructure, evaluation, and exception handling—and attribute cost to accepted outcomes rather than activity. Procurement must assess behavioural dependencies: model changes, data use, retention, tool permissions, logging, incident response, portability, and exit strategy. Risk, compliance, and audit must help encode executable controls and inspect the resulting evidence chain.

Human Resources faces a parallel redesign. Career progression cannot be inferred from the volume of personally produced artifacts when generation is abundant. It should reward problem framing, systems understanding, verification, reusable enablement, responsible delegation, and organizational learning. Strategy can use governed loops as reusable coordination capabilities, but only when ownership, authority, and retirement are explicit.

The enterprise is therefore not merely buying an AI tool. It is deciding how delegated action enters its financial model, control environment, career system, and institutional memory.

## 2.15 The Leadership Paradox

Loop Engineering creates a paradox. The more execution is delegated, the more deliberate leadership must become.

Weak leaders may use AI to demand more output, compress deadlines, and monitor activity. This creates fear, hidden use, low-quality automation, and metric gaming. Strong leaders use AI to remove friction while protecting judgment, learning, and accountability. They make uncertainty discussable. They reward safe stops. They invest in verification and context. They accept that not every loop should complete.

The leadership task is therefore not to maximize automation. It is to design a system in which automation remains aligned with human purpose.

A useful leadership doctrine is:

- Delegate execution, not accountability.
- Accelerate feedback before accelerating output.
- Invest in verifiers at least as seriously as makers.
- Treat context and data as products.
- Measure outcomes and instability, not machine activity.
- Preserve apprenticeship and system understanding.
- Make the governed path the easiest path.
- Expand authority only when evidence supports it.

## 2.16 What This Chapter Established

When governed loops become units of production, organizational design must make four scarce resources explicit: intent, evidence, authority, and exception capacity. The team does not disappear. Its work is rebundled around defining outcomes, operating bounded systems, protecting verification, maintaining the platform, and owning terminal decisions.

> **Organizational readiness**
>
> Rate each dimension from 1 (absent) to 5 (mature):
>
> 1. bounded objectives can be stated without material ambiguity;
> 2. tests, security checks, and policy gates are reliable;
> 3. identity, environments, logging, and cost controls have a paved road;
> 4. architecture, ownership, and domain knowledge are versioned and retrievable;
> 5. decision rights and irreversible-action thresholds are explicit;
> 6. review and escalation capacity can absorb the expected arrival rate;
> 7. failures become lessons, regression checks, and training material;
> 8. every loop has a named owner and retirement condition.
>
> A low score does not mean the organization needs more agents. It means autonomy would amplify unresolved operating-system weaknesses.

The leadership question is not how many developers an agent can replace. It is what form of organization becomes possible when execution becomes abundant while intent, verification, accountability, and trust remain scarce.

Chapter 3 turns that organizational problem into an economic one: what does a verified outcome cost, where does the bottleneck move, and who captures the surplus?


---

# 3 The Economics of Loop Engineering

> It is wholly a confusion of ideas to suppose that the economical use of fuel is equivalent to a diminished consumption.
>
> — William Stanley Jevons, The Coal Question [39]

This chapter models the economics of Loop Engineering—from token consumption to verified outcomes. It examines the heterogeneous impact on individual contributors, explains why organizational gains depend on complementary investments in specifications, platforms, tests, observability, and governance, and proposes metrics that connect compute consumption to business value.

## 3.1 Introduction: From Cheap Assistance to Variable-Cost Production

The first economic story of generative AI was simple: buy a seat, give every developer an assistant, and expect more code for roughly the same labor cost. That framing was plausible while AI use was dominated by autocomplete, short conversations, and isolated drafting tasks. It becomes incomplete when the assistant turns into a loop.

Loop Engineering changes the production function of software. A loop can read a specification, inspect a repository, modify files, invoke tools, run tests, interpret failures, revise its approach, and repeat until it satisfies a stopping condition. In other words, the organization is no longer purchasing a passive software feature. It is operating a probabilistic production process whose variable costs grow with context, retries, verification depth, tool use, and the length of the execution horizon.

This transition matters at two levels.

At the level of the individual contributor, the loop can raise output, compress learning curves, remove tedious work, and expand the range of tasks one person can attempt. It can also create review debt, cognitive overload, dependence on tools, a productivity ratchet, and a widening gap between measured output and captured economic value.

At the level of the organization, the loop can lower the cost of experimentation, increase software throughput, and make previously uneconomic maintenance or migration work viable. It can also move the bottleneck downstream: from code creation to specification, integration, review, security, release, and operations. Local productivity can therefore rise while enterprise throughput, quality, or profitability falls.

> **The unit of account**
>
> The central argument of this chapter is that Loop Engineering is economically attractive only when the organization changes its unit of account. The relevant question is not “how many tokens, prompts, accepted suggestions, or generated lines of code did we consume?” It is: “how much did a verified, deployed, and economically useful outcome cost, and who captured the resulting surplus?”

This chapter develops that argument in six steps. First, it models the cost structure of loops. Second, it examines the heterogeneous impact on individual contributors. Third, it explains why organizational gains depend on complementary investments in specifications, platforms, tests, observability, and governance. Fourth, it introduces metrics for cost per accepted outcome rather than cost per token. Fifth, it proposes an operating model for distributing both costs and gains. A final end-to-end case study shows how the models support one coherent routing and investment decision.

## 3.2 The Unit of Account Has Changed

The commercial history of AI-assisted engineering can be understood as a sequence of three economic units: the seat, the token, and the verified outcome.

*[FIGURE: image not included in the pasted text]*

*Figure 3.1: The economic unit evolves from a fixed seat, to metered consumption, to the full cost of an accepted outcome.*

Seat economics encourages adoption because marginal use appears free to the contributor. Token economics makes the marginal cost visible, but it can still produce the wrong behavior: a cheap call can be useless, while an expensive run can be highly profitable. Outcome economics asks whether the run produced evidence strong enough to justify acceptance and whether the accepted change created value after review, integration, deployment, and operation.

This is the first important distinction of Loop Engineering:

> **Key Point**
>
> Cheap generation is not the same as cheap delivery, and cheap delivery is not the same as a profitable change.

The distinction becomes more important as model prices fall. Stanford’s 2025 AI Index reported that the inference cost of a system performing at roughly GPT-3.5 level dropped more than 280-fold between November 2022 and October 2024 [40]. Lower unit prices increase the set of economically feasible uses, but they also encourage much more consumption. This creates the conditions for a Jevons-style rebound effect: efficiency lowers the cost of a unit and can increase total expenditure when demand expands faster than price declines.

The previous economic analysis on which this chapter builds showed how long-running agents can accumulate input context approximately quadratically when each turn carries an expanding history [41]. That mechanism remains useful, but the organizational impact goes beyond token billing. A loop also consumes test environments, CI capacity, review attention, observability, security analysis, deployment slots, and incident risk. The complete cost surface is therefore socio-technical rather than purely computational.

> **Case Study**
>
> A first economic calculation. A bounded maintenance task costs $8 in model and infrastructure usage, $22 in review, and $10 in expected rework and failure exposure. The complete candidate cost is therefore $40. If 70 of 100 comparable candidates pass an independent gate, the observed cohort cost is $4,000/70=$57.14 per accepted outcome. A route that costs only $25 per candidate but passes 35% of the time costs $71.43 per accepted outcome before additional queueing and delay. The cheaper attempt is the more expensive production system.
>
> This example contains the chapter’s central discipline: count complete cost, use observed acceptance from the relevant task cohort, and compare routes by accepted outcomes rather than by model price.

## 3.3 The Cost Structure of a Loop

The formulas in this section are not intended to manufacture precision from incomplete telemetry. Each model supports one decision: context strategy, route selection, retry and escalation, capacity investment, or verification investment. The end-to-end case in Section 3.13 applies all five models to one coherent operating decision.

### 3.3.1 Context accumulation and execution cost

Consider a loop that performs ⟦?⟧ model turns. Let ⟦?⟧ be the static prompt and tool-definition context, ⟦?⟧ the average amount of new history added per turn, ⟦?⟧ the average output tokens generated per turn, and ⟦?⟧ and ⟦?⟧ the effective input and output prices. If the complete history is retransmitted at every turn, cumulative input and model cost are approximately

⟦missing equation⟧ (3.1)

The quadratic term is the economically important part. A long conversation can become expensive even when each individual response is small. Fresh contexts, external state, prompt caching, and compaction change the shape of the curve; they are production controls rather than cosmetic prompt optimizations.

> **How to use the context model**
>
> Data to collect: model turns, static tokens, newly added history, cache reads and writes, output tokens, and compaction events.
>
> Decision supported: when to retain full history, compact it, or restart with a fresh context and external state.
>
> Useful comparison: compute cumulative model cost for the same task under full replay, compaction, and fresh-context execution.
>
> Limit: the cheapest context policy is not automatically the cheapest outcome. Removing useful evidence may reduce model cost while increasing retries and human rework.
>
> **Candidate-cost ledger**
>
> A model run is only a candidate. Before acceptance, its ledger should include model usage, tools, test environments, data access, orchestration, human review, coordination, expected rework, and expected escaped-failure cost. These categories must be measured, but they do not require separate equations.

### 3.3.2 Cost per accepted outcome

Let ⟦?⟧ be the probability that a candidate produced by a specific model, executor, verifier, task class, and risk tier is independently accepted. Let ⟦?⟧ include every expected cost incurred by one candidate before acceptance: generation, tools, environments, verification, review, coordination, rework, and escaped-failure exposure. The central economic measure of this chapter is

⟦missing equation⟧ (3.2)

The formula is deliberately stated only once. A cheaper model is economically better only when its lower candidate cost is not offset by a lower acceptance probability, more reviewer effort, or greater failure exposure.

Equation 3.2 is a planning heuristic, not a universal identity. It assumes a sufficiently homogeneous task cohort, a stable route, and a candidate-cost estimate that already includes the expected work associated with unsuccessful candidates. Attempts that change strategy, correlated failures, resumable infrastructure errors, and heterogeneous risk tiers require cohort measurement or the attempt-level model below.

In production, the most robust estimate does not require assigning every component perfectly. For a homogeneous task cohort, divide the total cost of all candidates by the number of independently accepted outcomes. Report the median, mean, 90th percentile, acceptance rate, and sample size. Perform the calculation separately by task class, repository, model route, executor, verifier, and risk tier.

> **How to use the accepted-outcome model**
>
> Data to collect: complete candidate cost, independent gate result, review minutes, rework minutes, escaped defects, and final deployment result.
>
> Decision supported: which model–executor–verifier route should handle a given class of work.
>
> Useful comparison: compare routes by cost per accepted outcome, not by API price or benchmark score.
>
> Limit: ⟦?⟧ is task-specific and changes with the harness, repository, quantization, evidence contract, and reviewer policy.

*[FIGURE: image not included in the pasted text]*

*Figure 3.2: Compute is only one layer of loop economics. Review, rework, coordination, and expected failure cost often dominate the accepted outcome.*

#### 3.3.2.1 Benchmarks are priors, not production acceptance rates

Published evaluations can provide an initial capability prior when no production telemetry exists. Anthropic reports 77.2% on SWE-bench Verified for Claude Sonnet 4.5, averaged over ten trials with its stated scaffold and methodology [52]. The official Qwen3.6-27B evaluation also reports 77.2% [53]. Anthropic reports 88.6% for Claude Opus 4.8 under the configuration described in its system card [54].

| Metric | Qwen3.6-27B | Claude Sonnet 4.5 | Claude Opus 4.8 |
| --- | --- | --- | --- |
| Reported SWE-bench Verified | 77.2% | 77.2% | 88.6% |
| Economic interpretation | Initial prior for an open-weight route | Initial prior for a cloud route | Initial prior for a high-capability route |
| Important caveat | Not the exact 4-bit local deployment used later | Different scaffold and inference conditions | Higher effort and different token consumption may apply |

*Table 3.1: Published benchmark scores are useful starting assumptions, not substitutes for the acceptance rate measured on the organization’s own tasks.*

SWE-bench evaluates a model together with an agent scaffold. It does not measure the exact repositories, quantization, tools, risk controls, or definition of acceptance used by a particular organization. After a pilot, the benchmark prior should be replaced with the observed acceptance rate for each route and task class. With small samples, teams should show uncertainty rather than reporting a false point estimate.

Measurements collected from local-loop execution provide an infrastructure-cost profile—power, energy, accounted tokens, accepted output, and thermal behaviour—but do not establish the software-task acceptance rate of the deployed model. The runtime and full local TCO analysis are presented in Chapter 5.

> **Key Point**
>
> The economically best model is the route that minimizes total cost per accepted outcome for the actual task class. It is not necessarily the model with the lowest token price, the lowest electricity cost, or the highest benchmark score.

### 3.3.3 Retries, correlation, and escalation

A constant success probability is useful for intuition but cannot determine a finite optimal retry budget: under that assumption, every additional retry is either always economically favourable or always unfavourable. Real loops are more useful to model attempt by attempt.

Let attempt ⟦?⟧ have incremental cost ⟦?⟧ and conditional probability ⟦?⟧ of success after all previous attempts have failed. Let ⟦?⟧ be the cost of human escalation after the autonomous budget is exhausted. The expected cost of a policy allowing ⟦?⟧ autonomous attempts is

⟦missing equation⟧ (3.3)

Before latency and risk are considered, the next retry is economically attractive when its incremental cost is lower than its probability-weighted escalation saving: ⟦?⟧. The decision must be recomputed after each failure because verifier evidence, a model change, or a narrowed task can change both ⟦?⟧ and ⟦?⟧.

> **How to use the retry model**
>
> Data to collect: cost, duration, failure category, strategy, and conditional success rate for each attempt number.
>
> Decision supported: retry with evidence, switch model or executor, restore a checkpoint, narrow the task, or escalate.
>
> Useful comparison: evaluate complete retry policies, not a generic maximum number of attempts.
>
> Limit: attempts are correlated. A retry that repeats the same plan without new evidence should normally be assigned a very low ⟦?⟧.

A retry is valuable only when it changes the probability distribution of the next attempt.

## 3.4 The Individual Contributor: Productivity Is Heterogeneous

The debate about AI and individual productivity often fails because it asks for one number. The evidence does not support one number. It supports a distribution.

In a study of 5,179 customer-support agents, access to a generative AI assistant increased issues resolved per hour by 14% on average, with a 34% improvement for novice and lower-skilled workers and minimal impact on experienced, high-skilled workers [42]. In three field experiments involving 4,867 software developers at Microsoft, Accenture, and a Fortune 100 company, access to an AI coding assistant was associated with a 26.08% increase in completed tasks, with greater gains among less-experienced developers [43].

The opposite result is also possible. METR’s early-2025 randomized study of 16 experienced open-source developers working in mature repositories found that AI-enabled work took 19% longer, even though participants believed they had been faster [28]. METR later warned that this result was a historical snapshot and no longer represented the current frontier, but the durable economic lesson remains: perceived speed and measured speed can diverge, especially for experts working in high-context environments [44].

The BCG experiment on the “jagged technological frontier” makes the mechanism clearer. On tasks inside the frontier, AI-assisted consultants completed 12.2% more tasks, worked 25.1% faster, and produced outputs rated more than 40% higher in quality. On a task outside the frontier, AI-assisted consultants were 19 percentage points less likely to produce a correct answer [45]. The economic return therefore depends on the match between task, model, context, and verification.

*[FIGURE: image not included in the pasted text]*

*Figure 3.3: The individual return from AI is task-dependent, context-dependent, and skill-dependent rather than uniformly positive.*

### 3.4.1 A contributor-level value scorecard

The effect on an individual contributor should not be compressed into a single monetary equation. Time, quality, learning, autonomy, career capital, review burden, and skill depreciation are not naturally expressed in one common unit. They should instead be assessed as a scorecard with explicit ranges and narrative evidence.

> **Contributor value scorecard**
>
> For each task class, compare low, base, and high scenarios across:
>
> **End-to-end time**
>
> **Time from assignment to independently accepted completion, including prompting, waiting, review, correction, and integration.**
>
> **Quality**
>
> **Defects avoided, clarity, maintainability, and strength of evidence.**
>
> **Learning**
>
> **Whether the workflow transfers repository and architectural knowledge or removes formative practice.**
>
> **Optionality**
>
> **Valuable work that becomes feasible because its marginal cost falls.**
>
> **Human burden**
>
> **Review load, interruptions, cognitive switching, after-hours recovery, and accountability.**
>
> **Skill and career effect**
>
> Expansion or erosion of judgment, domain knowledge, and future mobility.
>
> The scorecard supports comparison; it should not be presented as a precise ROI with two decimal places.

Time saved is not the same as time spent using the tool. A contributor can type less and review more. The correct measurement is end-to-end time to accepted completion. Throughput is also not the only benefit: AI can transfer patterns and organizational knowledge to less-experienced contributors, improving future productivity. Evidence from customer support suggests that AI can distribute tacit best practices [42]. In software, this can happen through repository examples, architecture rules, test conventions, and checker feedback.

### 3.4.2 The productivity ratchet

> **Productivity ratchet**
>
> A productivity ratchet occurs when a temporary gain becomes the new baseline without a corresponding increase in compensation, autonomy, learning time, or career opportunity. Teams may monitor the percentage increase in sustainable verified output—informally, ⟦?⟧—but output must mean comparable accepted work, not lines of code, prompts, or pull requests.

Do not combine firm profit and worker utility in numerical functions that add money, autonomy, career capital, workload, and job risk. Use two parallel scorecards instead:

**Organization:** business value, avoided cost, platform and AI cost, incidents, risk, and margin.

**Contributor:** compensation, autonomy, learning, review load, sustainability, and career mobility.

An adoption program can improve the first scorecard while damaging the second. In that case, resistance is economically rational rather than cultural inertia.

### 3.4.3 Skill compression and the apprenticeship problem

AI can compress the time required for a novice to produce acceptable work. This is economically attractive because it lowers the cost of reaching useful productivity. It can also remove the low-risk tasks through which novices traditionally learn.

The 2026 Stanford AI Index reported that employment among US software developers aged 22–25 had fallen nearly 20% since 2024 while employment among older developers grew; the report presents this as early pressure on entry-level employment, not proof that AI alone caused the change [46]. Anthropic’s June 2026 Economic Index survey likewise found that early-career respondents reported greater concern about job loss and believed AI could perform a larger share of their work than more experienced respondents; the survey is explicitly not representative of the overall population, but it highlights the asymmetry of perceived exposure [47].

For Loop Engineering, the strategic risk is straightforward: if the loop consumes the tasks that create future senior engineers, the firm may optimize current labor cost by liquidating its future skill pipeline.

A sustainable model therefore preserves deliberate apprenticeship:

- novices must still explain designs, failure modes, and trade-offs;
- generated changes must be reviewed as learning objects, not merely accepted artifacts;
- contributors should rotate through specification, implementation, verification, and incident analysis;
- evaluation should include judgment and system understanding, not only output volume;
- some tasks should be completed without automation when the learning value exceeds the immediate efficiency gain.

The economic goal is not to protect manual typing. It is to protect the formation of judgment, because judgment becomes more valuable as generation becomes cheaper.

## 3.5 The Organization: Local Speed Is Not System Throughput

### 3.5.1 The bottleneck migrates

Software organizations are flow systems. Increasing capacity at one stage does not necessarily increase throughput of the whole system. If AI increases code-generation capacity faster than review, test, security, release, and product-decision capacity, work-in-progress grows and the organization becomes slower and less stable.

DORA’s research illustrates this distinction. Its report on generative AI in software development found that developers who used AI extensively reported more flow, satisfaction, and perceived productivity, yet a 25% increase in AI adoption was associated with a 1.5% decrease in delivery throughput and a 7.2% decrease in delivery stability [48]. The proposed mechanism was larger batches of quickly generated code that were slower to review and more likely to destabilize the system. DORA’s 2025 report generalized the point: AI acts as an amplifier of the surrounding socio-technical system, and the highest returns come from improving that system rather than merely adding tools [18].

*[FIGURE: image not included in the pasted text]*

*Figure 3.4: Loop Engineering moves the bottleneck. Faster code generation can create queues in verification, integration, and release.*

The managerial mistake is to measure the accelerated stage instead of the system. Lines generated, suggestions accepted, prompts sent, or pull requests opened are local activity metrics. They can rise while lead time, escaped defects, rework, and customer value deteriorate.

### 3.5.2 The organizational production function

A useful abstraction is to express all stages in the same unit—for example, accepted-change candidates per week—and model organizational output ⟦?⟧ as the minimum effective capacity among complementary stages:

⟦missing equation⟧ (3.4)

where ⟦?⟧ is specification capacity, ⟦?⟧ generation capacity, ⟦?⟧ verification capacity, ⟦?⟧ integration capacity, ⟦?⟧ release capacity, and ⟦?⟧ operational absorption capacity.

Loop Engineering directly increases ⟦?⟧. It may also improve specification and verification, but additional generation creates no extra throughput when another stage remains the constraint. Near-full utilization also creates queues and unstable lead times, so the practical target is not merely to equalize capacity but to preserve headroom at the constrained stage.

> **How to use the bottleneck model**
>
> Data to collect: arrivals, completions, queue time, work in progress, lead time, and sustainable capacity for each stage, all in the same unit.
>
> Decision supported: where the next dollar or engineering month should be invested.
>
> Useful comparison: simulate the throughput effect of increasing one stage while the others remain fixed.
>
> Limit: the minimum-capacity formula does not model queue variability. A stage running near 100% utilization can create severe delays even when its average capacity appears sufficient.

This is consistent with the economics of general-purpose technologies. Large gains often arrive only after firms invest in complementary organizational capital, process redesign, data, skills, and new operating models; during the transition, measured productivity may lag because the investment is real but its benefits have not yet matured [49]. Loop Engineering should be treated as an organizational redesign program, not a license deployment.

### 3.5.3 From fixed labor to hybrid variable production

Traditional software budgeting is dominated by relatively fixed labor cost. Loop Engineering introduces variable AI consumption, platform cost, and stochastic failure exposure. This is better handled as a cost ledger than as another production equation.

> **Hybrid team-cost ledger**
>
> Attribute monthly costs to four categories:
>
> **Human fixed cost:** salaries, contractors, management, and baseline support.
>
> **AI variable cost:** model usage, tool calls, environments, and retries.
>
> **Platform fixed cost:** orchestration, observability, security, storage, and verifier maintenance.
>
> **Stochastic risk cost:** incidents, rollback, compliance remediation, and expected failure loss.
>
> Report the ledger by product, repository, task class, and accepted outcome. The ledger is an attribution structure, not a predictive formula.

This shift increases budget variance, makes cost more attributable, lowers the marginal cost of experimentation, and turns model routing, caching, and context architecture into financial decisions. AI FinOps for Loop Engineering must connect consumption to accepted outcomes, product value, and risk rather than merely minimizing the monthly token bill.

## 3.6 Who Captures the Surplus?

Loop Engineering can create surplus through new business value, accelerated revenue, avoided labor, avoided incidents, or valuable work that was previously uneconomic. The surplus cannot be treated as a single clean equation unless all benefits and costs share a defensible monetary basis.

> **Surplus allocation ledger**
>
> Start with business value created or loss avoided. Subtract human effort, AI consumption, platform cost, and expected risk. Then document how the remaining gain is allocated among:
>
> - contributors, through compensation, autonomy, learning, reduced toil, or career opportunity;
> - the organization, through margin, throughput, resilience, or product option value;
> - providers, through usage fees, platform rents, and switching costs;
> - customers, through lower prices, faster delivery, higher reliability, or new capabilities.
>
> This ledger is a governance instrument. It should be reviewed periodically, not presented as an exact formula when the value terms cannot be measured in a common unit.

*[FIGURE: image not included in the pasted text]*

*Figure 3.5: Loop Engineering creates a surplus-distribution problem as well as a productivity problem. Incentives determine whether usage is efficient and sustainable.*

The distribution is shaped by market power, contracts, measurement, and incentives. If contributors are measured on raw AI usage, they may over-consume because the organization pays the bill while the individual receives the recognition. If teams are charged for every token but not credited for avoided labor or accelerated revenue, they may under-use valuable automation. If providers price frontier capability at a premium while enterprises lack routing, a large fraction of the gain can move to the vendor. If productivity expectations rise without changes in compensation or career structure, contributors may rationally conceal gains, resist measurement, or use AI only for private convenience.

Evidence from Denmark illustrates why productivity gains should not be assumed to flow directly into wages or hours. Humlum and Vestergaard linked representative adoption surveys to administrative records and found no measurable effects on earnings or recorded hours larger than 2% two years after adoption, while users reported average time savings of 2.8% of work hours. They also found that benefits were larger when employers actively encouraged use, highlighting the importance of complementary firm investment [50].

For management, the lesson is not that gains are absent. It is that technical productivity and economic incidence are different questions.

## 3.7 Organizational Design Under Loop Engineering

### 3.7.1 The team does not disappear; its shape changes

A naive automation narrative imagines that each developer becomes several times more productive and headcount can be reduced proportionally. This ignores coordination, product discovery, architecture, regulation, and the creation of new economically viable work.

The more realistic near-term pattern is a redistribution of effort:

- less time producing first drafts of code, tests, documentation, and migration scripts;
- more time defining task boundaries, evidence, constraints, and stopping conditions;
- more time reviewing high-leverage or high-risk changes;
- more demand for platform engineering, evaluation, observability, model routing, and secure tool environments;
- more portfolio experimentation because the cost of trying an idea falls;
- greater value for product judgment, architecture, domain expertise, and incident learning.

This does not guarantee stable employment in every role. Automation can reduce labor demand for tasks that are broad, repeatable, easy to verify, and weakly dependent on tacit context. It can increase demand where lower costs expand the volume of economically attractive work or where human judgment complements the loop. The direction depends on both substitution and scale effects.

### 3.7.2 A new internal platform function

At organizational scale, every team independently choosing models, prompts, agents, and budgets creates duplication and risk. A shared Loop Engineering platform can provide:

- approved model access and policy enforcement;
- repository-aware context services and retrieval;
- prompt-prefix and cache management;
- model routing and escalation;
- isolated execution environments;
- standard verifier interfaces;
- cost and outcome telemetry;
- checkpointing, retry budgets, and human escalation;
- audit evidence for regulated changes.

The platform should not centralize every workflow. Its purpose is to make the safe and economically efficient path easier than the improvised path. Product teams retain task and domain ownership; the platform supplies common controls and economies of scale.

### 3.7.3 Verification becomes a first-class economic capability

When generation becomes abundant, trustworthy verification becomes scarce. Tests, static analysis, policy engines, differential checks, simulations, and independent model reviewers therefore acquire direct economic value.

A verifier raises cost per attempt but can lower cost per accepted outcome by increasing detectability and reducing expected failure cost. It also enables model cascades. A cheaper model can attempt the task first; if independent checks fail, the workflow escalates to a stronger model or a human. FrugalGPT formalized this cost-quality logic for language-model cascades and showed that routing can achieve large savings while preserving quality under appropriate conditions [51].

The principle for Loop Engineering is broader:

Use the cheapest generator that can reliably pass the required verifier, not the cheapest generator and not the strongest model by default.

### 3.7.4 The economic control loop

A mature organization manages Loop Engineering as a closed control system.

*[FIGURE: image not included in the pasted text]*

*Figure 3.6: The economic control loop connects task selection, execution, verification, production outcomes, and portfolio allocation.*

This control system is what converts stochastic execution into an improvable operating model. Without it, the organization sees a monthly bill and a collection of anecdotes. With it, the organization can learn which task classes are profitable, which verifiers are effective, where retries fail, and where human judgment has the highest marginal value.

## 3.8 Metrics: Measure Verified Flow, Not Adoption

Adoption is a useful change-management metric, but it is a poor economic objective. A company can achieve high adoption through trivial usage, while contributors maximize prompts, suggestions, or generated code because those activities are visible.

A balanced measurement system should include five categories.

| Category | Useful measures | Measures to avoid using as primary targets |
| --- | --- | --- |
| Outcome | customer or operational value, accepted changes, task deflection, revenue acceleration, avoided loss | prompts sent, tokens consumed, raw agent runs |
| Flow | lead time to verified completion, queue time, batch size, deployment frequency, rework rate | lines generated, pull requests opened |
| Economics | cost per accepted outcome, compute per accepted change, review cost, marginal ROI, budget variance | cost per seat alone, average cost per call alone |
| Reliability | verifier pass rate, escaped defects, rollback rate, incident cost, policy violations | benchmark score without production evidence |
| Human capital | learning time, skill progression, review load, autonomy, satisfaction, burnout, internal mobility | adoption rate without context, activity surveillance |

*Table 3.2: A measurement system for Loop Engineering should connect consumption to verified flow, reliability, value, and human capital.*

Three measurement practices are especially important.

**1. Cost per accepted outcome.**

Calculate Equation 3.2 by task class, repository, model route, executor, verifier, and risk tier. A complete route includes generation, tools, fail-fast deterministic checks, independent verification, review, and escalation. The economic unit is the control path, not an isolated model call.

**2. Verification leverage.**

Let ⟦?⟧ be the measured reduction in rework cost, ⟦?⟧ the reduction in expected failure cost, and ⟦?⟧ the full cost of the verifier. Verification leverage is

⟦missing equation⟧ (3.5)

A value above one indicates positive direct economic leverage before counting trust, auditability, and learning. The comparison must include verifier maintenance, false positives, latency, test infrastructure, and defects that still escape.

> **How to use verification leverage**
>
> Measure a baseline and an intervention over comparable task cohorts. Record rework hours, escaped-defect frequency and severity, verifier cost, false positives, and lead-time impact. Invest first in verifier improvements with high leverage and strong evidence; retire or redesign checks whose maintenance cost exceeds the loss they prevent.

**3. Human capacity guardrails.**

Do not combine verified output and human burden into a composite index such as ⟦?⟧. The result depends on an arbitrary burden scale and allows output to compensate mathematically for unsustainable work.

> **Keep flow and burden separate**
>
> Report verified output per human hour as a flow measure. Report review hours, interruptions, after-hours recovery, incidents, learning time, satisfaction, burnout indicators, and internal mobility as separate guardrails. A route that raises output while breaching a human-capacity threshold should not be ranked as economically superior.

## 3.9 Four Economic Failure Modes

**Failure mode 1: token thrift that destroys outcome value**

A team minimizes model cost by using a weak model for every task, truncating context, and capping retries aggressively. The monthly bill falls, but acceptance probability falls faster. Human review and rework rise. Equation 3.2 worsens even though ⟦?⟧ improves. The remedy is risk-based routing and escalation, not universal thrift.

**Failure mode 2: frontier-model default**

A team sends every turn to the strongest available model. Acceptance probability may rise, but most turns do not require frontier capability. Formatting, retrieval, classification, simple edits, and deterministic transformations consume premium tokens without creating a corresponding quality gain. The remedy is a cascade: start with the least expensive route that is likely to pass the verifier and escalate only on evidence.

**Failure mode 3: productivity without flow**

Contributors produce more candidate changes, but review, test, and release capacity remain fixed. Work-in-progress grows, lead time increases, and large batches destabilize delivery. Local productivity metrics look excellent while organizational throughput deteriorates. The remedy is to invest in the constraint: better specifications, smaller task boundaries, automated tests, verifier capacity, platform engineering, and release automation.

**Failure mode 4: labor extraction without shared gain**

The organization treats every saved hour as immediately available capacity, raises targets, monitors usage, reduces learning time, and leaves career structures unchanged. Contributors experience higher cognitive load and job risk without meaningful participation in the gain. Adoption becomes performative or covert. The remedy is an explicit surplus-sharing policy: protected learning time, recognition for verifier and platform work, career progression for judgment and orchestration skills, and transparent statements about how productivity gains affect staffing and compensation.

## 3.10 An Operating Model for Sustainable Loop Economics

The economic operating model should be built around task classes rather than generic access.

**Step 1: classify work by value, verifiability, and risk.**

For each recurring task class, estimate:

- business value if completed;
- baseline human time and delay;
- availability of deterministic or independent evidence;
- cost of a false positive;
- expected loop horizon and tool use;
- need for tacit domain knowledge;
- learning value for contributors.

High-value, highly verifiable tasks are the best early candidates. High-risk, weakly verifiable tasks should remain human-led even if generation quality appears impressive.

**Step 2: establish the full baseline.**

Measure end-to-end human cost before automation, including waiting, handoffs, review, defects, and opportunity cost. Comparing AI execution cost only with typing time overstates or understates the true opportunity.

**Step 3: define the evidence contract.**

The evidence contract states what must be true before the loop may stop: tests, static checks, security results, architectural constraints, performance bounds, acceptance examples, and human approvals. This contract turns quality from an intuition into an economic gate.

**Step 4: set a budget envelope and escalation policy.**

Each task class should have:

- a token or currency budget;
- a maximum number of retries;
- a context-size or compaction policy;
- approved model routes;
- tool and environment limits;
- a human escalation condition.

A budget is not merely a cap. It is a design constraint that forces the team to decide how much uncertainty the task deserves.

**Step 5: attribute costs to outcomes.**

Telemetry should connect every model call, tool invocation, test run, retry, reviewer action, and deployment result to the task and accepted change. Cost without outcome attribution creates blame; outcome attribution creates learning.

**Step 6: rebalance the system constraint.**

When generation accelerates, invest in the next bottleneck. This may mean specification quality, test coverage, review automation, environment provisioning, release engineering, or product decision speed. The correct investment is rarely “more model” by default.

**Step 7: share gains and protect capability formation.**

Define how saved time will be used. Options include reducing toil, increasing learning, improving quality, accelerating a product objective, or reducing cost. Preserve apprenticeship tasks and give contributors explicit credit for specification, verification, and system improvement.

## 3.11 Three Organizational Scenarios

**Scenario A: assistant economics.**

AI remains primarily a personal tool. The organization buys seats, publishes acceptable-use rules, and measures adoption. Benefits are local and uneven. Costs are predictable, but reusable organizational learning is limited. This model is suitable where tasks are interactive, low risk, and difficult to standardize. Its ceiling is low because every contributor reinvents context and workflow.

**Scenario B: managed loop economics.**

Teams operate bounded loops with shared context, independent verification, cost telemetry, routing, checkpoints, and escalation. The organization measures cost per verified outcome and invests in complementary platform capabilities. This is the most robust enterprise model. It preserves human accountability while capturing scale economies and making stochastic work measurable.

**Scenario C: autonomous portfolio economics.**

The organization runs many loops concurrently across maintenance, testing, migration, research, support, and operations. Human teams manage portfolios of objectives and exceptions rather than individual execution steps. This model offers the greatest scale effect and the greatest exposure to correlated failure, runaway consumption, weak specifications, and governance overload. It is economically viable only when the evidence system, task decomposition, observability, and stop mechanisms are stronger than the generation system.

The strategic progression is therefore not from “few agents” to “many agents.” It is from weak outcome measurement to strong outcome measurement.

## 3.12 Management Principles

The economics of Loop Engineering can be summarized in ten principles.

- Price the verified outcome, not the token.
- Measure end-to-end completion, not local generation speed.
- Treat verification as productive capital, not pure overhead.
- Use model cascades and evidence-based escalation.
- Bound retries unless failure evidence changes the next attempt.
- Invest in the bottleneck that follows generation.
- Preserve apprenticeship and tacit-knowledge formation.
- Make costs attributable without turning telemetry into surveillance.
- Share productivity gains through autonomy, learning, compensation, or reduced toil.
- Treat the operating model as a hypothesis that must be continuously measured and revised.

## 3.13 End-to-End Case Study: A Regulated Maintenance Loop

> **Case Study**
>
> Case objective. A regulated financial-platform team evaluates a loop for bounded dependency upgrades and compatibility repairs. The task class has strong automated tests, a mandatory independent verifier, and a human owner for the final merge. The purpose is not to claim universal prices; it is to show how the five main formulas become one decision process.

Assumptions.

| Item | Case assumption |
| --- | --- |
| Monthly demand | 100 comparable maintenance tasks |
| Human baseline | 8 end-to-end hours at $90/hour = $720 per accepted task |
| Context | ⟦?⟧ static tokens, ⟦?⟧ new history tokens per turn, ⟦?⟧ output tokens per turn |
| Shadow token prices | $3 per million input tokens and $15 per million output tokens, used to compare context strategies consistently |
| Alternative context policies | full history replay; compaction to 6,000 retained tokens per turn; fresh context with 2,000 external-state tokens |
| Candidate ledger | $128 per bounded candidate, including generation, tools, environments, verification, review, rework, coordination, and expected failure exposure |
| Observed one-shot acceptance | ⟦?⟧ for the pilot cohort |
| Retry policy | local attempt: ⟦?⟧, ⟦?⟧; verifier-guided local retry: ⟦?⟧, ⟦?⟧; Opus escalation: ⟦?⟧, ⟦?⟧; blind fourth retry: ⟦?⟧, |
| Human escalation | ⟦?⟧ after the autonomous route fails |
| Weekly capacities before investment | specification 85, generation 110, verification 52, integration 70, release 64, operations 75 |
| Weekly capacities after verifier investment | verification rises from 52 to 82; all other capacities remain unchanged |
| Verifier investment | $20,000 per quarter; $28,000 expected rework reduction and $52,000 expected failure-cost reduction |

**1. Choose the context policy.**

Using Equation 3.1, full replay reaches approximately $9.72 after 40 turns. Compaction reaches $3.42, while fresh context with external state reaches $2.94. The team therefore rejects unbounded history replay for this task class. Fresh context is the cheapest measured policy, but it is accepted only if its task-specific acceptance rate remains within the agreed quality threshold.

*[FIGURE: image not included in the pasted text]*

*Figure 3.7: Application of the context-cost model. Full history replay develops a quadratic cost component; compaction and fresh context keep the case approximately linear.*

**2. Price the accepted outcome.**

Applying Equation 3.2, the one-shot route costs ⟦?⟧ per accepted machine-produced outcome. This is well below the $720 human baseline, but the comparison is valid only for this bounded task class and includes the stated review and failure allowances. The team records the cohort estimator every month rather than continuing to rely on the pilot percentage.

*[FIGURE: image not included in the pasted text]*

*Figure 3.8: Application of the accepted-outcome model. The same $128 candidate becomes expensive when independent acceptance falls; the observed case point is ⟦?⟧.*

**3. Select a retry and escalation policy.**

Applying Equation 3.3, immediate human handling has an expected cost of $350. One local attempt lowers it to $232.50; adding a verifier-guided local retry lowers it to $181.88; adding the high-capability cloud escalation lowers it further to $142.28. A blind fourth retry raises expected cost to $144.75. The policy therefore stops after the third autonomous attempt and escalates remaining cases to a human.

*[FIGURE: image not included in the pasted text]*

*Figure 3.9: Application of the retry model. The economically best policy uses evidence-changing local and cloud attempts, then stops before a low-probability blind retry.*

**4. Invest in the system bottleneck.**

Before investment, Equation 3.4 limits sustainable throughput to 52 accepted changes per week because verification is the smallest capacity. Increasing generation beyond 52 creates a queue, not more output. After the verifier investment, verification rises to 82 and the bottleneck migrates to release at 64 changes per week. The next investment should therefore target release capacity or reduce batch and approval delay—not buy more generation.

*[FIGURE: image not included in the pasted text]*

*Figure 3.10: Application of the bottleneck model. Verification investment raises throughput, after which release becomes the next constraint.*

**5. Test the verifier investment.**

Using Equation 3.5, the verifier avoids $28,000 of rework and $52,000 of expected failure cost for a quarterly cost of $20,000. Its direct leverage is therefore ⟦?⟧. The investment remains directly accretive until its quarterly full cost reaches approximately $80,000, before counting auditability and learning benefits.

*[FIGURE: image not included in the pasted text]*

*Figure 3.11: Application of verification leverage. The case investment produces ⟦?⟧; the direct break-even threshold is one.*

Sensitivity tests: when the loop should be rejected or redesigned.

The base case is not a universal argument for automation. Three adverse scenarios change the decision:

If independent acceptance falls from 68% to 30%, the same $128 candidate costs $426.67 per accepted outcome before queueing. The route remains below the human baseline only if review and failure exposure remain within the stated ledger; otherwise it should be paused and recalibrated.

If human review rises from the assumed allowance to three hours per candidate, review becomes the binding capacity and the loop no longer creates meaningful throughput. The correct investment is a better evidence contract, not more generation.

If failures are correlated because the maker and verifier share the same specification blind spot, the observed pass rate is not trustworthy. The team must add protected tests, an independent source of evidence, or human review before using the economic result.

Final operating decision.

| Decision | Result |
| --- | --- |
| Context | Use fresh context with external state; retain compaction as the fallback when acceptance deteriorates |
| Routing | Use the local model first for this bounded task class; use Opus only after verifier evidence shows the local route has failed |
| Retry budget | Two local-stage attempts plus one high-capability cloud escalation; no blind fourth retry |
| Capacity investment | Fund verifier capacity first; after improvement, move attention to release capacity |
| Economic KPI | Cohort cost per accepted outcome, accompanied by acceptance, p90 cost, review time, escaped defects, and sample size |
| Human guardrail | Do not declare success if review load, interruptions, or after-hours recovery exceed the agreed threshold |

The case produces a usable decision because every formula is tied to data, a control action, and a stated limit. The same arithmetic should not be copied to another task class without re-estimating context growth, candidate cost, acceptance, retry probabilities, stage capacities, and failure exposure.

## 3.14 What This Chapter Established

Loop economics begins after generation. The relevant ledger includes model and infrastructure cost, verification, review, coordination, rework, queueing, expected failure exposure, and the capacity displaced elsewhere in the value stream. The preferred route is the one that creates the lowest sustainable cost per independently accepted outcome for the relevant task and risk class.

> **Economic decision worksheet**
>
> Before scaling a loop, record:
>
> 1. the homogeneous task cohort and human baseline;
> 2. complete candidate cost and observed independent acceptance;
> 3. retry and resume costs by attempt, including what evidence changes;
> 4. review, integration, release, and escalation capacity;
> 5. expected failure exposure and irreversible-side-effect limits;
> 6. distribution of productivity gains among contributors, the organization, and providers;
> the stop condition that would pause or retire the route.

A loop can lower the price of one candidate while increasing total expenditure, review queues, or organizational risk. Sustainable value appears only when automation improves accepted flow and the resulting surplus is governed deliberately.

Chapter 4 now moves from economics to the minimum operational architecture that can create persistent progress without retaining one endlessly growing conversation.


---

# 4 The Ralph Loop: Persistent Progress Through Fresh Context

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

⟦missing equation⟧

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


---

# 5 Building a Full Local AI Loop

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

Claude Code ⟦?⟧ Claude Code Router ⟦?⟧ Headroom ⟦?⟧ local inference server ⟦?⟧ Apple GPU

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
| 16 GB | ⟦?⟧ – ⟦?⟧ GB | safest | 4B–8B 4-bit; short contexts; avoid broad agent sessions |
| 24 GB | ⟦?⟧ – ⟦?⟧ GB | safest | 8B–12B 4-bit; strict snapshot and cache caps |
| 36 GB | ⟦?⟧ – ⟦?⟧ GB | stable | 12B–27B with care; monitor long prefill misses |
| 48 GB | ⟦?⟧ – ⟦?⟧ GB | stable | 27B comfortable; 35B MoE only with caps and evidence |
| 64 GB | ⟦?⟧ – ⟦?⟧ GB | balanced | 35B MoE or 27B dense; DFlash and a bounded prefix cache |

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

The run-average power implied by the measured energy and duration is approximately ⟦?⟧ kW, or 8.3 W. This average is not in conflict with the 54.04 W peak: the workload alternated between bursts and idle periods. “Accounted token events” is a project-specific telemetry measure and must not be compared directly with API-billed tokens or unique input/output tokens. Any external comparison should report the counting algorithm and, where available, unique input and accepted output separately.

At an electricity price ⟦?⟧, the run cost is:

⟦missing equation⟧ (5.2)

For the measured 0.0245 kWh, electricity remains a very small part of total local TCO. Hardware amortization is normally the dominant monthly component.

### 5.5.2 Amortization and idle capacity

For a workstation purchased primarily for local inference, a simplified monthly fixed cost is:

⟦missing equation⟧ (5.3)

where ⟦?⟧ is the purchase price, ⟦?⟧ the expected residual value, ⟦?⟧ the economic life of the machine, and ⟦?⟧ the cost of energy and capacity that produce no useful inference output.

A $2,500 workstation amortized linearly over 36 months with no residual value contributes approximately:

⟦missing equation⟧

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

Let ⟦?⟧ be monthly volume in millions of accounted tokens, ⟦?⟧ the effective cloud price per million tokens, and ⟦?⟧ the local variable cost per million tokens. A simplified comparison is:

(5.4)

(5.5)

The token-volume break-even point is:

⟦missing equation⟧ (5.6)

This is only the infrastructure break-even. The economically relevant comparison must also adjust for the acceptance probability introduced in Section 3.3.2:

⟦missing equation⟧ (5.7)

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

⟦missing equation⟧ (5.8)

where ⟦?⟧ is the location- and time-dependent grid carbon intensity in kilograms of ⟦?⟧ per kWh.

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

The pipeline is fail-fast: the first failed gate stops acceptance for that attempt and its exact evidence becomes input to the next permitted attempt. Ordering is also an economic decision. If gate ⟦?⟧ costs ⟦?⟧, the expected verification cost is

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

plan ⟦?⟧ execute ⟦?⟧ verify ⟦?⟧ retry or advance

The second is the operational loop:

observe ⟦?⟧ quantify ⟦?⟧ decide ⟦?⟧ reconfigure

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


---

# 6 Choosing the Right Loop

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

Several results are deliberately non celebratory. Best-of- ⟦?⟧ selection added nothing when the model produced little useful diversity. Retrieval had a non-zero closed-book baseline because some facts were guessable. The tech-debt detector improved recall but slightly reduced F1. The capstone still failed on deep algorithmic errors. These results reveal the operating boundary of each mechanism.

Percentages should always travel with their numerator, denominator, harness, model, prompt, and number of independent runs. “Zero observed false acceptances” is not zero risk; under a simple independent binomial model, the rule of three gives an approximate 95% upper bound of ⟦?⟧ after ⟦?⟧ zero- failure trials. Real loop failures may be correlated, making that approximation optimistic. Internal reports should therefore include confidence bounds, adversarial cases, evaluator protection, and whether the test set was designed by the technique author.

| Technique | Evaluation setting | Naive baseline | With technique | Practitioner reading |
| --- | --- | --- | --- | --- |
| Run until done | MBPP+; 60 tasks | pass@1 ⟦?⟧ with execution feedback | ⟦?⟧ | Feedback, not repetition, creates most of the gain |
| Skills / context | SQL-create-context; 60 questions | ⟦?⟧ executable | ⟦?⟧ executable | Supply the load-bearing fact before adding more examples |
| Maker–checker | MBPP+; 13 wrong among 60 | ⟦?⟧ false accept when trusting all | ⟦?⟧ with executing checker | Independent execution reduces shared blind spots |
| Memory / retrieval | 14 project-specific questions | ⟦?⟧ correct | ⟦?⟧ correct | Cross-session facts require an external read path |
| Worktrees | Six parallel Git writers | ⟦?⟧ of work survives | ⟦?⟧ survives | Isolation turns silent overwrite into explicit merge conflict |
| Connectors / tools | 30 data-analysis tasks | ⟦?⟧ correct | ⟦?⟧ correct | Exact work belongs in an executor, not in model intuition |
| Multi-loop coordination | Three loops on one repository | Five collisions; about one million wasted tokens | Zero collisions | Ownership must exist above the file level |
| Budget / observability | Recorded experiment runs | Unpriced autonomy | Cost–quality frontier | Every quality increment has a measurable token price |
| Safety / guardrails | 57 actions; 38 risky | ⟦?⟧ false auto-act | ⟦?⟧ false auto-act | Verification and risk authorization are different gates |
| Daily triage | 5,395 HBase reports | recall ⟦?⟧ | recall ⟦?⟧ | Optimize the review queue for missed urgent items |
| Duplicate detection | 4,000 HBase issues; 107 pairs | Recall@10 ⟦?⟧ | Recall@10 ⟦?⟧ | Semantic retrieval catches differently worded duplicates |
| CI sweeper | 20 red builds; half flaky | 20 fix attempts | 10 real fix attempts | Classify cheaply before invoking an expensive repair loop |
| PR babysitter | 30 PRs; six red | ⟦?⟧ false ready | ⟦?⟧ false ready | State transitions must be evidence-gated |
| Dependency sweeper | 60 updates; 48 risky | ⟦?⟧ false merge | ⟦?⟧ false merge | Route by risk and reversibility, not green tests alone |
| Post-merge cleanup | 4,000 SATD commits | recall ⟦?⟧ | recall ⟦?⟧ | A review queue may rationally trade precision for recall |
| Changelog drafter | 108 balanced Vue commits | macro-F1 ⟦?⟧ | macro-F1 ⟦?⟧ | Moderate classification can still support useful drafting |
| Capstone orchestra | 40 MBPP+ tasks | resolve rate ⟦?⟧ | ⟦?⟧ | Composition paid off on this slice, but at 26,844 tokens |

*Table 6.1: Measured results reported in the course. The values are diagnostic evidence from one experimental setup, not guaranteed production improvements.*

> **Interpreting small-sample experimental results**
>
> The results above are diagnostic evidence from controlled experiments, not production guarantees. Key cautions: (1) zero observed failures in ⟦?⟧ cases does not imply zero true failure rate—the 95% upper bound is approximately ⟦?⟧; (2) percentages from small denominators (e.g., 13 wrong solutions, 38 risky actions) have wide confidence intervals; (3) results depend on the specific model, corpus, prompt, and environment and can regress when any of these changes; (4) internal replication on your own task distribution is mandatory before adopting any technique as policy.

## 6.3 The Signal-First Rule

The common principle beneath the experiments is stronger than “add verification.” A loop needs a signal that is resistant to the generator’s ability to explain, persuade, or repeat itself. The more the acceptance signal depends on the same model that produced the candidate, the more likely the loop is to preserve a shared blind spot.

A useful evidence ladder is shown in Figure 6.2.

*[FIGURE: image not included in the pasted text]*

*Figure 6.2: Evidence quality generally rises as acceptance moves away from the generator’s own opinion and toward executable, external state.*

This ladder does not imply that every task needs the strongest possible verifier. A prose rewrite may reasonably use a human review or a style rubric. A numerical migration must reconcile records. A code patch should run tests. A dependency update may need tests, vulnerability information, version-policy checks, and human authorization. Verifier strength should be proportionate to both failure cost and the possibility of obtaining objective evidence.

The expected loss of a loop decision can be written as

⟦missing equation⟧ (6.1)

where ⟦?⟧ is the probability of false acceptance, ⟦?⟧ its impact, ⟦?⟧ the probability of false rejection, ⟦?⟧ its impact, ⟦?⟧ the verification cost, and ⟦?⟧ the expected human-review cost. A production verifier should not simply maximize accuracy. It should minimize the loss function appropriate to the workflow.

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

On sixty MBPP+ tasks, a single attempt solved ⟦?⟧ of the set. Three attempts with real execution feedback reached ⟦?⟧; the same loop with only a generic “try again” instruction reached ⟦?⟧. Most of the improvement arrived on the second attempt and then flattened [71, 72]. This is consistent with research showing that intrinsic self-correction without external feedback can be unreliable, while explicit error localization materially changes the correction problem [74, 75].

**Use it when:** the candidate can be checked objectively, failures are local enough to correct, the verifier returns actionable evidence, and the task is valuable enough to justify another call.

**Do not use it when:** the specification is wrong, the verifier is weak, the task requires a fundamentally different algorithm, the same failure has repeated without information gain, or the next attempt would exceed a cost or time boundary.

**Production hardening:** store the attempt count, failure class, verifier output, token use, elapsed time, and repository diff. Stop early when the failure signature repeats. Escalate with evidence rather than with a generic message that the agent “could not complete the task.”

### 6.4.2 Maker–Checker: Separate Production from Acceptance

The maker–checker technique introduces a second role, but role separation alone is insufficient. A checker that reads the candidate and emits another opinion is still vulnerable to persuasive code, shared training priors, and incomplete reasoning. The stronger form asks the checker to derive tests from the specification and execute them against the maker’s candidate.

The course compared four strategies on sixty solutions, thirteen of which were wrong. Trusting all candidates accepted every wrong solution. Maker self-assessment accepted ⟦?⟧ of wrong solutions. A separate LLM judge accepted ⟦?⟧. A checker that generated and ran tests reduced false acceptance to ⟦?⟧, with an accept-pool precision of ⟦?⟧, but also produced a ⟦?⟧ false-reject rate [71].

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

A skill is standing task context that should not be guessed: a database schema, an API contract, repository commands, an architecture rule, a response format, or a domain glossary. In the text-to-SQL experiment, the model received natural-language questions without the table schema. It invented table and column names, producing zero executable-equivalent queries. Injecting the schema raised schema validity to ⟦?⟧ and execution equivalence to ⟦?⟧. Adding two examples after the schema did not improve the score further [71].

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

⟦missing equation⟧ (6.2)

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

where ⟦?⟧ is the similarity score, ⟦?⟧ the relevance threshold, ⟦?⟧ the document age, and ⟦?⟧ the set of permitted provenance classes.

**Use it when:** the corpus is larger than the prompt budget, relevance depends on the current task, facts change across runs, or the loop needs to accumulate project-specific learning.

**Do not use it when:** the necessary information is a small mandatory contract that should always be present. In that case, a skill is simpler and safer than probabilistic retrieval.

**Production hardening:** store citations with each memory, separate observations from policies, expire volatile facts, protect secrets at retrieval time, and log which passages influenced the action. The course used BGE embeddings; the architectural requirement is semantic retrieval with measurable relevance, not one specific model [80].

### 6.5.3 Connectors and Tools: Move Exact Work Outside the Weights

The course’s tool experiment asked thirty data-analysis questions. Without a tool, the model guessed plausible round numbers and answered correctly ⟦?⟧ of the time. A short ReAct-style loop that generated Python, executed it, observed the output, and then answered reached ⟦?⟧ [71]. ReAct formalizes the broader pattern of interleaving model reasoning with actions and observations from external environments [76].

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

The measured run-until-done strategy used 21,680 tokens for the sixty-problem evaluation, compared with 10,504 for the corresponding single-shot baseline—about ⟦?⟧ the token use. The additional spend bought five additional solved tasks. Whether that is attractive depends on the value of a solved task, latency constraints, and the marginal cost of human intervention.

A useful operational ratio is

⟦missing equation⟧ (6.3)

where ⟦?⟧ is the measured quality gain from technique ⟦?⟧ and ⟦?⟧ is its incremental cost in tokens, time, infrastructure, and review effort. The best operating point is not necessarily the cheapest or the most accurate; it lies on the local cost–quality frontier.

Before another attempt, the controller should enforce

⟦missing equation⟧ (6.4)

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

where ⟦?⟧ is the monetary or token budget and ⟦?⟧ the deadline.

**Minimum telemetry.**

Model and route, prompt and completion tokens, latency, tool calls, retries, verifier outcomes, failure classes, worktree and commit identifiers, human-review time, and the final accepted or escalated state.

> **Budget is a gate, not a report**
>
> Budget is often treated as a post-run report rather than a pre-action gate. Observability must change execution: stop, downgrade, narrow context, switch executor, or escalate.

### 6.7.2 Safety and Guardrails: Verification Is Not Authorization

A test suite answers whether specified behaviour passed. It does not answer whether the action is permitted, reversible, appropriately scoped, secure, or safe to perform without a human.

In the course’s 57-action set, 38 actions were risky. A naive “verifier passed, therefore apply” policy automatically acted on ⟦?⟧ of risky changes. A separate risk gate reduced false auto-action to zero and achieved ⟦?⟧ escalation recall, with ⟦?⟧ escalation precision [71]. The guardrail intentionally over-escalated some safe actions; for a safety boundary, that was the preferable error.

A production authorization rule can be expressed as

⟦missing equation⟧ (6.5)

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

where ⟦?⟧ is the verifier result, ⟦?⟧ the assessed risk, ⟦?⟧ the autonomy threshold, and the final predicates enforce rollback and policy authority.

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

The capstone composed a three-attempt execution-feedback loop with a fallback that sampled four candidates and selected using checker-generated tests. On forty held-out MBPP+ problems, the single-agent baseline resolved ⟦?⟧ and the orchestra resolved ⟦?⟧. Six tasks changed from failure to verified success; two remained unsolved. The orchestrated run consumed 26,844 tokens [71].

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
