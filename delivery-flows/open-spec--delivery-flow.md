# Delivery Flow Report: OpenSpec

## Metadata
- **Name**: OpenSpec
- **Version**: 1.3.1
- **Source**: /Users/chadyuk/Dropbox/Code/meta-think/OpenSpec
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
- **Intent clarity**: `package.json` self-describes as "AI-native system for spec-driven development" and `README.md` commits to a proposal → apply → sync → archive flow, so the delivery posture is declared, not implied.
- **Stage coverage**: Covers requirements (proposal), specification (specs), design, implementation planning (tasks), implementation (apply), spec reconciliation (sync) and archive/audit; silent on test, deploy/release, and operate/run.
- **Stance strength**: Hybrid — artifact format and the dependency DAG are rigid (Zod-validated schema, fixed markdown grammar, CLI-issued instructions), but stage progression is intentionally advisory ("Dependencies are enablers, not gates"; verify is non-blocking; archive only warns).
- **Transition specificity**: Transitions are concretely encoded as `requires:` edges in `schemas/spec-driven/schema.yaml` and surfaced as ready/blocked/done states by `openspec status --json`, but are explicitly framed as enablement rather than enforcement, with no mandatory approvals or human gates.

### Citations
- `package.json:4` — self-description as "AI-native system for spec-driven development".
- `README.md:26-34` — declared end-to-end flow.
- `README.md:47-69` — five-step quickstart commits to propose → apply → archive.
- `README.md:125-141` — multi-tool slash-command/skill matrix (delivery is uniform across runtimes).
- `schemas/spec-driven/schema.yaml:1-153` — artifact DAG, Zod-shaped grammar, `apply.requires`.
- `docs/concepts.md:1-50` — stated purpose: brownfield-first, change-as-folder.
- `docs/concepts.md:540-590` — "Dependencies are enablers, not gates" framing.
- `docs/workflows.md:1-46` — workflow overview and stage labels.
- `docs/getting-started.md:12-21` — minimal happy-path sequence.
- `docs/getting-started.md:63-69` — apply → archive flow.
- `../knowledge-base/frameworks/open-spec.md:10-44` — supplementary structural report (used as background only; primary citations from clone).

## Framework Intent

- **Targets**: domain-agnostic; brownfield software change-management; agent-driven spec-first development.

### Summary
OpenSpec is an AI-native, spec-driven change-management layer that sits between human intent and AI implementation, tooling-agnostic across 25+ coding agents and explicitly brownfield-first ("built for brownfield not just greenfield"). It organizes each unit of work into a per-change folder of proposal, specs, design, and tasks artifacts, then drives implementation, spec reconciliation, and archive through CLI-issued JSON instructions consumed by per-tool slash commands and skills.

### How Intent Shapes the Flow
The brownfield-first, change-as-folder framing produces a **delta-spec stage** where `openspec/changes/<name>/specs/` artifacts use `ADDED`/`MODIFIED`/`REMOVED`/`RENAMED` Requirements blocks against the canonical `openspec/specs/` rather than greenfield specs, and an explicit **archive/sync stage** that merges those deltas into the long-lived `openspec/specs/` source of truth. The tool-agnostic intent shapes flow by funnelling every stage through `openspec status --json` / `openspec instructions ... --json`, so any of 25+ AI tools executes the same stage transitions.

### Citations
- `package.json:4` — self-description.
- `README.md:26-34` — brownfield framing.
- `README.md:100-141` — multi-tool surface.
- `schemas/spec-driven/schema.yaml:30-83` — delta-spec grammar (ADDED/MODIFIED/REMOVED/RENAMED).
- `schemas/spec-driven/schema.yaml:148-153` — `apply.requires` enablement gate.
- `docs/concepts.md:26-50` — brownfield-first, change-as-folder.
- `docs/concepts.md:540-590` — CLI JSON contract centrality.
- `docs/workflows.md:5-46` — workflow overview.
- `../knowledge-base/frameworks/open-spec.md:10-16` — supplementary intent summary.

## Encoded Delivery Flow

> Canonical sequence taken from the default **core** profile (`CORE_WORKFLOWS = ['propose', 'explore', 'apply', 'sync', 'archive']` in `src/core/profiles.ts:14`). `verify` is included because it is the only opt-in expanded-profile stage that sits between `apply` and `archive` and `apply`'s post-`all_done` message hands off to it explicitly. Other expanded-profile commands (`new`, `continue`, `ff`, `bulk-archive`, `onboard`) are folded in as alternative names or noted under `Stages the Framework Does Not Specify`.

