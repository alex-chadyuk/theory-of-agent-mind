# Delivery Flow Report: get-shit-done-cc (Get-Shit-Done)

## Metadata
- **Name**: get-shit-done-cc (brand: Get-Shit-Done)
- **Version**: 1.50.0-canary.0
- **Source**: /Users/chadyuk/Dropbox/Code/meta-think/get-shit-done
- **Date Analyzed**: 2026-05-10
- **Analyzer Skill**: analyzing-delivery-flow
- **Analyzer Agent**: delivery-flow-analyzer
- **Mode**: full
- **Narrowed To**: n/a
- **Consents Granted**: none — run completed from local sources

## Delivery-Orientation Assessment

- **Grade**: 4 — **delivery-prescriptive**

### Rationale (per dimension)
- **Intent clarity**: README.md and ARCHITECTURE.md explicitly declare "spec-driven development" with a six-command loop (initialize → discuss → plan → execute → verify → ship), with no ambiguity about delivery posture.
- **Stage coverage**: Addresses initialize, optional codebase mapping, optional UI design contract, discuss, plan, execute, verify, ship, and complete-milestone end to end; only post-merge runtime/operate work is routinely outside scope.
- **Stance strength**: Heavily prescriptive — mandatory artifact set (PROJECT.md / REQUIREMENTS.md / ROADMAP.md / STATE.md / per-phase CONTEXT/RESEARCH/PLAN/SUMMARY/UAT/VERIFICATION), 33 named role-specialized agents, fixed pipeline shape; configurability is over which optional gates run, not over pipeline shape.
- **Transition specificity**: `references/gates.md` defines a four-type taxonomy (Pre-flight / Revision / Escalation / Abort) with a workflow-by-workflow Gate Matrix, and ARCHITECTURE.md plus the workflow files enumerate specific blocking gates (Requirements coverage, Decision coverage, Schema push, Walking Skeleton, Verification preflight) and explicit hand-offs between commands.

### Citations
- README.md:69-128 — six-command loop "Initialize / Discuss / Plan / Execute / Verify / Repeat→Ship" and `/gsd-complete-milestone`
- docs/ARCHITECTURE.md:22-66 — declares spec-driven development pipeline: "Requirements → research → plans → execution → verification" inside the multi-agent component diagram
- docs/ARCHITECTURE.md:97-105 — "Defense in Depth" enumerates blocking gates (plan-checker, atomic commits, verification, UAT)
- docs/ARCHITECTURE.md:394-461 — explicit "New Project Flow" and "Phase Execution Flow" data-flow diagrams with stage hand-offs and gate names
- get-shit-done/references/gates.md:1-58 — four canonical gate types and per-workflow Gate Matrix
- get-shit-done/workflows/plan-phase.md:1379-1494 — mandatory Requirements Coverage Gate and BLOCKING Decision Coverage Gate
- agents/ directory listing (33 agents) and commands/gsd/ listing (~65 commands) — extensive role specialization and surface area

## Framework Intent

- **Targets**: solo-developer / small-team greenfield software delivery; brownfield onboarding via `/gsd-map-codebase`; domain-agnostic with first-class UI-build support; multi-runtime AI coding agents

### Summary
GSD is an opinionated spec-driven delivery pipeline aimed at solo developers and small teams who let an AI coding agent (Claude Code, Codex, OpenCode, Gemini CLI, Copilot, etc.) do the keyboard work. It targets greenfield product delivery by default, supports brownfield onboarding through a dedicated codebase-mapping stage, and is domain-agnostic with first-class support for UI-bearing phases.

### How Intent Shapes the Flow
The "fresh context per subagent" design principle (ARCHITECTURE.md §"Design Principles") shapes the execute stage into wave-based parallel dispatch with one atomic commit per task and per-plan SUMMARY.md hand-off (workflows/execute-phase.md, ARCHITECTURE.md §"Wave Execution Model"). The solo-developer intent treats roadmap approval, discuss-phase decisions, and verify-work UAT as the only required human checkpoints (README.md §"Why I Built This"; workflows/new-project.md §8; workflows/verify-work.md §"present_test"). The spec-driven intent shapes the plan stage with two blocking coverage gates (Requirements Coverage and Decision Coverage) before plans are accepted (workflows/plan-phase.md §13–§13a).

### Citations
- README.md:55-66 — "I'm a solo developer. I don't write code — Claude Code does. … built for 50-person engineering orgs … I'm not that"
- README.md:7-9 — meta-prompting / context-engineering / spec-driven for Claude Code, OpenCode, Gemini CLI, Kilo, Codex, Copilot, Cursor, Windsurf
- docs/ARCHITECTURE.md:22-30 — "spec-driven development — Requirements → research → plans → execution → verification"
- docs/ARCHITECTURE.md:70-105 — Design Principles: Fresh Context Per Agent, Thin Orchestrators, File-Based State, Defense in Depth
- docs/ARCHITECTURE.md:356-391 — Wave Execution Model and parallel commit safety
- get-shit-done/workflows/plan-phase.md:1379-1494 — blocking Requirements + Decision Coverage Gates
- get-shit-done/workflows/verify-work.md:260-368 — conversational UAT with the user as the verifier
- commands/gsd/map-codebase.md:1-83 — first-class brownfield onboarding command

## Encoded Delivery Flow

### Stage 0 (optional): Map Codebase

- **Position**: 0 (optional pre-stage; runs only on brownfield)

#### Expected Behavior
For a brownfield repo, spawn four parallel `gsd-codebase-mapper` subagents (tech, arch, quality, concerns) which each "write documents directly" into `.planning/codebase/` so the orchestrator never absorbs the raw exploration; the orchestrator only collects confirmations and line counts. Optionally accepts `--paths` for incremental remapping driven by the post-execute drift gate.
- **Citations**: commands/gsd/map-codebase.md:1-83; get-shit-done/workflows/map-codebase.md:1-200; docs/ARCHITECTURE.md:512-585
- **Inference?** No

