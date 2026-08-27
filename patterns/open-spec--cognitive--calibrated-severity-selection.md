# Pattern: Calibrated Severity Selection (Prefer-Lower-Severity Rule)

## Metadata
- **Framework**: OpenSpec (v1.3.1)
- **Domain**: cognitive
- **Pattern Type**: uncertainty-handling
- **Rigidity**: strongly-recommended (within verify skill)
- **Date Cataloged**: 2026-05-07

## Source Evidence

### Primary Source
- **File**: `OpenSpec/src/core/templates/workflows/verify-change.ts`
- **Lines**: 147-153
- **Quote**:
> **Verification Heuristics**
>
> - **Completeness**: Focus on objective checklist items (checkboxes, requirements list)
> - **Correctness**: Use keyword search, file path analysis, reasonable inference - don't require perfect certainty
> - **Coherence**: Look for glaring inconsistencies, don't nitpick style
> - **False Positives**: When uncertain, prefer SUGGESTION over WARNING, WARNING over CRITICAL
> - **Actionability**: Every issue must have a specific recommendation with file/line references where applicable

### Additional Occurrences
- `verify-change.ts:127-141` — bucket definitions: CRITICAL ("Must fix before archive"), WARNING ("Should fix"), SUGGESTION ("Nice to fix"), each with examples (incomplete tasks → CRITICAL; spec/design divergences → WARNING; pattern inconsistencies → SUGGESTION).
- `verify-change.ts:142-145` — final assessment statements branch on severity: "If CRITICAL issues: 'X critical issue(s) found. Fix before archiving.' / If only warnings: 'No critical issues. Y warning(s) to consider. Ready for archive (with noted improvements).' / If all clear: 'All checks passed. Ready for archive.'"

## Pattern Description

When the agent has a finding to report but is uncertain whether it's a real problem, OpenSpec mandates a **lower-severity bias**: select SUGGESTION instead of WARNING, WARNING instead of CRITICAL when the underlying evidence is ambiguous. The rule is calibrated, not invariant — clear evidence still produces CRITICAL findings — but the *directional* preference is explicitly downward when uncertainty is in play.

The pattern combines two distinct rules:

1. **Severity ladder** — every issue is tagged CRITICAL / WARNING / SUGGESTION, each with named consequences (CRITICAL = "must fix before archive"; WARNING = "should fix"; SUGGESTION = "nice to fix"). The ladder is shared across the three audit dimensions of verify (Completeness × Correctness × Coherence).
2. **Uncertainty-to-severity mapping** — when the agent's confidence is below "obvious", it must downgrade rather than upgrade. This is the inverse of the usual security-mindset default ("when in doubt, escalate").

The pattern is also reinforced by the explicit assessment language: only CRITICAL findings produce "Fix before archiving"; WARNING and SUGGESTION findings produce "Ready for archive (with noted improvements)". So the calibration directly shapes the user-visible recommendation.

## Underlying Theory

OpenSpec believes that an agent doing audit work has two failure modes, and the LLM-typical one is over-flagging:

- **False CRITICAL** — agent reports a CRITICAL issue based on weak evidence (e.g., a keyword search miss). User dismisses; trust in the audit decays.
- **False clean** — agent reports no issues when problems exist. User over-trusts; problem ships.

Frameworks vary in which they fear more. OpenSpec's verify is non-blocking (the report is advisory, not a gate), so the cost of false CRITICAL is high (it produces noise the user must dismiss) while the cost of false clean is bounded by other QA layers (Zod validation, archive warnings, downstream review). The **lower-severity bias** is calibrated to this asymmetry: a SUGGESTION costs little when wrong; a CRITICAL costs trust when wrong.

The pattern is also a metacognitive intervention: the agent is asked to **self-monitor confidence** and let confidence influence severity selection. This is uncertainty-handling explicitly externalized — the agent's epistemic state is encoded into the report's severity tags rather than hidden behind a binary "is this a problem?".