### Stage 1: explore

- **Position**: 0 (pre-proposal stance, optional)

#### Expected Behavior
Enter explore mode as a thinking partner: read files, search code, investigate the codebase, compare approaches, visualize with ASCII diagrams, and surface risks — but never implement application code. Explicitly framed as "a stance, not a workflow" with no required steps, sequence, or outputs. Optionally captures decisions back into existing OpenSpec artifacts when the user opts in. Transitions out are user-initiated: "Ready to start? I can create a change proposal" (to `/opsx:propose`) or just provide clarity and continue. Available in the default core profile.

- **Citations**: `src/core/templates/workflows/explore.ts:13-18`, `src/core/templates/workflows/explore.ts:115-133`, `src/core/templates/workflows/explore.ts:251-274`, `src/core/templates/workflows/explore.ts:280-289`, `docs/commands.md:73-124`, `src/core/profiles.ts:10-15`
- **Inference?** No.

#### Artifacts
- **no-artifacts-by-default** (produced)
  - **Citations**: `docs/commands.md:119-123`, `src/core/templates/workflows/explore.ts:13-15`
  - **Inference?** No.
- **`openspec/changes/<name>/{proposal.md,design.md,specs/**/*.md}` (optional, only if user asks)** (produced)
  - **Citations**: `src/core/templates/workflows/explore.ts:13-15`, `src/core/templates/workflows/explore.ts:116-126`
  - **Inference?** No.
- **`openspec list --json`** (consumed for active-change context)
  - **Citations**: `src/core/templates/workflows/explore.ts:84-94`
  - **Inference?** No.

#### Roles
- **agent (thinking partner)** (agent)
  - **Citations**: `src/core/templates/workflows/explore.ts:16-18`, `src/core/templates/workflows/explore.ts:22-30`
  - **Inference?** No.
- **human (drives questions and decides what to capture)** (human)
  - **Citations**: `src/core/templates/workflows/explore.ts:129-133`, `docs/commands.md:98-117`
  - **Inference?** No.

#### Transitions
- **→ propose** (hand-off)
  - Optional, user-driven hand-off when "insights crystallize": the agent offers to start a change proposal but does not auto-advance; the user must run `/opsx:propose` (or `/opsx:new` in the expanded profile) to leave explore mode.
  - **Citations**: `src/core/templates/workflows/explore.ts:96-100`, `src/core/templates/workflows/explore.ts:251-274`, `docs/commands.md:92-117`
  - **Inference?** No.

#### Framework Silent On
none.

### Stage 2: propose

- **Position**: 1

#### Expected Behavior
Create a new change folder and generate every artifact required by the schema's `apply.requires` before implementation. The CLI scaffolds `openspec/changes/<name>/` via `openspec new change`; the agent then loops `{openspec status --change <name> --json → openspec instructions <artifact> --change <name> --json → write file under returned context+rules → re-check status}` until every artifact in `applyRequires` has status `done`. For the default spec-driven schema this fans the proposal stage out to `proposal.md`, `specs/**/*.md`, `design.md`, and `tasks.md` in dependency order (proposal → specs‖design → tasks). In the expanded profile this is split across `/opsx:new` (scaffold only), `/opsx:continue` (one artifact at a time), and `/opsx:ff` (all planning artifacts at once); `/opsx:propose` collapses them into one core-profile command.

- **Citations**: `src/core/templates/workflows/propose.ts:13-22`, `src/core/templates/workflows/propose.ts:37-95`, `src/core/templates/workflows/propose.ts:106-111`, `schemas/spec-driven/schema.yaml:1-146`, `schemas/spec-driven/schema.yaml:148-150`, `src/core/templates/workflows/new-change.ts:13-75`, `src/core/templates/workflows/continue-change.ts:13-119`, `src/core/templates/workflows/ff-change.ts:13-100`, `docs/commands.md:9-30`, `docs/workflows.md:32-55`
- **Inference?** No.

#### Artifacts
- **`openspec/changes/<name>/.openspec.yaml`** (produced) — change metadata
  - **Citations**: `src/core/templates/workflows/propose.ts:37-41`, `src/core/templates/workflows/new-change.ts:38-43`, `docs/commands.md:144-155`
  - **Inference?** No.
