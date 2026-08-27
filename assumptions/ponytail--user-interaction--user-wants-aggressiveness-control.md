# Assumption: The User Wants to Control the Aggressiveness of the Constraint (Intensity Dial)

## Metadata
- **Framework**: Ponytail
- **Category**: user-interaction
- **Explicitness**: explicit
- **Strength**: strong-default
- **Date Extracted**: 2026-06-15

## Source Evidence

### Primary Source
- **File**: skills/ponytail/SKILL.md
- **Lines**: 64-74
- **Quote**:
> | **lite** | Build what's asked, but name the lazier alternative in one line. User picks. |
> | **full** | The ladder enforced. Stdlib and native first. Shortest diff, shortest explanation. Default. |
> | **ultra** | YAGNI extremist. Deletion before addition. Ship the one-liner and challenge the rest of the requirement in the same breath. |

### Supporting Evidence
- **File**: skills/ponytail/SKILL.md, Lines 26 — "Switch: `/ponytail lite|full|ultra`."
- **File**: README.md, Lines 142 — "`/ponytail ultra` exists for when the codebase has wronged you personally."
- **File**: hooks/ponytail-config.js, Lines 18 — `RUNTIME_MODES = ['off', 'lite', 'full', 'ultra']` plus the statusline badge that surfaces the current level.
- **File**: hooks/ponytail-statusline.sh / .ps1 (per framework report) — display the active intensity, so the user always sees the current setting.

## The Assumption

The framework assumes the user wants a single-axis control over *how aggressively* the minimization constraint binds — and that one dial (lite / full / ultra, plus off) captures the meaningful variation in user need. It assumes the user's preference is not binary (lazy or not) but graded: sometimes "name the alternative but build what I asked" (lite), sometimes "enforce the ladder" (full), sometimes "delete first, argue with the requirement" (ultra).

## Why This Is an Assumption

A framework could expose no dial (one fixed behavior) or many orthogonal knobs (per-rung toggles, per-domain settings). Ponytail assumes the *right* abstraction for user control is a single gain dial on one behavior, and that three named levels are enough granularity. This bets that (a) users want *some* control over aggressiveness (not just on/off), (b) they want it as one intuitive axis rather than a config surface, and (c) the variation they care about is "how hard to push minimalism," not "which kinds of minimalism." It is consistent with the zero-config stance: control is offered, but as a minimal one-axis runtime command, not configuration.

## Implications

- Control is a runtime command (`/ponytail <level>`), persisted to a flag file, surfaced in the statusline — not a config file.
- The dial only varies aggressiveness, never *direction*; there is no level that makes the agent more thorough or more verbose.
- 'ultra' lets the agent "challenge the rest of the requirement" — at max aggression the agent is licensed to push back on scope, an interaction stance the user must opt into.
- 'lite' shifts decision authority to the user (build-then-name-alternative), so the dial also controls *who decides*, not just how aggressively.

## Dependencies and Conflicts

### Depends On
- The user-wants-less-code assumption (the dial only goes toward less)
- The zero-config stance (control is a command, not config)

### Conflicts With
- A fixed-behavior framework with no user control
- A multi-knob configurable framework

### Related Patterns
- Intensity-dial (single-axis behavioral gain control) pattern
- Statusline badge (surfacing current state)

### Related Interceptions
- The persisted flag + statusline intercept ambiguity about which mode is active

### Theory Linkage
- Bridges the prescriptive-constraint and advisory-at-the-boundary stance: the dial lets the user tune *how* prescriptive the single constraint is, without changing what it constrains.
