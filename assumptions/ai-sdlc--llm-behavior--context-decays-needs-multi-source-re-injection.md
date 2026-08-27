# Assumption: Governance Context Decays in Long Sessions and Must Be Re-Injected

## Metadata
- **Framework**: AI-SDLC
- **Category**: llm-behavior
- **Explicitness**: implicit-structural
- **Strength**: hard-requirement
- **Date Extracted**: 2026-05-11

## Source Evidence

### Primary Source
- **File**: `ai-sdlc-plugin/hooks/subagent-start.js`
- **Lines**: 8-16
- **Quote**:
> Why this exists separately from session-start.js: SessionStart hooks do NOT
> fire for subagents (verified in claude-code source: runAgent.ts:532-543
> dispatches executeSubagentStartHooks instead of processSessionStartHooks).
> Without this hook the developer subagent and reviewers would run with no
> governance context at all.

### Supporting Evidence
- **File**: framework report — Context Management section
> SessionStart (hooks/session-start.js): parses .ai-sdlc/agent-role.yaml, emits structured additionalContext with role, goal, constraints, blocked paths, blocked actions, the four NEVER trio (merge/close/force-push), pre-commit checklist…
> SubagentStart (hooks/subagent-start.js): tighter context — drops the pre-commit checklist (subagents don't drive lifecycle) but keeps the six hard rules and permittedExternalPaths advisory.
> Skill autoContext (ai-sdlc-governance/SKILL.md): autoContext: true triggers automatic load at session start; duplicates much of the SessionStart context but in skill format so it stays in the skill index.

- The same NEVER trio appears in `session-start.js`, `subagent-start.js`, `SKILL.md`, `CLAUDE.md`, `developer.md`, `execute.md`, `rebase-resolver.md`, and on the `agent-role.yaml` source — at least 8 surfaces inject the same rules.

## The Assumption

AI-SDLC assumes that governance rules degrade in salience over a session — the longer the conversation, the more likely the model is to "forget" or de-emphasise the hard rules — and that the only reliable countermeasure is to **re-inject the rules from multiple independent surfaces**. SessionStart, SubagentStart, autoContext skill, prompt body, hook deny-reasons, MCP `get_governance_context` tool, CLAUDE.md inclusion at session start — all carry the same rule set in slightly different forms.

## Why This Is an Assumption

A counter-belief held by some frameworks is that *one well-placed instruction is enough* — load the rules on session start, trust them to persist. AI-SDLC explicitly contradicts this with its architecture. The framework writes SubagentStart as a separate hook precisely because the SessionStart context does not propagate to subagents ("Without this hook the developer subagent and reviewers would run with no governance context at all"). The framework even has a comment locating the upstream Claude Code source (`runAgent.ts:532-543`) where this was empirically verified. The investment in eight surfaces of duplicated rules tells us the framework treats rule decay as a load-bearing failure mode.

## Implications

- The "Hard rules (NEVER violate)" block is duplicated across at least 8 framework artifacts.
- A separate SubagentStart hook exists solely to re-inject context that the SessionStart hook would have provided in a main-session.
- The MCP server exposes `get_governance_context` and `get_review_policy` tools — letting subagents (and the main session) re-fetch the same content as a tool call, in case the hook-injected context was truncated.
- The autoContext skill is the third re-injection layer at session-load time.
- `subagent-start.js` is tighter than `session-start.js` (drops the pre-commit checklist) — the framework calibrates re-injected content by recipient.

## Dependencies and Conflicts

### Depends On
- The Claude Code platform's hook system firing reliably on every session and subagent spawn.
- Re-injection actually working — the LLM weighting the most recent governance content over older context.

### Conflicts With
- Frameworks that rely on a single-source-of-truth for rules (those see AI-SDLC's duplication as anti-DRY).

### Related Patterns
- Multi-surface duplication pattern (same rule, many voices).
- Per-recipient calibration pattern (subagents get a tighter version of the rules than main sessions).
- Hook-based context injection pattern (SessionStart and SubagentStart as two distinct attention-direction surfaces).

### Related Interceptions
- The duplicated NEVER trio is a context-injection interception running on every subagent spawn.
- `get_governance_context` MCP tool is an on-demand re-injection surface.

### Theory Linkage
Linked to the **error theory** — the framework's error model includes context-rot / attention-decay (architectural failure mode), addressed by re-injection. Linked to the **compliance theory** — the framework engineers compliance through repetition across independent surfaces, mirroring the "three-register" compliance pattern from Claude Code analysis.
