# Assumption: Agents Will Over-Escalate Severity Unless Calibrated Toward Lower Bands

## Metadata
- **Framework**: OpenSpec
- **Category**: llm-behavior
- **Explicitness**: explicit
- **Strength**: strong-default
- **Date Extracted**: 2026-05-07

## Source Evidence

### Primary Source
- **File**: src/core/templates/workflows/verify-change.ts
- **Lines**: 147-153
- **Quote**:
> **Verification Heuristics**
>
> - **Completeness**: Focus on objective checklist items (checkboxes, requirements list)
> - **Correctness**: Use keyword search, file path analysis, reasonable inference - don't require perfect certainty
> - **Coherence**: Look for glaring inconsistencies, don't nitpick style
> - **False Positives**: When uncertain, prefer SUGGESTION over WARNING, WARNING over CRITICAL
> - **Actionability**: Every issue must have a specific recommendation with file/line references where applicable

### Supporting Evidence
- **File**: src/core/templates/workflows/verify-change.ts, lines 316-323 — same heuristics block in the slash-command body.
- **File**: src/core/templates/workflows/verify-change.ts, lines 142-145 — final assessment uses these severity bands directly: "If CRITICAL issues: 'X critical issue(s) found. Fix before archiving.' / If only warnings: 'No critical issues. Y warning(s) to consider. Ready for archive (with noted improvements).' / If all clear: 'All checks passed.'"
- **File**: src/core/templates/workflows/verify-change.ts, lines 169 — "No vague suggestions like 'consider reviewing'" — anti-low-content interception that lives in the same heuristics framework.
- **File**: docs/workflows.md, lines 277 — "Verify won't block archive, but it surfaces issues you might want to address first." Verify is non-blocking, so over-escalation has high cost (false alarms) and low protective value (won't actually halt anything).

## The Assumption

OpenSpec assumes that LLMs, when asked to audit something, will tend to over-flag — escalating uncertainty into WARNING/CRITICAL severity when SUGGESTION/WARNING would be more accurate. The verify skill therefore explicitly anchors the agent toward the *lower* end of the severity scale ("prefer SUGGESTION over WARNING, WARNING over CRITICAL") — the opposite calibration of frameworks that worry about under-flagging. The "don't nitpick style" and "don't require perfect certainty" notes are companion calibrations.

## Why This Is an Assumption

This is a specific compliance-psychology claim: that an LLM acting as an auditor experiences a kind of social-proof / authority drift toward making findings sound more serious than they are (similar to over-zealous code review). A framework that disbelieved this would either: (a) not bother with severity tiers (collapse to a single "issues found" list), (b) calibrate the *opposite* way ("err on the side of CRITICAL — the user can dismiss"), or (c) tie severity to programmatic checks (Spec Kit's `analyze` does some of this). OpenSpec's choice — non-blocking severity tiers + bias toward the lower end — reflects a belief that false positives at higher severity are *more* costly than missed findings, *given* that verify is advisory not blocking.

## Implications

This calibration has compound effects with the rest of OpenSpec's QA model. (1) **Verify is non-blocking AND under-calibrated.** The two design choices reinforce each other: verify will produce few CRITICAL findings, and even when it does, the user is free to archive anyway. The system is biased toward "ready for archive (with noted improvements)" rather than "blocked." (2) **The pattern matches OpenSpec's broader stance.** Archive-change's "warn-not-block" on incomplete tasks (`archive-change.ts:36-50`), the absence of constitution-check gates, the "Dependencies are enablers, not gates" principle — all reflect the same low-friction philosophy. (3) **Trust shifts to the user.** Because severity won't block, the user must read the verify report and decide. This is consistent with `open-spec--user-interaction--user-as-final-selector.md`. (4) **Anti-fluff guardrail.** "No vague suggestions like 'consider reviewing'" (line 169) is a complementary interception: don't escalate severity to feel important, AND don't pad output with vague-suggestion noise.

## Dependencies and Conflicts

### Depends On
- The recommended-tier model (Opus 4.5 / GPT 5.2) actually has the calibration headroom to comply with "prefer SUGGESTION".
- The user reads the verify report before archiving — if they skip it, the calibration choice doesn't matter.
- "Glaring inconsistencies" is recognizable to the model without per-project pattern enumeration.

### Conflicts With
- spec-kit's `analyze` severity gating, which uses CRITICAL/HIGH/MEDIUM/LOW with hard rules (CRITICAL must be resolved before /tasks).
- BMAD's adversarial review which deliberately *over-flags* ("Find at least ten issues to fix or improve" — `bmad--threat-model--agent-is-primary-adversary.md`).
- Frameworks where the auditor's job is to be paranoid, not calibrated.

### Related Patterns
- Three-tier severity (SUGGESTION / WARNING / CRITICAL) with calibration anchor
- Non-blocking-with-noted-improvements stance (verify, archive)
- Anti-vague-suggestion interception ("No 'consider reviewing'")

### Related Interceptions
- "When uncertain, prefer SUGGESTION over WARNING, WARNING over CRITICAL" (verify-change.ts:152) — direct severity-calibration interception.
- "don't require perfect certainty" (line 150) and "don't nitpick style" (line 151) — false-positive countermeasures.
- "Code references in format: `file.ts:123`" + "Specific, actionable recommendations" (lines 167-168) — anti-fluff complement.

### Theory Linkage
- Likely supports a Quality Theory positioned toward `outcome-correct`: an audit's value is whether it surfaces real, fixable issues, not whether it scores high on completeness.
- Reinforces an Autonomy Theory toward `graduated-autonomy`: auditing is delegated to the agent with calibrated severity, but the user retains the archive decision.
- Connects to a Compliance Theory blending `structure-based` (severity tiers) and `persuasion-based` (the "prefer X over Y" anchoring).
