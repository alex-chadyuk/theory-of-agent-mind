# Assumption: Users Will Review and Approve Agent-Drafted Outputs Before Submission

## Metadata
- **Framework**: OpenSpec
- **Category**: user-interaction
- **Explicitness**: explicit
- **Strength**: hard-requirement
- **Date Extracted**: 2026-05-07

## Source Evidence

### Primary Source
- **File**: src/core/templates/workflows/feedback.ts
- **Lines**: 86-94
- **Quote**:
> **Guardrails**
>
> - MUST show complete draft before submitting
> - MUST ask for explicit approval
> - MUST anonymize sensitive information
> - ALLOW user to modify draft before submitting
> - DO NOT submit without user confirmation
> - DO include relevant technical context
> - DO keep conversation-specific insights

### Supporting Evidence
- **File**: src/core/templates/workflows/feedback.ts, lines 96-110 — explicit confirmation script: "Always ask: 'Here's the feedback I've drafted: ... Does this look good? I can modify it if you'd like, or submit it as-is.' Only proceed with submission after user confirms."
- **File**: src/core/templates/workflows/feedback.ts, lines 33-39 — anonymization rules act as quality preconditions for the user's review (replace paths, API keys, company names, personal names, URLs).
- **File**: src/core/templates/workflows/onboard.ts, lines 218-251 — onboarding's Phase 5: "DO: Draft the proposal content (don't save yet) ... PAUSE - Wait for user approval/feedback. After approval, save the proposal." Same draft-then-approve pattern in a different skill.
- **File**: src/core/templates/workflows/onboard.ts, lines 388-391 — Phase 8 tasks: "**PAUSE** - Wait for user to confirm they're ready to implement. Save to openspec/changes/<name>/tasks.md."
- **File**: README.md, line 99 — "select it with `openspec config profile` and apply with `openspec update`" — even profile configuration follows a propose-then-apply pattern.

## The Assumption

OpenSpec assumes users will actively engage with agent-drafted outputs — reading them, considering modifications, and giving explicit approval — at every step where the agent produces user-facing content. The pattern recurs across `feedback` (anonymized drafts), `onboard` (proposal/tasks PAUSE-and-confirm), and the broader workflow's archive prompt-on-warnings posture. The user is not just a final disambiguator; they are an active reviewer of agent output.

## Why This Is an Assumption

This is a behavioral claim about both users (they will engage) and agents (they need approval). A framework that disbelieved either side would: (a) auto-submit feedback (minimum-friction model), (b) batch-confirm at the end of a workflow rather than per-artifact, (c) provide a "trusted mode" where approval is implicit. OpenSpec instead pays the friction cost of per-artifact review, betting it is worth it. The assumption shows up most starkly in `feedback.ts`, where the *only* purpose of the skill is to anonymize and submit feedback, and yet four out of seven guardrails are about user approval — anonymization is in service of a meaningful review, not a substitute for it.

## Implications

(1) **The agent is a drafter, not an author.** Every user-facing artifact (feedback body, proposal content, task list) is positioned as a draft the user owns. (2) **Onboarding teaches the rhythm.** Onboard's EXPLAIN → DO → SHOW → PAUSE pattern (`onboard.ts:557`) deliberately enforces draft-review-approve cadence so the user internalizes it; subsequent solo work is expected to follow the same cadence even when not explicitly prompted. (3) **No feedback leaks without consent.** Combined with anonymization, this is OpenSpec's primary defense against accidental data exposure — the user must approve, and they are seeing the anonymized draft. (4) **Disengaged users break the model.** A user who hits "yes" reflexively without reading effectively bypasses OpenSpec's quality safety net. The framework offers no defense against rubber-stamping. (5) **The pattern doesn't extend to apply.** Notably, `apply-change.ts` lets the agent loop through tasks without per-task approval (only "Pause if ... task is unclear / Implementation reveals a design issue / Error or blocker / User interrupts"). Implementation work runs more autonomously than authorship work — a deliberate split.

## Dependencies and Conflicts

### Depends On
- The user is in-session and willing to read drafts (links to `open-spec--user-interaction--solo-developer-or-small-team.md`).
- The anonymization rules are sufficient (`<path>`, `<redacted>`, `<company>`, `<user>`, `<url>` placeholders) — they are illustrative, not exhaustive.
- The host harness allows the agent to display drafts and wait for response.

### Conflicts With
- BMAD's "Absolutely DO NOT stop" stance which mandates the agent push through to completion.
- Auto-mode-style frameworks where approval is implicit on tool-use.
- Spec Kit's heavier per-phase gating which approves at *milestones* rather than per-artifact.

### Related Patterns
- Draft-then-approve pattern (feedback, onboard)
- EXPLAIN → DO → SHOW → PAUSE (onboard.ts:557)
- Per-artifact review (instead of batch-confirmation)

### Related Interceptions
- "MUST show complete draft before submitting / MUST ask for explicit approval / DO NOT submit without user confirmation" (feedback.ts:88-92) — multi-rule approval interception.
- "PAUSE - Wait for user approval/feedback" (onboard.ts:251, 391) — explicit pause-for-approval interception.

### Theory Linkage
- Strongly supports a Specification Theory positioned toward `collaborative-discovery`: agent drafts, user refines, both iterate.
- Connects to an Autonomy Theory toward `constant-oversight` for authorship work specifically (apply work is more autonomous — see split mentioned above).
- Reinforces a Compliance Theory toward `structure-based`: the PAUSE markers and MUST-rules structurally compel approval, rather than merely persuading.
