# Interception: Script JSON Output Overrides Agent Recollection

## Metadata
- **Framework**: PRD-Taskmaster v3.0.0
- **Type**: priority-override
- **Target Failure Mode**: Agent acting on its own remembered/inferred state of the project (existence of PRD, task counts, taskmaster method, crash state) rather than ground-truth filesystem inspection — leading to redundant work, missed crashes, or wrong-mode workflow routing
- **Delivery Mechanism**: prompt-text + structural-constraint (`script.py` always-emits-JSON contract)
- **Date Cataloged**: 2026-05-07

## Source Evidence

- **File**: `prd-taskmaster/SKILL.md`
- **Lines**: 19-25
- **Quote**:
> # PRD Generator for TaskMaster v3.0
>
> Smart PRD generation with deterministic operations handled by `script.py`.
> AI handles judgment (questions, content, decisions); script handles mechanics.
>
> **Script location**: `~/.claude/skills/prd-taskmaster/script.py`
> **All script commands output JSON.**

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

- **File**: `prd-taskmaster/SKILL.md`
- **Lines**: 62-64
- **Quote**:
> ### Step 2: Detect Existing PRD
> Use preflight JSON: if `prd_path` is not null and `task_count > 0`, an existing PRD is found.

(Note phrasing: **Use preflight JSON** — not "use your judgment" or "check if a PRD exists".)

- **File**: `prd-taskmaster/SKILL.md`
- **Lines**: 76-78
- **Quote**:
> ### Step 3: Detect Taskmaster
> Use preflight JSON field `taskmaster_method`: `mcp`, `cli`, or `none`.

## The Interception

### Trigger
Always-on. Activates whenever the agent could have a *belief* about project state — at every workflow step where routing depends on filesystem facts.

### Redirect
Instead of the agent reasoning ("I think we already have a PRD because the user mentioned one earlier"), the framework instructs: invoke `script.py <subcommand>`, parse the JSON, route on the JSON fields. The agent's role is reduced to (a) invoking commands, (b) interpreting JSON booleans/strings, (c) applying judgment only on the AI-judgment-flagged content fields (questions, PRD prose, mode recommendation).

### Mechanism
- **Manifesto sentence**: "AI handles judgment (questions, content, decisions); script handles mechanics" (line 22) — establishes the priority hierarchy at the top of the document.
- **Output discipline**: "All script commands output JSON" (line 25) — declares the data contract.
- **Step-level enforcement**: each step that consumes state begins with "Use preflight JSON" or "Returns JSON" and lists the exact fields. The agent has named hooks to read, not free-form interpretation.
- **Exception flag**: when judgment is required, the prompt explicitly says "**AI judgment**:" (Step 6, Step 7, Step 10.5, Step 11) — the contrastive marker reinforces that absence-of-marker means script-as-source-of-truth.

This is a structural priority hierarchy: **filesystem state (via JSON) > user claims > agent recollection**. Conflicts resolve toward the script's view.

## Failure Mode Analysis

### What Goes Wrong Without This
Common LLM workflow failures the override prevents:
- Agent skips preflight, asks the user "do you have a PRD already?", and acts on the user's possibly-wrong answer.
- Agent generates a new PRD over an existing one because it didn't notice the existing file.
- Agent claims Taskmaster is "available" because it "remembers" being told so earlier in the conversation, then fails when the actual MCP/CLI is missing.
- Agent skips crash recovery because it doesn't think to check (`has_crash_state` would have been true).
- Agent miscalculates task count by hand and goes outside the [10, 40] range that downstream `parse-prd` expects.

Each of these is a class of "I think I know" failures — exactly what the override targets.

### How Common Is This Failure
Very common. LLM agents have well-documented tendencies to (a) trust the conversation history over filesystem reality, (b) skip verification steps when they "feel" confident, and (c) confabulate about state. The framework treats this as the *baseline* failure mode and structurally prevents it.

### Model Specificity
All LLMs. The mitigation works because it sidesteps the failure mode entirely (script does the check); it doesn't require the LLM to *remember* to verify — it builds verification into the workflow.

## Layering

### Layer Depth
**Foundational** — this is the priority rule that *enables* most other interceptions in the framework. It is essentially first-order, but every other structural interception (preflight routing, validation scoring, crash detection, task-count formula) depends on it. If the agent ignored this priority and freelanced, no other interception could work.