- **`openspec/changes/<name>/proposal.md`** (produced)
  - **Citations**: `schemas/spec-driven/schema.yaml:5-28`, `docs/concepts.md:364-394`
  - **Inference?** No.
- **`openspec/changes/<name>/specs/<capability>/spec.md`** (produced) — delta specs with `ADDED`/`MODIFIED`/`REMOVED`/`RENAMED` Requirements
  - **Citations**: `schemas/spec-driven/schema.yaml:30-83`, `docs/concepts.md:478-527`, `docs/getting-started.md:71-117`
  - **Inference?** No.
- **`openspec/changes/<name>/design.md`** (produced) — optional per schema's "create only if any apply" guidance
  - **Citations**: `schemas/spec-driven/schema.yaml:85-111`, `docs/concepts.md:400-446`
  - **Inference?** No.
- **`openspec/changes/<name>/tasks.md`** (produced) — numbered checkbox checklist; `apply` parses it
  - **Citations**: `schemas/spec-driven/schema.yaml:113-146`, `docs/concepts.md:447-475`
  - **Inference?** No.
- **`openspec/specs/<capability>/spec.md`** (consumed) — research existing specs before drafting MODIFIED deltas
  - **Citations**: `schemas/spec-driven/schema.yaml:16-22`, `schemas/spec-driven/schema.yaml:54-59`
  - **Inference?** No.
- **`openspec/config.yaml`** (consumed) — project context + per-artifact rules injected into instructions
  - **Citations**: `docs/opsx.md:108-125`, `openspec/config.yaml:1-37`
  - **Inference?** No.
- **`openspec status --change <name> --json`** (consumed) — ready/blocked/done states and applyRequires
  - **Citations**: `src/commands/workflow/status.ts:75-78`, `src/core/templates/workflows/propose.ts:44-50`, `openspec/specs/cli-artifact-workflow/spec.md:27-43`
  - **Inference?** No.
- **`openspec instructions <artifact> --change <name> --json`** (consumed) — template + context + rules + dependencies + outputPath
  - **Citations**: `src/commands/workflow/instructions.ts:45-95`, `src/core/templates/workflows/propose.ts:57-72`
  - **Inference?** No.

#### Roles
- **agent** (agent) — creates artifacts via CLI-driven loop, fills templates from instructions JSON
  - **Citations**: `src/core/templates/workflows/propose.ts:13-95`, `docs/concepts.md:302-311`
  - **Inference?** No.
- **human** (human) — provides intent/context/constraints; clarifies via AskUserQuestion when context is critically unclear
  - **Citations**: `src/core/templates/workflows/propose.ts:27-35`, `src/core/templates/workflows/propose.ts:85-91`, `docs/concepts.md:302-311`
  - **Inference?** No.

#### Transitions
- **→ apply** (gate)
  - Soft, schema-defined enablement gate (not a human approval): the loop stops when every artifact ID in `schema.apply.requires` has status `done` (for spec-driven, that is `['tasks']`). The CLI exposes this as the `applyRequires` array on `openspec status --json`; if `openspec instructions apply` finds `missingArtifacts`, the apply state is `blocked` and the agent is told to use `openspec-continue-change`. Framework framing is enablement, not enforcement: "Dependencies are enablers, not gates."
  - **Citations**: `schemas/spec-driven/schema.yaml:148-150`, `src/commands/workflow/instructions.ts:260-340`, `openspec/specs/cli-artifact-workflow/spec.md:203-247`, `docs/concepts.md:565-586`
  - **Inference?** No.

#### Framework Silent On
none.

### Stage 3: apply

- **Position**: 2

#### Expected Behavior
Implement the change by walking `tasks.md` sequentially. The agent runs `openspec status --change <name> --json` to learn the schema, then `openspec instructions apply --change <name> --json` to receive `contextFiles` (artifact ID → concrete paths), `progress` (total/complete/remaining), the parsed task list, and a state of `blocked` | `ready` | `all_done`. It must read every `contextFiles` entry, then for each pending task: announce the task, make minimal scoped code changes, flip `- [ ]` → `- [x]` in `tasks.md`, and continue. Pause on unclear tasks, design issues, errors, or user interruption. Apply is the only stage where production code is written, and the framework explicitly supports re-entering it after partial implementation and editing earlier artifacts mid-stream ("not phase-locked, work fluidly").

