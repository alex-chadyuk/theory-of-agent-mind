# Assumption: External Taskmaster MCP/CLI Is Discoverable and Usable

## Metadata
- **Framework**: PRD-Taskmaster
- **Category**: agent-capability
- **Explicitness**: explicit
- **Strength**: hard-requirement
- **Date Extracted**: 2026-05-07

## Source Evidence

### Primary Source
- **File**: prd-taskmaster/SKILL.md
- **Lines**: 35-38, 76-86
- **Quote**:
> - **Taskmaster Required**: Blocks if not detected
> ...
> ### Step 3: Detect Taskmaster
> Use preflight JSON field `taskmaster_method`: `mcp`, `cli`, or `none`.
> **If `none`**: Block and show installation instructions
> ...
> **No proceeding without taskmaster detected.**

### Supporting Evidence
- **File**: prd-taskmaster/script.py, Lines 167-206 — `_detect_taskmaster_method()` probes `~/.claude/settings/mcp.json`, `~/.config/claude-code/mcp.json`, `.mcp.json`, plus `shutil.which("taskmaster")` and `taskmaster --version`. MCP > CLI > none.
- **File**: prd-taskmaster/script.py, Lines 178-180 — the CLI version probe has a hard 10s timeout.
- **File**: prd-taskmaster/SKILL.md, Lines 177-187 — task generation is delegated to either `mcp__task-master-ai__parse_prd` (MCP) or `taskmaster parse-prd` (CLI). The PRD-side of the framework cannot generate tasks itself.
- **File**: prd-taskmaster/SKILL.md.pre-codify, Lines 237-286 — Step 3 is titled "Detect Taskmaster (MANDATORY - Blocks if Missing)" with explicit "BLOCK and display installation instructions" / "NO PROCEEDING WITHOUT TASKMASTER DETECTED".

## The Assumption

PRD-Taskmaster assumes (1) external Taskmaster (MCP server `task-master-ai` OR the `taskmaster` CLI from `eyaltoledano/claude-task-master`) exists, is installable by the user during a single session, and is discoverable via either an MCP config file or PATH lookup; (2) the agent has the ability to invoke `mcp__task-master-ai__*` tools when MCP is detected; (3) the user is willing to install third-party software on the framework's say-so. The hard gate at Step 3 enforces this — the framework refuses to function without it.

## Why This Is an Assumption

This is a strong dependency-injection bet. Many agent platforms cannot install MCP servers mid-session, cannot install npm packages, or cannot reach the public internet. A framework not making this assumption would either bundle its own task-breakdown engine or accept a free-form task list. PRD-Taskmaster instead pushes task generation entirely to a separate project (eyaltoledano/claude-task-master) and treats its presence as a precondition. The pre-codify version makes this explicit ("MANDATORY - Blocks if Missing") and the codified version preserves it verbatim — a sign the authors viewed it as essential, not ornamental.

## Implications

- The framework is best understood as a wrapper, not a self-contained tool. It cannot complete its workflow alone.
- A user who only wants the PRD (and not Taskmaster integration) is forced through a Taskmaster install before the skill will help.
- The framework's "detection" relies on MCP-config probing (looking for any server name containing `task-master`) — a brittle heuristic that conflates similarly-named MCPs.
- The MCP path has no way to verify the MCP server is actually live (the script just checks the config file mentions it); failures surface only at tool-call time.
- If the user installs the CLI but doesn't restart their shell, `shutil.which()` may miss it on the same session — no retry guidance.

## Dependencies and Conflicts

### Depends On
- User has shell + npm or has Claude Code MCP-server installation rights.
- MCP server / CLI binary is reachable from the agent's execution environment.
- The agent has the `mcp__task-master-ai__*` tool family pre-loaded (Claude Code only).

### Conflicts With
- Air-gapped or strictly-permissioned development environments.
- Agent platforms without MCP support.
- Users who reject third-party-tool dependencies.

### Related Patterns
- Pre-flight detection (Step 1) → blocking gate (Step 3) → fallback ladder (MCP > CLI > none).
- Wrapper-over-Taskmaster architecture (the framework adds validation, USER-TEST cadence, time tracking, security audit on top of Taskmaster's task generation).

### Related Interceptions
- "Block and show installation instructions" hard-gate (SKILL.md:80).
- "No proceeding without taskmaster detected" priority-override (SKILL.md:85).

### Theory Linkage
- **compliance-theory** (structure-based): the framework refuses to soft-fail; the dependency is enforced architecturally.
- **autonomy-theory** (constant-oversight at infrastructure layer): even before the user gets to choose anything, the environment must be in the framework's expected state.
