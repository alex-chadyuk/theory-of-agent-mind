# Framework Report: Get-Shit-Done

## Metadata
- **Name**: get-shit-done-cc
- **Version**: 1.30.0
- **Source**: ./get-shit-done (npm: get-shit-done-cc, GitHub: gsd-build/get-shit-done)
- **Date Analyzed**: 2026-03-29 (structural mapping) → 2026-03-31 (deep analysis complete)
- **Analyzer**: framework-analyzer agent + extraction agents + theory synthesis
- **Entries Extracted**: 67 total (17 assumptions, 22 patterns, 21 interceptions, 7 theories, 1 cross-framework comparison)

## Purpose and Philosophy

Get-Shit-Done (GSD) is a meta-prompting, context engineering, and spec-driven development system for AI coding agents. It solves "context rot" — the quality degradation that occurs as an agent fills its context window — by spawning fresh subagents for each atomic task, each with a clean 200k context window and precisely curated input. The framework structures development as a pipeline of phases, each containing plans that are researched, specified, executed, and verified independently.

### Theory of Agent Failure
GSD believes agents fail through **context degradation** (accumulated noise reduces output quality), **scope drift** (agents wander from the task), **unverified completion** (agents claim success without evidence), **lost decisions** (context resets erase prior reasoning), and **unstructured work** (ad-hoc coding without specifications produces inconsistent results). The framework also guards against **prompt injection** from user-supplied content contaminating agent instructions, and **parallel execution conflicts** (concurrent agents corrupting shared state).

### Theory of Agent Success
Agents succeed when given **fresh context** with precisely the information needed, **clear specifications** derived from user-approved requirements, **atomic work units** small enough to complete reliably, **persistent state** that survives context resets and session boundaries, and **verification gates** that catch failures before they compound. The key insight is that the orchestrator should stay thin (10-15% context) while delegating heavy lifting to specialized subagents.

### Prescriptive vs. Advisory
**Heavily prescriptive** in its core pipeline (questions → research → requirements → roadmap → discuss → plan → execute → verify → ship) but **configurable** in which stages are active. Users can toggle research, plan-checking, verification, discussion mode, UI phases, and more via config.json. The framework offers multiple execution modes (interactive, yolo/autonomous, quick, fast) that trade rigor for speed. However, the structural invariants — atomic commits, file-based state, subagent isolation — are non-negotiable architectural constraints rather than configurable options.

## Structure

### Directory Layout
```
get-shit-done/
├── agents/                          # 16 specialized agent definitions
│   ├── gsd-planner.md
│   ├── gsd-executor.md
│   ├── gsd-verifier.md
│   ├── gsd-project-researcher.md
│   ├── gsd-phase-researcher.md
│   ├── gsd-research-synthesizer.md
│   ├── gsd-roadmapper.md
│   ├── gsd-plan-checker.md
│   ├── gsd-debugger.md
│   ├── gsd-codebase-mapper.md
│   ├── gsd-ui-researcher.md
│   ├── gsd-ui-auditor.md
│   ├── gsd-ui-checker.md
│   ├── gsd-integration-checker.md
│   ├── gsd-user-profiler.md
│   ├── gsd-assumptions-analyzer.md
│   ├── gsd-advisor-researcher.md
│   └── gsd-nyquist-auditor.md
├── bin/                             # Installation & CLI tools
│   └── install.js
├── commands/gsd/                    # 57 user-facing slash commands
├── docs/                            # Documentation + 4 language translations
│   ├── ARCHITECTURE.md
│   ├── USER-GUIDE.md
│   ├── COMMANDS.md
│   ├── CONFIGURATION.md
│   ├── FEATURES.md
│   └── ja-JP/, ko-KR/, pt-BR/, zh-CN/
├── get-shit-done/                   # Core framework
│   ├── bin/lib/                     # 17 Node.js modules (~10,700 LOC)
│   │   ├── core.cjs
│   │   ├── state.cjs
│   │   ├── phase.cjs
│   │   ├── roadmap.cjs
│   │   ├── config.cjs
│   │   ├── verify.cjs
│   │   ├── template.cjs
│   │   ├── frontmatter.cjs
│   │   ├── init.cjs
│   │   ├── milestone.cjs
│   │   ├── commands.cjs
│   │   ├── model-profiles.cjs
│   │   ├── security.cjs
│   │   ├── uat.cjs
│   │   ├── profile-output.cjs
│   │   ├── profile-pipeline.cjs
│   │   └── workstream.cjs
│   ├── references/                  # 15 shared knowledge documents
│   ├── templates/                   # 43 artifact templates
│   └── workflows/                   # 46 orchestration workflows
├── hooks/                           # 5 runtime integration hooks
│   ├── gsd-statusline.js
│   ├── gsd-context-monitor.js
│   ├── gsd-check-update.js
│   ├── gsd-prompt-guard.js
│   └── gsd-workflow-guard.js
├── sdk/                             # TypeScript SDK for headless execution
│   ├── src/                         # 40+ TypeScript source files
│   └── prompts/                     # Bundled agent prompts
├── tests/                           # 50+ test files (vitest)
├── scripts/                         # Build & test utilities
├── package.json
├── tsconfig.json
├── vitest.config.ts
├── SECURITY.md
├── CHANGELOG.md
├── CONTRIBUTING.md
└── LICENSE (MIT)
```

