# Interception: Preflight Environmental Routing (9-Field JSON At Step 1)

## Metadata
- **Framework**: PRD-Taskmaster v3.0.0
- **Type**: attention-director
- **Target Failure Mode**: Agent skipping environmental detection and immediately producing artifacts based on the user's stated intent — missing prior PRDs, missing crash state, missing taskmaster, missing host CLAUDE.md
- **Delivery Mechanism**: prompt-text + structural-constraint (`script.py preflight` invocation as Step 1)
- **Date Cataloged**: 2026-05-07

## Source Evidence

- **File**: `prd-taskmaster/SKILL.md`
- **Lines**: 44-58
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

- **File**: `prd-taskmaster/script.py`
- **Lines**: 110-164
- **Quote** (function signature + emit):
> def cmd_preflight(args: argparse.Namespace) -> None:
>     """Detect environment: .taskmaster, PRD, task count, taskmaster method, CLAUDE.md, crash state."""
>     ...
>     emit({
>         "ok": True,
>         "has_taskmaster": has_taskmaster,
>         "prd_path": prd_path,
>         "task_count": task_count,
>         "tasks_completed": tasks_completed,
>         "tasks_pending": tasks_pending,
>         "taskmaster_method": tm_method["method"],
>         "has_claude_md": has_claude_md,
>         "has_crash_state": crash_state.get("has_incomplete", False),
>         "crash_state": crash_state if crash_state.get("has_incomplete") else None,
>     })

## The Interception

### Trigger
Always-on at workflow entry. Step 1 is the literal first instruction in the workflow. The agent cannot reach Step 2 without invoking `script.py preflight` (the priority-override `script-json-as-source-of-truth` makes the JSON the ground truth for Steps 2, 3, 5, 7, 10.5).

### Redirect
The agent is redirected from "What does the user want?" to "What does the environment look like?". The 9 returned fields each correspond to a distinct downstream routing decision:
- `has_taskmaster` → Step 5 (initialize or skip)
- `prd_path`, `task_count` → Step 2 (existing-PRD detection)
- `tasks_completed`, `tasks_pending` → execution-mode resume logic
- `taskmaster_method` → Step 3 hard gate
- `has_claude_md` → Step 10.5 idempotency check
- `has_crash_state`, `crash_state` → Step 1's resume sub-flow

The interception forces the agent to consider *every routing dimension* before any artifact-producing work begins.

### Mechanism
- **First-step positioning**: by being literally Step 1, the preflight call is unavoidable in any execution of the workflow. There is no path that begins elsewhere.
- **JSON envelope with named fields**: the agent's attention is directed to specific keys, not to free-form interpretation.
- **Single-call coverage**: nine concerns checked in one invocation — minimises the chance of partial detection.
- **Crash-state branch**: the only inline conditional in Step 1 is the `has_crash_state` handler — surfacing recovery as a first-class concern alongside detection.

This is **forced-consultation-of-state-before-action**, the canonical attention-director shape.

## Failure Mode Analysis

### What Goes Wrong Without This
Without preflight, an LLM would respond to "make me a PRD" by jumping to template generation:
- Missing existing PRD → overwrite without backup
- Missing crash state → reset progress, lose work
- Missing taskmaster check → run partway and fail at Step 8
- Missing CLAUDE.md → overwrite user customisation
- Missing task counts → request task generation that conflicts with existing tasks

The PRD-generation prompt is *salient*; the environmental concerns are *invisible-by-default*. Without the attention director, the agent privileges the salient request and silently violates the others.

### How Common Is This Failure
Universal among LLM agents without explicit pre-flight discipline. The behaviour is so pervasive that nearly every mature agentic framework now includes some form of environmental detection at workflow start (BMAD config-and-context-loading, Spec Kit Constitution check, Claude Code memory file selection).

### Model Specificity
General. The interception works because it removes the choice — even a model with weak self-monitoring will follow Step 1 if the workflow is structured as numbered sequential steps. The codification's emphasis on "**Then proceed to Step N**" markers reinforces sequential execution.

## Layering

### Layer Depth
**Foundational first-order**. This is the "session-start hook" of the framework — every other downstream interception depends on the JSON values it produces. It is the load-bearing entry-point.

### Related Interceptions
- `prd-taskmaster--priority-override--script-json-as-source-of-truth` — establishes that the JSON is binding
- `prd-taskmaster--behavioral-guardrail--no-proceeding-without-taskmaster` — consumes `taskmaster_method`
- `prd-taskmaster--behavioral-guardrail--preserve-existing-claude-md` — consumes `has_claude_md`
- `prd-taskmaster--failure-mode-countermeasure--crash-state-resume-detection` — consumes `has_crash_state`/`crash_state`

### Guards Pattern
- `pipeline` organizational pattern — Step 1 is the canonical entry
- `context-injection` organizational pattern — preflight injects state into the agent's context
- `read-before-write` behavioral pattern — environmental state is "read" before any artifact is written

### Based On Assumption
- `prd-taskmaster--llm-behavior--salience-bias-on-user-request` — agents privilege the user request over environmental concerns
- `prd-taskmaster--agent-capability--platform-capability-bash` — the agent has Bash to invoke `script.py`
- `prd-taskmaster--threat-model--environment-adversarial-stale-state` — the framework anticipates stale state from prior sessions

## Effectiveness

### Evidence of Effectiveness
- **Single source of truth**: every routing field comes from one call, eliminating disagreement between different detection mechanisms.
- **Survives codification**: the v2.0 → v3.0 transition strengthened this — v2.0 had multiple detection blocks across multiple steps; v3.0 consolidated them into preflight.
- **JSON shape is documented in-prompt** (line 50): the agent has the schema in front of it.
- **Crash-state path is inline** (lines 52-56): not deferred to "if you encounter a crash state somewhere later".

### Potential Weaknesses
- **Stale-after-call**: filesystem changes between preflight and downstream steps are not re-detected unless the workflow loops back.
- **Substring-based MCP detection**: `_detect_taskmaster_method` matches on `"task-master"` substring in MCP server names — false positives possible (analysed in `behavioral-guardrail--no-proceeding-without-taskmaster`).
- **PRD discovery falls back to glob**: if `.taskmaster/docs/prd.md` is absent, the script picks the first `.md` in `.taskmaster/docs/` — this could route Step 2 to an unrelated document (e.g. `architecture.md`).
- **No file-mtime check**: a stale `.taskmaster/state/execution-state.json` from months ago will register as a crash state even if the project has moved on. There is no freshness threshold.
- **Single-call atomicity not guaranteed**: between reading the filesystem fields, state could change; the JSON snapshot is not consistency-guaranteed.

### Comparable Approaches
- BMAD's `attention-director--mandatory-config-and-context-loading` — same shape, different artifact.
- OpenSpec's `openspec status --json` — same JSON-CLI contract.
- Spec Kit's Constitution-load-at-start — different artifact (markdown vs JSON) but same role.
- Claude Code's memory-file pre-flight selection — similar idea applied to memory files.
- This framework's preflight is *more compact* than BMAD's (single command vs multi-file load) and *more comprehensive* than OpenSpec's (9 fields vs status-only).
