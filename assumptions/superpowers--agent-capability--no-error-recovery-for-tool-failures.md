# Assumption: Tool Invocations Succeed — No Error Recovery for Tool Failures

## Metadata
- **Framework**: superpowers
- **Category**: agent-capability
- **Explicitness**: implicit-absence
- **Strength**: background-assumption
- **Date Extracted**: 2026-03-28

## Source Evidence

### Primary Source
- **File**: skills/subagent-driven-development/SKILL.md
- **Lines**: 102-118
- **Quote**:
> **DONE:** Proceed to spec compliance review.
>
> **DONE_WITH_CONCERNS:** The implementer completed the work but flagged doubts...
>
> **NEEDS_CONTEXT:** The implementer needs information that wasn't provided...
>
> **BLOCKED:** The implementer cannot complete the task. Assess the blocker:
> 1. If it's a context problem, provide more context and re-dispatch with the same model
> 2. If the task requires more reasoning, re-dispatch with a more capable model
> 3. If the task is too large, break it into smaller pieces
> 4. If the plan itself is wrong, escalate to the human

### Supporting Evidence
- **File**: skills/using-superpowers/SKILL.md — No mention of what happens if the Skill tool fails to load a skill. The entire skill discovery and loading mechanism assumes the Skill tool works.
- **File**: hooks/session-start, lines 18 — Minimal error handling: `using_superpowers_content=$(cat "${PLUGIN_ROOT}/skills/using-superpowers/SKILL.md" 2>&1 || echo "Error reading using-superpowers skill")` — falls back to an error string but the framework has no guidance for what happens if the session-start hook fails.
- **File**: skills/verification-before-completion/SKILL.md — No guidance for when verification commands themselves fail (not "test fails" but "test runner crashes" or "bash tool unavailable").
- **File**: skills/using-git-worktrees/SKILL.md, lines 132-135 — Only test failure is handled: "**If tests fail:** Report failures, ask whether to proceed or investigate." No guidance for when `git worktree add` itself fails (disk full, permissions, git version).
- **File**: skills/subagent-driven-development/SKILL.md — The four-status protocol handles logical failures (BLOCKED, NEEDS_CONTEXT) but not tool failures (subagent dispatch fails, Task tool unavailable, network timeout).

## The Assumption

The framework assumes that tool invocations (Skill tool, Task/subagent tool, Read, Write, Edit, Bash, TodoWrite, git commands) succeed at the platform level. Error handling exists for logical failures within tools (tests fail, subagent is stuck, git merge has conflicts) but not for infrastructure failures (tool is unavailable, network timeout, disk full, permission denied, context window exceeded). The SDD four-status protocol is revealing: it handles every state the implementer might reach logically but has no fifth status for "tool crashed" or "dispatch failed." The session-start hook has a single `|| echo "Error reading..."` fallback, but the framework provides no guidance for what the agent should do if the bootstrap itself fails.

## Why This Is an Assumption

Tool failures are common in real-world environments. The Skill tool might fail to load (skill not found, file corrupted), the Task tool might timeout (subagent never returns), Bash might be sandboxed or unavailable, and git operations can fail for filesystem reasons. A framework that anticipated tool failures would provide: retry logic, fallback paths (if subagent dispatch fails, execute inline), degraded mode operation (if Skill tool fails, use default behavior), and explicit error-handling guidance for each tool dependency. The absence of any such guidance suggests the framework authors either haven't encountered significant tool failures or consider them rare enough to ignore.

## Implications

If a tool failure occurs, the agent has no framework-provided guidance for recovery. A Skill tool failure during the "even 1% chance" check would leave the agent unsure whether to proceed without the skill or stop entirely. A Task tool failure during SDD would interrupt the implementer → spec review → code review pipeline with no recovery path. The verification-before-completion skill's requirement to "run the command" assumes the command can be run; if the test runner is unavailable, the agent faces a deadlock: it cannot claim completion (no evidence) but also cannot generate evidence (tool unavailable). The framework's robustness depends entirely on platform reliability.

## Dependencies and Conflicts

### Depends On
- Platform tools (Skill, Task, Bash, Read, Write, Edit) are highly reliable
- Git operations succeed given correct parameters
- The underlying infrastructure (filesystem, network, model API) is stable

### Conflicts With
- Robust system design principles (handle all error paths)
- Environments with unreliable tool access (sandboxed, rate-limited, intermittent)
- Defensive programming practices the framework itself advocates in systematic-debugging

### Related Patterns
- Pipeline (each stage assumes the previous stage's tools worked)
- Escalation (exists for logical blocks but not tool failures)

### Related Interceptions
- None — the absence of tool-failure interceptions is itself the finding. The framework intercepts reasoning failures (rationalization, sycophancy, premature claims) but not infrastructure failures.
