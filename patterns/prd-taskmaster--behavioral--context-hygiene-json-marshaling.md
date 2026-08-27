# Pattern: Context Hygiene via JSON Marshaling and Deferred Loading

## Metadata
- **Framework**: PRD-Taskmaster (v3.0.0)
- **Domain**: behavioral
- **Pattern Type**: context-hygiene
- **Rigidity**: mandatory
- **Date Cataloged**: 2026-05-07

## Source Evidence

### Primary Source
- **File**: `prd-taskmaster/SKILL.md`
- **Lines**: 21–25
- **Quote**:
> Smart PRD generation with deterministic operations handled by `script.py`.
> AI handles judgment (questions, content, decisions); script handles mechanics.
>
> **Script location**: `~/.claude/skills/prd-taskmaster/script.py`
> **All script commands output JSON.**

### Additional Occurrences
- `prd-taskmaster/script.py:42–45` — `emit(data)` is the single output path: every subcommand prints JSON via `json.dumps(data, indent=2, default=str)` and exits.
- `prd-taskmaster/script.py:235–252` — `cmd_load_template` returns `{type, path, content, line_count}` only when the agent asks (deferred loading), rather than templates being preloaded into the skill.
- `prd-taskmaster/script.py:566–598` — `cmd_gen_scripts` materializes the 5 runtime utilities into `.taskmaster/scripts/` only when called (Step 10), rather than at install time.
- `prd-taskmaster/SKILL.md:50` — Step 1's preflight returns the entire session-relevant state in one JSON envelope: 9 fields, all that subsequent steps need.
- `prd-taskmaster/templates/CLAUDE.md.template:410–417` — "Use agents for exploration - Keep main context for implementation"; "Read files once - Cache information, don't re-read"; "Minimize context - Only read what's needed".
- `prd-taskmaster/templates/CLAUDE.md.template:166–177` — agents are explicitly recommended "to reduce main context consumption".

## Pattern Description

The framework manages context cost through **three coordinated context-hygiene moves**:

1. **JSON-marshaled tool output**: every `script.py` subcommand returns structured JSON, not prose. The agent receives compact, parseable, field-named state instead of paragraphs of file content. Context cost is bounded by the response shape.

2. **Deferred template loading**: PRD templates (~24 KB comprehensive, ~2 KB minimal), the CLAUDE.md template (~14 KB), and the 5 runtime utility scripts (~650 lines combined) are not preloaded at skill activation. They are loaded only when the corresponding step needs them — `script.py load-template`, `script.py gen-scripts`, `Read templates/CLAUDE.md.template` — and only the relevant one is loaded.

3. **Agent delegation for context-heavy reads**: `CLAUDE.md.template` directs the host agent to use Explore / general-purpose / research-squadron agents for codebase exploration so that "main context" is preserved for implementation work. Agents act as context-isolation containers.

The pattern is summarized by the SKILL.md preamble's compression principle: *script handles mechanics, AI handles judgment*. By routing every deterministic operation through a JSON-emitting CLI, the framework keeps the agent's context stream populated only with judgment-relevant data, never with raw bytes.

A secondary affordance is *bounded preflight*: a single 9-field JSON envelope (`script.py preflight`) captures all session-start state, replacing what would otherwise be 9 separate Read/Glob/Bash calls each loading raw output.

## Underlying Theory

The framework's belief is that context window pressure is the primary degradation cause for long-running agent work. As the context fills with file contents, tool outputs, and accumulated prose, the agent's effective reasoning capacity drops — instructions get less weight, recent state becomes harder to retrieve, and judgment quality degrades.

Three structural defenses are coordinated:

- **JSON shrinks output**: a 9-field JSON envelope is dramatically smaller than reading a directory listing, parsing a JSON file, running `which`, etc., yet contains the same information. The compression saves tokens for actual reasoning.

- **Deferred loading shrinks startup cost**: loading the comprehensive template at skill activation would consume ~24 KB before any user interaction. The agent only needs the template at Step 6, after the four-bucket discovery — by which time the agent has interpretive context to anchor the template against.

- **Agent delegation shrinks per-task cost**: codebase exploration generates the most context per unit of insight; pushing it into a sub-agent means the sub-agent's context absorbs the file reads, and only the synthesized result returns to main context.

The framework's "AI handles judgment, script handles mechanics" principle is partly a context-hygiene principle: anything that can be deterministically computed should not consume model context, because model context is the scarce resource.