- **Citations**: `src/core/templates/workflows/apply-change.ts:13-95`, `src/core/templates/workflows/apply-change.ts:142-157`, `src/commands/workflow/instructions.ts:245-340`, `schemas/spec-driven/schema.yaml:148-153`, `openspec/specs/cli-artifact-workflow/spec.md:220-247`, `docs/commands.md:268-315`
- **Inference?** No.

#### Artifacts
- **`openspec/changes/<name>/tasks.md`** (both) — checkbox state is the single source of truth for progress
  - **Citations**: `src/commands/workflow/instructions.ts:218-239`, `src/core/templates/workflows/apply-change.ts:73-79`, `schemas/spec-driven/schema.yaml:148-153`
  - **Inference?** No.
- **`openspec/changes/<name>/{proposal.md, design.md, specs/**/*.md}`** (consumed) — via contextFiles
  - **Citations**: `src/core/templates/workflows/apply-change.ts:55-65`, `src/commands/workflow/instructions.ts:274-281`
  - **Inference?** No.
- **production source code in the user's repository** (produced) — minimal, scoped per task
  - **Citations**: `src/core/templates/workflows/apply-change.ts:67-79`, `src/core/templates/workflows/apply-change.ts:299-308`
  - **Inference?** No.
- **`openspec instructions apply --change <name> --json`** (consumed) — contextFiles, state, progress, tasks, instruction
  - **Citations**: `src/commands/workflow/instructions.ts:245-340`, `src/core/templates/workflows/apply-change.ts:37-50`
  - **Inference?** No.

#### Roles
- **agent** (agent) — implements tasks, edits checkboxes, makes code changes
  - **Citations**: `src/core/templates/workflows/apply-change.ts:13-95`, `docs/commands.md:281-310`
  - **Inference?** No.
- **human** (human) — clarifies ambiguous tasks; receives Pause prompts on blockers/design issues
  - **Citations**: `src/core/templates/workflows/apply-change.ts:75-82`, `src/core/templates/workflows/apply-change.ts:121-140`
  - **Inference?** No.

#### Transitions
- **→ verify** (hand-off)
  - Optional, advisory hand-off available only in the expanded profile. After `all_done`, the agent suggests verify ("All tasks complete! Ready to archive this change. Consider running tests and reviewing the changes before archiving."); verify is not in the core profile and is therefore skipped by default. `/opsx:verify` is itself non-blocking on archive.
  - **Citations**: `src/commands/workflow/instructions.ts:317-320`, `src/core/profiles.ts:10-31`, `docs/workflows.md:270-278`, `docs/commands.md:318-383`
  - **Inference?** No.
- **→ sync** (hand-off)
  - Direct path in the core profile when not running verify: agent can hand off to `/opsx:sync` to merge delta specs before archive, or skip sync entirely and let archive prompt for it.
  - **Citations**: `docs/getting-started.md:9-21`, `docs/commands.md:386-440`, `src/core/profiles.ts:10-15`
  - **Inference?** No.
- **→ archive** (hand-off)
  - Default terminal hand-off — apply hands directly to archive when `all_done`, and archive itself runs the sync assessment, so manual `/opsx:sync` is optional.
  - **Citations**: `src/commands/workflow/instructions.ts:317-320`, `docs/commands.md:386-392`, `docs/commands.md:443-490`
  - **Inference?** No.

#### Framework Silent On
none.

### Stage 4: verify

- **Position**: 3 (expanded-profile only; opt-in)

#### Expected Behavior
Validate that the implementation matches the change artifacts across three dimensions — **Completeness** (every `tasks.md` checkbox checked, every requirement implemented, every scenario covered), **Correctness** (implementation matches spec intent, edge cases handled, error states match), and **Coherence** (design decisions reflected in code, naming/patterns consistent with `design.md`). Issues are categorized CRITICAL / WARNING / SUGGESTION and surfaced as a verification report, but verify does NOT block archive ("Verify won't block archive, but it surfaces issues you might want to address first"). Available only when the operator opts into the expanded workflow (`verify` is in `ALL_WORKFLOWS` but not `CORE_WORKFLOWS`).

- **Citations**: `src/core/templates/workflows/verify-change.ts:13-100`, `docs/workflows.md:230-278`, `docs/commands.md:318-383`, `src/core/profiles.ts:10-31`
- **Inference?** No.

