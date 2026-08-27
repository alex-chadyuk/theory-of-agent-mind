# Pattern: Sequential Twelve-Step Reasoning

## Metadata
- **Framework**: PRD-Taskmaster (v3.0.0)
- **Domain**: cognitive
- **Pattern Type**: sequential-reasoning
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
> **Then proceed to Step 2.**
>
> ### Step 2: Detect Existing PRD
> [...]
> **If no PRD found**: Proceed to Step 3.
>
> ### Step 3: Detect Taskmaster
> [...]
> **No proceeding without taskmaster detected.**

### Additional Occurrences
- `prd-taskmaster/SKILL.md` Step 1–12: every step is a numbered heading and most end with "Then proceed to Step N" or a hard gate ("No proceeding without...").
- `prd-taskmaster/SKILL.md.pre-codify:1–600` — the pre-codify version was a 13-step workflow (Step 0 was an explicit "Detect existing project" pre-step, since merged into preflight). Step numbering is preserved across versions.
- `prd-taskmaster/script.py` — every step has a corresponding `cmd_*` subcommand (preflight, detect-taskmaster, load-template, validate-prd, calc-tasks, gen-test-tasks, gen-scripts, init-taskmaster, log-progress, backup-prd, read-state). The script *structure* mirrors the prompt structure.

## Pattern Description

The agent's reasoning is constrained to a **12-step linear pipeline** with explicit "Then proceed to Step N" terminators. Each step has a deterministic entry condition (preflight JSON field, prior-step output, AskUserQuestion answer) and a single legal exit (the next step, a fan-out branch, or a hard block). The agent is never asked to "decide what to do next" — the next step is always nameable.

The 12 steps in order:
1. Preflight & resume detection
2. Detect existing PRD (4-way fan-out)
3. Detect taskmaster (hard gate)
4. Discovery questions (four-bucket decomposition)
5. Initialize taskmaster (conditional)
6. Generate PRD
7. Validate PRD quality (grade gate)
8. Parse & expand tasks
9. Insert USER-TEST tasks
10. Setup tracking scripts
10.5. Generate CLAUDE.md (conditional, gated by Glob check)
11. Choose next action (4-mode fan-out)
12. Summary & start

Steps are numbered, not named — numbering is the primary load-bearing affordance. The agent reads its position by step number, not by inferred state.

## Underlying Theory

The framework's theory of agent failure (`SKILL.md.pre-codify` shows this most clearly) is that LLMs *skip ahead* when they think they know what comes next, *backtrack* when intermediate output looks promising, or *meander* when given open-ended task lists. Numbered linear steps eliminate all three: the only legal forward move is the next number, and intermediate output is bounded to the step it serves.

The 12-step ordering also encodes a quality theory: planning artifacts (Steps 1–7) must be complete and graded before execution scaffolding (Steps 8–10) is created, which must be complete before execution mode is chosen (Step 11). Bypass paths exist (existing-PRD → execute), but they reuse the same numbered targets — Step 11 is the convergence point.

Compared to a tree-shaped or graph-shaped workflow, the linear pipeline sacrifices flexibility for traceability: any agent action is locatable on the pipeline.

## Mechanism

### Structure
- Each step has: a heading (`### Step N: <name>`), a primary script call or AskUserQuestion, a JSON-output-driven branch description, and an explicit terminator.
- Terminators come in three forms:
  - **Continuation** ("Then proceed to Step N") — the default linear exit.
  - **Conditional skip** ("If existing PRD found, skip to Step 11") — the only legal non-linear forward jumps, named by step number.
  - **Hard gate** ("No proceeding without taskmaster detected") — refuses any forward motion.

### Enforcement
- Prompt-level: "Then proceed to Step N" appears at every step boundary.
- Script-level: `cmd_preflight` returns the state machine's current cursor (`has_taskmaster`, `prd_path`, `task_count`, `has_crash_state`); the agent cannot self-locate on the pipeline without consulting the script.
- Codification artifact: the v2.0 (pre-codify) version uses prose like "FIRST ACTION", "THEN", "CRITICAL: do NOT proceed until..." (compliance via persuasion). The v3.0 codified version replaces these with bare numeric continuations (compliance via structure). Step numbering survived; persuasion did not.

### Variations
- **Step 10.5** is a half-numbered step (`SKILL.md:215`), reflecting late insertion into the pipeline. It is gated by a Glob existence check rather than fitting the standard preflight-driven pattern.
- **Step 2's existing-PRD branch** can fan-out to 4 sub-paths (execute / update / replace / review); only "execute" jumps forward (to Step 11), the others rejoin at Step 6.
- **Step 11's mode fan-out** terminates the pipeline four different ways (Sequential / Parallel / Full / Manual), each with its own execution-rules subsection — the pipeline ends, but execution discipline continues.

## Cross-References

### Relies On Assumptions
- `prd-taskmaster--llm-behavior--instruction-fidelity-numbered-steps` (expected): the LLM follows numbered headings as authoritative state markers.
- `prd-taskmaster--agent-capability--script-py-available` (expected): each step's deterministic operations are owned by `script.py`, presumed reachable.

### Protected By Interceptions
- "No proceeding without taskmaster detected" (Step 3) — `behavioral-guardrail` interception preventing forward motion.
- "If grade is NEEDS_WORK, strongly recommend fixing before proceeding" (Step 7) — `attention-director` interception forcing reconsideration before forward motion.
- "Pre-check: Use Glob to check if `./CLAUDE.md` exists. If it exists, skip" (Step 10.5) — `behavioral-guardrail` against overwriting user customization.

### Composes With Patterns
- `prd-taskmaster--organizational--pipeline-twelve-step` — the organizational counterpart to this cognitive pattern.
- `prd-taskmaster--cognitive--four-bucket-discovery-decomposition` — Step 4 inside the pipeline.
- `prd-taskmaster--organizational--review-gate-validate-prd` — Step 7 inside the pipeline.

### Instances Across Frameworks
- **Spec Kit**: `/specify → /plan → /tasks → /implement` is a comparable linear pipeline, but uses slash commands rather than numbered steps.
- **BMAD**: step-file architecture also enforces sequential reasoning, but with frontmatter `stepsCompleted` rather than ordinal numbers in prose.
- **OpenSpec**: workflow files (`apply-change.ts`, `propose.ts`) are sequenced but use CLI-mediated state instead of step numbers.

### Theory Linkage
Implements a **compliance-theory** position toward `structure-based`: forward motion is gated by structural conditions (preflight JSON, taskmaster presence) rather than by persuasion ("CRITICAL: don't skip"). The codification diff (v2.0 → v3.0) is a recorded shift along this spectrum: persuasion compressed out, structure preserved.