### Component Inventory

#### Agent Definitions
| File | Name | Purpose |
|------|------|---------|
| agents/gsd-planner.md | gsd-planner | Creates PLAN.md files with XML task structure, waves, must-haves |
| agents/gsd-executor.md | gsd-executor | Executes plans atomically with per-task commits and deviation handling |
| agents/gsd-verifier.md | gsd-verifier | Goal-backward verification of phase achievement |
| agents/gsd-project-researcher.md | gsd-project-researcher | Domain ecosystem research (stack, features, architecture, pitfalls) |
| agents/gsd-phase-researcher.md | gsd-phase-researcher | Per-phase implementation approach research |
| agents/gsd-research-synthesizer.md | gsd-research-synthesizer | Distills parallel research into actionable findings |
| agents/gsd-roadmapper.md | gsd-roadmapper | Creates roadmaps with phase breakdown and success criteria |
| agents/gsd-plan-checker.md | gsd-plan-checker | Goal-backward validation of plans before execution |
| agents/gsd-debugger.md | gsd-debugger | Post-mortem investigation of failures |
| agents/gsd-codebase-mapper.md | gsd-codebase-mapper | Brownfield codebase analysis |
| agents/gsd-ui-researcher.md | gsd-ui-researcher | UI/UX research and design contract generation |
| agents/gsd-ui-auditor.md | gsd-ui-auditor | 6-pillar visual audit of implemented UI |
| agents/gsd-ui-checker.md | gsd-ui-checker | Validates UI matches design contract |
| agents/gsd-integration-checker.md | gsd-integration-checker | Validates end-to-end integration across phases |
| agents/gsd-user-profiler.md | gsd-user-profiler | 8-dimension behavioral profiling of developers |
| agents/gsd-assumptions-analyzer.md | gsd-assumptions-analyzer | Surfaces code-based assumptions before planning |
| agents/gsd-advisor-researcher.md | gsd-advisor-researcher | Domain expert research for gray-area decisions |
| agents/gsd-nyquist-auditor.md | gsd-nyquist-auditor | Maps automated test coverage to requirements |

