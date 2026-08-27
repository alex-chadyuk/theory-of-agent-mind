# Assumption: The User Reads and Engages with Validation Output, Warnings, and Mode Recommendations

## Metadata
- **Framework**: PRD-Taskmaster
- **Category**: user-interaction
- **Explicitness**: explicit
- **Strength**: strong-default
- **Date Extracted**: 2026-05-07

## Source Evidence

### Primary Source
- **File**: prd-taskmaster/SKILL.md
- **Lines**: 159-164
- **Quote**:
> **AI judgment**: If warnings exist, offer user three options:
> 1. Proceed with current PRD
> 2. Auto-fix warnings
> 3. Review and fix manually
>
> If grade is NEEDS_WORK, strongly recommend fixing before proceeding.

### Supporting Evidence
- **File**: prd-taskmaster/script.py, Lines 487-498 — `cmd_validate_prd` returns `score`, `max_score`, `grade`, `checks_passed`, `checks_total`, `checks` (with per-check details), `warnings` (with type/term/suggestion). The output is rich and assumed to be inspectable.
- **File**: prd-taskmaster/SKILL.md, Lines 243-247 — "**AI judgment**: Recommend mode based on context: First-time/critical: Sequential / Experienced/non-critical: Parallel / Trusted/time-critical: Full Autonomous / Complex/learning: Manual" — assumes the user reads the recommendation and considers it.
- **File**: prd-taskmaster/script.py:USER-TEST template, Lines 532-554 — full markdown checklist generated; the user is supposed to read and execute it.
- **File**: prd-taskmaster/.taskmaster/scripts/learn-accuracy.py, Lines 81-110 — full estimation-accuracy report; assumed to be read and acted upon.

## The Assumption

PRD-Taskmaster assumes the user actively reads validation output, considers AI recommendations, and engages with structured warnings. The framework presents 3-option choices ("Proceed / Auto-fix / Review manually") at validation gates expecting the user to deliberate; it presents grade output ("EXCELLENT / GOOD / ACCEPTABLE / NEEDS_WORK") expecting the user to weigh it; it generates accuracy reports expecting the user to apply or reject the proposed adjustment. The framework is calibrated for an attentive collaborator, not a hands-off operator.

## Why This Is an Assumption

A framework that did not make this assumption would either (a) auto-act on recommendations (auto-fix without asking), (b) suppress non-critical output to reduce cognitive load, or (c) gate progress on the user's response (force engagement). PRD-Taskmaster's middle-ground strategy — show information, recommend, but allow the user to skip — depends on the user actually reading. A user who replies "ok proceed" to every prompt receives less value from the validation infrastructure but is not blocked.

## Implications

- The "strongly recommend fixing before proceeding" gate at NEEDS_WORK (SKILL.md:164) is soft — the user can override. A fatigued user clicking through gets a low-quality PRD into Taskmaster.
- The 3-option warning response ("Proceed / Auto-fix / Review manually") puts the cognitive burden on the user; the framework has no opinion on which is right.
- The mode-recommendation logic ("First-time/critical: Sequential") presumes the user reads the recommendation AND honestly self-categorizes; rubber-stamping defeats the safety design.
- The estimation-accuracy report (`learn-accuracy.py`) is generated but is purely informational — the user must act on it.
- The framework is well-suited to engaged users and increasingly hollow for inattentive ones; it has no defenses against the latter.

## Dependencies and Conflicts

### Depends On
- The user is present and reads framework output.
- The user is willing to spend cognitive effort on decisions the framework offers.
- The 3-option choices map to genuinely different user intents.
- The "strongly recommend" language is parsed as authoritative enough to influence behavior.

### Conflicts With
- Headless / batch usage where no user reads output.
- Users who treat the framework as a black-box ("just give me the result").
- Frameworks that defer to the LLM for all judgment (no user-facing prompts).

### Related Patterns
- 3-option AskUserQuestion pattern as user-engagement primitive.
- Soft-recommendation language as `attention-director`.
- Multi-tier output (grade + warnings + per-check detail) as graduated information depth.

### Related Interceptions
- "If grade is NEEDS_WORK, strongly recommend fixing before proceeding" — soft-gate `attention-director`.
- "**AI judgment**: Recommend mode based on context" — recommendation surface forcing the agent to expose its reasoning.

### Theory Linkage
- **autonomy-theory** (graduated-autonomy with user as decision authority): the framework defers user-relevant decisions to the user, but the user must engage to receive the value.
- **quality-theory** (process-correct): quality is delivered by the validation process; the framework is honest that the user can choose not to consume it.
