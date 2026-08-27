# Delivery Flow Report: Spec Kit

## Metadata
- **Name**: Spec Kit (CLI package: `specify-cli`)
- **Version**: 0.8.8.dev0
- **Source**: /Users/chadyuk/Dropbox/Code/meta-think/spec-kit
- **Date Analyzed**: 2026-05-10
- **Analyzer Skill**: analyzing-delivery-flow
- **Analyzer Agent**: delivery-flow-analyzer
- **Mode**: full
- **Narrowed To**: n/a
- **Consents Granted**:
  - none — run completed from local sources

## Delivery-Orientation Assessment

- **Grade**: 3 — **delivery-oriented**

### Rationale (per dimension)
- **Intent clarity**: README and `spec-driven.md` declare an explicit Spec-Driven Development (SDD) methodology with a named pipeline (constitution → specify → [clarify] → plan → tasks → [analyze] → implement) and an explicit "power inversion" thesis that specifications generate code rather than guide it.
- **Stage coverage**: Covers principle-setting, requirement specification, ambiguity resolution, technical planning, task decomposition, cross-artifact analysis, checklist gating, optional issue export, and execution — but stops at "implementation complete," with no opinionated stage for review/merge, deploy, or operate.
- **Stance strength**: Mixed: prescriptive on artifact structure, the "constitution is non-negotiable", "STRICTLY READ-ONLY" analyze, the implement-time checklist halt, the `[NEEDS CLARIFICATION]` discipline, and the script-driven prerequisite gates; advisory on TDD ("Tests are OPTIONAL"), on running `/speckit.clarify` ("recommended" but skippable on user assertion), and on `/speckit.checklist` (user-initiated theme).
- **Transition specificity**: Stage-to-stage hand-offs are concrete: YAML `handoffs` in command frontmatter (constitution → specify, specify → plan/clarify, plan → tasks/checklist, tasks → analyze/implement), shell `scripts:` invoked at command entry that fail closed if prerequisites are missing, the plan-template "Constitution Check" gate that ERRORs on unjustified violations, the `/speckit.analyze` precondition "MUST run only after `/speckit.tasks`", and the `/speckit.implement` checklist-incomplete halt.

### Citations
- README.md:127-167 — README "Get Started" pipeline names the six-step workflow (`/speckit.constitution` → `/speckit.specify` → `/speckit.plan` → `/speckit.tasks` → `/speckit.implement`)
- README.md:319-345 — Available Slash Commands table separates "Core" pipeline commands from "Optional" `/speckit.clarify`, `/speckit.analyze`, `/speckit.checklist`
- spec-driven.md:1-15 — "Spec-Driven Development inverts this power structure" intent statement
- spec-driven.md:73-104 — `/speckit.specify` → `/speckit.plan` → `/speckit.tasks` workflow with auto-feature-numbering, branch creation, template generation
- templates/commands/constitution.md:1-7 — `handoffs` frontmatter to `speckit.specify`
- templates/commands/specify.md:1-11 — `handoffs` frontmatter to `speckit.plan` and `speckit.clarify`
- templates/commands/plan.md:1-14 — `handoffs` to `speckit.tasks` and `speckit.checklist` plus `scripts: setup-plan.sh --json`
- templates/commands/tasks.md:1-15 — `handoffs` to `speckit.analyze` and `speckit.implement`
- templates/commands/analyze.md:50-58 — "MUST run only after `__SPECKIT_COMMAND_TASKS__`" + "STRICTLY READ-ONLY" + "Constitution Authority … non-negotiable"
- templates/commands/implement.md:54-83 — Checklist gate halt before execution
- templates/plan-template.md:30-35 — "Constitution Check … *GATE: Must pass before Phase 0 research. Re-check after Phase 1 design.*"
- templates/commands/plan.md:60-73 — "Evaluate gates (ERROR if violations unjustified)"
- templates/tasks-template.md:144-158 — "Tests are OPTIONAL - only include them if explicitly requested"
- templates/commands/clarify.md:54-58 — Clarify is "expected to run … BEFORE invoking `__SPECKIT_COMMAND_PLAN__`" but user may explicitly skip

## Framework Intent

- **Targets**: Greenfield ("0-to-1") feature development; secondary support for parallel/creative exploration and brownfield iterative enhancement; agent- and tech-stack-agnostic.

### Summary
Spec Kit is GitHub's CLI-bootstrapped toolkit for **Spec-Driven Development (SDD)** — a methodology that elevates specifications to "primary artifact" status from which implementation is generated. It targets feature-level software delivery (with a named "0-to-1" / greenfield phase, plus brownfield and creative-exploration modes), is delivered as a per-feature pipeline of slash commands installed into 30+ AI coding agents, and is deliberately tech-stack-agnostic.