#### Skills / Capabilities (Commands)
| File | Name | Type | Purpose |
|------|------|------|---------|
| commands/gsd/new-project.md | /gsd:new-project | Process | Full project initialization pipeline |
| commands/gsd/plan-phase.md | /gsd:plan-phase | Process | Research + plan + verify loop |
| commands/gsd/execute-phase.md | /gsd:execute-phase | Process | Wave-based parallel plan execution |
| commands/gsd/verify-work.md | /gsd:verify-work | Process | Conversational UAT |
| commands/gsd/autonomous.md | /gsd:autonomous | Process | Full autonomous milestone execution |
| commands/gsd/quick.md | /gsd:quick | Flexible | Ad-hoc tasks with optional quality steps |
| commands/gsd/fast.md | /gsd:fast | Flexible | Trivial inline tasks, no subagents |
| commands/gsd/do.md | /gsd:do | Flexible | Natural language command dispatch |
| commands/gsd/manager.md | /gsd:manager | Process | Interactive multi-phase dashboard |
| commands/gsd/ship.md | /gsd:ship | Process | PR creation and review |
| commands/gsd/debug.md | /gsd:debug | Process | Systematic debugging with state persistence |
| commands/gsd/forensics.md | /gsd:forensics | Process | Post-mortem workflow investigation |
| ... | (44+ more) | Various | Navigation, config, backlog, workspace, etc. |

#### Orchestration Mechanisms
| Mechanism | Type | Trigger | Purpose |
|-----------|------|---------|---------|
| gsd-context-monitor.js | Hook (PostToolUse) | Context usage exceeds 65%/75% | Inject warnings to agent about context limits |
| gsd-prompt-guard.js | Hook (PreToolUse) | Write to .planning/ | Scan for prompt injection patterns |
| gsd-workflow-guard.js | Hook (PreToolUse) | File edit | Detect edits outside GSD workflow (opt-in) |
| gsd-check-update.js | Hook (SessionStart) | Session begins | Background version check |
| gsd-statusline.js | Hook (statusLine) | Always | Display model, task, context usage |
| Wave execution | Structural | execute-phase workflow | Dependency-aware parallel plan dispatch |
| Plan checker loop | Structural | plan-phase workflow | Planner → checker → re-plan cycle |
| Gap closure cycle | Structural | verify-work → diagnose → re-plan | Iterative verification and fix |
| Checkpoint system | Structural | Executor encounters checkpoint | Pause for human-verify/decision/human-action |

#### Configuration / Manifests
| File | Purpose |
|------|---------|
| package.json | npm metadata, version, dependencies |
| .planning/config.json | Workflow configuration (28 keys, 3-level merge) |
| get-shit-done/references/model-profiles.md | Agent-to-model tier mapping |
| get-shit-done/references/planning-config.md | Config schema documentation |

#### Platform Adapters
| Platform | Files | Notes |
|----------|-------|-------|
| Claude Code | Primary target | Full integration, hooks, agents, commands |
| OpenCode | bin/install.js | Adapted commands, different config paths |
| Gemini CLI | bin/install.js | Tool name mapping, hook event translation |
| Codex | bin/install.js | Skills-first architecture, sandbox levels |
| Copilot | bin/install.js | GitHub Copilot CLI adaptation |
| Cursor | bin/install.js | IDE-based, .cursorrules conversion |
| Windsurf | bin/install.js | Codeium VS Code adaptation |
| Antigravity | bin/install.js | Google's new platform |

## Key Observations

### Instruction Priority Scheme
GSD uses an **implicit priority hierarchy** through structural layering rather than explicit precedence declarations. User-approved artifacts (REQUIREMENTS.md, ROADMAP.md) take precedence over agent-generated artifacts (PLAN.md, SUMMARY.md). CONTEXT.md contains "locked decisions" that planners and executors must respect. The framework does not declare an explicit user > system > framework priority order — instead, it encodes priority through the artifact pipeline: user intent → requirements → roadmap → context → plan → execution, where each layer constrains the next.

### Context Management
GSD's defining architectural decision is **fresh context per subagent**. The orchestrator stays at 10-15% context utilization and delegates all heavy work to specialized agents, each spawned with a clean 200k context window and precisely curated file references. The `gsd-context-monitor` hook injects warnings at 35% and 25% remaining context. State persists across sessions and context resets via `.planning/` files (STATE.md, ROADMAP.md, REQUIREMENTS.md, phase-specific artifacts). The `pause-work` / `resume-work` commands create handoff files for session continuity.

