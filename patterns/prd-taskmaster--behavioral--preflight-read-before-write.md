# Pattern: Preflight Read-Before-Write

## Metadata
- **Framework**: PRD-Taskmaster (v3.0.0)
- **Domain**: behavioral
- **Pattern Type**: read-before-write
- **Rigidity**: mandatory
- **Date Cataloged**: 2026-05-07

## Source Evidence

### Primary Source
- **File**: `prd-taskmaster/SKILL.md`
- **Lines**: 44–58
- **Quote**:
> ### Step 1: Preflight & Resume Detection
>
> ```bash
> python3 ~/.claude/skills/prd-taskmaster/script.py preflight
> ```
>
> Returns JSON: `has_taskmaster`, `prd_path`, `task_count`, `tasks_completed`, `tasks_pending`, `taskmaster_method`, `has_claude_md`, `has_crash_state`, `crash_state`.
>
> **If `has_crash_state` is true**: Present resume options to user:
> 1. Continue from last subtask
> 2. Restart current task
> 3. Resume from last checkpoint
> 4. Start fresh
>
> **Then proceed to Step 2.**

### Additional Occurrences
- `prd-taskmaster/script.py:110–164` — `cmd_preflight` is the single function that reads filesystem state, taskmaster method (MCP/CLI/none), CLAUDE.md presence, and crash state, returning all of it as one JSON envelope.
- `prd-taskmaster/SKILL.md:64` — Step 2 explicitly references preflight output: "Use preflight JSON: if `prd_path` is not null and `task_count > 0`...".
- `prd-taskmaster/SKILL.md:78` — Step 3: "Use preflight JSON field `taskmaster_method`...".
- `prd-taskmaster/SKILL.md:120` — Step 5: "Only if `.taskmaster/` doesn't exist (check preflight `has_taskmaster`)."
- `prd-taskmaster/SKILL.md:217` — Step 10.5: "Pre-check: Use Glob to check if `./CLAUDE.md` exists. If it exists, skip." — local read-before-write at a single step.

## Pattern Description

The agent's first mandatory action is to call `script.py preflight`, which scans the local filesystem and returns a single JSON envelope describing the project's complete state along nine axes (taskmaster directory, PRD path, task counts, taskmaster method, CLAUDE.md presence, crash state, etc.). All subsequent steps in the 12-step pipeline reference fields of this envelope rather than re-probing state.

The pattern is "read everything once, structurally, before deciding anything." There is no agent reasoning that precedes preflight — even the question of whether the agent is in a fresh-project, mid-project, or crashed-mid-task scenario is answered by preflight.

A second narrower instance appears at Step 10.5: before generating `CLAUDE.md`, the agent must `Glob` to check if `./CLAUDE.md` already exists, and **skip** if it does. This is read-before-write at a single decision point — preserve user customization by checking first.

Together they implement the framework's overall stance: writes are gated on prior reads, and the prior reads are concentrated into a single up-front query rather than scattered probes.

## Underlying Theory

The framework's belief is that LLMs frequently act on stale or fabricated assumptions about local state — they assume the project is greenfield when it isn't, assume taskmaster is installed when it isn't, or overwrite user customization in CLAUDE.md without checking. Each of these failure modes produces irreversible damage that cannot be detected from the agent's later output.

The structural defense is to refuse to act before reading. Concentrating the read into a single preflight call has secondary benefits:

- The agent is forced to *consult ground truth* rather than trust the user's claim ("I'm starting a new project"). The user might be wrong; the filesystem isn't.
- The JSON envelope structure forces all relevant state into one consultation, eliminating the failure mode where the agent reads some state but skips other state.
- Subsequent steps reference fields by name (`prd_path`, `taskmaster_method`, `has_crash_state`), making the dependency between read and decision auditable.

The pattern is a generalization of the "read the README before editing" injunction, scaled to encompass the entire project state and applied at the start of *every session*, not just every project.

## Mechanism

### Structure
1. Agent enters skill (triggered by user mention of PRD / taskmaster / etc.).
2. Agent's first action: `python3 ~/.claude/skills/prd-taskmaster/script.py preflight`.
3. Agent receives JSON envelope.
4. Agent does NOT generate, write, or modify anything until envelope is parsed.
5. Subsequent steps (2–12) reference envelope fields by name.
6. Step 10.5 has a **secondary read-before-write**: `Glob` for `./CLAUDE.md` before deciding whether to write.

### Enforcement
- **Prompt-level**: Step 1 is the first action of the skill; the heading and "Then proceed to Step 2" position make it mandatory.
- **Structural**: every subsequent step that needs state references a preflight field by name, so the agent cannot skip preflight without leaving downstream references unresolved.
- **No alternative path**: there is no "if you already know the state, skip preflight" branch; the framework treats agent self-knowledge of state as untrustworthy.

### Variations
- **Crash branch**: if `has_crash_state` is true, the linear pipeline branches early into a 4-option resume menu before continuing.
- **Existing PRD branch**: `prd_path` non-null and `task_count > 0` routes to the 4-mode existing-PRD fan-out (execute / update / replace / review).
- **Step 10.5 micro-instance**: a smaller read-before-write at a single write-point. Glob is the read; CLAUDE.md generation is the conditional write.

## Cross-References

### Relies On Assumptions
- `prd-taskmaster--agent-capability--script-py-available` (expected): the preflight script can be invoked.
- `prd-taskmaster--agent-capability--shell-available` (expected): `Bash` tool can run python3 scripts.
- `prd-taskmaster--llm-behavior--will-call-tools-vs-confabulate` (expected): the agent will actually call preflight rather than guessing the state.

### Protected By Interceptions
- "No proceeding without taskmaster detected" (Step 3) — the gate is *armed by* preflight's `taskmaster_method` field. Without preflight, the gate has no input.
- Step 10.5's Glob check is itself an interception against the failure mode "overwrite user customization."

### Composes With Patterns
- `prd-taskmaster--organizational--context-injection-preflight-and-claude-md` — the organizational pattern that uses preflight as a context-injection mechanism at session start.
- `prd-taskmaster--cognitive--sequential-twelve-step-reasoning` — preflight is Step 1, the entry point.
- `prd-taskmaster--behavioral--recovery-via-crash-resume` — preflight surfaces crash state as part of the same envelope.

### Instances Across Frameworks
- **BMAD**: each story file's frontmatter is read before any sprint action; conceptually similar.
- **OpenSpec**: `openspec status --change "<name>" --json` is the canonical preflight equivalent — invoked at the top of every workflow file (`open-spec--cognitive--cli-mediated-ground-truth`). PRD-Taskmaster is a single-call equivalent; OpenSpec re-queries throughout.
- **Spec Kit**: prerequisite scripts (`--require-tasks`, etc.) play this role at slash-command boundaries.
- **Claude Code**: system reminders inject session-start state; less explicit single-call surface.

### Theory Linkage
Implements an **externalization-theory** position toward `prosthetic-cognition`: project state is canonicalized in the filesystem and the JSON envelope is its accessor. The agent does not maintain a mental model of state; it consults the script.

Also serves **error-theory**: treats "agent fabricates project state" as a primary failure mode and structurally precludes it.

## Economic Attributes
- **Cost Tier**: low — one shell call per session entry.
- **When to Skip**: never; the framework provides no skip path. The codified version (`SKILL.md`) elides the persuasion language ("CRITICAL: do this first") that the pre-codify version had, betting that step ordering alone enforces compliance.
- **Tradeoff**: a small fixed startup cost in exchange for state correctness and crash-recovery capability.