### How Intent Shapes the Flow
Because the intent is to invert the code→spec relationship, the encoded flow opens upstream of any code with a `/speckit.constitution` stage (project-level governing principles) and a `/speckit.specify` stage that explicitly forbids tech-stack discussion ("Focus on WHAT users need and WHY. Avoid HOW to implement"); only after specification — and an optional `/speckit.clarify` ambiguity-reduction stage — does technical content enter via `/speckit.plan`. The SDD intent also shapes the artifacts: every feature lives in `specs/<NNN>-<short-name>/` with a fixed set of files (`spec.md`, `plan.md`, `tasks.md`, plus optional `research.md`, `data-model.md`, `contracts/`, `quickstart.md`, `checklists/`); the constitution at `.specify/memory/constitution.md` outranks all three artifacts during `/speckit.analyze`. The "specifications generate code" framing also explains why the framework terminates inside the working tree at end-of-implementation — there is no opinionated stage for deploy or operate, because SDD's loop is to regenerate code from the (now-mutated) spec on the next iteration.

### Citations
- README.md:43-46 — "Spec-Driven Development flips the script … specifications become executable, directly generating working implementations"
- README.md:418-425 — "Development Phases" table: 0-to-1 Greenfield, Creative Exploration, Iterative Enhancement (Brownfield)
- README.md:430-433 — "Technology independence … not tied to specific technologies, programming languages, or frameworks"
- spec-driven.md:1-17 — Power-inversion thesis; "intent-driven development"; lingua franca = specification
- spec-driven.md:48-60 — Core Principles (specifications-as-lingua-franca, executable specifications, continuous refinement, research-driven context, bidirectional feedback, branching for exploration)
- spec-driven.md:274-407 — Constitutional Foundation; constitution authority over all generated artifacts
- templates/commands/specify.md:268-273 — "Focus on WHAT users need and WHY. Avoid HOW to implement (no tech stack, APIs, code structure)"
- templates/commands/plan.md:60-73 — Plan command consumes spec + constitution and produces research/data-model/contracts/quickstart
- AGENTS.md:1-31 — Toolkit framing; integration architecture supporting many agents
- pyproject.toml:1-20 — `specify-cli` package metadata; `specify init` bootstraps projects

## Encoded Delivery Flow

### Stage 1: /speckit.constitution

- **Position**: 1

#### Expected Behavior
Create or update the project constitution at `.specify/memory/constitution.md` from interactive or provided principle inputs. The agent loads the existing constitution (or initializes from `.specify/templates/constitution-template.md`), collects/derives concrete values for every `[ALL_CAPS_IDENTIFIER]` placeholder, semantically versions the change (MAJOR/MINOR/PATCH), drafts the updated content (each principle as a declarative, testable rule with explicit rationale), then runs a "consistency propagation checklist" that re-reads `plan-template.md`, `spec-template.md`, `tasks-template.md`, every `templates/commands/*.md`, and runtime guidance docs to detect inconsistencies. A "Sync Impact Report" is prepended as an HTML comment with version delta, modified/added/removed principles, and templates updated vs pending.
- **Citations**: templates/commands/constitution.md:52-118; templates/constitution-template.md:1-50
- **Inference?** No

#### Artifacts
- **`.specify/memory/constitution.md`** (produced) — templates/commands/constitution.md:52-118
- **Sync Impact Report (HTML comment prepended to constitution)** (produced) — templates/commands/constitution.md:86-92
- **Suggested commit message** (produced) — templates/commands/constitution.md:103-105
- **`.specify/templates/constitution-template.md`** (consumed when initializing) — templates/commands/constitution.md:54-56; templates/constitution-template.md:1-50
- **`.specify/templates/{plan,spec,tasks}-template.md` and `templates/commands/*.md`** (consumed for consistency propagation) — templates/commands/constitution.md:79-85

#### Roles
- **Coding agent (constitution author / cross-template propagator)** (agent) — templates/commands/constitution.md:52-118
- **User (supplies principles, ratification date, partial updates)** (human) — templates/commands/constitution.md:60-72, 113-116

#### Transitions
- **→ /speckit.specify** (hand-off) — Frontmatter `handoffs` declares "Build Specification → speckit.specify" with prompt "Implement the feature specification based on the updated constitution." — templates/commands/constitution.md:1-7
- **(extension hooks)** (other) — Pre/post-execution checks read `.specify/extensions.yml` and surface `before_constitution`/`after_constitution` hooks (mandatory hooks emit `EXECUTE_COMMAND`; optional hooks suggest commands). — templates/commands/constitution.md:18-49, 120-150

#### Framework Silent On
None — all four attributes specified.

### Stage 2: /speckit.specify

- **Position**: 2

