# Assumption: JSON Is the Reliable Substrate Between Agent and Mechanics

## Metadata
- **Framework**: PRD-Taskmaster
- **Category**: agent-capability
- **Explicitness**: explicit
- **Strength**: hard-requirement
- **Date Extracted**: 2026-05-07

## Source Evidence

### Primary Source
- **File**: prd-taskmaster/SKILL.md
- **Lines**: 24-25, 50, 138, 155, 175
- **Quote**:
> **All script commands output JSON.**
> Returns JSON: `has_taskmaster`, `prd_path`, `task_count`, `tasks_completed`, `tasks_pending`, `taskmaster_method`, `has_claude_md`, `has_crash_state`, `crash_state`.
> Returns JSON: `score`, `max_score`, `grade`, `checks` (13 items), `warnings`.

### Supporting Evidence
- **File**: prd-taskmaster/script.py, Lines 42-51 — every helper is `emit(data: dict)` / `fail(message)` printing `json.dumps(...)` and exiting; there is no plaintext path out of this script.
- **File**: prd-taskmaster/script.py, Lines 487-498 — `cmd_validate_prd` returns a 13-element `checks` array with stable keys (`id`, `category`, `name`, `passed`, `detail`, `points`); the agent is expected to read these by name.
- **File**: prd-taskmaster/script.py, Lines 514-563 — `cmd_gen_test_tasks` returns a structured `tasks` array with `title`, `description`, `dependencies`, `template`; the agent is told to "for each task in the array" call `mcp__task-master-ai__add_task` with those fields.
- **File**: prd-taskmaster/SKILL.md, Lines 50, 64 — "Use preflight JSON: if `prd_path` is not null and `task_count > 0`" — the agent's branch logic is parametrized on JSON field presence.

## The Assumption

PRD-Taskmaster assumes the agent (a) reliably parses JSON output from shell commands, (b) holds the parsed structure in working memory across the next several steps, and (c) routes its branching logic on JSON field values rather than on its own re-derivation of state. The script never explains "the PRD path is X, the task count is Y" in prose — it returns `{"prd_path": …, "task_count": …}` and trusts the agent to read the keys.

## Why This Is an Assumption

This presumes a level of structured-data fluency that early LLMs and many smaller models do not reliably exhibit. Frameworks for those models often emit human-readable prose because key-name pinpointing fails on bare JSON. A framework with the opposite assumption would either render shell output as numbered prose ("1. Found taskmaster at /usr/local/bin/taskmaster …") or use ad-hoc delimiters parseable by string-matching. PRD-Taskmaster goes the other way — pure JSON, every command, no fallback rendering — implicitly betting on Claude-class instruction following plus structured-output stability.

## Implications

- The agent must hold JSON results across multiple turns to make routing decisions ("if has_crash_state is true, present resume options").
- There is NO defensive parsing or schema validation on the agent side — the agent is trusted to read fields by name without re-asking the script.
- Context cost is bounded by JSON structure, not by raw artifact size — this is the framework's primary context-management win.
- A regression in structured-output adherence (the LLM hallucinating an extra field, mis-spelling a key) would silently route the workflow wrong.
- The framework loses portability to agents that strip or reformat JSON output (some platforms truncate long stdout).

## Dependencies and Conflicts

### Depends On
- LLM stably reads JSON keys by name without re-derivation.
- Shell tool returns stdout intact (no truncation, no ANSI re-formatting).
- Agent treats script JSON as authoritative over its own session memory.

### Conflicts With
- Frameworks built for prose-first agents (older small-model setups).
- Frameworks that mistrust their own LLM's structured-output adherence and re-render to YAML/Markdown for resilience.

### Related Patterns
- AI-judgment / script-mechanics separation (SKILL.md:21).
- Pre-flight detection as JSON ground-truth at session start (`cmd_preflight`).
- Iterative refinement loop driven by `learn-accuracy.py` JSON outputs.

### Related Interceptions
- "Use preflight JSON: …" attention-director phrasing forces the agent to re-read the JSON rather than infer.

### Theory Linkage
- **compliance-theory** (structure-based): JSON contracts as a structural-constraint replacement for prose imperatives.
- **externalization-theory** (prosthetic-cognition): the JSON output IS the externalized state; the agent is a JSON-routing layer over a Python reasoning core.
