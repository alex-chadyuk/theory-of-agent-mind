# Assumption: The User Can Self-Select an Appropriate Autonomy Mode

## Metadata
- **Framework**: PRD-Taskmaster
- **Category**: user-interaction
- **Explicitness**: explicit
- **Strength**: strong-default
- **Date Extracted**: 2026-05-07

## Source Evidence

### Primary Source
- **File**: prd-taskmaster/SKILL.md
- **Lines**: 237-247
- **Quote**:
> **If Autonomous Execution selected**, ask execution mode:
> - **Sequential to Checkpoint** (recommended): Tasks one-by-one until next USER-TEST
> - **Parallel to Checkpoint**: Independent tasks in parallel until USER-TEST
> - **Full Autonomous**: All tasks parallel, skip user validation
> - **Manual Control**: User decides each task
>
> **AI judgment**: Recommend mode based on context:
> - First-time/critical: Sequential
> - Experienced/non-critical: Parallel
> - Trusted/time-critical: Full Autonomous
> - Complex/learning: Manual

### Supporting Evidence
- **File**: prd-taskmaster/SKILL.md.pre-codify, Lines 842-851 — same recommendation logic, plus the explicit "⭐ Claude Recommends: Mode {N}" surface.
- **File**: prd-taskmaster/SKILL.md.pre-codify, Lines 818-822 — Full Autonomous warning: "WARNING: Skips manual validation".
- **File**: prd-taskmaster/SKILL.md, Lines 285-288 — "Full Autonomous: Maximum parallelization (up to 5 concurrent). Auto-complete USER-TEST tasks."

### Quote (default-route)
- **File**: prd-taskmaster/SKILL.md, Lines 232-235
> - **Show TaskMaster Commands** (default): Display command reference, then exit skill
> - **Autonomous Execution**: Ask follow-up for execution mode

## The Assumption

PRD-Taskmaster assumes the user is capable of self-selecting an appropriate autonomy/parallelism mode after a brief description of each — including correctly identifying their work as "first-time / critical" vs "experienced / non-critical" vs "trusted / time-critical". The framework provides an LLM recommendation (Step 11's "AI judgment: Recommend mode based on context") but treats the user's selection as authoritative. The autonomy-mode escalation is consensual, not earned.

## Why This Is an Assumption

This is a meaningful trust position. A framework with a more conservative posture would (a) only unlock Full Autonomous after N successful Sequential runs, (b) require explicit acknowledgement of the warning, or (c) refuse to offer Full Autonomous on first use. PRD-Taskmaster offers all four modes in a single AskUserQuestion menu, ranks Sequential as "recommended", but allows immediate selection of Full Autonomous on a fresh invocation — relying on the in-line warning ("skip user validation") and the user's self-knowledge.

## Implications

- A new user who optimistically selects Full Autonomous on their first run gets up-to-5x parallelism + auto-completed USER-TESTs — the highest-risk configuration with no prior experience.
- The "Show TaskMaster Commands (default)" exit path is the safest — the framework's actual default is to NOT execute autonomously and instead hand off to the user.
- The mode descriptions lean on adjective vocabulary ("trusted", "time-critical", "experienced") that the user must self-apply; there is no checklist of "are you ready for Full Autonomous?".
- This is structurally similar to consenting to a "skip safety prompts" toggle — frameworks that take adversarial-user threat models more seriously do not let users opt-out of safety on first contact.
- The "AI judgment" recommendation gives the LLM a chance to talk the user out of a risky choice, but the user can override.

## Dependencies and Conflicts

### Depends On
- Users accurately self-assess their experience and the criticality of the work.
- Users read the inline warnings on Full Autonomous.
- The LLM's mode recommendation is good enough to nudge most users to safer choices.
- The default ("Show TaskMaster Commands") is meaningfully safer than the autonomy modes.

### Conflicts With
- Frameworks that earn-autonomy through demonstrated reliability.
- Frameworks that require explicit per-mode acknowledgements.
- Threat models that treat the user as susceptible to convenience pressure.

### Related Patterns
- 4-mode autonomy ladder (Sequential → Parallel → Full → Manual).
- Mode-recommendation as `cognitive/perspective-taking` (LLM advises, user decides).

### Related Interceptions
- "Full Autonomous: ... skip user validation" inline warning (SKILL.md:240).
- "AI judgment: Recommend mode based on context" — attention-director toward safe default.

### Theory Linkage
- **autonomy-theory** (graduated-autonomy): the framework presents a discrete ladder, but trust the user to pick their rung.
- **compliance-theory** (persuasion-based): the rung-recommendation is persuasion, not gating.
