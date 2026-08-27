# Assumption: Command Execution Either Succeeds or Is Retried by the User Without Framework Guidance

## Metadata
- **Framework**: spec-kit
- **Category**: threat-model
- **Explicitness**: implicit-absence
- **Strength**: background-assumption
- **Date Extracted**: 2026-03-31

## Source Evidence

### Primary Source
- **File**: templates/commands/specify.md
- **Lines**: 98-100
- **Quote**:
> 1. Parse user description from Input
>    If empty: ERROR "No feature description provided"
> 2. Extract key concepts from description
>    Identify: actors, actions, data, constraints

### Supporting Evidence
- **File**: templates/commands/specify.md, lines 174-180 — Validation loop has a maximum of 3 iterations, after which: "If still failing after 3 iterations, document remaining issues in checklist notes and warn user" — no recovery strategy, just a warning.
- **File**: templates/commands/plan.md, lines 158-159 — "ERROR on gate failures or unresolved clarifications" — errors halt execution with no recovery guidance.
- **File**: templates/commands/implement.md, lines 158-163 — "Halt execution if any non-parallel task fails / For parallel tasks [P], continue with successful tasks, report failed ones / Provide clear error messages with context for debugging / Suggest next steps if implementation cannot proceed" — error handling exists but is limited to reporting and suggesting.
- **File**: templates/commands/clarify.md, lines 27-28 — "If JSON parsing fails, abort and instruct user to re-run `/speckit.specify` or verify feature branch environment." — failure recovery is "start over."
- Absence: No command template includes retry logic, partial recovery, rollback procedures, or state-saving for resume-after-failure.

## The Assumption

Spec Kit assumes that command execution follows a success-or-abort model. When errors occur (script failures, gate violations, parsing errors, validation failures), the framework reports the error and either halts or warns the user. There is no automated retry logic, no partial recovery mechanism, no checkpointing for long-running commands (like implement), and no rollback procedures for partially completed work. The implicit expectation is that the user will diagnose the issue, potentially fix it manually, and re-run the command from the beginning.

## Why This Is an Assumption

Long-running commands like implement — which may execute dozens of tasks over an extended session — are particularly vulnerable to mid-execution failures. A failure on task T015 of 30 means all progress since T014 may be lost (though the implement command does mark completed tasks as [X]). A framework with stronger error recovery might implement automatic checkpointing, partial rollback (undo the failed task's changes), retry with modified parameters, or the ability to resume from the last successful checkpoint. The extension hook system compounds this: a mandatory hook failure halts the entire pipeline with no fallback.

## Implications

This assumption means the framework's reliability depends heavily on the reliability of the underlying agent platform, shell scripts, and git operations. Any transient failure (network timeout during git fetch, file permission error, script crash) requires manual intervention. For the implement command, which is the most failure-prone due to its length and complexity, the [X] task marking provides some state persistence, but there is no formal "resume from task T015" capability — the user must manually figure out where to restart. This creates a hidden time cost for error recovery that the framework does not acknowledge.

## Dependencies and Conflicts

### Depends On
- Shell scripts execute reliably (no transient failures)
- Agent platforms handle errors gracefully
- Git operations succeed (network available, no merge conflicts)
- Users can diagnose and fix errors without framework guidance
- The implement command's task marking ([X]) provides sufficient state for manual resumption

### Conflicts With
- Enterprise-grade reliability expectations (automated retry, recovery, rollback)
- Long-running pipeline execution where interruptions are expected
- Environments with unreliable network connectivity or tool availability
- superpowers' structured error escalation (BLOCKED, NEEDS_CONTEXT statuses with recovery protocols)

### Related Patterns
- Success-or-abort execution model
- Error reporting without recovery guidance
- Task marking as lightweight checkpointing ([X] in tasks.md)
- "Re-run the command" as universal recovery strategy

### Related Interceptions
- Error messages at failure points instruct users on next steps
- Implement command's [X] task marking provides partial state persistence
- Extension hook system fails silently on YAML parse errors (graceful degradation for hooks specifically)