A subtler effect: by giving the agent three severity slots, the pattern eliminates the "everything looks bad → mark everything CRITICAL" failure mode. The presence of SUGGESTION as a legitimate destination relieves pressure on CRITICAL.

## Mechanism

### Structure
1. For each finding, agent constructs evidence (file location, scenario name, keyword match).
2. Agent assesses confidence (typically a binary "obvious / inferred" judgment from the heuristics: keyword search, design header extraction, etc.).
3. Agent maps to severity:
   - High confidence + impactful → CRITICAL
   - Medium confidence or moderate impact → WARNING
   - Low confidence or low impact → SUGGESTION
4. Each issue receives an actionable recommendation with file:line references.
5. Final assessment computed by the highest-severity bucket present.

### Enforcement
- **Prompt** — `verify-change.ts:152` is the explicit "prefer SUGGESTION over WARNING, WARNING over CRITICAL" rule.
- **Per-dimension heuristics** are also calibrated downward: "Correctness: don't require perfect certainty"; "Coherence: don't nitpick style".
- **Output structure** — the report template forces severity bucketing; ungrouped findings would be invalid output.
- **Final-assessment template** — the framework hard-codes the user-facing message conditional on severity, which means severity selection has direct user-facing consequences.

### Variations
- **Verify** — the canonical instance (Completeness/Correctness/Coherence × CRITICAL/WARNING/SUGGESTION).
- **Bulk-archive** — implicit calibration in the conflict-resolution branch ("If neither implemented → skip spec sync, warn user"). Same lower-severity bias when uncertain (warn vs. proceed).
- **Archive** — non-blocking warnings on incomplete artifacts/tasks: "Don't block archive on warnings - just inform and confirm" (`archive-change.ts:111`). Warning-not-blocking is the structural counterpart of severity calibration.

## Cross-References

### Relies On Assumptions
- That LLMs can perform self-confidence assessment reliably enough to drive severity selection.
- That users prefer high-precision audits over high-recall (fewer flags, all real) — encoded in the asymmetric cost model.
- That non-blocking verify is the right gate model (so over-flagging is more costly than under-flagging).

### Protected By Interceptions
- "Every issue must have a specific recommendation with file/line references" prevents agents from emitting unactionable findings to fill quota.
- "Don't nitpick style" (Coherence heuristic) explicitly truncates the long tail of low-value SUGGESTION items.

### Composes With Patterns
- `open-spec--cognitive--three-dimension-audit-reasoning` — the severity axis of the 3×3 audit matrix.
- `open-spec--behavioral--warn-not-block-archive` — same calibrated-confidence philosophy applied to archive gating.

### Instances Across Frameworks
- **Spec Kit**: `analyze` produces severity tags but doesn't include an explicit "prefer lower severity" rule.
- **GSD**: planner has a similar-spirit "anti-enterprise pattern detection" calibration (avoid false-flagging legitimate complexity).
- **Claude Code**: Verification Specialist scans for "shortcuts" and "claims" but uses pass/fail not severity tiers.
- The explicit prefer-lower-severity-on-uncertainty rule is OpenSpec-distinctive among analyzed frameworks.

### Theory Linkage
Implements **error-theory** at a hybrid position: psychological (recognizes LLM over-flagging tendency) + architectural (encodes severity in output structure rather than just instruction). Also implements **quality-theory** by accepting that some quality findings are advisory rather than blocking — connects to the framework's "fluid not rigid" stance.

## Economic Attributes
- **Cost Tier**: low — the pattern adds no extra reasoning cost; it shifts which slot the agent picks for an existing finding.
- **When to Skip**: not skippable within verify; the rule applies whenever a finding is generated.
- **Tradeoff**: better-calibrated reports at the cost of potentially under-flagging real issues; the framework accepts this because verify is non-blocking and other QA layers exist.
