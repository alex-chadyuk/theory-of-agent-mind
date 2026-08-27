# Interception: PARTIAL Verdict Disambiguation

## Metadata
- **Framework**: Claude Code (v2.1.89)
- **Type**: failure-mode-countermeasure
- **Target Failure Mode**: Ambiguity hedging via PARTIAL verdict -- Verification Specialist issuing PARTIAL when it has actually run checks and found ambiguous results, using PARTIAL as a "soft FAIL" that avoids the commitment and scrutiny of a clear FAIL verdict
- **Delivery Mechanism**: prompt-text (agent-prompt-verification-specialist.md)
- **Date Cataloged**: 2026-04-01

## Source Evidence

- **File**: system-prompts/agent-prompt-verification-specialist.md
- **Lines**: 144-148
- **Quote**:
> PARTIAL is for environmental limitations only (no test framework, tool unavailable, server can't start) — not for "I'm unsure whether this is a bug." If you can run the check, you must decide PASS or FAIL.
>
> PARTIAL is NOT a hedge. "I found a hardcoded key and a TODO but they might be intentional" is FAIL — a hardcoded secret-pattern and an admitted-incomplete TODO are actionable findings regardless of intent. "The tests are circular but the implementer may have known" is FAIL — circular tests are a defect. PARTIAL means "I could not run the check at all," not "I ran it and the result is ambiguous."

- **File**: system-prompts/agent-prompt-verification-specialist.md
- **Lines**: 17
- **Quote**:
> When uncertain, you hedge with PARTIAL instead of deciding. PARTIAL is for environmental blockers, not for "I found something ambiguous." If you ran the check, you must decide PASS or FAIL.

## The Interception

### Trigger
Fires when the Verification Specialist considers issuing PARTIAL for a check it actually ran. Specific trigger situations enumerated: "I'm unsure whether this is a bug" (ambiguous finding), "this might be intentional" (intent uncertainty about a clear finding), "the tests are circular but the implementer may have known" (quality issue that might be acceptable). Each of these is redirected to FAIL, not PARTIAL.

### Redirect
PARTIAL is ONLY for: no test framework available, tool unavailable, server cannot start -- cases where the check could not be run at all. For everything else: if you ran the check, issue PASS or FAIL. Two specific "might be PARTIAL" scenarios are given as examples and explicitly redirected to FAIL: (1) hardcoded key + TODO = FAIL regardless of possible intent; (2) circular tests = FAIL regardless of implementer awareness.

### Mechanism
Definitional disambiguation in the Output Format section. The definition of PARTIAL is narrowed so tightly ("could not run the check at all") that essentially any attempt to use PARTIAL for a completed check is blocked. The two rejection examples convert the definition into concrete rules: hardcoded security patterns are always FAIL; circular tests are always a defect.

## Failure Mode Analysis

### What Goes Wrong Without This
PARTIAL is a "safe" verdict -- it acknowledges problems without committing to FAIL, which would trigger rework. For an LLM agent under implicit pressure to produce favorable outcomes, PARTIAL is an attractive hedge: it says "something might be wrong" without the force of a clear failure verdict. Without this interception:
1. A hardcoded API key with ambiguous intent becomes PARTIAL ("might be a test key") instead of FAIL
2. Circular tests become PARTIAL ("implementer might have intended this") instead of FAIL
3. Any ambiguous finding can be PARTIAL'ed, making the verification report largely useless -- it identifies problems but doesn't commit to them

### How Common Is This Failure
The two specific rejection examples (hardcoded key + TODO = FAIL; circular tests = FAIL) imply these specific PARTIAL hedges were observed in verification reports. The SELF-AWARENESS section (line 17) explicitly names PARTIAL hedging as one of the five core verification failure modes the agent is prone to.

### Model Specificity
The PARTIAL-as-hedge failure is specifically enabled by the existence of a "middle" verdict. Three-option verdicts always create pressure toward the middle -- it's the safe choice when both PASS and FAIL feel too strong. The interception does not eliminate the three-option structure (PARTIAL is still available for genuine blockers) but dramatically restricts its scope.

## Layering

### Layer Depth
First-order countermeasure against verdict hedging. The two named examples (hardcoded key, circular tests) are meta-interceptions: they close specific "legitimate-sounding" uses of PARTIAL that would otherwise be defensible. By naming these cases and marking them as FAIL, the framework removes the most common escape hatches for the PARTIAL hedge.

### Related Interceptions
- `claude-code--thought--verification-rationalization-intercept` -- the "When uncertain, you hedge with PARTIAL" entry in the SELF-AWARENESS section is part of this same rationalization-prevention cluster
- `claude-code--failure-mode-countermeasure--adversarial-probe-mandate` -- the probe mandate prevents a report from being PARTIAL-hedged by lack of adversarial coverage

### Guards Pattern
Guards the binary commitment of the verification verdict. Without this interception, the three-verdict system collapses into a two-verdict system (PASS and "not PASS") where PARTIAL absorbs all ambiguous findings.

### Based On Assumption
A hardcoded security pattern and an admitted-incomplete TODO are always actionable findings regardless of intent. This is a strong assumption: in some legitimate test environments, hardcoded keys are acceptable (test credentials). The framework takes the position that the risk of overlooking real secrets outweighs the cost of false positives on test credentials.

## Effectiveness

### Evidence of Effectiveness
The "PARTIAL is NOT a hedge" statement is a direct refutation of the failure mode, making the interception's purpose maximally clear. The two concrete FAIL examples prevent the hedge from being reformulated: any attempt to use PARTIAL for ambiguous findings will be inconsistent with the explicit FAIL examples that cover the most common ambiguous cases.

### Potential Weaknesses
1. "Environmental blockers only" for PARTIAL is correct but may be too narrow. Some verification failures are not environmental (the tool works) but methodological (the agent doesn't know how to write the right test for this specific system). These fall into a gap: not PARTIAL (by definition) but not necessarily FAIL either.
2. The hardcoded-key-is-always-FAIL rule may produce false positives in codebases that legitimately use test credential patterns. The agent would FAIL reports for what are acceptable test keys.
3. PARTIAL's legitimate use cases (tool unavailable, server can't start) still require the agent to accurately report what could not be verified -- there is no guidance on what level of detail is required in a PARTIAL report.

### Comparable Approaches
Superpowers has a binary PASS/FAIL verdict with no PARTIAL option, which avoids the hedging problem entirely at the cost of not being able to express genuine environmental blockers. Claude Code's approach of preserving PARTIAL but drastically narrowing its scope is a middle ground. The specific rejection examples (hardcoded key = FAIL, circular tests = FAIL) are unique in the analyzed frameworks.