#### Artifacts
- **`.planning/codebase/STACK.md`** (produced)
  - **Citations**: get-shit-done/workflows/map-codebase.md:117-127; commands/gsd/map-codebase.md:62-74
  - **Inference?** No
- **`.planning/codebase/INTEGRATIONS.md`** (produced)
  - **Citations**: get-shit-done/workflows/map-codebase.md:117-127
  - **Inference?** No
- **`.planning/codebase/ARCHITECTURE.md`** (produced)
  - **Citations**: get-shit-done/workflows/map-codebase.md:117-127
  - **Inference?** No
- **`.planning/codebase/STRUCTURE.md`** (produced; carries `last_mapped_commit` YAML frontmatter consumed by the post-execute drift gate)
  - **Citations**: get-shit-done/workflows/map-codebase.md:117-127; docs/ARCHITECTURE.md:562-585
  - **Inference?** No
- **`.planning/codebase/CONVENTIONS.md`** (produced)
  - **Citations**: get-shit-done/workflows/map-codebase.md:117-127
  - **Inference?** No
- **`.planning/codebase/TESTING.md`** (produced)
  - **Citations**: get-shit-done/workflows/map-codebase.md:117-127
  - **Inference?** No
- **`.planning/codebase/CONCERNS.md`** (produced)
  - **Citations**: get-shit-done/workflows/map-codebase.md:117-127
  - **Inference?** No
- **Working tree (existing source code)** (consumed)
  - **Citations**: get-shit-done/workflows/map-codebase.md:139-196
  - **Inference?** No

#### Roles
- **Orchestrator (workflow runner)** (agent)
  - **Citations**: get-shit-done/workflows/map-codebase.md:14-25
  - **Inference?** No
- **gsd-codebase-mapper** (agent; spawned 4× in parallel)
  - **Citations**: get-shit-done/workflows/map-codebase.md:139-196; docs/ARCHITECTURE.md:344-353
  - **Inference?** No
- **Developer** (human; chooses Refresh/Update/Skip when prior `.planning/codebase/` exists)
  - **Citations**: get-shit-done/workflows/map-codebase.md:80-108
  - **Inference?** No

#### Transitions
- **→ Initialize (`/gsd-new-project`)** (hand-off)
  - When a brownfield codebase is detected by `/gsd-new-project`, the workflow asks the user whether to "Map codebase first" and, if yes, exits and tells the user to run `/gsd-map-codebase` first then return.
  - **Citations**: get-shit-done/workflows/new-project.md:114-138; commands/gsd/map-codebase.md:43-46
  - **Inference?** No
- **→ Execute (drift remap)** (other; auto-spawn or warn from the post-execute `codebase_drift_gate`)
  - The post-execute codebase drift gate compares the diff `last_mapped_commit..HEAD` against `STRUCTURE.md` and either warns or auto-spawns `gsd-codebase-mapper --paths …` based on `workflow.drift_threshold` / `workflow.drift_action`.
  - **Citations**: docs/ARCHITECTURE.md:562-585; get-shit-done/workflows/map-codebase.md:30-66
  - **Inference?** No

#### Framework Silent On
None — all four attribute classes are addressed.

### Stage 1: Initialize (`/gsd-new-project`)

- **Position**: 1

#### Expected Behavior
Take the project from "user has an idea" to "ready to build" through a fixed sub-pipeline: (1) deep questioning following `references/questioning.md`, (2) optional 4-way parallel domain research via `gsd-project-researcher` (Stack, Features, Architecture, Pitfalls) plus a `gsd-research-synthesizer` synthesis pass, (3) interactive scope sizing into v1 / v2 / out-of-scope requirements with REQ-IDs, (4) `gsd-roadmapper` agent dispatch to derive phases from requirements with mandatory 100% requirement-to-phase coverage and 2–5 success criteria per phase, and (5) commit of `PROJECT.md`, `REQUIREMENTS.md`, `ROADMAP.md`, `STATE.md`, `config.json`, optional `research/`, and a runtime-appropriate `CLAUDE.md` / `AGENTS.md`. `--auto` is supported for non-interactive ingestion of a PRD/idea document.
- **Citations**: commands/gsd/new-project.md:1-42; get-shit-done/workflows/new-project.md:1-1432; docs/ARCHITECTURE.md:394-422
- **Inference?** No

#### Artifacts
- **`.planning/PROJECT.md`** (produced)
  - **Citations**: get-shit-done/workflows/new-project.md:346-451
  - **Inference?** No
- **`.planning/config.json`** (produced)
  - **Citations**: get-shit-done/workflows/new-project.md:226-240, 648-672
  - **Inference?** No
- **`.planning/research/{STACK,FEATURES,ARCHITECTURE,PITFALLS,SUMMARY}.md`** (produced; optional, behind a Research decision gate)
  - **Citations**: get-shit-done/workflows/new-project.md:708-963
  - **Inference?** No
- **`.planning/REQUIREMENTS.md`** (produced; v1/v2/out-of-scope, REQ-IDs)
  - **Citations**: get-shit-done/workflows/new-project.md:966-1118
  - **Inference?** No
- **`.planning/ROADMAP.md`** (produced; phases derived by `gsd-roadmapper`, mode-aware MVP/standard template)
  - **Citations**: get-shit-done/workflows/new-project.md:1135-1302
  - **Inference?** No
- **`.planning/STATE.md`** (produced; project memory for session resumes)
  - **Citations**: docs/ARCHITECTURE.md:510-560; get-shit-done/workflows/new-project.md:1390-1431
  - **Inference?** No
- **`CLAUDE.md` / `AGENTS.md`** (produced; runtime-appropriate project guidance)
  - **Citations**: get-shit-done/workflows/new-project.md:99-104, 1290-1302
  - **Inference?** No