The codification artifact (SKILL.md.pre-codify ~37.5 KB → SKILL.md ~9.6 KB, a ~75% compression) is a meta-instance of the same pattern: the skill body itself is the agent's persistent context, and shrinking the skill shrinks every agent's per-session burden.

## Mechanism

### Structure
- **Output side**: `emit(data: dict)` → `json.dumps(data, indent=2, default=str)` → stdout → exit 0. All subcommands.
- **Error side**: `fail(message, **extra)` → `json.dumps({"ok": False, "error": message, **extra})` → stdout → exit 1. Errors are also JSON.
- **Loading side**: templates and runtime scripts live as triple-quoted strings inside `script.py` (`_SCRIPT_TRACK_TIME`, `_SCRIPT_ROLLBACK`, etc.) and are materialized by `cmd_gen_scripts` only when the agent calls Step 10.
- **Delegation side**: `CLAUDE.md.template` prescribes when to use agents (large codebases, validation, parallel exploration) and when not to (simple reads, single greps, single-step tasks).

### Enforcement
- **Output is structurally JSON**: `emit` is the only sanctioned print path; no subcommand bypasses it.
- **Templates require explicit load calls**: `cmd_load_template --type comprehensive|minimal` is the only way to obtain the template content; no preloading.
- **Agent-usage rules in CLAUDE.md.template**: prompt-level guidance for the host agent on when to delegate.
- **No structural enforcement on agent delegation**: the host agent can ignore the agent-usage rules; relies on instruction fidelity.

### Variations
- **JSON output is uniform**: all 11+ subcommands emit JSON; no subcommand emits prose or partial structures.
- **Template variants**: comprehensive (24 KB) vs. minimal (2 KB) — the smaller template is offered as a context-cost relief for simple features.
- **In-script materialization vs. file shipping**: the framework chose to embed runtime scripts as Python strings rather than ship them as separate files; the consequence is that `script.py` is large (~37.7 KB) but materialized scripts are bounded.

## Cross-References

### Relies On Assumptions
- `prd-taskmaster--llm-behavior--json-parsing-reliable` (expected): the agent reliably parses indented JSON.
- `prd-taskmaster--llm-behavior--context-pressure-degrades-quality` (expected): smaller context produces better judgment, all else equal.
- `prd-taskmaster--agent-capability--task-tool-available` (expected): the host harness provides Task agents for delegation.
- `prd-taskmaster--agent-capability--shell-available` (expected): script.py is reachable via Bash.

### Protected By Interceptions
- "Don't use agents for simple tasks" — `CLAUDE.md.template:173–176` — `attention-director` against over-delegation that would itself burn context.
- "Read files once - Cache information, don't re-read" — `CLAUDE.md.template:413` — `attention-director` against re-loading.

### Composes With Patterns
- `prd-taskmaster--organizational--context-injection-preflight-and-claude-md` — preflight is the canonical context-injection method.
- `prd-taskmaster--organizational--agent-as-context-isolation` — delegation pattern that frees main context.
- `prd-taskmaster--organizational--materialize-on-demand-runtime-scripts` — gen-scripts is the deferred-loading variant for runtime utilities.
- `prd-taskmaster--cognitive--sequential-twelve-step-reasoning` — the pipeline structure makes deferred loading possible (each step loads only what it needs).

### Instances Across Frameworks
- **OpenSpec**: `open-spec--cognitive--cli-mediated-ground-truth` is the same pattern at higher fidelity — JSON-emitting CLI is the agent's only sanctioned state source.
- **BMAD**: step-file architecture is similar (load only the current step's frontmatter) but uses YAML rather than JSON.
- **Spec Kit**: hook-driven loading per slash command; deferred but not JSON-marshaled.
- **Claude Code**: agent-based context isolation (Explore agents); no JSON-marshaling pattern.

### Theory Linkage
Implements an **externalization-theory** position toward `prosthetic-cognition`: deterministic state lives in scripts and JSON envelopes, not in the agent's prompt. The agent's role is judgment over compact data, not mechanics over raw data.

Also serves a **compliance-theory** stance toward `structure-based`: the JSON contract is a structural defense against the failure mode where the agent burns context re-reading raw outputs.

## Economic Attributes
- **Cost Tier**: low (per-call) — JSON marshaling is cheap; deferred loading is free until invoked.
- **When to Skip**: never. The pattern is the framework's primary context-management strategy.
- **Tradeoff**: small per-call indirection cost (parsing JSON) in exchange for substantial context savings across the 12-step pipeline. The codification diff (37.5 KB → 9.6 KB skill body) shows the framework explicitly investing in this tradeoff at the instruction layer.