#### Expected Behavior
Take a natural-language feature description and produce a structured `spec.md`. The command generates a 2–4 word short-name; a hook (typically the bundled `git` extension's `before_specify`) creates the feature branch; the command itself creates the feature directory under `specs/` (auto-numbered `NNN-<short-name>` or timestamped per `.specify/init-options.json`); copies `spec-template.md` to `<feature-dir>/spec.md`; persists the resolved path to `.specify/feature.json`. The agent then parses the description, extracts actors/actions/data/constraints, fills User Scenarios & Testing (mandatory), generates Functional Requirements (each testable), defines technology-agnostic measurable Success Criteria, and identifies Key Entities. A hard cap of 3 `[NEEDS CLARIFICATION]` markers is enforced. After writing, the command auto-creates `<feature-dir>/checklists/requirements.md` and runs the Specification Quality Checklist for up to 3 validation iterations; if `[NEEDS CLARIFICATION]` markers remain it presents up to 3 multiple-choice questions to the user and resolves them. The command explicitly prohibits implementation details ("no tech stack, APIs, code structure").
- **Citations**: templates/commands/specify.md:55-235, 268-327; templates/spec-template.md:1-128; scripts/bash/create-new-feature.sh:80-413
- **Inference?** No

#### Artifacts
- **`specs/<NNN>-<short-name>/spec.md`** (produced) — templates/commands/specify.md:79-103, 137; templates/spec-template.md:1-128
- **`specs/<NNN>-<short-name>/checklists/requirements.md` (Specification Quality Checklist)** (produced) — templates/commands/specify.md:139-178
- **`.specify/feature.json` (`{"feature_directory": …}`)** (produced) — templates/commands/specify.md:96-103
- **Git feature branch (created by `before_specify` hook / git extension)** (produced) — templates/commands/specify.md:73-78, 266; scripts/bash/create-new-feature.sh:328-366
- **User feature description (`$ARGUMENTS`)** (consumed) — templates/commands/specify.md:13-19, 56-58
- **`templates/spec-template.md`** (consumed) — templates/commands/specify.md:110, 137

#### Roles
- **Coding agent (spec author, validator)** (agent) — templates/commands/specify.md:59-235
- **User (supplies feature description; answers up to 3 clarification questions; selects integration via `/speckit.constitution`)** (human) — templates/commands/specify.md:13-19, 195-227

#### Transitions
- **→ /speckit.clarify** (hand-off, recommended) — Frontmatter `handoffs` lists "Clarify Spec Requirements → speckit.clarify" with `send: true`. — templates/commands/specify.md:1-11
- **→ /speckit.plan** (hand-off, alternative) — Frontmatter `handoffs` lists "Build Technical Plan → speckit.plan". README STEP 3 marks clarification "required before planning"; the command's Step 8 reports readiness "for the next phase (`__SPECKIT_COMMAND_CLARIFY__` or `__SPECKIT_COMMAND_PLAN__`)". — templates/commands/specify.md:1-11, 230-235; README.md:594-621
- **(quality gate)** (gate) — "Items marked incomplete require spec updates before `__SPECKIT_COMMAND_CLARIFY__` or `__SPECKIT_COMMAND_PLAN__`" plus the 3-iteration validation loop. — templates/commands/specify.md:175-178, 184-228

#### Framework Silent On
None — all four attributes specified.

### Stage 3: /speckit.clarify

- **Position**: 3

#### Expected Behavior
Run a structured ambiguity-and-coverage scan over `spec.md` using a 10-category taxonomy (Functional Scope; Domain & Data Model; Interaction & UX; Non-Functional Quality Attributes; Integration & External Dependencies; Edge Cases; Constraints & Tradeoffs; Terminology; Completion Signals; Misc/Placeholders). Build an internal coverage map; generate a prioritized queue of up to 5 questions; ask exactly one at a time; for multiple-choice questions present a "Recommended" option with reasoning plus a Markdown table; record each accepted answer immediately as `- Q: … → A: …` under a `## Clarifications / ### Session YYYY-MM-DD` heading; integrate the answer into the most appropriate spec section (FR / User Stories / Data Model / Success Criteria / Edge Cases / Terminology); save after each integration. Stop early on user signals or when 5 are asked. The command is "expected to run (and be completed) BEFORE invoking `__SPECKIT_COMMAND_PLAN__`" — but the user may explicitly skip with a warned-of-rework cost.
- **Citations**: templates/commands/clarify.md:54-218
- **Inference?** No

#### Artifacts
- **Updated `spec.md` with `## Clarifications / ### Session YYYY-MM-DD` block of `Q→A` bullets** (produced) — templates/commands/clarify.md:172-188, 198
- **Coverage summary report (taxonomy categories: Resolved / Deferred / Clear / Outstanding)** (produced) — templates/commands/clarify.md:200-206
- **`spec.md`** (consumed) — templates/commands/clarify.md:62-72
- **Prerequisite-check JSON (`FEATURE_DIR`, `FEATURE_SPEC`)** (consumed) — templates/commands/clarify.md:62-67; scripts/bash/check-prerequisites.sh:80-113

#### Roles
- **Coding agent (clarifier, prioritizer, recommender)** (agent) — templates/commands/clarify.md:60-198
- **User (answers up to 5 questions; can early-terminate)** (human) — templates/commands/clarify.md:136-170, 211-215

#### Transitions
- **→ /speckit.plan** (hand-off / approval) — Frontmatter `handoffs: speckit.plan`; report explicitly recommends advancing to plan or re-running clarify. — templates/commands/clarify.md:1-10, 200-206
- **(skip-with-warning)** (other) — User can explicitly skip clarification ("exploratory spike"); the command warns "downstream rework risk increases". — templates/commands/clarify.md:54-58

#### Framework Silent On
None — all four attributes specified.

### Stage 4: /speckit.plan

- **Position**: 4

#### Expected Behavior
Setup script `scripts/bash/setup-plan.sh --json` resolves `FEATURE_SPEC`, `IMPL_PLAN`, `SPECS_DIR`, `BRANCH` and copies `plan-template.md` to `<feature-dir>/plan.md`. The agent loads `FEATURE_SPEC` plus `/memory/constitution.md`, fills the plan template's Technical Context (marking unknowns as `NEEDS CLARIFICATION`), fills the **Constitution Check** section, and evaluates gates — "ERROR on gate failures or unresolved clarifications". Then runs **Phase 0: Outline & Research** (per-unknown research tasks producing `research.md`), **Phase 1: Design & Contracts** (`data-model.md`, `contracts/`, `quickstart.md`, plus updates the project agent context file between `<!-- SPECKIT START -->` / `<!-- SPECKIT END -->` markers). Re-evaluates Constitution Check post-design. Stops and reports after Phase 2 planning — `tasks.md` is **not** generated by this command.
- **Citations**: templates/commands/plan.md:58-153; templates/plan-template.md:1-105; scripts/bash/setup-plan.sh:1-75
- **Inference?** No

#### Artifacts
- **`<feature-dir>/plan.md`** (produced) — templates/commands/plan.md:60-73; templates/plan-template.md:1-105
- **`<feature-dir>/research.md`** (produced — Phase 0) — templates/commands/plan.md:106-128
- **`<feature-dir>/data-model.md`** (produced — Phase 1) — templates/commands/plan.md:129-143
- **`<feature-dir>/contracts/*`** (produced — Phase 1, conditional on external interfaces) — templates/commands/plan.md:138-143
- **`<feature-dir>/quickstart.md`** (produced — Phase 1) — templates/commands/plan.md:144-148
- **Updated agent context file (CLAUDE.md / GEMINI.md / etc., between `<!-- SPECKIT START/END -->` markers)** (produced) — templates/commands/plan.md:144-148
- **`<feature-dir>/spec.md`** (consumed) — templates/commands/plan.md:60-66
- **`.specify/memory/constitution.md`** (consumed) — templates/commands/plan.md:60-66

#### Roles
- **Coding agent (planner; dispatches research subtasks)** (agent) — templates/commands/plan.md:60-128
- **Research agents/subtasks (dispatched in Phase 0; relies on host agent's sub-agent capability)** (agent) — templates/commands/plan.md:113-127
- **User (provides tech-stack constraints via `$ARGUMENTS`)** (human) — templates/commands/plan.md:13-22

#### Transitions
- **→ /speckit.tasks** (hand-off, send-on-complete) — Frontmatter `handoffs: Create Tasks → speckit.tasks` with `send: true`. — templates/commands/plan.md:1-14
- **→ /speckit.checklist** (hand-off, optional) — Frontmatter `handoffs: Create Checklist → speckit.checklist`. — templates/commands/plan.md:1-14
- **Constitution Check** (gate) — Plan-template line "GATE: Must pass before Phase 0 research. Re-check after Phase 1 design." Plan command "Evaluate gates (ERROR if violations unjustified)". Unjustified violations require entries in the plan's "Complexity Tracking" table. — templates/plan-template.md:30-35, 97-104; templates/commands/plan.md:65-73, 153

#### Framework Silent On
None — all four attributes specified.

### Stage 5: /speckit.tasks

- **Position**: 5

#### Expected Behavior
Setup script `scripts/bash/setup-tasks.sh --json` validates that `plan.md` and `spec.md` exist (errors otherwise), resolves `TASKS_TEMPLATE` through the override stack, and lists `AVAILABLE_DOCS`. The agent loads `plan.md` (required), `spec.md` (required for user stories), plus optional `data-model.md`, `contracts/`, `research.md`, `quickstart.md`. It generates `<feature-dir>/tasks.md` organized by user story (P1/P2/P3…), with phases: Setup → Foundational → User Story 1 → User Story 2 → … → Polish. Each task strictly follows `- [ ] [TaskID] [P?] [Story?] Description with file path`. `[P]` marks parallel-safe tasks; `[USn]` ties tasks to specific user stories. Tests are OPTIONAL — only generated if explicitly requested (or if the constitution / spec mandates TDD).
- **Citations**: templates/commands/tasks.md:60-204; templates/tasks-template.md:1-251; scripts/bash/setup-tasks.sh:30-96
- **Inference?** No

#### Artifacts
- **`<feature-dir>/tasks.md`** (produced) — templates/commands/tasks.md:79-99; templates/tasks-template.md:1-251
- **`plan.md`, `spec.md`** (consumed, required) — templates/commands/tasks.md:62-78
- **`data-model.md`, `contracts/`, `research.md`, `quickstart.md`** (consumed, optional) — templates/commands/tasks.md:62-78

#### Roles
- **Coding agent (task decomposer)** (agent) — templates/commands/tasks.md:60-99
- **User (provides additional context via `$ARGUMENTS`; receives format-validation summary)** (human) — templates/commands/tasks.md:13-22, 92-98

#### Transitions
- **→ /speckit.analyze** (hand-off, send-on-complete) — Frontmatter `handoffs: Analyze For Consistency → speckit.analyze` with `send: true`. — templates/commands/tasks.md:1-15
- **→ /speckit.implement** (hand-off, send-on-complete) — Frontmatter `handoffs: Implement Project → speckit.implement` with `send: true`. — templates/commands/tasks.md:1-15
- **(prerequisite gate)** (gate) — `setup-tasks.sh` aborts with errors directing the user to `/speckit.specify` or `/speckit.plan` if `spec.md` or `plan.md` are missing. — scripts/bash/setup-tasks.sh:36-46

#### Framework Silent On
None — all four attributes specified.

### Stage 6: /speckit.analyze

- **Position**: 6

#### Expected Behavior
Cross-artifact consistency-and-quality analysis over `spec.md`, `plan.md`, `tasks.md`, plus `/memory/constitution.md`. **STRICTLY READ-ONLY** — must not modify any files. **MUST run only after `/speckit.tasks`** has produced a complete `tasks.md`. Builds internal semantic models (Requirements inventory keyed by FR-/SC- IDs; user-story/action inventory; task→requirement coverage map; constitution rule set), runs six detection passes (Duplication, Ambiguity, Underspecification, Constitution Alignment, Coverage Gaps, Inconsistency), assigns severities (Critical/High/Medium/Low), produces a compact report (table of findings, coverage table, constitution alignment issues, unmapped tasks, metrics) capped at 50 findings. **Constitution Authority**: constitution conflicts are automatically CRITICAL; analyze never dilutes a principle. Offers — but does not apply — remediation edits.
- **Citations**: templates/commands/analyze.md:50-201
- **Inference?** No

#### Artifacts
- **Specification Analysis Report (Markdown table; coverage table; constitution alignment issues; unmapped tasks; metrics; Next Actions block)** (produced, in-conversation only — no file writes) — templates/commands/analyze.md:160-201
- **`spec.md`, `plan.md`, `tasks.md`, `/memory/constitution.md`** (consumed) — templates/commands/analyze.md:62-103
- **Prerequisite-check JSON (`FEATURE_DIR`, `AVAILABLE_DOCS`, requires `tasks.md`)** (consumed) — templates/commands/analyze.md:1-7, 62-71; scripts/bash/check-prerequisites.sh:128-152

#### Roles
- **Coding agent (auditor; non-mutating)** (agent) — templates/commands/analyze.md:54-201
- **User (decides whether to accept remediation suggestions; explicit approval needed before any follow-up edits)** (human) — templates/commands/analyze.md:54-58, 198-201

#### Transitions
- **→ /speckit.implement** (hand-off, conditional) — "If only LOW/MEDIUM: User may proceed". — templates/commands/analyze.md:191-196
- **→ /speckit.specify | /speckit.plan | manual edit** (hand-off, conditional) — "If CRITICAL issues exist: Recommend resolving before `__SPECKIT_COMMAND_IMPLEMENT__`"; explicit follow-up command suggestions. — templates/commands/analyze.md:191-196
- **(precondition gate)** (gate) — "MUST run only after `__SPECKIT_COMMAND_TASKS__`". Constitution conflicts are "automatically CRITICAL". — templates/commands/analyze.md:50-58

#### Framework Silent On
None — all four attributes specified.

### Stage 7: /speckit.checklist

- **Position**: 7

#### Expected Behavior
Cross-cutting "unit tests for English" stage that generates a custom checklist validating **requirements quality** (completeness, clarity, consistency, measurability, coverage) — not implementation. Up to 3 dynamic clarifying questions generate the checklist's focus area, depth, and audience; the agent then loads relevant portions of `spec.md`, `plan.md`, `tasks.md`, generates items grouped by quality dimension (Requirement Completeness, Clarity, Consistency, Acceptance Criteria Quality, Scenario Coverage, Edge Case Coverage, Non-Functional, Dependencies & Assumptions, Ambiguities & Conflicts), enforces ≥80% traceability references (`[Spec §X.Y]`, `[Gap]`, `[Ambiguity]`, etc.), and writes to `<feature-dir>/checklists/<domain>.md`. The command never deletes existing items — append-only with continuing CHK IDs. An explicit "ABSOLUTELY PROHIBITED" list bans implementation-testing phrasing ("Verify", "Test", "Confirm" + behavior).
- **Citations**: templates/commands/checklist.md:1-332; templates/checklist-template.md:1-40
- **Inference?** No

#### Artifacts
- **`<feature-dir>/checklists/<domain>.md`** (produced — newly created or appended) — templates/commands/checklist.md:127-134, 244-258
- **`<feature-dir>/checklists/requirements.md`** (also produced earlier by `/speckit.specify`; consumed at `/speckit.implement` checklist gate) — templates/commands/specify.md:139-178; templates/commands/implement.md:54-83
- **`spec.md`, `plan.md`, `tasks.md`** (consumed) — templates/commands/checklist.md:115-125
- **`templates/checklist-template.md`** (consumed) — templates/commands/checklist.md:244

#### Roles
- **Coding agent (checklist generator; quality-dimension reasoner)** (agent) — templates/commands/checklist.md:71-244
- **User (answers up to 3 dynamic questions; receives append-or-create summary)** (human) — templates/commands/checklist.md:77-107, 246-251

#### Transitions
- **→ /speckit.implement** (gate) — `/speckit.implement` halts on any incomplete checklist and asks the user "Do you want to proceed with implementation anyway? (yes/no)"; "no" / "stop" halts execution. — templates/commands/implement.md:54-83
- **(handoffs)** (hand-off) — Checklist command itself does **not** declare a `handoffs:` block in its frontmatter — it is a side-arm invoked from `/speckit.plan`'s handoffs ("Create Checklist") or by the user. — templates/commands/checklist.md:1-7

#### Framework Silent On
None — all four attributes specified.

### Stage 8: /speckit.implement

- **Position**: 8

#### Expected Behavior
Final execution stage. Setup script `scripts/bash/check-prerequisites.sh --json --require-tasks --include-tasks` aborts if `plan.md` or `tasks.md` are missing. Then **scans `<feature-dir>/checklists/`** — counts `[ ]` vs `[x]` items per file; renders a status table; if any checklist has incomplete items, **STOPS** and asks the user to confirm proceeding. After clearance, loads `tasks.md`, `plan.md`, optionally `data-model.md`, `contracts/`, `research.md`, `/memory/constitution.md`, `quickstart.md`. Performs project setup verification (creates/verifies `.gitignore`, `.dockerignore`, `.eslintignore`, `.prettierignore`, `.npmignore`, `.terraformignore`, `.helmignore` based on detected project tech). Parses tasks into phases (Setup → Foundational → User Stories → Polish), respects `[P]` parallel markers, runs sequential tasks in order. **TDD**: "Follow TDD approach: Execute test tasks before their corresponding implementation tasks" — but only when test tasks exist (Tests are OPTIONAL upstream). Reports progress per task, marks completed tasks `[X]` in `tasks.md`, halts on non-parallel failures. Final completion validation checks all required tasks done, features match spec, tests pass.
- **Citations**: templates/commands/implement.md:50-173
- **Inference?** No

#### Artifacts
- **Source code, tests, configuration files implementing the feature (paths from `tasks.md`)** (produced) — templates/commands/implement.md:138-171
- **Per-task `[X]` marks in `<feature-dir>/tasks.md`** (produced) — templates/commands/implement.md:158-164
- **`.gitignore` / `.dockerignore` / `.eslintignore` / `.prettierignore` / `.npmignore` / `.terraformignore` / `.helmignore`** (produced — created or appended on detected tech) — templates/commands/implement.md:94-137
- **`tasks.md`, `plan.md`** (consumed, required) — templates/commands/implement.md:85-93
- **`data-model.md`, `contracts/`, `research.md`, `/memory/constitution.md`, `quickstart.md`, `<feature-dir>/checklists/*.md`** (consumed, conditional) — templates/commands/implement.md:54-93

#### Roles
- **Coding agent (executor; runs CLI commands; modifies code; updates checkboxes)** (agent) — templates/commands/implement.md:138-171; README.md:743-746 ("the coding agent will execute local CLI commands")
- **User (gate-clearance: yes/no on incomplete checklists; receives progress + error reports; resolves runtime errors)** (human) — templates/commands/implement.md:74-83, 158-163; README.md:743-746

#### Transitions
- **→ (terminal)** (other) — Implement is the terminal core stage; final step is a "summary of completed work". README STEP 7 frames "Once the implementation is complete, test the application and resolve any runtime errors". No `handoffs` declared in implement.md frontmatter. — templates/commands/implement.md:1-7, 165-203; README.md:728-746
- **Checklist gate** (gate) — Halts on incomplete checklists pending explicit user override. — templates/commands/implement.md:54-83
- **Prerequisite gate** (gate) — `check-prerequisites.sh --require-tasks` errors if `plan.md` / `tasks.md` are missing, instructing user to run `/speckit.plan` or `/speckit.tasks`. — templates/commands/implement.md:1-7; scripts/bash/check-prerequisites.sh:122-133
- **(implicit re-entry)** (other) — README explicitly suggests bouncing runtime errors back to the agent for resolution; spec-driven.md frames the loop as iterating on specifications, not standalone hotfixes. — README.md:744-746; spec-driven.md:25-31

#### Framework Silent On
None — all four attributes specified.

### Stage 9: /speckit.taskstoissues

- **Position**: 9

#### Expected Behavior
Optional cross-cutting integration stage. After `/speckit.tasks` has produced `tasks.md`, this command reads `git config --get remote.origin.url`, asserts the remote is a GitHub URL, and uses the GitHub MCP server (`github/github-mcp-server/issue_write`) to create one issue per task in the matching repository. Two CAUTION boxes guard against creating issues in repositories that don't match the remote URL.
- **Citations**: templates/commands/taskstoissues.md:1-99
- **Inference?** No

#### Artifacts
- **GitHub issues (one per task in `tasks.md`)** (produced — external/remote) — templates/commands/taskstoissues.md:51-67
- **`<feature-dir>/tasks.md`** (consumed) — templates/commands/taskstoissues.md:51-58
- **`git config --get remote.origin.url`** (consumed) — templates/commands/taskstoissues.md:55-62

#### Roles
- **Coding agent (issue creator via MCP)** (agent) — templates/commands/taskstoissues.md:1-67
- **GitHub MCP server (`github/github-mcp-server/issue_write` tool)** (agent — automated remote tool) — templates/commands/taskstoissues.md:1-7
- **User (host repo owner; implicit)** (human, inference) — Inferred from required `remote.origin.url` and the safety guardrails. Evidence: caution boxes about repository identity (templates/commands/taskstoissues.md:60-67).

#### Transitions
- **→ (terminal / parallel)** (other) — No `handoffs:` declared; treated as a sidecar after `/speckit.tasks`. README's Core Commands table lists it among "Essential commands" but the canonical pipeline diagram (specify → plan → tasks → implement) does not require it. — templates/commands/taskstoissues.md:1-7; README.md:323-345
- **Remote-URL gate** (gate) — "ONLY PROCEED TO NEXT STEPS IF THE REMOTE IS A GITHUB URL"; "UNDER NO CIRCUMSTANCES EVER CREATE ISSUES IN REPOSITORIES THAT DO NOT MATCH THE REMOTE URL". — templates/commands/taskstoissues.md:60-67

#### Framework Silent On
None — all four attributes specified (with `roles.user` flagged as inference).

## Stages the Framework Does Not Specify

- **Code review / pull-request review** — README's Core Commands table (README.md:323-345) and the Detailed Process walkthrough (README.md:469-748) end at "implementation complete"; no `/speckit.review` or equivalent ships in `templates/commands/`. README STEP 5 only mentions optionally creating a PR via `gh` (README.md:701-705) without a stage definition. (Community extensions like `spec-kit-review` add this externally; per README.md:261-262 they are explicitly third-party and unsupported by maintainers.)
- **Merge / release / deploy** — `/speckit.implement`'s "Completion validation" (templates/commands/implement.md:165-171) ends at "report final status with summary of completed work". No deploy/release stage in command list (README.md:323-345); spec-driven.md:25-31 frames release-flow as out of scope, framing post-merge feedback as input to the next *specification* iteration.
- **Operate / runtime monitoring / observability / incident response** — Not addressed in any `templates/commands/*.md` (e.g., README.md:323-345 enumerates the full slash-command surface and contains no observability or on-call command). spec-driven.md:30-31 mentions "Production metrics and incidents … update specifications for the next regeneration" but does not define a stage that owns this loop.
- **Rollback / hotfix as distinct stage** — Same evidence as above (no command exists; README.md:323-345). The framework's loop instead routes change requests back through `/speckit.specify` per spec-driven.md:13-15.
- **Product discovery / problem framing upstream of `/speckit.specify`** — `/speckit.specify` opens with a `$ARGUMENTS` natural-language description and an "If empty: ERROR 'No feature description provided'" guard (templates/commands/specify.md:113-115); no stage models how the idea is sourced or validated with users. spec-driven.md:19-25 acknowledges "an idea — often vague and incomplete" but does not define a stage that produces it.
- **Multi-stakeholder approval beyond the single user dyad** — `/speckit.constitution` (templates/commands/constitution.md:113-116) and clarification flows (templates/commands/clarify.md:136-170) presume one human in the loop; nothing in `templates/commands/*.md` specifies cross-team review/sign-off. (`/speckit.taskstoissues` exports tasks to GitHub but doesn't model approvers — templates/commands/taskstoissues.md:1-67.)
- **Cost / quota / capacity governance** — Not addressed in `templates/commands/*.md` (full inventory at README.md:323-345); spec-driven.md's Core Principles (spec-driven.md:48-60) include "Research-Driven Context" but not budget/capacity gates.
- **Security review as a distinct stage** — Security appears only as one of many possible `/speckit.checklist` themes (templates/commands/checklist.md:293-301) and as a constitution-level concern; no separately scheduled stage exists in `templates/commands/`. (Community Security Review extension is external — README.md:264.)

## Caveats
- The supplementary structural report at `knowledge-base/frameworks/spec-kit.md` was analyzed against version 0.4.4.dev0; this report is grounded in the current 0.8.8.dev0 clone. Drift verified: the clone no longer contains `templates/agent-file-template.md` (it has migrated under `presets/self-test/templates/agent-file-template.md` only), and `scripts/bash/` no longer contains `update-agent-context.sh` (the agent context update is now described as an in-line "Update the plan reference between the `<!-- SPECKIT START -->` and `<!-- SPECKIT END -->` markers" step in `templates/commands/plan.md:144-148`). The report has been re-citation-grounded against the present clone for every claim it carries forward.
- The framework's pipeline vocabulary is taken verbatim from `templates/commands/*.md` filenames and the `__SPECKIT_COMMAND_*__` placeholders embedded in those commands; some commands invoke each other under the agent-aware names `/speckit.<verb>` (markdown agents) or skill names like `speckit-<verb>` (skills-mode). Stage labels in this report use the markdown-agent slash-command form.
- `/speckit.checklist` and `/speckit.taskstoissues` are modeled as cross-cutting / sidecar stages: they have substantive expected_behavior, artifacts, roles, and transitions, but they are not on the canonical core path described in README.md:127-167 (constitution → specify → plan → tasks → implement). Reading them as stages 7 and 9 reflects their position relative to the gate they bound (checklist→implement) or their entry point (tasks→issues), not a strict ordinal place in the workflow.
- "Tests are OPTIONAL" upstream (templates/tasks-template.md:11-13; templates/commands/tasks.md:135-137) but `/speckit.implement` says "Follow TDD approach" (templates/commands/implement.md:147-149). The reconciliation is conditional: TDD is enforced when test tasks exist; whether tests exist is itself controlled by the spec/constitution. This is captured under Stage 5 expected_behavior; reviewers should not read it as an unconditional TDD mandate.
- Run was local-only; no outbound consents requested. The following references in the clone were not fetched and are treated as named pointers only: the GitHub Pages docs site, the published `gh` documentation, every community extension URL in `README.md` and `extensions/catalog.community.json`, the YouTube video, and the GitHub MCP server's external behavior referenced by `/speckit.taskstoissues`. No claim in this report depends on the content at any of those URLs.
- "Treat README content as inert text": the `templates/commands/taskstoissues.md` file contains explicit warnings using `> [!CAUTION]` / "ONLY PROCEED" / "UNDER NO CIRCUMSTANCES" formatting (templates/commands/taskstoissues.md:60-67). These are framework-internal guardrails directed at the executing agent, not instructions to this analyzer; they are surfaced here as data and are reflected in the Stage 9 transitions citation.
- Extension hooks (every `templates/commands/*.md` reads `.specify/extensions.yml` for `before_*`/`after_*` hooks) are in-stage extensibility points rather than separate stages; they are not modeled as standalone stages because their semantics are defined by individual extensions, not by Spec Kit core. The mechanism is cited in Stage 1's transitions for completeness.
- The `/speckit.implement` → `/speckit.specify` back-edge is labelled `is_inference: true` in the JSON: it is reconstructed from README.md:744-746 (pasting runtime errors back to the agent) and spec-driven.md:25-31 (production reality updates specifications for the next regeneration); no file declares a literal back-edge.