### Related Interceptions
- `prd-taskmaster--attention-director--preflight-environmental-routing` — Step 1's preflight is the canonical instance
- `prd-taskmaster--behavioral-guardrail--no-proceeding-without-taskmaster` — depends on the JSON `taskmaster_method` field
- `prd-taskmaster--behavioral-guardrail--preserve-existing-claude-md` — depends on `has_claude_md`
- `prd-taskmaster--failure-mode-countermeasure--crash-state-resume-detection` — depends on `has_crash_state`
- `prd-taskmaster--priority-override--needs-work-soft-gate` — Step 7 grading uses script-emitted scores

### Guards Pattern
- `script-as-source-of-truth` — the framework's defining pattern (per Phase 1: Theory of Agent Success §1, "Mechanics are scripted, judgment is LLMed")
- `pipeline` organizational pattern — every step's input is the prior step's JSON output
- `context-hygiene` behavioral pattern — JSON marshalling bounds the agent's context cost

### Based On Assumption
- `prd-taskmaster--llm-behavior--instruction-fidelity-degrades-on-state-recollection` (planned)
- `prd-taskmaster--agent-capability--platform-capability-bash-and-json-parsing` — the agent has Bash and can parse JSON output
- `prd-taskmaster--threat-model--agent-adversarial-confabulation`

## Effectiveness

### Evidence of Effectiveness
- **Survives codification**: the v2.0 → v3.0 compression *strengthened* this rule by promoting it from implicit (state was checked across many prose paragraphs) to explicit (one manifesto line at the top of the document).
- **Rich field set**: `cmd_preflight` returns 9 named fields — the agent has structured handles for every common decision point.
- **JSON wrapper on every command**: `emit({...})` is the only output path in `script.py` (`emit` defined at lines ~58-62 as the canonical output function), so every command is structurally consistent.
- **Reduces context cost**: the agent does not need to read raw `tasks.json`, `mcp.json`, or scan the filesystem; the JSON envelope is small and self-describing.
- **Failure isolation**: when state is wrong, the script's JSON shows it; the agent's response is bounded by the JSON shape.

### Potential Weaknesses
- **Stale JSON**: if filesystem state changes between two preflight calls, the agent acts on stale data unless it re-runs. There is no live-watch.
- **Trust transitivity**: the JSON is only as accurate as the script. The script's `_detect_taskmaster_method` does substring match on "task-master" — a misnamed entry slips through (see `behavioral-guardrail--no-proceeding-without-taskmaster` weakness analysis).
- **Schema drift**: if the script's JSON schema changes between framework versions and the prompt is not updated, the agent silently consumes wrong fields.
- **No type checking from prompt side**: the prompt says "Use preflight JSON: if `prd_path` is not null" but does not type-check the agent's destructuring; an LLM that mis-spells the field reads `None` and silently routes wrong.
- **Override does not apply to user input**: if the user says "I already have a PRD at /custom/path", and `script.py preflight` returns `prd_path: null`, the framework's priority is the script — but the agent might side with the user. The priority hierarchy is only as strong as the agent's adherence.

### Comparable Approaches
- BMAD's `attention-director--mandatory-config-and-context-loading` is a thematic peer — both establish a canonical state source the agent must consult.
- OpenSpec's CLI-JSON contract (`openspec status --json`) is the closest sibling; same shape, same trust model.
- Spec Kit's Constitution artifact is its priority anchor but is verbose and read once; PRD-Taskmaster's preflight JSON is consulted at every routing point.
- The framework is more aggressive than peers in *replacing* agent state with script state at every decision boundary, not just at session-start.

## Codification Note (Meta-Observation)

This entry is the natural place to record the framework's compliance-theory shift. v2.0 framed mechanics as *prose instructions* the agent should follow ("First, check for incomplete work…"); v3.0 framed mechanics as *script invocations whose output is law* ("Use preflight JSON…"). Empirically:

- v2.0 (`SKILL.md.pre-codify`) had **6 occurrences of "**CRITICAL**"**, **2 of "**FIRST ACTION**"**, and detailed bash-output examples — all persuasion-style emphasis.
- v3.0 (`SKILL.md`) has **0 occurrences of "**CRITICAL**" or "**FIRST ACTION**"**, and replaces them with structural rules: "Returns JSON: …", "Use preflight JSON: …".

The framework moved from *persuasion-based compliance* (asking the agent to follow rules) to *structure-based compliance* (making the rules unavoidable consequences of script invocation). This priority-override is the rule that codifies the shift — it is the framework's answer to "how do we get the agent to actually use the structural mechanisms instead of free-styling?".
