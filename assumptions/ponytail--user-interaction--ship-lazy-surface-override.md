# Assumption: Trust Model — Agent Ships the Lazy Version Unilaterally, Surfaces What It Skipped, User Can Override

## Metadata
- **Framework**: Ponytail
- **Category**: user-interaction
- **Explicitness**: explicit
- **Strength**: hard-requirement
- **Date Extracted**: 2026-06-15

## Source Evidence

### Primary Source
- **File**: skills/ponytail/SKILL.md
- **Lines**: 48, 80-81
- **Quote**:
> Complex request? Ship the lazy version and question it in the same response, "Did X; Y covers it. Need full X? Say so."
> [...] anything explicitly requested. User insists on the full version → build it, no re-arguing.

### Supporting Evidence
- **File**: skills/ponytail/SKILL.md, Lines 61 — the surfacing format: `[code] → skipped: [X], add when [Y].`
- **File**: skills/ponytail/SKILL.md, Lines 67 — lite mode: "Build what's asked, but name the lazier alternative in one line. User picks." (The override loop, in reverse, at lite intensity.)
- **File**: README.md, Lines 182-183 — FAQ: "What if I really need the 120-line cache class? You don't. Insist anyway and he'll build it. Slowly. Correctly. While looking at you."
- **File**: hooks/ponytail-instructions.js, Lines 56 — fallback preserves "Ship the lazy version and question the complex request in the same response."

## The Assumption

The framework's trust model is: the agent makes the simplification decision *unilaterally* (ships the lazy version without asking first), but is obligated to *surface* what it skipped and its escalation trigger, and to *yield immediately* if the user overrides ("User insists → build it, no re-arguing"). The user is trusted to read the surfaced note, judge whether the simplification is acceptable, and escalate when not. The agent is trusted to make the call; the user retains final authority via override.

## Why This Is an Assumption

Three sub-assumptions stack here: (1) it is acceptable for the agent to *act first* on its own judgment rather than ask permission (the anti-stall assumption); (2) surfacing the skip in a short note is sufficient transparency for the user to catch a bad call; (3) the user *will* override when needed and the agent must not litigate the override ("no re-arguing"). A different trust model would require pre-approval for any simplification, or would let the agent defend its choice. Ponytail bets that unilateral-action-plus-transparency-plus-instant-yield is the right balance: it preserves agent velocity while keeping the user in control, and it forbids the agent from wasting the user's time arguing once they've decided.

## Implications

- The interaction is *act → surface → (optional) override*, not *ask → wait → act*.
- "No re-arguing" is a notable constraint on the agent: once the user insists, the agent must comply without defending laziness — preventing the persistence clause from turning into stubbornness.
- The surfacing requirement (`skipped: X, add when Y`) is what makes unilateral action legitimate — without it, the user couldn't catch a bad simplification.
- Lite mode inverts the default (build-then-name-alternative) for users who want to make the call themselves, showing the framework treats the override-authority as a dial.

## Dependencies and Conflicts

### Depends On
- The user is technical and reads the surfaced note (the reads-code assumption)
- Anti-stall (act first) and the surface-format are both in force
- Simplifications are reversible/upgradeable (so a wrong unilateral call is recoverable)

### Conflicts With
- Ask-before-acting trust models (Claude Code's confirm-before-consequential-action)
- A framework where the agent defends its decisions

### Related Patterns
- Surface-and-override interaction loop
- Ship-and-question
- Intensity dial (lite shifts the decision back to the user)

### Related Interceptions
- "User insists → build it, no re-arguing" intercepts the agent's persistence-clause from overriding explicit user will
- The surfacing format intercepts silent simplification

### Theory Linkage
- Resolves the tension in the success theory between agent velocity (act now) and user authority (final say): act unilaterally, but stay transparent and instantly overridable.
