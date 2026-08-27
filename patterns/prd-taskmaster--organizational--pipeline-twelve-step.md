# Pattern: Twelve-Step Pipeline

## Metadata
- **Framework**: PRD-Taskmaster (v3.0.0)
- **Domain**: organizational
- **Pattern Type**: pipeline
- **Rigidity**: mandatory
- **Date Cataloged**: 2026-05-07

## Source Evidence

### Primary Source
- **File**: `prd-taskmaster/SKILL.md`
- **Lines**: 42–256
- **Quote**:
> ## Workflow (12 Steps)
>
> ### Step 1: Preflight & Resume Detection
> [...]
> ### Step 12: Summary & Start
>
> **If Handoff**: Display PRD location, task counts, key requirements, validation score, task phases, user test checkpoints, and TaskMaster commands. Then exit skill.
>
> **If Autonomous**: Display same summary plus execution mode, then begin execution using the selected mode's rules.

### Additional Occurrences
- `prd-taskmaster/SKILL.md.pre-codify:1–600` — pre-codify version had ~13 explicit steps (Step 0 was a separate detection step now folded into preflight).
- `prd-taskmaster/script.py:cmd_*` — the script subcommand list mirrors the pipeline: preflight, detect-taskmaster, load-template, validate-prd, calc-tasks, gen-test-tasks, gen-scripts, init-taskmaster, log-progress, backup-prd, read-state.
- `prd-taskmaster/script.py:719–1075` — the script's argparse subparsers list each subcommand, mirroring the pipeline at the CLI level.

## Pattern Description

The framework organizes the entire PRD-authoring-and-handoff workflow as a **12-step linear pipeline** with explicit gates between steps. Each step has:

- A numbered heading (`### Step N: <name>`).
- A primary action (script call or AskUserQuestion).
- A typed output that downstream steps consume.
- An explicit terminator ("Then proceed to Step N", "skip to Step 11", or a hard block).

The 12 steps in order:

1. **Preflight & Resume Detection** — read project state.
2. **Detect Existing PRD** — 4-way fan-out.
3. **Detect Taskmaster** — hard gate.
4. **Discovery Questions** — four-bucket decomposition.
5. **Initialize Taskmaster** — conditional setup.
6. **Generate PRD** — artifact creation.
7. **Validate PRD Quality** — review gate (NEEDS_WORK threshold).
8. **Parse & Expand Tasks** — Taskmaster handoff.
9. **Insert User Test Tasks** — checkpoint cadence injection.
10. **Setup Tracking Scripts** — runtime materialization.
10.5. **Generate CLAUDE.md** — context injection.
11. **Choose Next Action** — execution-mode fan-out.
12. **Summary & Start** — terminal step.

The pipeline has three convergence points (Step 6 receives both new-PRD and update-PRD branches; Step 11 receives both fresh-flow and existing-PRD-execute branches; the four execution modes diverge from Step 11 but are governed by the same execution-mode rules section).

The 12 steps map onto a tripartite phase structure:
- **Pre-PRD discovery (1–5)**: detect, gather, set up.
- **PRD authoring + validation (6–7)**: create the artifact and grade it.
- **Task generation + execution scaffolding (8–12)**: hand off to Taskmaster, inject runtime, choose mode.

## Underlying Theory

The framework's belief is that PRD generation is a sufficiently structured problem to support a fixed pipeline rather than an open-ended workflow. Three sub-beliefs:

1. **Order matters**: detection must precede generation; validation must precede handoff; runtime scaffolding must precede execution. Reversing any of these creates concrete failure modes (e.g. handing a NEEDS_WORK PRD to Taskmaster produces low-quality task breakdowns).

2. **Determinism reduces variance**: by fixing the step sequence and the per-step actions, the framework eliminates LLM variance in workflow design. The agent doesn't decide what to do next; the pipeline does.

3. **Numbering is more durable than naming**: pre-codify version included additional persuasion language ("FIRST ACTION", "CRITICAL", "DO NOT skip"); codified version preserved only the numbered structure. The framework empirically retained numbering as the load-bearing affordance.

The pipeline also encodes a quality theory: the artifacts before Step 8 (PRD, validation grade) must be complete before downstream artifacts (task list, runtime scripts, CLAUDE.md) are created. This is a form of artifact-cascade where each layer narrows the next.

The single half-step (10.5) is itself informative: the CLAUDE.md injection was added late in the framework's evolution and slotted in without renumbering — preserving the numbering convention's contract that step N produces input for step N+1.