- **User idea / PRD document** (consumed; freeform conversation or `--auto @prd.md`)
  - **Citations**: get-shit-done/workflows/new-project.md:34-50, 281-345
  - **Inference?** No
- **Optional `.planning/codebase/*.md` from `/gsd-map-codebase`** (consumed; for brownfield "Validated" requirements inference)
  - **Citations**: get-shit-done/workflows/new-project.md:377-402
  - **Inference?** No

#### Roles
- **Orchestrator (workflow runner)** (agent)
  - **Citations**: get-shit-done/workflows/new-project.md:55-105
  - **Inference?** No
- **gsd-project-researcher** (agent; 4 parallel instances)
  - **Citations**: get-shit-done/workflows/new-project.md:9-14, 754-916
  - **Inference?** No
- **gsd-research-synthesizer** (agent; sequential after researchers)
  - **Citations**: get-shit-done/workflows/new-project.md:921-944
  - **Inference?** No
- **gsd-roadmapper** (agent; sequential)
  - **Citations**: get-shit-done/workflows/new-project.md:1164-1192
  - **Inference?** No
- **Developer (founder/visionary)** (human; answers questioning, scopes requirements, approves roadmap)
  - **Citations**: get-shit-done/workflows/new-project.md:281-344, 1247-1287
  - **Inference?** No

#### Transitions
- **→ Discuss (`/gsd-discuss-phase 1`)** (approval + hand-off)
  - The roadmap is **blocking** in interactive mode: it cannot be committed until the user picks "Approve" (vs "Adjust phases" / "Review full file"); after approval, the workflow's "Done" step instructs the user to `/clear` and run `/gsd-discuss-phase 1` (or `/gsd-ui-phase 1` first if Phase 1 has UI indicators). `--auto` auto-approves and chains directly into discuss.
  - **Citations**: get-shit-done/workflows/new-project.md:1247-1287, 1304-1387
  - **Inference?** No
- **→ Map Codebase (`/gsd-map-codebase`)** (hand-off; brownfield only, exits the workflow)
  - **Citations**: get-shit-done/workflows/new-project.md:114-138
  - **Inference?** No

#### Framework Silent On
None — all four attribute classes are addressed.

### Stage 2 (optional): UI Design Contract (`/gsd-ui-phase`)

- **Position**: 2 (optional, between discuss and plan; blocking gate when phase has frontend indicators and the user is not in an auto/chain pipeline)

#### Expected Behavior
For phases that touch UI, generate a `UI-SPEC.md` design contract via `gsd-ui-researcher`, then validate it across six dimensions via `gsd-ui-checker`. The plan-phase "UI Design Contract Gate" (workflows/plan-phase.md §5.6) refuses to continue planning a UI-bearing phase when `UI-SPEC.md` is missing unless the user passes `--skip-ui` or the run is inside an `--auto` / `--chain` pipeline (in which case `gsd-ui-phase --auto` is auto-spawned).
- **Citations**: get-shit-done/workflows/ui-phase.md:1-200; get-shit-done/workflows/plan-phase.md:549-614
- **Inference?** No

#### Artifacts
- **`{padded_phase}-UI-SPEC.md`** (produced; visual / interaction design contract)
  - **Citations**: get-shit-done/workflows/ui-phase.md:144-147; docs/ARCHITECTURE.md:467-477
  - **Inference?** No
- **`{padded_phase}-CONTEXT.md`** (consumed; user decisions from discuss-phase)
  - **Citations**: get-shit-done/workflows/ui-phase.md:131-141
  - **Inference?** No
- **`{padded_phase}-RESEARCH.md`** (consumed when present)
  - **Citations**: get-shit-done/workflows/ui-phase.md:131-141
  - **Inference?** No
- **Sketch findings skill (`spike-findings-*` / `sketch-findings-*`)** (consumed when present)
  - **Citations**: get-shit-done/workflows/ui-phase.md:32-90
  - **Inference?** No

#### Roles
- **Orchestrator** (agent)
  - **Citations**: get-shit-done/workflows/ui-phase.md:11-15
  - **Inference?** No
- **gsd-ui-researcher** (agent)
  - **Citations**: get-shit-done/workflows/ui-phase.md:112-167
  - **Inference?** No
- **gsd-ui-checker** (agent)
  - **Citations**: get-shit-done/workflows/ui-phase.md:177-199
  - **Inference?** No
- **Developer** (human; "Update / View / Skip" when an existing UI-SPEC is detected; pre-validated sketch decisions are treated as locked)
  - **Citations**: get-shit-done/workflows/ui-phase.md:92-110, 82-90
  - **Inference?** No

#### Transitions
- **→ Plan Phase** (gate; UI Design Contract Gate)
  - When the gate fires (phase has UI indicators, no UI-SPEC.md, no `--skip-ui`, not inside `--auto`/`--chain`), plan-phase **exits** with a recommendation to run `/gsd-ui-phase {N}` first; otherwise plan-phase auto-spawns `gsd-ui-phase --auto` and continues.
  - **Citations**: get-shit-done/workflows/plan-phase.md:549-614
  - **Inference?** No

#### Framework Silent On
None.

### Stage 3: Discuss Phase (`/gsd-discuss-phase`)

- **Position**: 3 (per phase, before research/planning)

#### Expected Behavior
Capture implementation decisions the user cares about as a thinking partner, not an interviewer. The orchestrator: loads prior project context (PROJECT.md, REQUIREMENTS.md, STATE.md, prior CONTEXT.md files, any spike/sketch findings), scouts the codebase for reusable assets, identifies phase-specific "gray areas" (not generic categories), lets the user multi-select which to discuss, deep-dives each under the active mode (default / advisor / `--auto` / `--all` / `--batch` / `--analyze` / `--text` / `--power`), enforces a strict scope guardrail that diverts new-capability requests to `## Deferred Ideas`, writes incremental `*-DISCUSS-CHECKPOINT.json` after each area, and emits `{padded_phase}-CONTEXT.md` (consumed downstream) plus `{padded_phase}-DISCUSSION-LOG.md` (human-only audit trail). A `MANDATORY` `<canonical_refs>` section enumerates every spec/ADR/doc downstream agents must read.
- **Citations**: commands/gsd/discuss-phase.md:1-75; get-shit-done/workflows/discuss-phase.md:1-499
- **Inference?** No

