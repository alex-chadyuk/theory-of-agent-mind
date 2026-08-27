# Assumption: Agents Can Reliably Execute Shell Scripts and Parse Structured Output

## Metadata
- **Framework**: spec-kit
- **Category**: agent-capability
- **Explicitness**: implicit-structural
- **Strength**: hard-requirement
- **Date Extracted**: 2026-03-31

## Source Evidence

### Primary Source
- **File**: templates/commands/specify.md
- **Lines**: 76-94
- **Quote**:
> 2. **Create the feature branch** by running the script with `--short-name` (and `--json`). In sequential mode, do NOT pass `--number` -- the script auto-detects the next available number. In timestamp mode, the script generates a `YYYYMMDD-HHMMSS` prefix automatically:
>    - Bash example: `{SCRIPT} --json --short-name "user-auth" "Add user authentication"`
>    - PowerShell example: `{SCRIPT} -Json -ShortName "user-auth" "Add user authentication"`
>    **IMPORTANT**:
>    - Always include the JSON flag (`--json` for Bash, `-Json` for PowerShell) so the output can be parsed reliably
>    - The JSON output will contain BRANCH_NAME and SPEC_FILE paths

### Supporting Evidence
- **File**: templates/commands/plan.md, lines 63-64 — "Run `{SCRIPT}` from repo root and parse JSON for FEATURE_SPEC, IMPL_PLAN, SPECS_DIR, BRANCH."
- **File**: templates/commands/tasks.md, lines 61-62 — "Run `{SCRIPT}` from repo root and parse FEATURE_DIR and AVAILABLE_DOCS list."
- **File**: templates/commands/implement.md, lines 52-53 — "Run `{SCRIPT}` from repo root and parse FEATURE_DIR and AVAILABLE_DOCS list."
- **File**: scripts/bash/create-new-feature.sh, lines 334-343 — The script outputs structured JSON: `jq -cn --arg branch_name "$BRANCH_NAME" --arg spec_file "$SPEC_FILE" --arg feature_num "$FEATURE_NUM" '{BRANCH_NAME:$branch_name,SPEC_FILE:$spec_file,FEATURE_NUM:$feature_num}'`
- **File**: templates/commands/plan.md, lines 73-74 — Agent context update requires running a second script: "Run `{AGENT_SCRIPT}`"

## The Assumption

Spec Kit assumes every AI agent can: (1) execute shell scripts (Bash or PowerShell) as a tool-use action, (2) parse structured JSON output from those scripts, (3) use the parsed values (file paths, branch names) in subsequent steps, and (4) handle script error conditions. Every command in the pipeline begins with a script execution step, making this capability a non-negotiable prerequisite for any interaction with the framework.

## Why This Is an Assumption

Shell execution is a platform capability, not an LLM capability. Some agents (like Claude Code) have robust tool-use with shell execution built in. Others (particularly IDE-based agents like GitHub Copilot, Kilo Code, Roo Code) may have limited or no direct shell execution capability. Even agents with shell access may fail to correctly parse complex JSON output or chain parsed values into subsequent template-filling steps. A framework making a different assumption might provide a pure-conversation workflow that doesn't require tool execution, or use the agent platform's native file/git APIs instead of shell scripts.

## Implications

This assumption means the framework is effectively non-functional for any agent that cannot execute shell commands. The very first step of the very first command (specify) requires script execution. There is no graceful degradation path — if the agent cannot run the create-new-feature.sh script, the entire pipeline stalls with no alternative workflow provided. This also creates a cross-platform dependency: the framework ships both Bash and PowerShell variants, assuming the agent can select the correct variant for the current OS.

## Dependencies and Conflicts

### Depends On
- Agent platform provides tool-use for shell execution
- Agent can reliably parse JSON strings from stdout
- Agent can carry parsed values across multi-step instructions
- Operating system has bash or PowerShell available

### Conflicts With
- Pure-conversation agent interfaces (no tool-use)
- Sandboxed agent environments with restricted shell access
- Browser-based agents without local filesystem access

### Related Patterns
- Script-as-orchestration (shell scripts manage state the agent cannot)
- JSON-as-interface (structured output for agent consumption)
- Dual-platform scripts (Bash + PowerShell for cross-OS support)

### Related Interceptions
- None. No fallback or error recovery guidance is provided when script execution fails.