## Mechanism

### Structure
- **Step header convention**: `### Step N: <name>` for every step.
- **Step body convention**: prose describing trigger condition, primary action, conditional branches, terminator.
- **Terminator types**:
  - **Linear**: "Then proceed to Step N+1" (default).
  - **Skip**: "skip to Step 11" (existing-PRD execute branch).
  - **Block**: "No proceeding without taskmaster detected" (Step 3 hard gate).
  - **Exit**: Step 12 ("exit skill" or "begin execution").
- **Gate types**:
  - **Detection-driven** (Step 3 taskmaster, Step 5 has_taskmaster): preflight JSON drives.
  - **Quality-driven** (Step 7 grade): validate-prd output drives.
  - **User-driven** (Step 2 existing-PRD, Step 11 mode): AskUserQuestion drives.

### Enforcement
- **Step ordering** in `SKILL.md` is the primary enforcement: the agent reads top-to-bottom.
- **Script subcommands map 1-to-1** with steps where deterministic operations are involved, so skipping a step leaves a script call un-invoked, which is observable.
- **Convergence points are named by step number**: existing-PRD branches rejoin at Step 6 or skip to Step 11; the agent cannot rejoin at an unspecified location.
- **No formal validation that all steps ran**: the framework relies on instruction fidelity and the script call sequence as soft proof.

### Variations
- **Existing-PRD execute branch**: Steps 1, 2, 11, 12 only — bypasses authoring entirely.
- **Existing-PRD update/replace branch**: rejoins at Step 6 after backup.
- **Existing-PRD review branch**: terminates at Step 2 ("display summary, then exit").
- **Crash-resume branch**: from Step 1 directly into the 4-option resume menu, then resumes execution mid-pipeline (typically post-Step 12).

## Cross-References

### Relies On Assumptions
- `prd-taskmaster--llm-behavior--instruction-fidelity-numbered-steps` (expected): numbered headings are read as authoritative.
- `prd-taskmaster--agent-capability--script-py-available` (expected): every step's deterministic operation is reachable.
- `prd-taskmaster--development-workflow--prd-pipeline-stable` (expected): PRD generation is a well-enough understood problem that a fixed pipeline applies.

### Protected By Interceptions
- "No proceeding without taskmaster detected" — `behavioral-guardrail` at Step 3.
- "If grade is NEEDS_WORK, strongly recommend fixing" — `attention-director` at Step 7.
- "Pre-check: Use Glob to check if `./CLAUDE.md` exists. If it exists, skip" — `behavioral-guardrail` at Step 10.5.

### Composes With Patterns
- `prd-taskmaster--cognitive--sequential-twelve-step-reasoning` — the cognitive realization of this organizational pattern.
- `prd-taskmaster--organizational--review-gate-validate-prd` — Step 7 is the canonical gate.
- `prd-taskmaster--organizational--fan-out-fan-in-execution-modes` — Step 11 is the canonical fan-out.
- `prd-taskmaster--organizational--artifact-cascade-prd-to-tasks` — Steps 6 → 7 → 8 → 9 → 10 form the artifact cascade.

### Instances Across Frameworks
- **Spec Kit**: `/specify → /plan → /tasks → /implement` is a 4-step pipeline at slash-command granularity.
- **BMAD**: 4-phase lifecycle pipeline (`bmad--organizational--four-phase-lifecycle-pipeline`); coarser-grained.
- **OpenSpec**: workflow files (apply-change, propose, ff-change, archive-change) define multiple pipelines, not one master pipeline.
- **Claude Code**: no master pipeline; tool-driven rather than step-driven.

### Theory Linkage
Implements a **compliance-theory** position toward `structure-based`: the agent's forward motion is gated by structural conditions (script outputs, fan-out choices) rather than by self-discipline. The codification diff is a record of the framework moving along this spectrum (persuasion language compressed out, numbered structure preserved).

Also implements a **specification-theory** position toward `formal-translation`: a fixed pipeline maps user intent through fixed transformations (discovery → PRD → task list → execution).

## Economic Attributes
- **Cost Tier**: medium — 12 steps with several user roundtrips and multiple script invocations. The codification compression (4× SKILL.md reduction) was partly an explicit cost optimization.
- **When to Skip**: branches exist (existing-PRD execute skips most of the pipeline) but no full skip is allowed for fresh PRDs.
- **Tradeoff**: workflow inflexibility in exchange for variance reduction. The framework cannot adapt the pipeline to unusual project shapes; the existing-PRD fan-out is the only escape valve.