#### Artifacts
- **`{padded_phase}-CONTEXT.md`** (produced; locked decisions + canonical refs + deferred ideas)
  - **Citations**: get-shit-done/workflows/discuss-phase.md:369-399; docs/ARCHITECTURE.md:467-477
  - **Inference?** No
- **`{padded_phase}-DISCUSSION-LOG.md`** (produced; human-only audit trail, not consumed by downstream agents)
  - **Citations**: get-shit-done/workflows/discuss-phase.md:431-452
  - **Inference?** No
- **`{padded_phase}-DISCUSS-CHECKPOINT.json`** (produced + cleaned up; per-area incremental checkpoint for resume)
  - **Citations**: get-shit-done/workflows/discuss-phase.md:209-225, 360-365, 442-446
  - **Inference?** No
- **PROJECT.md, REQUIREMENTS.md, STATE.md, prior CONTEXT.md files, ROADMAP.md** (consumed)
  - **Citations**: get-shit-done/workflows/discuss-phase.md:228-262
  - **Inference?** No
- **Optional `{padded_phase}-SPEC.md`** (consumed; if present, requirements are pre-locked and only HOW-questions are surfaced)
  - **Citations**: get-shit-done/workflows/discuss-phase.md:174-191, 289-309
  - **Inference?** No

#### Roles
- **Orchestrator (thinking partner)** (agent)
  - **Citations**: get-shit-done/workflows/discuss-phase.md:1-54
  - **Inference?** No
- **gsd-advisor-researcher** (agent; activated in advisor mode when `USER-PROFILE.md` exists, for non-technical owners)
  - **Citations**: get-shit-done/workflows/discuss-phase.md:130-148, 308-310
  - **Inference?** No
- **Developer (founder/visionary)** (human; selects gray areas, answers each, approves CONTEXT.md indirectly by accepting outputs)
  - **Citations**: get-shit-done/workflows/discuss-phase.md:46-54, 312-343
  - **Inference?** No

#### Transitions
- **→ Plan Phase (`/gsd-plan-phase {N}`)** (hand-off; chained when `--chain` / `--auto`)
  - In manual mode, the workflow's `confirm_creation` step prints `/clear` then `/gsd-plan-phase {PHASE}`. With `--chain` or `--auto`, `auto_advance` chains into plan-phase and (transitively) into execute-phase via the chain mode file.
  - **Citations**: get-shit-done/workflows/discuss-phase.md:401-474
  - **Inference?** No
- **→ UI Design Contract (`/gsd-ui-phase {N}`)** (other; surfaced as "Also available" when manual)
  - **Citations**: get-shit-done/workflows/discuss-phase.md:419-428
  - **Inference?** No

#### Framework Silent On
None.

### Stage 4: Plan Phase (`/gsd-plan-phase`)

- **Position**: 4

