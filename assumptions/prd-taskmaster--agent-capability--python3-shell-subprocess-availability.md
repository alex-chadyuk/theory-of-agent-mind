# Assumption: Python 3 and Shell Subprocess Execution Are Always Available

## Metadata
- **Framework**: PRD-Taskmaster
- **Category**: agent-capability
- **Explicitness**: implicit-structural
- **Strength**: hard-requirement
- **Date Extracted**: 2026-05-07

## Source Evidence

### Primary Source
- **File**: prd-taskmaster/SKILL.md
- **Lines**: 24, 46-48, 122-124, 194, 263-267
- **Quote**:
> **Script location**: `~/.claude/skills/prd-taskmaster/script.py`
> **All script commands output JSON.**
> ```bash
> python3 ~/.claude/skills/prd-taskmaster/script.py preflight
> ```
> - **DateTime tracking**: `python3 .taskmaster/scripts/track-time.py start|complete <task_id> [subtask_id]`
> - **State tracking**: `python3 .taskmaster/scripts/execution-state.py start|complete|checkpoint <task_id>`

### Supporting Evidence
- **File**: prd-taskmaster/script.py, Lines 1-30 — shebang `#!/usr/bin/env python3`, imports `subprocess`, `shutil`, `Path`, `json`, `re`, `datetime`. The whole architecture is "scripts emit JSON, AI reads JSON".
- **File**: prd-taskmaster/script.py, Lines 174-180, 674-687 — `subprocess.run(["taskmaster", "--version"], …, timeout=10)` and `subprocess.run(["taskmaster", "init", "--yes", …], timeout=60)` shell out blindly, expecting both Python and the OS shell to be available.
- **File**: prd-taskmaster/install.sh, Line 13 — `set -euo pipefail`; the installer is bash-only, calls `python3 -c "…"` inline (lines 84, 100, 127, 145) for JSON parsing because it expects every host to have a working `python3` interpreter.
- **File**: prd-taskmaster/templates/CLAUDE.md.template, Lines 70-86 — instructs the agent to literally run `npm test`, `pytest`, `taskmaster list`, `git checkout`, `git tag`, etc. as bash commands.
- **File**: prd-taskmaster/SKILL.md, Lines 9-16 — frontmatter `allowed-tools` includes `Bash`, declaring shell execution as a hard prerequisite.

## The Assumption

PRD-Taskmaster assumes that the host agent has a reliable, low-latency `Bash` tool capable of running arbitrary `python3 …` invocations and shell pipelines, that the host filesystem has a Python 3 interpreter on PATH, and that subprocess timeouts in the 10–60 second range are sufficient. The framework's entire AI-judgment / script-mechanics separation is built on the agent being able to invoke `script.py <subcommand>` as cheaply and reliably as it would call a native function.

## Why This Is an Assumption

This is not a fact: many agentic environments do not provide unrestricted shell execution. Hosted-IDE agents, browser-only agents, sandboxed code-interpreter environments, and tightly-permissioned enterprise deployments all routinely lack `python3` on PATH, lack a persistent CWD, or treat each shell call as a high-latency RPC. A framework that did not make this assumption would either ship the mechanics inline (everything in the SKILL prose) or provide a non-shell fallback (e.g. parameterize the operations through tool calls only). PRD-Taskmaster does the opposite — it pushes mechanics OUT of the prompt and INTO Python.

## Implications

- The skill cannot be installed or run on any agent platform that does not expose Bash plus Python 3.
- All deterministic operations (preflight, validation, scoring, USER-TEST insertion, script materialization, init, progress logging, backup) are shell-shaped — there is no in-prompt fallback.
- The five "embedded" runtime utilities are themselves Python files that get materialized into `.taskmaster/scripts/` and called as Python again — doubling the dependency.
- Token cost is amortized across these calls instead of paid up-front in the prompt; this is a deliberate context-management trade.
- Failure modes from missing `python3` (PATH issues, alpine containers, Windows hosts without Python in cmd.exe) are not handled — the skill simply will not function.

## Dependencies and Conflicts

### Depends On
- `Bash` tool with arbitrary command execution (no allow-list constraints on `python3` invocations).
- Persistent working directory across tool calls so `.taskmaster/state/*.json` reads/writes line up.
- File I/O permissions in the project root and in `~/.claude/skills/prd-taskmaster/`.

### Conflicts With
- Frameworks designed for browser-only or token-only agents (Claude.ai web with no code execution).
- Sandboxed agents that gate shell access behind explicit per-command approvals (every `python3` call would be a permission prompt).
- Cross-platform installs where `python3` is named `python` (Windows) or absent (minimal containers).

### Related Patterns
- AI-judgment / script-mechanics separation (SKILL.md:21–25).
- "Materialize on demand" — `gen-scripts` writes the runtime utilities only at install time into the host project.
- JSON-marshaled context bounding (`emit()` / `print(json.dumps(…))`).

### Related Interceptions
- Subprocess timeouts (10s for `taskmaster --version`, 60s for `taskmaster init`) catch hung shells.

### Theory Linkage
- **externalization-theory** (prosthetic-cognition): the framework deliberately moves cognition OUT of the LLM context and INTO a Python process the LLM merely orchestrates. This requires the prosthesis to actually be there.
- **compliance-theory** (structure-based): a script that returns JSON is a stronger compliance mechanism than prose instructions, but only if the agent can execute it.
