# Interception: Prerequisite Script Execution

## Metadata
- **Framework**: Spec Kit
- **Type**: attention-director
- **Target Failure Mode**: LLMs operating without knowledge of project state, file locations, or feature context
- **Delivery Mechanism**: hook
- **Date Cataloged**: 2026-03-31

## Source Evidence

- **File**: templates/commands/clarify.md
- **Lines**: 28-33
- **Quote**:
> Run `{SCRIPT}` from repo root **once** (combined `--json --paths-only` mode / `-Json -PathsOnly`). Parse minimal JSON payload fields:
> - `FEATURE_DIR`
> - `FEATURE_SPEC`
> - (Optionally capture `IMPL_PLAN`, `TASKS` for future chained flows.)
> - If JSON parsing fails, abort and instruct user to re-run `/speckit.specify` or verify feature branch environment.

- **File**: templates/commands/implement.md
- **Lines**: 52
- **Quote**:
> Run `{SCRIPT}` from repo root and parse FEATURE_DIR and AVAILABLE_DOCS list. All paths must be absolute.

- **File**: templates/commands/analyze.md
- **Lines**: 30-38
- **Quote**:
> Run `{SCRIPT}` once from repo root and parse JSON for FEATURE_DIR and AVAILABLE_DOCS. Derive absolute paths:
> - SPEC = FEATURE_DIR/spec.md
> - PLAN = FEATURE_DIR/plan.md
> - TASKS = FEATURE_DIR/tasks.md
>
> Abort with an error message if any required file is missing (instruct the user to run missing prerequisite command).

## The Interception

### Trigger
Activates at the very beginning of every command execution (except specify, which runs a creation script instead of a prerequisites script). The trigger is the command's start — the script must run before any other work.

### Redirect
Forces the agent to ground itself in the project's actual file system state before reasoning about the feature. The script output provides absolute paths, available documents, and feature metadata. Without this grounding, the agent would have to infer or guess file locations. The abort-on-failure behavior (line 33 of clarify.md) prevents the agent from proceeding with incomplete or incorrect context.

### Mechanism
Shell script execution (`{SCRIPT}` placeholder replaced at runtime with the appropriate bash or PowerShell script). The scripts output structured JSON that the agent must parse. The JSON format ensures deterministic, machine-readable context transfer from the project environment to the LLM. Scripts are declared in the command frontmatter and injected by the platform.

## Failure Mode Analysis

### What Goes Wrong Without This
The agent invents file paths, operates on the wrong feature branch, or attempts to generate artifacts that already exist. A clarify command without prerequisite discovery might read a stale spec from a different feature branch, or create a new spec in the wrong directory. The agent's reasoning becomes disconnected from the project's actual state.

### How Common Is This Failure
Very common. LLMs default to reasoning from their training data and the immediate prompt, not from the actual file system. Without forced discovery, agents regularly generate plausible but incorrect file paths (e.g., `./spec.md` instead of `./specs/003-user-auth/spec.md`). The universal deployment of prerequisite scripts across all commands confirms this is a systemic concern.

### Model Specificity
Applies to all LLMs. The tendency to reason from assumptions rather than observed reality is universal. Models with stronger tool-use abilities may be more reliable at parsing JSON output, but all benefit from forced context discovery.

## Layering

### Layer Depth
First-order attention director. Serves as the foundation for all subsequent command logic — without correct paths, no other interception can function correctly.

### Related Interceptions
- Constitution loading in plan (specific case of prerequisite loading for the constitution file)
- Extension hook checking (additional pre/post-execution context loaded after the prerequisite script)
- Checklist status check (depends on correct feature directory from prerequisite script)

### Guards Pattern
- `spec-kit--behavioral--template-before-generation`
- `spec-kit--cognitive--what-not-how-separation` (indirectly: grounding in actual project state)

### Based On Assumption
- `spec-kit--agent-capability--shell-execution-as-primitive`
- `spec-kit--agent-capability--no-subagent-orchestration-required`

## Effectiveness

### Evidence of Effectiveness
The JSON output format with `--json` flag ensures structured, parseable context (not free-text that the LLM might misinterpret). The `--paths-only` variant (clarify.md) minimizes unnecessary information. The abort-on-failure behavior prevents cascading errors from bad context. The absolute path requirement ("All paths must be absolute") eliminates relative path ambiguity.

### Potential Weaknesses
The agent must faithfully execute the script and correctly parse the JSON output. If the script fails silently or the agent misparses the JSON, subsequent operations use incorrect context. The framework addresses script failure with explicit abort instructions, but JSON misparsing is harder to detect. Also, the script runs once and the agent must maintain the parsed context throughout its execution — context loss in long sessions could cause the agent to fall back to guessing.

### Comparable Approaches
Get-Shit-Done uses mandatory initial file reads to establish context. BMAD uses configuration file loading. Superpowers does not use prerequisite scripts but relies on file system exploration. Spec Kit's script-based approach is the most automated, providing structured JSON context without requiring the LLM to navigate the file system.