### Quality Assurance Model
Multi-layered verification:
1. **Plan verification** (gsd-plan-checker): Goal-backward analysis before execution
2. **Execution verification** (gsd-verifier): Goal-backward analysis after execution
3. **UAT** (gsd-verifier → verify-work): Conversational user acceptance testing
4. **Integration checking** (gsd-integration-checker): Cross-phase E2E validation
5. **Milestone audit** (audit-milestone): Requirement coverage, tech debt scan
6. **UI audit** (gsd-ui-auditor): 6-pillar visual assessment
7. **Nyquist validation** (gsd-nyquist-auditor): Automated test coverage mapping
8. **Gap closure cycle**: verify → diagnose → re-plan → re-execute → re-verify

4-level verification depth: Existence → Substantive → Wired → Data Flowing.

### Multi-Agent Architecture
**Thin orchestrator + specialized workers.** 16 named agents with focused roles. Orchestrator workflows spawn agents with `run_in_background` for parallelism. Agents write directly to disk (files, git commits) and return only confirmations to the orchestrator. No context bleed between parallel agents. Wave-based execution groups independent plans for parallel dispatch. Model tiering assigns different models to different agent roles (opus for planning, sonnet for execution, haiku for verification in budget mode).

## Analysis Outputs

### Assumptions (17)

| Entry | Category | Key Finding |
|-------|----------|-------------|
| [fresh-context-per-agent](../assumptions/get-shit-done--agent-capability--fresh-context-per-agent.md) | agent-capability | Fresh 200k context per agent eliminates context rot — the defining architectural bet |
| [file-based-state-suffices](../assumptions/get-shit-done--agent-capability--file-based-state-suffices.md) | agent-capability | All inter-agent communication via .planning/ Markdown/JSON files |
| [wave-parallelism-task-independence](../assumptions/get-shit-done--agent-capability--wave-parallelism-task-independence.md) | agent-capability | Plans within a wave are fully independent — no shared mutable state |
| [absent-equals-enabled-defaults](../assumptions/get-shit-done--agent-capability--absent-equals-enabled-defaults.md) | agent-capability | Missing config keys default to true (quality features on by default) |
| [plans-are-sufficient-prompts](../assumptions/get-shit-done--agent-capability--plans-are-sufficient-prompts.md) | agent-capability | PLAN.md + file context = complete agent prompt |
| [context-rot-degrades-output](../assumptions/get-shit-done--llm-behavior--context-rot-degrades-output.md) | llm-behavior | Quality degrades as context window fills — motivates entire architecture |
| [agents-auto-fix-safely-within-scope](../assumptions/get-shit-done--llm-behavior--agents-auto-fix-safely-within-scope.md) | llm-behavior | Bugs/blocking issues safe to fix autonomously (deviation rules 1-3) |
| [model-tiers-match-task-complexity](../assumptions/get-shit-done--llm-behavior--model-tiers-match-task-complexity.md) | llm-behavior | Opus for planning, Sonnet for execution, Haiku for verification |
| [summaries-cannot-be-trusted](../assumptions/get-shit-done--llm-behavior--summaries-cannot-be-trusted.md) | llm-behavior | SUMMARY.md claims require independent verification |
| [agents-produce-stubs](../assumptions/get-shit-done--llm-behavior--agents-produce-stubs.md) | llm-behavior | LLMs frequently deliver placeholder/skeleton code |
| [users-dream-not-specify](../assumptions/get-shit-done--user-interaction--users-dream-not-specify.md) | user-interaction | Dream extraction over requirements gathering |
| [solo-developer-model](../assumptions/get-shit-done--user-interaction--solo-developer-model.md) | user-interaction | Single human + AI as productive unit |
| [trust-via-skip-permissions](../assumptions/get-shit-done--user-interaction--trust-via-skip-permissions.md) | user-interaction | Recommends --dangerously-skip-permissions for autonomy |
| [developer-style-affects-interaction](../assumptions/get-shit-done--user-interaction--developer-style-affects-interaction.md) | user-interaction | 8-dimension behavioral profiling |
| [spec-driven-over-ad-hoc](../assumptions/get-shit-done--development-workflow--spec-driven-over-ad-hoc.md) | development-workflow | Full pipeline: questions → research → requirements → roadmap → plan → execute → verify |
| [atomic-commits-enable-safety](../assumptions/get-shit-done--development-workflow--atomic-commits-enable-safety.md) | development-workflow | Per-task atomic commits for bisect-ability |
| [verification-at-every-gate](../assumptions/get-shit-done--development-workflow--verification-at-every-gate.md) | development-workflow | 8+ verification mechanisms at every gate |