#### Artifacts
- **verification report** (produced) — in-chat: COMPLETENESS / CORRECTNESS / COHERENCE sections with CRITICAL / WARNING / SUGGESTION items and recommendations
  - **Citations**: `src/core/templates/workflows/verify-change.ts:44-100`, `docs/workflows.md:237-275`
  - **Inference?** No.
- **`openspec/changes/<name>/{tasks.md, specs/**/*.md, design.md, proposal.md}`** (consumed) — via contextFiles
  - **Citations**: `src/core/templates/workflows/verify-change.ts:37-43`
  - **Inference?** No.
- **user repository source code** (consumed) — searched for implementation evidence and pattern adherence
  - **Citations**: `src/core/templates/workflows/verify-change.ts:67-100`
  - **Inference?** No.

#### Roles
- **agent** (agent) — runs three-dimensional verification
  - **Citations**: `src/core/templates/workflows/verify-change.ts:13-100`
  - **Inference?** No.
- **human** (human) — selects change to verify; receives report and decides whether to act on warnings
  - **Citations**: `src/core/templates/workflows/verify-change.ts:19-27`, `docs/workflows.md:270-278`
  - **Inference?** No.

#### Transitions
- **→ sync** (hand-off)
  - Recommended next step when warnings or critical issues motivate updating delta specs or running sync before archive. Verify itself does not invoke sync.
  - **Citations**: `docs/workflows.md:224-232`, `docs/commands.md:375-383`
  - **Inference?** Yes — evidence chain: Verify is described as the optional gate before archive ("verify ──► archive" in `workflows.md:227-232` and "Run before archiving to catch mismatches early" in `commands.md:378`). Sync sits between them as an optional spec-merging step. The framework does not codify a verify→sync hand-off in CLI/skill code, hence inference.
- **→ archive** (hand-off)
  - Advisory pass-through: verify reports "Ready to archive: Yes (with warnings)" and the user decides whether to archive. Verify never blocks archive.
  - **Citations**: `docs/workflows.md:237-278`, `docs/commands.md:375-383`
  - **Inference?** No.

#### Framework Silent On
none.

### Stage 5: sync

- **Position**: 4 (optional in core profile; archive runs sync assessment regardless)

#### Expected Behavior
Agent-driven merge of delta specs from `openspec/changes/<name>/specs/<capability>/spec.md` into the canonical `openspec/specs/<capability>/spec.md`. The agent reads both files and applies `ADDED` (append, or implicit `MODIFIED` if the requirement already exists), `MODIFIED` (locate requirement, apply partial updates while preserving unmentioned scenarios), `REMOVED` (delete the requirement block), and `RENAMED` (FROM/TO) sections. Explicitly framed as "intelligent merging" and "idempotent — running twice should give same result". Sync is optional in the core profile ("Most users will never need to call this directly — archive prompts if needed") and the change remains active afterwards.

- **Citations**: `src/core/templates/workflows/sync-specs.ts:13-139`, `docs/commands.md:386-440`, `docs/concepts.md:634-687`
- **Inference?** No.

#### Artifacts
- **`openspec/changes/<name>/specs/<capability>/spec.md`** (consumed) — delta spec
  - **Citations**: `src/core/templates/workflows/sync-specs.ts:30-46`
  - **Inference?** No.
- **`openspec/specs/<capability>/spec.md`** (both) — source-of-truth spec, possibly newly created if capability did not exist
  - **Citations**: `src/core/templates/workflows/sync-specs.ts:47-79`
  - **Inference?** No.

#### Roles
- **agent** (agent) — intelligent merger; applies delta semantics, not programmatic copy-paste
  - **Citations**: `src/core/templates/workflows/sync-specs.ts:14-16`, `src/core/templates/workflows/sync-specs.ts:108-115`
  - **Inference?** No.
- **human** (human) — selects which change to sync via AskUserQuestion; sync explicitly forbids auto-selection
  - **Citations**: `src/core/templates/workflows/sync-specs.ts:21-28`
  - **Inference?** No.

#### Transitions
- **→ archive** (hand-off)
  - After sync the change remains active; the agent reports "The change remains active - archive when implementation is complete" and the user must run `/opsx:archive` separately. Sync does not auto-archive.
  - **Citations**: `src/core/templates/workflows/sync-specs.ts:118-131`, `docs/commands.md:419-440`
  - **Inference?** No.

