# Assumption: Each Skill Should Run in a Fresh Context Window

## Metadata
- **Framework**: BMAD-METHOD
- **Category**: user-interaction
- **Explicitness**: explicit
- **Strength**: recommendation
- **Date Extracted**: 2026-03-31

## Source Evidence

### Primary Source
- **File**: src/core-skills/bmad-help/SKILL.md
- **Lines**: 71
- **Quote**:
> Recommend running each skill in a **fresh context window**

### Supporting Evidence
- **File**: src/bmm-skills/4-implementation/bmad-dev-story/workflow.md, Lines 443
> **Tip:** For best results, run `code-review` using a **different** LLM than the one that implemented this story.

- **File**: src/bmm-skills/4-implementation/bmad-code-review/steps/step-02-review.md, Lines 17-18
> Launch parallel subagents without conversation context. If subagents are not available, generate prompt files in `{implementation_artifacts}` — one per reviewer role below — and HALT. Ask the user to run each in a separate session (ideally a different LLM) and paste back the findings.

- **File**: src/bmm-skills/4-implementation/bmad-quick-dev/step-04-review.md, Lines 9
> Review subagents get NO conversation context.

## The Assumption

BMAD assumes that users should start new context windows for each skill invocation, rather than chaining skills within a single conversation. The help system explicitly recommends this. Code review goes further, recommending not just a fresh context but a different LLM entirely. Review subagents receive "NO conversation context" by design. This reflects the context-rot assumption applied to user workflow: accumulated conversation history pollutes subsequent skill execution.

## Why This Is an Assumption

This assumes users are willing to manage multiple context windows, restart conversations, and potentially switch between LLM providers between workflow phases. The opposite assumption would be that users prefer a continuous conversation thread where they move naturally from one skill to the next, and that the LLM can manage its own context effectively. Frameworks making that assumption would design for conversation continuity, with context management handled internally rather than through user-initiated window switches.

## Implications

The user experience is fragmented across multiple sessions: one session for story creation, a new session for development, another session (ideally with a different LLM) for code review. This increases the friction of using the framework but potentially improves output quality. It also means the framework cannot assume cross-skill context continuity -- each skill must discover and load its own context from files rather than relying on conversation history. This reinforces the file-system-as-state-machine assumption: files are the continuity mechanism that spans context windows.

## Dependencies and Conflicts

### Depends On
- Users are willing to manage multiple context windows
- File-based state transfer is sufficient for cross-skill continuity
- Context freshness genuinely improves output quality
- Users have access to multiple LLM providers (for cross-model review)

### Conflicts With
- Continuous conversation workflow models
- User expectations of seamless skill chaining
- Single-provider environments

### Related Patterns
- File-based state persistence for cross-session continuity
- Independent context windows per skill
- Cross-model review recommendation
- "NO conversation context" for review subagents

### Related Interceptions
- Fresh context recommendation as anti-pollution guidance
- Different LLM recommendation as anti-blind-spot guidance

### Theory Linkage
- Context pollution accumulates across skills within a session
- Cross-model diversity catches model-specific blind spots