### Patterns (22)

| Entry | Domain | Key Finding |
|-------|--------|-------------|
| [goal-backward-verification](../patterns/get-shit-done--cognitive--goal-backward-verification.md) | cognitive | Start from desired outcome, derive truths/artifacts/wiring, verify |
| [dream-extraction-questioning](../patterns/get-shit-done--cognitive--dream-extraction-questioning.md) | cognitive | Collaborative vision discovery over requirements gathering |
| [quality-degradation-awareness](../patterns/get-shit-done--cognitive--quality-degradation-awareness.md) | cognitive | Explicit model of output quality vs. context usage |
| [four-level-verification-depth](../patterns/get-shit-done--cognitive--four-level-verification-depth.md) | cognitive | Existence → Substantive → Wired → Data Flowing |
| [deviation-rule-judgment](../patterns/get-shit-done--cognitive--deviation-rule-judgment.md) | cognitive | 4-rule decision tree for autonomous vs. escalated fixes |
| [context-budget-estimation](../patterns/get-shit-done--cognitive--context-budget-estimation.md) | cognitive | Quality curve with per-task context consumption targeting 50% |
| [two-step-context-assembly](../patterns/get-shit-done--cognitive--two-step-context-assembly.md) | cognitive | Digest for selection, full read for understanding |
| [revision-as-surgery](../patterns/get-shit-done--cognitive--revision-as-surgery.md) | cognitive | Dimension-specific minimal fixes from checker feedback |
| [tdd-detection-heuristic](../patterns/get-shit-done--cognitive--tdd-detection-heuristic.md) | cognitive | Can you write expect(fn(input)).toBe(output) before writing fn? |
| [mandatory-initial-read](../patterns/get-shit-done--behavioral--mandatory-initial-read.md) | behavioral | \<files_to_read\> block forces context loading before action |
| [atomic-commit-per-task](../patterns/get-shit-done--behavioral--atomic-commit-per-task.md) | behavioral | Per-task commits with individual file staging |
| [checkpoint-pause-protocol](../patterns/get-shit-done--behavioral--checkpoint-pause-protocol.md) | behavioral | Stop at checkpoints, present info, wait for human response |
| [automation-before-verification](../patterns/get-shit-done--behavioral--automation-before-verification.md) | behavioral | Automate everything possible before asking human |
| [interface-first-task-ordering](../patterns/get-shit-done--behavioral--interface-first-task-ordering.md) | behavioral | Define contracts first, implement second, wire last |
| [discovery-level-protocol](../patterns/get-shit-done--behavioral--discovery-level-protocol.md) | behavioral | 4-level mandatory research (Skip/Quick/Standard/Deep) |
| [wave-based-parallel-execution](../patterns/get-shit-done--organizational--wave-based-parallel-execution.md) | organizational | Dependency-aware parallel plan dispatch in waves |
| [thin-orchestrator-delegation](../patterns/get-shit-done--organizational--thin-orchestrator-delegation.md) | organizational | Orchestrators at 10-15% context, delegate all heavy work |
| [fan-out-fan-in-research](../patterns/get-shit-done--organizational--fan-out-fan-in-research.md) | organizational | 4 parallel researchers → synthesizer → actionable findings |
| [plan-check-replan-loop](../patterns/get-shit-done--organizational--plan-check-replan-loop.md) | organizational | Planner → checker → iterate (max 3) before execution |
| [gap-closure-cycle](../patterns/get-shit-done--organizational--gap-closure-cycle.md) | organizational | Verify → diagnose → re-plan → re-execute → re-verify |
| [vertical-slices-over-horizontal-layers](../patterns/get-shit-done--organizational--vertical-slices-over-horizontal-layers.md) | organizational | Feature-oriented decomposition maximizes Wave 1 parallelism |
| [file-ownership-for-parallel-execution](../patterns/get-shit-done--organizational--file-ownership-for-parallel-execution.md) | organizational | Exclusive file ownership prevents merge conflicts by construction |

