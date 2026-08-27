# Interception: Out-of-Workflow Edit Detection

## Metadata
- **Framework**: get-shit-done
- **Type**: attention-director
- **Target Failure Mode**: State tracking bypass -- edits made outside the GSD workflow lose project state visibility
- **Delivery Mechanism**: hook
- **Date Cataloged**: 2026-03-29

## Source Evidence

- **File**: hooks/gsd-workflow-guard.js
- **Lines**: 3-12, 77-86
- **Quote**:
> GSD Workflow Guard -- PreToolUse hook
> Detects when Claude attempts file edits outside a GSD workflow context
> (no active /gsd: command or Task subagent) and injects an advisory warning.
>
> This is a SOFT guard -- it advises, not blocks. The edit still proceeds.
> The warning nudges Claude to use /gsd:quick or /gsd:fast instead of
> making direct edits that bypass state tracking.

> WORKFLOW ADVISORY: You're editing ${path.basename(filePath)} directly without a GSD command. This edit will not be tracked in STATE.md or produce a SUMMARY.md. Consider using /gsd:fast for trivial fixes or /gsd:quick for larger changes to maintain project state tracking. If this is intentional (e.g., user explicitly asked for a direct edit), proceed normally.

## The Interception

### Trigger
Fires on PreToolUse events for Write and Edit tool calls targeting files outside `.planning/` when: (a) a GSD project exists (`.planning/config.json` present), (b) the workflow guard is explicitly enabled (`hooks.workflow_guard: true` in config), and (c) the edit is not happening inside a Task subagent context. Excludes common config files (.gitignore, .env, CLAUDE.md, AGENTS.md, settings.json) that naturally get edited outside workflows.

### Redirect
Injects an advisory message suggesting the agent use `/gsd:fast` (for trivial fixes) or `/gsd:quick` (for larger changes) instead of direct edits. These commands create state-tracked plans and summaries. The redirect explicitly acknowledges that intentional direct edits (user explicitly asked) should proceed normally.

### Mechanism
JavaScript PreToolUse hook. Checks multiple conditions before firing: tool must be Write/Edit, file must not be in `.planning/`, file must not match allowed patterns (config files), guard must be enabled in config, and the operation must not be inside a subagent. The warning is injected as `additionalContext` in the hook output.

## Failure Mode Analysis

### What Goes Wrong Without This
When users ask Claude to make quick edits directly (without a `/gsd:` command), the changes are not recorded in STATE.md, no SUMMARY.md is produced, and the project's state tracking becomes incomplete. Future agents spawned by GSD workflows may not know about these changes, leading to inconsistencies, duplicated work, or conflicts. The project's audit trail has gaps.

### How Common Is This Failure
Very common. Users naturally ask for quick fixes ("just change X in file Y") without thinking about workflow tracking. The more natural the interaction, the more likely state tracking is bypassed.

### Model Specificity
Not model-specific. This addresses a workflow discipline issue that applies regardless of which LLM is being used.

## Layering

### Layer Depth
First-order interception. Directly catches the failure mode of untracked edits.

### Related Interceptions
- Context depletion warning (both are PostToolUse/PreToolUse advisory hooks)
- STATE.md file locking (prevents concurrent state corruption during tracked edits)

### Guards Pattern
Guards the state management pattern -- ensures that all code changes flow through the GSD pipeline and are recorded in planning artifacts.

### Based On Assumption
Agents will take the path of least resistance. Without explicit nudging, the agent will make direct edits when asked rather than routing through the workflow system.

## Effectiveness

### Evidence of Effectiveness
The hook is opt-in (default: false), suggesting the framework recognizes this is an opinionated behavior that not all users want. The soft/advisory approach avoids blocking legitimate direct edits. The exclusion list for config files shows awareness of common false-positive scenarios.

### Potential Weaknesses
1. Disabled by default -- users must explicitly enable it, so most users won't benefit.
2. Advisory-only -- the agent can and will ignore it if the user's request is clear.
3. Cannot detect edits made via Bash commands (only Write/Edit tool calls are intercepted).
4. The subagent detection heuristic (`is_subagent` or `session_type === 'task'`) may not reliably detect all GSD workflow contexts.

### Comparable Approaches
Most frameworks have no equivalent. This is analogous to Git's pre-commit hooks that enforce workflow discipline, but applied at the agent interaction level rather than the VCS level.