#### Framework Silent On
none.

### Stage 6: archive

- **Position**: 5 (terminal)

#### Expected Behavior
Finalize the change by checking artifact and task completion, assessing delta-spec sync state, optionally running sync, and moving the change folder to `openspec/changes/archive/YYYY-MM-DD-<name>/` for audit history. Specifically: (1) prompt the user to choose a change (no auto-select); (2) run `openspec status --change <name> --json` and warn-but-not-block on incomplete artifacts; (3) parse `tasks.md` and warn-but-not-block on incomplete tasks; (4) compare each delta spec against the main spec, present a combined summary, and offer "Sync now (recommended)" / "Archive without syncing"; (5) `mkdir -p openspec/changes/archive` then `mv` the change directory under `YYYY-MM-DD-<name>`; if the target already exists, fail with rename guidance. Archive can succeed with warnings when artifacts or tasks are incomplete or sync was skipped.

- **Citations**: `src/core/templates/workflows/archive-change.ts:13-115`, `src/core/templates/workflows/archive-change.ts:236-268`, `docs/commands.md:443-490`, `docs/concepts.md:634-687`
- **Inference?** No.

#### Artifacts
- **`openspec/changes/archive/YYYY-MM-DD-<name>/`** (produced) — full change folder preserved with `.openspec.yaml` and all artifacts
  - **Citations**: `src/core/templates/workflows/archive-change.ts:70-94`, `docs/concepts.md:655-687`
  - **Inference?** No.
- **`openspec/specs/<capability>/spec.md`** (both) — produced/updated when archive triggers sync
  - **Citations**: `src/core/templates/workflows/archive-change.ts:54-67`, `docs/concepts.md:655-687`
  - **Inference?** No.
- **`openspec/changes/<name>/`** (consumed) — source folder is removed by `mv`
  - **Citations**: `src/core/templates/workflows/archive-change.ts:82-85`
  - **Inference?** No.
- **`openspec status --change <name> --json`** (consumed) — artifact completion warnings
  - **Citations**: `src/core/templates/workflows/archive-change.ts:29-40`
  - **Inference?** No.

#### Roles
- **agent** (agent) — runs archival, performs sync assessment, executes mv
  - **Citations**: `src/core/templates/workflows/archive-change.ts:13-115`
  - **Inference?** No.
- **human** (human) — selects change; confirms archive on warnings; chooses sync-now vs archive-without-syncing
  - **Citations**: `src/core/templates/workflows/archive-change.ts:19-50`, `src/core/templates/workflows/archive-change.ts:62-67`
  - **Inference?** No.

#### Transitions
- **→ (terminal)** (other)
  - Terminal stage of the encoded flow. The change folder moves to `openspec/changes/archive/YYYY-MM-DD-<name>/`, the source-of-truth `openspec/specs/` is updated with merged deltas, and the next change is started by re-entering at `/opsx:propose` ("Specs updated. Ready for the next feature."). The framework does not specify any post-archive stages (test, deploy, release, operate).
  - **Citations**: `src/core/templates/workflows/archive-change.ts:94-115`, `README.md:66-69`, `docs/concepts.md:634-687`
  - **Inference?** No.

#### Framework Silent On
none.

## Stages the Framework Does Not Specify

