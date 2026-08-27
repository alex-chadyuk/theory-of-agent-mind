# Interception: No Proceeding Without Taskmaster Detected

## Metadata
- **Framework**: PRD-Taskmaster v3.0.0
- **Type**: behavioral-guardrail
- **Target Failure Mode**: Agent attempts to generate tasks (or simulate Taskmaster) without the Taskmaster MCP/CLI present, producing freeform task lists that the framework treats as an anti-pattern
- **Delivery Mechanism**: prompt-text + structural-constraint (preflight JSON output)
- **Date Cataloged**: 2026-05-07

## Source Evidence

- **File**: `prd-taskmaster/SKILL.md`
- **Lines**: 76-85
- **Quote**:
> ### Step 3: Detect Taskmaster
>
> Use preflight JSON field `taskmaster_method`: `mcp`, `cli`, or `none`.
>
> **If `none`**: Block and show installation instructions:
> - Option 1 (recommended): Install MCP Task-Master-AI
> - Option 2: `npm install -g task-master-ai`
> - Wait for user to install and confirm, then re-run: `script.py detect-taskmaster`
>
> **No proceeding without taskmaster detected.**

- **File**: `prd-taskmaster/SKILL.md.pre-codify`
- **Lines**: 237, 286
- **Quote**:
> ### Step 3: Detect Taskmaster (MANDATORY - Blocks if Missing)
> **CRITICAL**: Must detect taskmaster BEFORE proceeding with PRD generation.
> ...
> **NO PROCEEDING WITHOUT TASKMASTER DETECTED**

- **File**: `prd-taskmaster/SKILL.md`
- **Lines**: 35
- **Quote**:
> - **Taskmaster Required**: Blocks if not detected

## The Interception

### Trigger
Activated unconditionally at Step 3 of every workflow run. The `script.py preflight` command emits `taskmaster_method` as one of `mcp`, `cli`, or `none`. The string `none` is a hard sentinel for the agent.

### Redirect
Instead of synthesising a task breakdown itself, the agent must (a) print installation instructions, (b) wait for the user to install Taskmaster, (c) re-run `script.py detect-taskmaster`, and (d) only then advance to Step 4. The interception substitutes "produce tasks" with "wait + re-detect + verify".

### Mechanism
Two-layer: a structural mechanism (the script returns ground truth, not the agent's recollection) and a prose mechanism (the imperative line "**No proceeding without taskmaster detected.**" appears as a final-word sentence in Step 3). The codified v3.0 dropped the `**CRITICAL**` and `MANDATORY` framing of v2.0 and replaced it with a curt sentence — this reflects the framework-wide codification shift from persuasion-based to structure-based compliance.

## Failure Mode Analysis

### What Goes Wrong Without This
The agent, upon being asked to "produce a PRD and tasks", would generate a markdown task list inline — bypassing Taskmaster's `parse-prd`, dependency expansion, research-mode enrichment, and `tasks.json` schema. The framework's downstream operations (`calc-tasks`, `gen-test-tasks`, `gen-scripts`, USER-TEST insertion every 5 tasks, `track-time.py`, `learn-accuracy.py`, `rollback.sh`) all key off the Taskmaster-managed `.taskmaster/tasks/tasks.json`. A freeform task list would silently break every downstream gate.

### How Common Is This Failure
Frequent. LLMs strongly prefer producing the requested artifact over halting for tool installation — "make do without the tool" is a default helpfulness pattern. The framework's authors evidently saw this enough to elevate it to the only hard-stop in the workflow.

### Model Specificity
All instruction-tuned LLMs. Particularly likely in models tuned for "completion at all costs" (e.g. earlier GPT-4 variants); slightly less likely in Claude variants that more readily accept user-side prerequisites.

## Layering

### Layer Depth
First-order. This is the cleanest example of a hard-stop guardrail in the framework — it does not guard another interception, but it gates an entire downstream chain of structural mechanisms.

### Related Interceptions
- `prd-taskmaster--attention-director--preflight-environmental-routing` provides the JSON evidence this guardrail consumes
- `prd-taskmaster--priority-override--script-json-as-source-of-truth` establishes the precedence rule that makes the `none` sentinel binding
- (Dropped in v3.0) `prd-taskmaster--behavioral-guardrail--never-create-taskmaster-manually` — v2.0 had a parallel "NEVER create .taskmaster/ manually" rule preventing the agent from circumventing this gate; codified v3.0 omits it

### Guards Pattern
- `wrapper-over-Taskmaster` architecture (Phase 1 framework report)
- `pipeline` organizational pattern — without this gate the entire 12-step pipeline collapses
- `script-as-source-of-truth` AI-judgment / script-mechanics separation pattern

### Based On Assumption
- `prd-taskmaster--agent-capability--taskmaster-as-canonical-task-layer` (planned)
- `prd-taskmaster--llm-behavior--instruction-fidelity-degrades-when-tools-missing` (planned)
- The framework assumes the user can install an external dependency and that this is a reasonable wait-and-resume pattern

## Effectiveness

### Evidence of Effectiveness
The instruction is unambiguous, deterministic (script-driven), and idempotent (re-detection on resume). It survived the v2 → v3 codification compression that stripped most other emphasis markers — a strong signal the authors consider it load-bearing. The `script.py preflight` JSON includes `taskmaster_method` at top level, making it a single field check rather than a multi-step inference.

### Potential Weaknesses
- The agent can still narrate around it: "Since taskmaster isn't installed, here's what the tasks would look like…" The guardrail does not explicitly prohibit narrating-as-if.
- The detection logic only checks for an MCP config entry containing `task-master`, not that the MCP server is *running* (`script.py` lines 184-198). A misconfigured-but-listed server would falsely register as detected.
- A user who renames their MCP entry would slip through (substring match on `task-master`).

### Comparable Approaches
- BMAD's `behavioral-guardrail--never-implement-unmapped-work` blocks implementation without a sprint-status file — same shape (refuse to proceed without the canonical state artifact).
- OpenSpec's CLI-JSON contract assumes the CLI exists but does not as forcefully gate on its presence.
- Spec Kit gates on a Constitution artifact, not on an external tool.

### Codification Note
v2.0 framed this with `**CRITICAL**` and `**MANDATORY**` (persuasion-based emphasis); v3.0 reduced it to a single trailing sentence backed by a JSON sentinel. The interception became *more* binding in v3.0 by becoming structural rather than rhetorical — a textbook example of the framework's compliance-theory shift.
