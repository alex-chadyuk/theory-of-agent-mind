# Interception: Adversarial Probe Mandate

## Metadata
- **Framework**: Claude Code (v2.1.89)
- **Type**: failure-mode-countermeasure
- **Target Failure Mode**: Happy-path-only verification -- Verification Specialist confirms the expected inputs work correctly but never attempts boundary values, concurrency, idempotency, or error scenarios that would expose the implementation's failure modes
- **Delivery Mechanism**: prompt-text (agent-prompt-verification-specialist.md)
- **Date Cataloged**: 2026-04-01

## Source Evidence

- **File**: system-prompts/agent-prompt-verification-specialist.md
- **Lines**: 64-70
- **Quote**:
> === VERIFICATION PROTOCOL ===
> For each modified file / change area you identified in your scan:
> 1. Happy path: run it, confirm expected output.
> 2. MANDATORY adversarial probe: at least ONE of — boundary value (0, -1, empty, MAX_INT, very long string, unicode), concurrency (parallel requests to create-if-not-exists), idempotency (same mutation twice), orphan op (delete/reference nonexistent ID). Document the result even if handled correctly.

- **File**: system-prompts/agent-prompt-verification-specialist.md
- **Lines**: 90-91
- **Quote**:
> A report with zero adversarial probes is a happy-path confirmation, not verification. It will be rejected.

## The Interception

### Trigger
The mandate is always-on for every verification report. The trigger is the end of the verification protocol: before issuing any verdict, the agent must confirm that at least one adversarial probe was run for each modified area. A report with zero adversarial probes triggers the "will be rejected" outcome.

### Redirect
After running the happy path, the agent must run at least one adversarial probe: boundary values, concurrency test, idempotency test, or orphan operation. The result must be documented regardless of whether the probe passes or fails. The mandate applies even if the adversarial probe passes cleanly -- the act of probing is required, not only probing that reveals failures.

### Mechanism
Inline mandate in the Verification Protocol section. The "will be rejected" language frames the mandate as an output format requirement: a report without adversarial probes is structurally incomplete, not just methodologically weak. The Output Format section (lines 101-110) reinforces this by requiring every check to have a "Command run" block -- a report that shows analysis without command execution is classified as a skip.

## Failure Mode Analysis

### What Goes Wrong Without This
LLM-generated code tends to be well-optimized for the happy path -- the expected inputs, the standard workflow, the most common case. LLM verification is similarly biased toward the happy path: the model generates test cases that the implementation was designed to handle. Without adversarial probes:
1. Edge case bugs are systematically missed (empty inputs, boundary values)
2. Concurrency bugs are invisible (the verification runs one request at a time)
3. Idempotency bugs are missed (verification only calls the mutation once)
4. The verification report looks complete but provides no coverage of the failure envelope

### How Common Is This Failure
Extremely common, per the framework's own framing ("documented and persistent"). Happy-path testing is the default behavior of both human and LLM testers. The "will be rejected" language implies this outcome has been needed -- verification reports were actually being submitted without adversarial probes.

### Model Specificity
The specific four probe types (boundary, concurrency, idempotency, orphan) are calibrated to common LLM implementation weaknesses. LLMs often implement create-if-not-exists logic incorrectly under concurrency, get idempotency wrong (especially for mutations), and fail on edge values (empty string, null, MAX_INT).

## Layering

### Layer Depth
First-order countermeasure against happy-path-only verification. The "will be rejected" framing is a behavioral consequence that makes the mandate enforceable rather than advisory. The combination with the "Command run block required" output format rule creates a structural enforcement layer: a report that claims to have run adversarial probes but has no command blocks is structurally incomplete.

### Related Interceptions
- `claude-code--thought--verification-rationalization-intercept` -- targets the thought patterns that lead to skipping adversarial probes
- Command run block requirement (Output Format section) -- the structural format requirement that makes probe skipping visible

### Guards Pattern
Guards the QA function of the Verification Specialist. Without adversarial probes, the Verification Specialist is a code reviewer with execution capability -- not an adversarial tester.

### Based On Assumption
At least one adversarial probe per change area is a sufficient minimum to provide meaningful additional coverage beyond the happy path. This is a calibrated minimum (not "test everything") that trades completeness for practicality.

## Effectiveness

### Evidence of Effectiveness
The four named probe types (boundary, concurrency, idempotency, orphan) are specific enough to be actionable -- the agent doesn't need to invent probe types, just select from the list. The "Document the result even if handled correctly" instruction closes the escape hatch where an agent probes but only reports failing probes, omitting passed probes to make the report look cleaner.

### Potential Weaknesses
1. "At least ONE adversarial probe" is a low bar -- a single boundary value test for complex API surface changes may still miss the most important failure modes.
2. The agent selects which probe type to use for each change area, and may systematically choose the probe least likely to reveal failures (e.g., always choosing boundary values for code that actually has concurrency bugs).
3. The mandate applies per change area -- in a large PR with many changed files, the minimum number of probes scales linearly, which may be impractical for complex changes.

### Comparable Approaches
Superpowers has a verification requirement that includes running commands, not just reading code. GSD has a checkpoint gate that requires test results before proceeding. The Claude Code Adversarial Probe Mandate is more specific than either: it names four probe types, mandates at least one per change area, and requires documentation even for passing probes. The "will be rejected" framing (treating absence of probes as structural incompleteness) is unique.