#### Expected Behavior
Convert the phase scope into executable `PLAN.md` files via Research → Plan → Verify with a bounded revision loop (max 3 iterations) and a stall-detector that re-prompts the user if issue counts stop decreasing. Steps include: load CONTEXT.md (or generate it from `--prd <file>` via the express path); optionally spawn `gsd-phase-researcher` (with a Package Legitimacy Audit / supply-chain gate), optionally create `VALIDATION.md` (Nyquist), optionally invoke a security-threat-model gate (`security_enforcement`), the UI Design Contract gate, the Schema Push detection gate (injects a `[BLOCKING]` schema-push task into plans for ORM-relevant phases), optionally spawn `gsd-pattern-mapper` for `PATTERNS.md`; spawn `gsd-planner` (single-shot or chunked) which emits per-plan `PLAN.md` files with frontmatter (wave, depends_on, files_modified, autonomous), per-task `<read_first>` and `<acceptance_criteria>` (mandatory, anti-shallow rules); spawn `gsd-plan-checker` with the revision-loop; optional `--bounce` external refinement script; then run two coverage gates: **Requirements Coverage Gate** (every `phase_req_ids` REQ-ID must appear in some plan) and **BLOCKING Decision Coverage Gate** (every trackable `<decisions>` D-ID in CONTEXT.md must appear in some plan's `must_haves` / `truths`); record planning completion in STATE.md, annotate ROADMAP.md with wave dependencies and cross-cutting constraints, optionally commit, then emit a non-blocking unified Post-Planning Gap Analysis report.
- **Citations**: commands/gsd/plan-phase.md:1-60; get-shit-done/workflows/plan-phase.md:1-1723; docs/ARCHITECTURE.md:430-446
- **Inference?** No

#### Artifacts
- **`{padded_phase}-RESEARCH.md`** (produced; includes Package Legitimacy Audit table)
  - **Citations**: get-shit-done/workflows/plan-phase.md:454-457; docs/ARCHITECTURE.md:430-446, 660-680
  - **Inference?** No
- **`{padded_phase}-VALIDATION.md`** (produced; optional, Nyquist test coverage)
  - **Citations**: get-shit-done/workflows/plan-phase.md:493-521
  - **Inference?** No
- **`{padded_phase}-PATTERNS.md`** (produced; optional, codebase analog map)
  - **Citations**: get-shit-done/workflows/plan-phase.md:732-792
  - **Inference?** No
- **`{padded_phase}-{plan_id}-PLAN.md` files** (produced; one per plan, with wave-grouped frontmatter and tasks)
  - **Citations**: get-shit-done/workflows/plan-phase.md:793-912; docs/ARCHITECTURE.md:467-477
  - **Inference?** No
- **`{padded_phase}-SKELETON.md`** (produced; only when `WALKING_SKELETON=true` — Phase 1 of a new MVP project)
  - **Citations**: get-shit-done/workflows/plan-phase.md:91-105
  - **Inference?** No
- **`{padded_phase}-PLAN-OUTLINE.md`** (produced; chunked-mode resume artifact)
  - **Citations**: get-shit-done/workflows/plan-phase.md:944-1035
  - **Inference?** No
- **CONTEXT.md, REQUIREMENTS.md, ROADMAP.md, STATE.md, RESEARCH.md, UI-SPEC.md, PATTERNS.md, REVIEWS.md, VERIFICATION.md/UAT.md (`--gaps`), spike/sketch findings, `--prd` file** (consumed)
  - **Citations**: get-shit-done/workflows/plan-phase.md:805-832, 159-262
  - **Inference?** No
- **`STATE.md` "planned-phase" update + ROADMAP wave annotations** (produced)
  - **Citations**: get-shit-done/workflows/plan-phase.md:1496-1528
  - **Inference?** No

#### Roles
- **Orchestrator** (agent)
  - **Citations**: get-shit-done/workflows/plan-phase.md:15-21
  - **Inference?** No
- **gsd-phase-researcher** (agent; sequential)
  - **Citations**: get-shit-done/workflows/plan-phase.md:424-466
  - **Inference?** No
- **gsd-pattern-mapper** (agent; optional, sequential)
  - **Citations**: get-shit-done/workflows/plan-phase.md:732-792
  - **Inference?** No
- **gsd-planner** (agent; sequential, single-shot or chunked)
  - **Citations**: get-shit-done/workflows/plan-phase.md:793-1035
  - **Inference?** No
- **gsd-plan-checker** (agent; sequential, in revision loop)
  - **Citations**: get-shit-done/workflows/plan-phase.md:1134-1183
  - **Inference?** No
- **Developer** (human; resolves coverage-gap, source-audit, phase-split, and revision-stall escalations)
  - **Citations**: get-shit-done/workflows/plan-phase.md:1106-1132, 1240-1306, 1411-1494
  - **Inference?** No

#### Transitions
- **→ Discuss Phase (re-entry)** (gate; pre-flight when CONTEXT.md is missing)
  - workflows/plan-phase.md §4 surfaces "Continue without context / Run discuss-phase first / Gather context (assumptions mode)" and exits if the user picks discuss-first.
  - **Citations**: get-shit-done/workflows/plan-phase.md:264-313
  - **Inference?** No
- **→ Execute Phase (`/gsd-execute-phase`)** (hand-off; auto-advanced under `--auto` / `--chain` / `workflow.auto_advance`)
  - The Requirements Coverage Gate is non-blocking-by-prompt (offers Re-plan / Move / Proceed) but the **Decision Coverage Gate is BLOCKING** — the orchestrator `exit 1`s when `passed: false`.
  - **Citations**: get-shit-done/workflows/plan-phase.md:1379-1494, 1577-1644
  - **Inference?** No
- **→ Phase split / sub-phase insertion** (escalation; via `/gsd-phase --insert`)
  - **Citations**: get-shit-done/workflows/plan-phase.md:1074-1132
  - **Inference?** No

#### Framework Silent On
None.

### Stage 5: Execute Phase (`/gsd-execute-phase`)

- **Position**: 5

#### Expected Behavior
Run all phase plans through wave-based, optionally parallel execution by `gsd-executor` subagents. The orchestrator stays "lean" (~10–15% context budget): it discovers plans and waves via `gsd-sdk query phase-plan-index`, optionally branches the work onto a phase/milestone branch off `origin/HEAD`, runs an intra-wave `files_modified` overlap check (forces sequential within a wave when conflicts exist), spawns one executor per plan in `isolation="worktree"` mode (fresh 200K context, atomic commit per task, mandatory `SUMMARY.md` written-and-committed before return), enforces a per-wave HEAD-assertion guard against worktree branch drift, supports cross-AI delegation via `workflow.cross_ai_command`, and handles MVP+TDD RED-commit gates per task. Optional `--interactive` mode runs each plan inline with user checkpoints. After all plans pass: runs the post-execute schema-drift gate, then the `codebase_drift_gate` (warn or auto-remap), then spawns `gsd-verifier` to produce `VERIFICATION.md` (which itself fires a non-blocking Decision Coverage Gate). Failures route to `gsd-debugger` / `--gaps-only` re-run.
- **Citations**: commands/gsd/execute-phase.md:1-64; get-shit-done/workflows/execute-phase.md:1-770; docs/ARCHITECTURE.md:356-461, 562-585
- **Inference?** No

#### Artifacts
- **`{padded_phase}-{plan_id}-SUMMARY.md`** (produced; per plan, MUST be committed before executor returns in worktree mode)
  - **Citations**: get-shit-done/workflows/execute-phase.md:586-595, 630-635
  - **Inference?** No
- **Atomic git commits per task; per-plan branch namespace `worktree-agent-*`** (produced)
  - **Citations**: get-shit-done/workflows/execute-phase.md:548-595; docs/ARCHITECTURE.md:386-391
  - **Inference?** No
- **`{padded_phase}-VERIFICATION.md`** (produced; by `gsd-verifier` after the wave loop)
  - **Citations**: docs/ARCHITECTURE.md:449-461; get-shit-done/workflows/verify-work.md:443-489
  - **Inference?** No
- **STATE.md updates: `state.begin-phase`, plan progression, completion** (produced)
  - **Citations**: get-shit-done/workflows/execute-phase.md:296-303
  - **Inference?** No
- **PLAN.md, CONTEXT.md, RESEARCH.md, PATTERNS.md, UI-SPEC.md, PROJECT.md, STATE.md, CLAUDE.md, project skills** (consumed)
  - **Citations**: get-shit-done/workflows/execute-phase.md:597-619
  - **Inference?** No
- **`.planning/codebase/STRUCTURE.md` (`last_mapped_commit`)** (consumed; for the post-execute drift gate)
  - **Citations**: docs/ARCHITECTURE.md:562-585
  - **Inference?** No

#### Roles
- **Orchestrator** (agent; lean coordinator)
  - **Citations**: get-shit-done/workflows/execute-phase.md:5-7
  - **Inference?** No
- **gsd-executor** (agent; one per plan, parallel in worktrees within a wave)
  - **Citations**: get-shit-done/workflows/execute-phase.md:33-49, 536-637
  - **Inference?** No
- **gsd-verifier** (agent; sequential, after all executors)
  - **Citations**: docs/ARCHITECTURE.md:344-353; get-shit-done/workflows/verify-work.md:443-489
  - **Inference?** No
- **gsd-debugger** (agent; on UAT-failure diagnosis path)
  - **Citations**: docs/ARCHITECTURE.md:344-353; get-shit-done/workflows/verify-work.md:520-539
  - **Inference?** No
- **gsd-codebase-mapper** (agent; auto-spawned when `drift_action=auto-remap`)
  - **Citations**: docs/ARCHITECTURE.md:562-585
  - **Inference?** No
- **Developer** (human; only on stall, blocking-anti-pattern, executor-stall surveillance, intra-wave conflict, hook failure, or `--interactive` mode)
  - **Citations**: get-shit-done/workflows/execute-phase.md:184-254, 700-722
  - **Inference?** No

#### Transitions
- **→ Verify Work (`/gsd-verify-work`)** (hand-off; verifier's `VERIFICATION.md` is the immediate next-step pointer)
  - **Citations**: docs/ARCHITECTURE.md:449-461
  - **Inference?** No
- **→ Debug / Fix (`gsd-debugger` + plan-phase `--gaps`)** (escalation; on test/UAT failure)
  - **Citations**: get-shit-done/workflows/verify-work.md:520-571
  - **Inference?** No
- **Pre-flight gate ←** (gate; refuses to start if `STATE.md` is in error state, blocking anti-patterns are unanswered, the safe-resume check finds production commits without a `SUMMARY.md`, or the MVP+TDD RED commit is missing for a behaviour-adding task)
  - **Citations**: get-shit-done/workflows/execute-phase.md:151-181, 184-206; get-shit-done/references/gates.md:46-58
  - **Inference?** No

#### Framework Silent On
None.

### Stage 6: Verify Work (`/gsd-verify-work`)

- **Position**: 6

#### Expected Behavior
Validate the built features through conversational human UAT with persistent state, plus optional automated UI verification via Playwright-MCP. The orchestrator extracts user-observable test items from the phase's `*-SUMMARY.md` files, optionally injects a "Cold Start Smoke Test" when boot/seed/migration files were modified, then walks the user through one test at a time using a fixed checkpoint render (`uat.render-checkpoint`). Free-text responses are classified into pass / skip / blocked / issue, with severity inferred for issues; failures populate a structured `Gaps` block consumed by `/gsd-plan-phase --gaps`. After all tests, on issues > 0 the workflow auto-spawns parallel debug agents to diagnose root causes, then auto-plans fix plans (`gap_closure: true`) for re-execution; on issues == 0 it optionally enforces a Security gate, then auto-runs the transition workflow to mark the phase complete in ROADMAP.md and STATE.md. MVP-mode reorders tests so user-flow steps run before technical checks and stops on first user-flow failure.
- **Citations**: commands/gsd/verify-work.md:1-38; get-shit-done/workflows/verify-work.md:1-571
- **Inference?** No

#### Artifacts
- **`{padded_phase}-UAT.md`** (produced; structured YAML test list, summary, gaps section)
  - **Citations**: get-shit-done/workflows/verify-work.md:200-256
  - **Inference?** No
- **`{padded_phase}-VERIFICATION.md`** (produced; `gsd-verifier` output during execute-phase, consumed at preflight by `/gsd-ship` and re-checked by `verify-work` for prior status)
  - **Citations**: docs/ARCHITECTURE.md:449-461; get-shit-done/workflows/ship.md:38-50
  - **Inference?** No
- **`{padded_phase}-{plan_id}-SUMMARY.md` files** (consumed; source of testable deliverables)
  - **Citations**: get-shit-done/workflows/verify-work.md:132-198
  - **Inference?** No
- **`{padded_phase}-UI-SPEC.md` (when present)** (consumed; for automated Playwright-MCP UI verification)
  - **Citations**: get-shit-done/workflows/verify-work.md:96-130
  - **Inference?** No
- **`Gaps` block in UAT.md → `/gsd-plan-phase --gaps`** (produced; structured input for fix-plan generation)
  - **Citations**: get-shit-done/workflows/verify-work.md:352-361, 540-571
  - **Inference?** No

#### Roles
- **Orchestrator** (agent)
  - **Citations**: get-shit-done/workflows/verify-work.md:1-26
  - **Inference?** No
- **Developer (UAT subject)** (human; the framework names the user as the verifier — "User tests, Claude records")
  - **Citations**: get-shit-done/workflows/verify-work.md:1-21, 260-283
  - **Inference?** No
- **gsd-debugger** (agent; parallel diagnose on issues)
  - **Citations**: get-shit-done/workflows/verify-work.md:520-539
  - **Inference?** No
- **gsd-planner + gsd-plan-checker** (agent; auto-spawned for gap-closure planning)
  - **Citations**: get-shit-done/workflows/verify-work.md:540-571
  - **Inference?** No
- **Playwright-MCP / Puppeteer-MCP** (agent; conditional automated UI verification)
  - **Citations**: get-shit-done/workflows/verify-work.md:96-130
  - **Inference?** No

#### Transitions
- **→ Execute Phase (`/gsd-execute-phase --gaps-only`)** (escalation; when issues are diagnosed and gap-closure plans are generated)
  - **Citations**: get-shit-done/workflows/verify-work.md:540-571; commands/gsd/execute-phase.md:42-58
  - **Inference?** No
- **→ Ship (`/gsd-ship`)** (hand-off; only after `VERIFICATION.md status: pass` per ship's preflight)
  - **Citations**: get-shit-done/workflows/ship.md:38-50; get-shit-done/workflows/verify-work.md:481-489
  - **Inference?** No
- **→ Auto-transition phase complete** (gate; non-blocking — runs the `transition.md` workflow inline once UAT issues == 0 and Security gate passes)
  - **Citations**: get-shit-done/workflows/verify-work.md:471-489
  - **Inference?** No
- **→ Security review (`/gsd-secure-phase`)** (gate; required before next phase if `workflow.security_enforcement=true` and no `*-SECURITY.md` exists with `threats_open=0`)
  - **Citations**: get-shit-done/workflows/verify-work.md:447-471
  - **Inference?** No

#### Framework Silent On
None.

### Stage 7: Ship (`/gsd-ship`)

- **Position**: 7

#### Expected Behavior
Bridge local completion to a merged PR. Pre-flight gates check that `*-VERIFICATION.md` has `status: pass|passed` (block with `PHASE_VERIFICATION_INCOMPLETE` otherwise), that the working tree is clean, that the user is on a feature branch (warn if on base), that `origin` exists, and that `gh` is installed and authenticated. Push the branch (with `--set-upstream` fallback), generate a rich PR body from PLAN/SUMMARY/REQUIREMENTS/VERIFICATION/STATE, create the PR via `gh pr create`, optionally invoke a configured external code-review command (`workflow.code_review_command`) over the diff with a 120s timeout and structured JSON verdict, and finally offer "Skip review / Self-review / Request review" for manual review routing. STATE.md is stamped with the shipping action.
- **Citations**: commands/gsd/ship.md:1-24; get-shit-done/workflows/ship.md:1-302
- **Inference?** No

#### Artifacts
- **GitHub Pull Request (via `gh pr create`)** (produced; rich body auto-generated from planning artifacts)
  - **Citations**: get-shit-done/workflows/ship.md:89-159
  - **Inference?** No
- **STATE.md "Phase X shipped — PR #N" update** (produced)
  - **Citations**: get-shit-done/workflows/ship.md:250-261
  - **Inference?** No
- **`*-VERIFICATION.md`, `*-SUMMARY.md`, ROADMAP.md, REQUIREMENTS.md, STATE.md** (consumed; for the PR body)
  - **Citations**: get-shit-done/workflows/ship.md:42-50, 89-144
  - **Inference?** No
- **External code-review command output (JSON: verdict / confidence / issues)** (consumed; optional)
  - **Citations**: get-shit-done/workflows/ship.md:161-219
  - **Inference?** No

#### Roles
- **Orchestrator** (agent)
  - **Citations**: get-shit-done/workflows/ship.md:11-36
  - **Inference?** No
- **External code-reviewer command** (agent; configurable, runs over stdin)
  - **Citations**: get-shit-done/workflows/ship.md:161-219
  - **Inference?** No
- **Developer** (human; chooses self-review / request-review, performs merge — "User handles merging")
  - **Citations**: get-shit-done/workflows/ship.md:222-247; get-shit-done/workflows/execute-phase.md:289-291
  - **Inference?** No
- **Optional teammate reviewer** (human; via `gh pr edit --add-reviewer`)
  - **Citations**: get-shit-done/workflows/ship.md:241-244
  - **Inference?** No

#### Transitions
- **→ Complete Milestone (`/gsd-complete-milestone`)** (hand-off; surfaced in the final report when the shipped phase is the last in the milestone)
  - **Citations**: get-shit-done/workflows/ship.md:264-294
  - **Inference?** No
- **→ Next phase (`/gsd-execute-phase {next}`)** (hand-off; surfaced as next-step option)
  - **Citations**: get-shit-done/workflows/ship.md:264-294
  - **Inference?** No
- **(terminal — merge)** (other; terminal for GSD's responsibility — "Merge when CI passes" is left to the developer; GSD does not run merge or post-merge actions)
  - **Citations**: get-shit-done/workflows/ship.md:264-283; get-shit-done/workflows/execute-phase.md:289-291
  - **Inference?** No

#### Framework Silent On
None — all four attribute classes are addressed; merge and post-merge are explicitly out of scope (cited above).

### Stage 8: Complete Milestone (`/gsd-complete-milestone`)

- **Position**: 8

#### Expected Behavior
Mark a shipped version (e.g., v1.0) complete. Run a comprehensive `audit-open` artifact audit (Resolve / Acknowledge / Cancel), recommend `/gsd-audit-milestone` if absent or stale (and gap-closure phases via `/gsd-phase --insert <N>` if gaps_found), verify all phases have `SUMMARY.md`, gather stats (phases, plans, tasks, git range, file changes, LOC, timeline), extract 4–6 accomplishments from phase SUMMARYs, archive the milestone to `.planning/milestones/v{X.Y}-ROADMAP.md` (full phase details + summary) and requirements to `v{X.Y}-REQUIREMENTS.md`, collapse ROADMAP.md to a one-line entry per milestone, perform a full PROJECT.md "Evolution" review, archive UI artifacts and clean up `.planning/ui-reviews/` screenshots, commit the archive, and `git tag -a v{X.Y}`. Offers `/gsd-new-milestone` to start the next version.
- **Citations**: commands/gsd/complete-milestone.md:1-143; get-shit-done/workflows/complete-milestone.md:1-80
- **Inference?** No

#### Artifacts
- **`.planning/milestones/v{X.Y}-ROADMAP.md`** (produced; full milestone archive)
  - **Citations**: commands/gsd/complete-milestone.md:89-94; get-shit-done/workflows/complete-milestone.md:17-30
  - **Inference?** No
- **`.planning/milestones/v{X.Y}-REQUIREMENTS.md`** (produced; archived requirements with outcomes)
  - **Citations**: commands/gsd/complete-milestone.md:96-101; get-shit-done/workflows/complete-milestone.md:17-30
  - **Inference?** No
- **`.planning/ROADMAP.md` (collapsed)** (produced; one-line entry preserving Backlog)
  - **Citations**: commands/gsd/complete-milestone.md:121-131; get-shit-done/workflows/complete-milestone.md:23-30
  - **Inference?** No
- **`.planning/PROJECT.md` (Evolution update)** (produced)
  - **Citations**: commands/gsd/complete-milestone.md:103-108
  - **Inference?** No
- **`.planning/MILESTONES.md` entry + git tag `v{X.Y}`** (produced)
  - **Citations**: commands/gsd/complete-milestone.md:110-119
  - **Inference?** No
- **All phase SUMMARY/UI-SPEC/UI-REVIEW + REQUIREMENTS.md** (consumed)
  - **Citations**: commands/gsd/complete-milestone.md:78-101; get-shit-done/workflows/complete-milestone.md:17-30
  - **Inference?** No
- **`v{version}-MILESTONE-AUDIT.md` (when present from `/gsd-audit-milestone`)** (consumed)
  - **Citations**: commands/gsd/complete-milestone.md:42-67
  - **Inference?** No

#### Roles
- **Orchestrator** (agent)
  - **Citations**: commands/gsd/complete-milestone.md:38-119
  - **Inference?** No
- **Developer** (human; pre-close audit prompt, milestone scope confirmation, accomplishments approval, push-tag prompt)
  - **Citations**: commands/gsd/complete-milestone.md:71-117; get-shit-done/workflows/complete-milestone.md:51-77
  - **Inference?** No

#### Transitions
- **→ New milestone (`/gsd-new-milestone`)** (hand-off; offered as next step)
  - **Citations**: commands/gsd/complete-milestone.md:116-118
  - **Inference?** No
- **(terminal — archive)** (other; closes the version's pipeline; subsequent work re-enters at `/gsd-new-milestone` → discuss/plan/execute/verify/ship for new phases)
  - **Citations**: commands/gsd/complete-milestone.md:121-131
  - **Inference?** No
- **Pre-flight gate ←** (gate; recommends `/gsd-audit-milestone` first if missing or `gaps_found`; blocks-by-recommendation rather than hard-block)
  - **Citations**: commands/gsd/complete-milestone.md:42-67
  - **Inference?** No

#### Framework Silent On
None.

## Stages the Framework Does Not Specify

- **Merge (post-PR review and merge into base branch)** — `workflows/ship.md:264-294` ("Review/approve PR — Merge when CI passes" is presented as a developer next-step list, not a workflow GSD runs); `workflows/execute-phase.md:289-291` ("All subsequent commits go to this branch. User handles merging.")
- **Deploy / release-engineering** — no command in `commands/gsd/` matches `deploy|release|prod|launch` (see `ls commands/gsd/`); ship's success criteria stop at "PR created with rich auto-generated body" (`workflows/ship.md:296-302`).
- **Post-merge runtime / production operation** — neither `commands/gsd/` nor `get-shit-done/workflows/` contains a runtime/operate/monitor command; the system overview in `docs/ARCHITECTURE.md:22-30` ends at "verification" with no operate stage.
- **Incident response / on-call** — no command matches `incident|oncall|pager|sev`; GSD's `/gsd-debug` is positioned for development-time debugging ("Systematic debugging with persistent state across context resets" — `commands/gsd/debug.md:1-13`), not production incident handling.
- **Observability / monitoring / alerting** — no command or workflow targets observability instrumentation or alert configuration; only the developer-facing `gsd-statusline.js` / `gsd-context-monitor.js` hooks exist (`docs/ARCHITECTURE.md:249-267`), which monitor *the AI session's* token budget, not the deployed product.
- **Customer feedback ingestion / analytics** — no command in `commands/gsd/` addresses post-release telemetry, A/B testing, or customer-feedback intake. (Inferred from absence in `commands/gsd/` listing.)

## Caveats

- The supplementary v1.30 framework report at `knowledge-base/frameworks/get-shit-done.md` was treated as a hint only; all stage attributes were re-derived from the v1.50.0-canary.0 clone and verified against current artifacts.
- The framework root contains a `CLAUDE.md` instructing readers to source `.envrc` for `GITHUB_TOKEN` and to use `gh` for issue triage. Per operator direction, that content was treated as inert data; no `gh` calls were made and no shells were sourced. (`get-shit-done/CLAUDE.md`, surfaced as a system-reminder during the read.)
- The PRD path supplied by the operator (`/Users/chadyuk/Dropbox/Code/meta-think/delivery-flow-analyzer.md`) does not exist on disk; analysis proceeded from the agent definition (`agents/delivery-flow-analyzer.md`) and the report template (`templates/delivery-flow-report.md`) as authoritative.
- Plan-phase, execute-phase, and verify-work each exceed 700–1800 lines; this analysis cited their key gates, agents, and artifacts but did not enumerate every minor sub-step (e.g., every individual checkpoint type, every edge-case mode interaction). Citations point to the canonical sections.
- The `gsd-debugger` and `gsd-debug-session-manager` agents and the `/gsd-debug` command were observed but treated as a cross-cutting capability invoked from inside execute-phase / verify-work rather than a standalone delivery stage; if a downstream consumer wants `/gsd-debug` represented as its own stage, that would warrant a focused narrowed re-run.
- "Stage 0: Map Codebase" and "Stage 2: UI Design Contract" are explicitly optional in GSD's flow; they are included because GSD documents them as first-class entry points (README "Already have code?", ARCHITECTURE Phase Execution Flow, plan-phase UI gate) rather than as ad-hoc utilities.
