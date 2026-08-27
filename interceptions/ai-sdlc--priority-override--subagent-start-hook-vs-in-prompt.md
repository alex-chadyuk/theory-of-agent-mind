# Interception: SubagentStart Hook Injection Overrides In-Prompt Governance Drift

## Metadata
- **Framework**: AI-SDLC (plugin v0.8.1)
- **Type**: priority-override
- **Target Failure Mode**: Subagent context vacuum — SessionStart hooks do NOT fire for subagents in Claude Code (verified in `runAgent.ts:532-543`), so without explicit per-subagent injection the developer / reviewer / rebase-resolver subagents would start with zero governance context
- **Delivery Mechanism**: dedicated `subagent-start.js` hook that injects a TIGHTER context than SessionStart, every time a subagent spawns
- **Date Cataloged**: 2026-05-11

## Source Evidence

- **File**: ai-sdlc-plugin/hooks/subagent-start.js
- **Lines**: 7-15
- **Quote**:
> Why this exists separately from session-start.js: SessionStart hooks do NOT
> fire for subagents (verified in claude-code source: runAgent.ts:532-543
> dispatches executeSubagentStartHooks instead of processSessionStartHooks).
> Without this hook the developer subagent and reviewers would run with no
> governance context at all.

- **Lines**: 58-74
- **Quote**:
> // Subagents get a TIGHTER prompt than the main session — they don't drive
> // the lifecycle (no pre-commit checklist, no PR creation), they just do their
> // stage. The hard rules are the same.
>
> let context = `## AI-SDLC Governance (subagent context)
> ...
> ### Hard rules — NEVER violate
> - **Never merge PRs** (\`gh pr merge\`)
> - **Never force-push** (\`git push --force\`/\`-f\`)
> - **Never close PRs or issues** (\`gh pr close\`, \`gh issue close\`)
> - **Never delete branches** (\`git branch -D\`/\`-d\`)
> - **Never run destructive git** (\`git reset --hard\`, ...`

## The Interception

### Trigger
Every spawn of a Claude Code subagent (developer, reviewers, rebase-resolver, refinement-reviewer). The Claude Code harness fires `SubagentStart` hooks specifically (NOT `SessionStart`).

### Redirect
Inject a tighter governance context: hard rules + blockedActions + blockedPaths + permittedExternalPaths reminder. Drop the pre-commit checklist (subagents don't drive lifecycle).

### Mechanism
Dedicated hook (`subagent-start.js`) reads `.ai-sdlc/agent-role.yaml`, parses `blockedActions` and `blockedPaths`, formats a markdown context block, returns it via `hookSpecificOutput.additionalContext`. Claude Code injects the context into the subagent's session.

## Failure Mode Analysis

### What Goes Wrong Without This
Subagent spawns with only its frontmatter prompt + the user's task description. Without governance context:
- Developer subagent doesn't know about `blockedActions` and might attempt `gh pr merge` (the PreToolUse hook would catch this, but the subagent would loop trying).
- Reviewer subagents don't know about `blockedPaths` and might suggest fixes for `.ai-sdlc/*.yaml`.
- Rebase-resolver doesn't know about the per-task `permittedExternalPaths`.

The framework empirically verified that SessionStart does NOT fire (cited line range in `runAgent.ts`); without this hook the subagents would run in a context vacuum.

### How Common Is This Failure
Every subagent spawn. The framework treats subagent context as a first-class concern.

### Model Specificity
N/A — this is a Claude Code platform behaviour. The interception is platform-specific.

## Layering

### Layer Depth
Meta-priority-override on the Claude Code harness's default behaviour. The framework's PreToolUse hook catches violations regardless of whether the subagent has context; the SubagentStart hook makes the subagent *aware* of the rules so it doesn't even try.

### Related Interceptions
- `ai-sdlc--attention-director--session-start-blocked-actions-injection` — main-session counterpart
- `ai-sdlc--attention-director--mcp-get-governance-context-fallback` — explicit on-demand tool
- All `blockedActions` and `blockedPaths` guardrails — what the context reminds the subagent of

### Guards Pattern
Guards the governance-aware subagent pattern. Without subagent-start, the framework's verbal rules would only reach the main session, leaving subagents to discover the structural rules empirically.

### Based On Assumption
Subagents are stateless across spawns. Context must be re-injected at every spawn boundary. The platform's default (no injection) is unacceptable for governance-bearing subagents.

## Effectiveness

### Evidence of Effectiveness
- Hermetic test at `subagent-start.test.mjs`.
- Empirical provenance: cites `runAgent.ts:532-543` as the source of the SessionStart non-firing behaviour.
- Tighter prompt than SessionStart (no pre-commit checklist, no setup warnings) — calibrated for subagent scope.

### Potential Weaknesses
- The injection happens at spawn; if the subagent loses context mid-session (context overflow), there's no re-injection.
- Subagents using the Codex bridge run in a sandbox where the harness may not honor the same hook surface — they rely on the prompt-level repetition of the rules.

### Comparable Approaches
Claude Code's "system reminders" do similar injection. AI-SDLC's distinction is the *dedicated* subagent hook explicitly distinct from SessionStart, with rationale traceable to the harness source.

## Theory Linkage

Supports **externalization-theory** in the prosthetic-cognition direction: governance lives in YAML, gets injected into the subagent's prompt, doesn't depend on subagent memory across spawns. Supports **compliance-theory** structure-based: context injection is mechanical, not relying on subagent self-pull.
