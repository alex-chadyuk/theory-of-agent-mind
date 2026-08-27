# Assumption: The User Is the Final Selector for Every Ambiguous Action

## Metadata
- **Framework**: OpenSpec
- **Category**: user-interaction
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
- **File**: src/core/templates/workflows/sync-specs.ts, line 27 — same.
- **File**: src/core/templates/workflows/verify-change.ts, line 27 — same.
- **File**: src/core/templates/workflows/continue-change.ts, line 31 — same.
- **File**: src/core/templates/workflows/bulk-archive-change.ts, line 34 — variant: "**IMPORTANT**: Do NOT auto-select. Always let the user choose."
- **File**: src/core/templates/workflows/explore.ts, line 132 — "**The user decides** - Offer and move on. Don't pressure. Don't auto-capture."
- **File**: src/core/templates/workflows/feedback.ts, line 88-92 — "MUST show complete draft before submitting / MUST ask for explicit approval / DO NOT submit without user confirmation".
- **File**: src/core/templates/workflows/archive-change.ts, lines 36-50 — even when artifact and task completion checks fail, the framework warns rather than blocks: "Display warning ... Use **AskUserQuestion tool** to confirm user wants to proceed / Proceed if user confirms".
- **File**: docs/workflows.md, line 277 — "Verify won't block archive, but it surfaces issues you might want to address first." Verify decisions defer to the user.

## The Assumption

OpenSpec assumes the user — not the agent and not the CLI — is the only authority that can resolve ambiguity, decide when warnings are acceptable, and approve destructive operations. Selection ambiguity ("which change?"), incompleteness warnings (incomplete artifacts, incomplete tasks, sync state), and feedback submissions all funnel to the user via `AskUserQuestion`. There is no autonomous tier; even when the agent has high confidence (e.g., "the most recently modified change is probably it"), the rule is to ask, not act.

## Why This Is an Assumption

This is a trust-model claim: that the cost of asking the user (latency, friction, interrupted flow) is always lower than the cost of getting it wrong. A framework that disbelieved this would: (a) trust agent inference for "obvious" cases (Claude Code's auto mode), (b) provide an `--auto` or `--yes` flag that bypasses confirmation for power users, or (c) tier its prompts so simple selections happen silently and only complex ones escalate. OpenSpec's uniform "always ask" rule represents a maximalist trust-the-user position, especially notable given that the framework otherwise positions itself as "fluid not rigid · easy not complex" — easy doesn't mean "agent decides for you."

## Implications

(1) **High user-presence burden.** Every workflow assumes the user is in-session and responsive; OpenSpec is inappropriate for batch/CI-style automation. (2) **The `AskUserQuestion` tool is a hard dependency.** Tools without an equivalent UI primitive (skills-only tools like Forge / Kimi / Trae) must improvise via plain text. (3) **The user is also the *quality gate*.** Combined with verify being non-blocking and archive being warn-not-block, OpenSpec's quality model is: format-validation by Zod, *everything else* by the user. The framework deliberately keeps the agent on a tight leash for selection while delegating quality-judgment to the human. (4) **Bulk-archive is the only exception.** Bulk-archive's conflict resolution actually delegates the *judgment* to the agent ("agentic conflict resolution by inspecting codebase"), but still requires user confirmation of the resulting batch — selection-tier still belongs to the user, even when judgment-tier is delegated.

## Dependencies and Conflicts

### Depends On
- The user is present and responsive (see `open-spec--user-interaction--solo-developer-or-small-team.md`).
- The host harness exposes a question-asking primitive (`AskUserQuestion` or equivalent).
- The user has the context to disambiguate (knows what changes exist, knows their own past intent).

### Conflicts With
- Claude Code's "executing actions with care" gradient — Claude Code allows local reversible actions freely; OpenSpec asks for selection regardless of reversibility.
- spec-kit's `make informed guesses` stance for unspecified spec details (spec-kit defaults to action; OpenSpec defaults to ask, at least for selection).
- BMAD's persona-scoped autonomy.
- CI/automation-style workflows where there is no interactive user.

### Related Patterns
- Bounded-auto-select-on-singleton (apply.ts:23) — the only carve-out
- AskUserQuestion-as-disambiguation primitive (used in 7 of 11 skills)
- User-confirmation-on-warning pattern (archive-change.ts:36-50)

### Related Interceptions
- "Do NOT guess or auto-select a change. Always let the user choose." (multiple files) — verbatim repeated thought interception.
- "**The user decides** - Offer and move on. Don't pressure. Don't auto-capture." (explore.ts:132) — user-autonomy interception specific to explore.

### Theory Linkage
- Strongly supports an Autonomy Theory positioned toward `constant-oversight` for selection decisions specifically (despite OpenSpec being relatively permissive elsewhere).
- Connects to a Compliance Theory blending `persuasion-based` (verbatim "do NOT" warnings) and `structure-based` (the AskUserQuestion tool requirement).
