# Assumption: The User Is a Technical Decision Authority Who Reviews and Approves at Every Gate

## Metadata
- **Framework**: superpowers
- **Category**: user-interaction
- **Explicitness**: explicit
- **Strength**: hard-requirement
- **Date Extracted**: 2026-03-28

## Source Evidence

### Primary Source
- **File**: skills/brainstorming/SKILL.md
- **Lines**: 12-14
- **Quote**:
> Do NOT invoke any implementation skill, write any code, scaffold any project, or take any implementation action until you have presented a design and the user has approved it. This applies to EVERY project regardless of perceived simplicity.

### Supporting Evidence
- **File**: skills/using-superpowers/SKILL.md, lines 20-26 — User instructions override everything: "**User's explicit instructions** (CLAUDE.md, GEMINI.md, AGENTS.md, direct requests) — highest priority. **Superpowers skills** — override default system behavior where they conflict. **Default system prompt** — lowest priority."
- **File**: skills/brainstorming/SKILL.md, lines 127-131 — User reviews spec before implementation: "After the spec review loop passes, ask the user to review the written spec before proceeding: 'Spec written and committed to `<path>`. Please review it and let me know if you want to make any changes before we start writing out the implementation plan.' Wait for the user's response."
- **File**: skills/writing-plans/SKILL.md, lines 138-144 — User chooses execution mode: "**Plan complete and saved... Two execution options:** 1. Subagent-Driven (recommended)... 2. Inline Execution... **Which approach?**"
- **File**: skills/receiving-code-review/SKILL.md, lines 84-86 — User mediates external review conflicts: "IF conflicts with your human partner's prior decisions: Stop and discuss with your human partner first."
- **File**: skills/receiving-code-review/SKILL.md, lines 97-98 — User overrides reviewer: "**your human partner's rule:** 'You and reviewer both report to me. If we don't need this feature, don't add it.'"
- **File**: skills/systematic-debugging/SKILL.md, lines 210-211 — User decides on architecture: "**Discuss with your human partner before attempting more fixes.** This is NOT a failed hypothesis - this is a wrong architecture."
- **File**: skills/test-driven-development/SKILL.md, lines 24-25 — User can grant exceptions: "**Exceptions (ask your human partner):** Throwaway prototypes, Generated code, Configuration files."

## The Assumption

The framework assumes the user is a technically sophisticated decision authority who will actively participate at every quality gate in the workflow: reviewing designs, approving specs, choosing execution modes, mediating between conflicting recommendations, granting exceptions to rules, and making architectural decisions when the agent is stuck. The user is assumed to understand the implications of their approvals — they can evaluate whether a design is sound, whether a spec is complete, and whether TDD should be skipped for a particular case. The user is never bypassed: even when the framework gives the agent significant autonomy (e.g., SDD execution), it preserves user approval at the entry (spec) and exit (finishing branch) points.

## Why This Is an Assumption

Many users of AI coding agents are not deeply technical. Some want to describe an outcome and receive working code without intermediate review steps. The framework's multi-gate approval process assumes a user who is willing and able to review a design spec, understand implementation plans, evaluate execution mode tradeoffs, and make informed decisions about TDD exceptions. A framework making the opposite assumption might optimize for autonomous execution: accept a high-level goal, make design decisions internally, implement without intermediate approval, and present only the final result for review. The superpowers framework never provides this "autopilot" path.

## Implications

The framework produces a highly interactive workflow with multiple blocking gates. The brainstorming phase alone has three user-blocking points: clarifying questions (one at a time), design approval (section by section), and spec review. The planning phase adds execution mode selection. If the agent hits 3+ fix failures, it must stop and consult the user about architecture. This means the framework is unsuitable for fully autonomous operation — it requires a user who is present, responsive, and technically capable. The framework's value proposition is "higher quality through structured collaboration" rather than "autonomous code generation."

## Dependencies and Conflicts

### Depends On
- User is available for synchronous interaction (multiple blocking gates)
- User can evaluate design documents and implementation plans
- User understands enough about TDD, architecture, and testing to make informed exception decisions
- User is willing to engage with the multi-step approval process

### Conflicts With
- "Fire and forget" autonomous agent workflows
- Non-technical users who want working code from a description
- Asynchronous workflows where the user checks back periodically
- High-volume task execution where per-task approval is impractical

### Related Patterns
- Review-gate (quality checkpoint before proceeding)
- Pipeline (sequential phases with gates)
- Escalation (involving humans when agent is stuck)

### Related Interceptions
- HARD-GATE on brainstorming: no implementation without design approval
- "Ask your human partner" for TDD exceptions
- "Discuss with your human partner" for 3+ debugging failures
