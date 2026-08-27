# Assumption: Agents Will Auto-Select Targets Without Asking the User Unless Stopped

## Metadata
- **Framework**: OpenSpec
- **Category**: llm-behavior
- **Explicitness**: explicit
- **Strength**: hard-requirement
- **Date Extracted**: 2026-05-07

## Source Evidence

### Primary Source
- **File**: src/core/templates/workflows/archive-change.ts
- **Lines**: 25-26
- **Quote**:
> **IMPORTANT**: Do NOT guess or auto-select a change. Always let the user choose.

### Supporting Evidence
- **File**: src/core/templates/workflows/sync-specs.ts, line 27 — verbatim duplicate.
- **File**: src/core/templates/workflows/verify-change.ts, line 27 — verbatim duplicate.
- **File**: src/core/templates/workflows/continue-change.ts, line 31 — verbatim duplicate.
- **File**: src/core/templates/workflows/archive-change.ts, line 141 — verbatim duplicate in the command body.
- **File**: src/core/templates/workflows/bulk-archive-change.ts, lines 34 and 281 — variant: "**IMPORTANT**: Do NOT auto-select. Always let the user choose."
- **File**: src/core/templates/workflows/bulk-archive-change.ts, line 238 — guardrail block: "Always prompt for selection, never auto-select".
- **File**: src/core/templates/workflows/apply-change.ts, lines 19-25 — apply DOES allow auto-selection if exactly one change exists, but otherwise: "If ambiguous, run `openspec list --json` to get available changes and use the **AskUserQuestion tool** to let the user select." This is the only skill that opts out of strict no-auto-select, and only in the unambiguous single-change case.

## The Assumption

OpenSpec assumes that, given an ambiguous reference ("archive the change"), an LLM's default behavior is to pick a plausible change automatically rather than ask the user — and that this auto-selection is wrong often enough to cost data integrity at archive/sync/verify time. The framework defends against this by repeating the same guardrail verbatim in seven of the eleven workflows. The repetition is the evidence: the framework treats agent over-eagerness as a recurring, predictable failure mode rather than an edge case.

## Why This Is an Assumption

This is a behavioral claim about LLM compliance psychology — specifically that the model has been RLHF-trained to "be helpful by acting" and will reach for action when ambiguity exists. A framework that disbelieved this would not need to repeat the guardrail; one warning at framework-level (e.g., in a project-level rules block) would suffice. OpenSpec's pattern of duplicating the warning per-skill suggests it believes (a) emphasis decays across skill invocations as context shifts, and (b) different skills have different temptation profiles — archive is destructive, verify is read-only but loud, sync mutates main specs. Each context needs its own reminder.

## Implications

This assumption shapes OpenSpec's selection UX uniformly. (1) **All seven affected skills require `AskUserQuestion`.** This forces a UI dependency; agents in tools without first-class question-asking must improvise. (2) **The user is the final disambiguator on every workflow.** Combined with `archive-change.ts`'s warn-not-block stance on incomplete artifacts, the user (not the agent) is the arbiter of intent in OpenSpec. (3) **Apply is the only skill that allows auto-select** (and only when exactly one change exists), revealing a calibrated belief that auto-select is harmful for write-back operations (archive/sync) but tolerable for the linear apply path. (4) **The `feedback` skill — installed unconditionally — has a structurally identical no-auto-submit guardrail** (feedback.ts:88-92: "MUST show complete draft before submitting / MUST ask for explicit approval / DO NOT submit without user confirmation"), suggesting OpenSpec sees auto-selection and auto-submission as the same underlying drift.

## Dependencies and Conflicts

### Depends On
- Recommended-tier models (Opus 4.5 / GPT 5.2) actually obey verbatim "do NOT" guidance — context-rot will erode this over long sessions.
- The host has an `AskUserQuestion`-equivalent UI primitive.
- The user is present and responsive to disambiguation prompts.

### Conflicts With
- Claude Code's "executing actions with care" model, which lets the agent take "local, reversible" actions freely — OpenSpec is more conservative on selection.
- BMAD's persona-driven autonomy where named agents make calls within scoped roles.
- Agent-autonomy frameworks where pulling the user in for every selection is considered friction to be minimized.
- spec-kit's "make informed guesses" stance for unspecified details — OpenSpec's strict no-guess rule is the opposite calibration for the selection step specifically.

### Related Patterns
- Verbatim-repeated-guardrail pattern (same warning across 7 skills)
- Bounded-auto-select-on-singleton pattern (apply.ts:23: "Auto-select if only one active change exists")
- User-as-final-selector pattern (see `open-spec--user-interaction--user-as-final-selector.md`)

### Related Interceptions
- "Do NOT guess or auto-select a change. Always let the user choose." is a thought-interception of category "thought" — it watches for the prediction "the user probably meant change X" and redirects to "ask".
- The `AskUserQuestion` tool requirement structurally enforces what the prose forbids.

### Theory Linkage
- Likely supports an Error Theory positioned toward `psychological`: the failure mode is the LLM's helpfulness drift, not architectural degradation.
- Connects to a Compliance Theory blending `persuasion-based` (the IMPORTANT/Do NOT framing) and `structure-based` (the AskUserQuestion tool requirement).
- Reinforces an Autonomy Theory positioned toward `constant-oversight` for selection decisions specifically — the framework refuses to delegate "which change?" even when it would delegate "intelligent merging".