### Interceptions (21)

| Entry | Type | Key Finding |
|-------|------|-------------|
| [analysis-paralysis-guard](../interceptions/get-shit-done--thought--analysis-paralysis-guard.md) | thought | 5+ reads without action triggers stop-and-decide |
| [stub-detection-patterns](../interceptions/get-shit-done--thought--stub-detection-patterns.md) | thought | 35+ grep patterns catching placeholder/skeleton code |
| [anti-enterprise-pattern-detection](../interceptions/get-shit-done--thought--anti-enterprise-pattern-detection.md) | thought | Delete RACI matrices, sprint ceremonies, team structures from plans |
| [specificity-self-test](../interceptions/get-shit-done--thought--specificity-self-test.md) | thought | Could a different Claude instance execute without clarifying questions? |
| [reflexive-context-chaining-anti-pattern](../interceptions/get-shit-done--thought--reflexive-context-chaining-anti-pattern.md) | thought | Independent plans need NO prior SUMMARY references |
| [deviation-rule-escalation](../interceptions/get-shit-done--behavioral-guardrail--deviation-rule-escalation.md) | behavioral-guardrail | Auto-fix bugs (Rules 1-3), STOP for architecture (Rule 4) |
| [scope-boundary-enforcement](../interceptions/get-shit-done--behavioral-guardrail--scope-boundary-enforcement.md) | behavioral-guardrail | Only fix issues DIRECTLY caused by current task |
| [fix-attempt-limit](../interceptions/get-shit-done--behavioral-guardrail--fix-attempt-limit.md) | behavioral-guardrail | 3 auto-fix attempts then STOP and document |
| [never-git-add-all](../interceptions/get-shit-done--behavioral-guardrail--never-git-add-all.md) | behavioral-guardrail | Individual file staging only, NEVER git add . |
| [requirement-traceability-mandate](../interceptions/get-shit-done--behavioral-guardrail--requirement-traceability-mandate.md) | behavioral-guardrail | Every requirement ID MUST appear in at least one plan |
| [claude-md-precedence](../interceptions/get-shit-done--priority-override--claude-md-precedence.md) | priority-override | Project conventions override plan instructions |
| [artifact-pipeline-precedence](../interceptions/get-shit-done--priority-override--artifact-pipeline-precedence.md) | priority-override | Upstream artifacts constrain downstream (REQUIREMENTS → ROADMAP → CONTEXT → PLAN) |
| [user-decision-fidelity-enforcement](../interceptions/get-shit-done--priority-override--user-decision-fidelity-enforcement.md) | priority-override | Locked decisions NON-NEGOTIABLE, deferred ideas MUST NOT appear |
| [context-depletion-warning](../interceptions/get-shit-done--attention-director--context-depletion-warning.md) | attention-director | Hook injects warnings at 35%/25% remaining context |
| [out-of-workflow-edit-detection](../interceptions/get-shit-done--attention-director--out-of-workflow-edit-detection.md) | attention-director | Hook detects file edits outside GSD workflow |
| [mandatory-files-to-read](../interceptions/get-shit-done--attention-director--mandatory-files-to-read.md) | attention-director | \<files_to_read\> block forces context loading |
| [must-haves-forced-derivation](../interceptions/get-shit-done--attention-director--must-haves-forced-derivation.md) | attention-director | Template requires truths/artifacts/key_links in PLAN.md |
| [nyquist-rule-automated-verification](../interceptions/get-shit-done--attention-director--nyquist-rule-automated-verification.md) | attention-director | Every verify must include automated command; MISSING triggers Wave 0 task |
| [four-level-anti-stub-defense](../interceptions/get-shit-done--failure-mode-countermeasure--four-level-anti-stub-defense.md) | failure-mode-countermeasure | Multi-layer: template → executor scan → verifier → checklists |
| [checkpoint-gate-system](../interceptions/get-shit-done--failure-mode-countermeasure--checkpoint-gate-system.md) | failure-mode-countermeasure | Formalized pause points (verify 90%, decision 9%, action 1%) |
| [context-rot-architectural-defense](../interceptions/get-shit-done--failure-mode-countermeasure--context-rot-architectural-defense.md) | failure-mode-countermeasure | Fresh context per agent + hook monitoring + file-based state |
| [prompt-injection-scanning](../interceptions/get-shit-done--security-countermeasure--prompt-injection-scanning.md) | security-countermeasure | 17 regex patterns for injection detection in .planning/ writes |