- **test (automated test execution as a delivery stage)** — `src/core/profiles.ts:19-31` (absent from `ALL_WORKFLOWS`), `schemas/spec-driven/schema.yaml:1-153` (absent from artifacts/apply), `docs/workflows.md:431-447` (absent from workflow patterns table), `src/core/templates/workflows/apply-change.ts:299-308` (only "runs tests as needed" inside an apply task, not as a stage).
- **deploy / release** — `src/core/profiles.ts:19-31`, `schemas/spec-driven/schema.yaml:1-153`, `docs/workflows.md:431-447`, `docs/commands.md:9-30`.
- **operate / run / monitor** — `src/core/profiles.ts:19-31`, `docs/concepts.md:689-728`, `schemas/spec-driven/schema.yaml:1-153`.
- **incident response / on-call** — `src/core/profiles.ts:19-31`, `schemas/spec-driven/schema.yaml:1-153`, `docs/commands.md:9-30`.
- **review / approval (human PR review or spec sign-off as a mandatory gate)** — `schemas/spec-driven/schema.yaml:1-153`, `src/core/templates/workflows/archive-change.ts:108-115` (archive only warns; never blocks), `docs/concepts.md:565-586` ("Dependencies are enablers, not gates").
- **code review / merge to main branch (VCS workflow integration)** — `src/core/profiles.ts:19-31`, `schemas/spec-driven/schema.yaml:1-153`, `docs/workflows.md:431-447`.
- **rollback / production-failure handling** — `schemas/spec-driven/schema.yaml:1-153`, `src/core/profiles.ts:19-31`.
- **onboard** — offered as an expanded-profile teaching loop, not a delivery stage; cycles through propose→apply→archive on a small task. `src/core/templates/workflows/onboard.ts:20-66`, `src/core/profiles.ts:10-31`.
- **bulk-archive** — multi-change finalization variant of archive in the expanded profile, not a separate delivery stage. `src/core/templates/workflows/bulk-archive-change.ts:13-80`, `src/core/profiles.ts:10-31`.

## Caveats

- Two profiles ship side-by-side and both are first-class. The full reconstruction takes the canonical sequence from the default core profile (`CORE_WORKFLOWS = ['propose', 'explore', 'apply', 'sync', 'archive']` in `src/core/profiles.ts:14`) and folds the expanded-profile variants in as alternative names within each stage: `/opsx:new` + `/opsx:continue` + `/opsx:ff` fan out propose; `/opsx:verify` is the optional pre-archive checkpoint; `/opsx:bulk-archive` is a multi-change variant of archive; `/opsx:onboard` is a teaching loop, not a delivery stage. README states "OPSX is now the standard workflow", so OPSX command names anchor the flow.
- Stage progression is intentionally advisory at the process layer, even though the artifact format and the JSON contract are rigid. "Dependencies are enablers, not gates" (`docs/concepts.md:586`); `/opsx:verify` is non-blocking on archive (`src/core/templates/workflows/archive-change.ts:108-110`, `docs/workflows.md:277`); `/opsx:archive` only warns on incomplete artifacts/tasks (`src/core/templates/workflows/archive-change.ts:36-50`). The only structurally enforced transition is the soft "all required artifacts must exist" enablement gate from propose → apply, surfaced via `applyRequires`/`missingArtifacts` in `openspec instructions apply --json`.
- Workspace-level commands (workspace setup / list / link / relink / doctor / open and the planned workspace apply / verify / archive) are explicitly preview / under active development per `docs/concepts.md:52-54` ("Workspace support is under active development and is not ready for use yet. Do not build external automation, integrations, or long-lived workflows on top of workspace behavior"); `WORKSPACE_REIMPLEMENTATION_DIRECTION.md` and `openspec-parallel-merge-plan.md` document the in-progress redirection. They are intentionally excluded from the encoded delivery flow.
- OpenSpec is silent on test execution, deploy/release, operate/run, incident response, rollback, and code review/merge as delivery stages — none appear in `CORE_WORKFLOWS` or `ALL_WORKFLOWS` (`src/core/profiles.ts:14-31`), in the spec-driven schema's artifacts or apply block (`schemas/spec-driven/schema.yaml:1-153`), or in the workflow patterns table (`docs/workflows.md:431-447`). Apply mentions "runs tests as needed" (`src/core/templates/workflows/apply-change.ts:299-308`) but only as an in-task action, not a stage.
- Apply is the only stage that produces production code; `tasks.md` is its single source of truth for progress (parsed by `openspec instructions apply` at `src/commands/workflow/instructions.ts:218-239` and `286-298`). Tasks not formatted as `- [ ] X.Y` are silently untracked (`schemas/spec-driven/schema.yaml:120-122`).
- Spec/specs/sync semantics are agent-driven, not programmatic: "unlike programmatic merging, you can apply partial updates" (`src/core/templates/workflows/sync-specs.ts:108-115`) and merge correctness depends on the agent honoring delta semantics. `openspec-parallel-merge-plan.md` identifies this as a known data-loss surface for parallel deltas — relevant to bulk-archive and to any sync invocation across overlapping capabilities.
- Local-only run; no outbound consents requested or granted.
- The supplementary structural report at `../knowledge-base/frameworks/open-spec.md` was used as background context but every primary citation in the encoded delivery flow comes from the OpenSpec clone itself.