### Theories (7)

| Entry | Type | Spectrum Position |
|-------|------|-------------------|
| [context-rot-as-primary-threat](../theories/get-shit-done--error-theory--context-rot-as-primary-threat.md) | error-theory | Strongly architectural (vs. Superpowers' psychological) |
| [structural-constraint-engineering](../theories/get-shit-done--compliance-theory--structural-constraint-engineering.md) | compliance-theory | Strongly structure-based (fresh context, file ownership, decision trees) |
| [goal-backward-outcome-verification](../theories/get-shit-done--quality-theory--goal-backward-outcome-verification.md) | quality-theory | Strongly outcome-correct ("what must be TRUE?") |
| [dream-to-spec-pipeline](../theories/get-shit-done--specification-theory--dream-to-spec-pipeline.md) | specification-theory | Strongly collaborative-discovery |
| [graduated-autonomy-with-deviation-rules](../theories/get-shit-done--autonomy-theory--graduated-autonomy-with-deviation-rules.md) | autonomy-theory | Strongly graduated-autonomy (4 deviation rules, 90/9/1 checkpoints) |
| [adaptive-treatment-by-discovery-level](../theories/get-shit-done--novelty-theory--adaptive-treatment-by-discovery-level.md) | novelty-theory | Strongly adaptive-treatment (4 discovery levels, multiple execution modes) |
| [prosthetic-cognition-via-files](../theories/get-shit-done--externalization-theory--prosthetic-cognition-via-files.md) | externalization-theory | Strongly prosthetic-cognition (.planning/ as externalized working memory) |

### Cross-Framework Comparison

- [Superpowers vs. Get-Shit-Done](../comparisons/superpowers-vs-get-shit-done.md) — Shared consensus on context management and verification; sharp divergence on error theory (psychological vs. architectural), TDD (universal mandate vs. selective heuristic), and autonomy (constant oversight vs. graduated)

## Areas for Deep Analysis

### Assumption-Rich Files
- [x] **agents/gsd-executor.md** — Deviation rules. Extracted: agents-auto-fix-safely-within-scope, deviation-rule-judgment, deviation-rule-escalation, scope-boundary-enforcement, fix-attempt-limit.
- [x] **agents/gsd-planner.md** — 45KB+ planning instructions. Extracted: plans-are-sufficient-prompts, context-budget-estimation, two-step-context-assembly, revision-as-surgery, tdd-detection-heuristic, specificity-self-test, anti-enterprise-pattern-detection, reflexive-context-chaining-anti-pattern, must-haves-forced-derivation, nyquist-rule-automated-verification, interface-first-task-ordering, requirement-traceability-mandate.
- [x] **get-shit-done/references/questioning.md** — Dream extraction. Extracted: users-dream-not-specify, dream-extraction-questioning, dream-to-spec-pipeline (theory).
- [x] **get-shit-done/references/model-profiles.md** — Model tiering. Extracted: model-tiers-match-task-complexity.
- [x] **get-shit-done/references/user-profiling.md** — Behavioral profiling. Extracted: developer-style-affects-interaction, solo-developer-model.
- [x] **docs/ARCHITECTURE.md** — Design decisions. Extracted: absent-equals-enabled-defaults, file-based-state-suffices.

### Pattern-Rich Files
- [x] **Workflow files (46 total)** — Organizational pipeline. Extracted: wave-based-parallel-execution, thin-orchestrator-delegation, fan-out-fan-in-research, plan-check-replan-loop, gap-closure-cycle, vertical-slices-over-horizontal-layers, file-ownership-for-parallel-execution, discovery-level-protocol.
- [x] **agents/gsd-verifier.md** — Goal-backward verification. Extracted: goal-backward-verification, four-level-verification-depth, goal-backward-outcome-verification (theory).
- [x] **get-shit-done/references/verification-patterns.md** — Stub detection. Extracted: stub-detection-patterns, four-level-anti-stub-defense, agents-produce-stubs.
- [x] **get-shit-done/references/checkpoints.md** — Checkpoint taxonomy. Extracted: checkpoint-pause-protocol, checkpoint-gate-system, graduated-autonomy-with-deviation-rules (theory).
- [x] **commands/gsd/execute-phase.md** — Wave execution. Extracted: wave-based-parallel-execution, automation-before-verification, atomic-commit-per-task.
- [ ] **commands/gsd/manager.md** — Interactive dashboard pattern with background agent coordination. Not yet deeply analyzed.

### Interception-Rich Files
- [x] **hooks/gsd-context-monitor.js** — Extracted: context-depletion-warning, quality-degradation-awareness, context-rot-architectural-defense.
- [x] **hooks/gsd-prompt-guard.js** — Extracted: prompt-injection-scanning.
- [x] **hooks/gsd-workflow-guard.js** — Extracted: out-of-workflow-edit-detection.
- [x] **get-shit-done/bin/lib/security.cjs** — Centralized security module. Covered in prompt-injection-scanning entry.
- [x] **agents/gsd-executor.md** — Extracted: deviation-rule-escalation, scope-boundary-enforcement, fix-attempt-limit, never-git-add-all.
- [x] **get-shit-done/references/checkpoints.md** — Extracted: checkpoint-gate-system.

## Notes and Caveats
- The gsd-planner.md and gsd-debugger.md agent files exceeded token limits during initial read, requiring chunked analysis. These are the most instruction-dense files in the framework. The planner was subsequently deep-analyzed (2026-03-30), yielding 14 additional entries.
- The framework is actively developed (v1.30.0, extensive CHANGELOG.md ~87KB) and some behaviors may have changed between the version analyzed and the source code state.
- The SDK (`@gsd-build/sdk`) provides a parallel TypeScript implementation for headless execution; this analysis focuses on the primary prompt-based system rather than the SDK internals.
- Security considerations are unusually prominent for an agentic framework — path traversal prevention, prompt injection scanning, and shell argument validation suggest real-world attack surface awareness. This led to the addition of the `security-countermeasure` interception type in taxonomy v2.0.
- The framework recommends `--dangerously-skip-permissions` flag for Claude Code, which trades safety for autonomy — a significant trust model decision.
- **Remaining gap**: commands/gsd/manager.md (interactive dashboard pattern) has not been deeply analyzed. The economic patterns domain (cost-quality-tradeoff, effort-allocation, automation-boundary) added in taxonomy v2.0 has not been applied to GSD entries — GSD's multiple execution modes (interactive/yolo/quick/fast) and model tiering are strong candidates for economic pattern extraction.
- **Cross-framework synthesis**: Comparison with Superpowers revealed 7 shared assumptions (context management, verification, model tiering, subagent spawning, user-as-vision-holder, sequential process, read-before-write) and sharp divergences on error theory, TDD, and autonomy. See [comparison entry](../comparisons/superpowers-vs-get-shit-done.md).
