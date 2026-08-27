# Interception: Evidence-First — No Trace, No Flag

## Metadata
- **Framework**: AI-SDLC (plugin v0.8.1)
- **Type**: thought
- **Target Failure Mode**: "This looks wrong" reviewer hallucination — reporting a finding based on surface-pattern recognition rather than executing-the-code-in-your-head, producing findings that don't correspond to any reachable execution path
- **Delivery Mechanism**: prompt-text (review-principles.md Principle 1, Evidence-First)
- **Date Cataloged**: 2026-05-11

## Source Evidence

- **File**: .ai-sdlc/review-principles.md
- **Lines**: 6-10
- **Quote**:
> ## 1. Evidence-First
>
> Only report findings where you can trace the code path to a concrete failure.
> If you cannot describe WHO is affected and HOW, it is not critical or major.
> "This looks wrong" is never sufficient — trace the execution.

## The Interception

### Trigger
A reviewer thought beginning with "this looks wrong" or "this seems off" — pattern-recognition without execution-trace. The trigger phrase is named verbatim so the model catches itself.

### Redirect
Trace the actual code path: identify WHO is affected (caller, end-user, system component) and HOW (what input causes the failure, what state is corrupted). If neither can be filled, suppress the finding entirely or downgrade to suggestion.

### Mechanism
Inline principle text in `review-principles.md`. Required reading for all reviewer agents (referenced from `code-reviewer.md`, `code-reviewer-codex.md`, `test-reviewer.md`, `test-reviewer-codex.md`, `security-reviewer.md`). The principle is durable — it replaces specific suppression rules with a general rule that applies even to unseen patterns.

## Failure Mode Analysis

### What Goes Wrong Without This
Reviewer scans diff, recognises a pattern that "looks unsafe" (e.g., unsanitised input, missing null check), flags it without verifying whether the path is actually reachable or whether downstream code already handles the case. Result: PR receives findings the developer has to dismiss or argue against, slowing the autonomous loop.

### How Common Is This Failure
The framework promotes Evidence-First to Principle 1 of 7 — top priority. Implicitly the framework treats pattern-matching-without-trace as the *primary* reviewer failure mode.

### Model Specificity
LLMs are pattern-matching engines by construction; flagging-by-resemblance is their natural mode. The interception explicitly redirects from resemblance to execution-trace.

## Layering

### Layer Depth
First-order interception. Pairs with `ai-sdlc--thought--theoretically-possible-not-critical` (severity gating) to form a two-stage filter: first, can you trace? second, if traced, is the failure concrete? Both checks must pass for critical/major.

### Related Interceptions
- `ai-sdlc--thought--theoretically-possible-not-critical` — the severity-gating partner
- `ai-sdlc--thought--context-awareness-before-flag` — "read surrounding code before flagging"
- `ai-sdlc--attention-director--review-principles-mandatory-read` — the attentional director that ensures principles are loaded

### Guards Pattern
Guards the reviewer epistemology — distinguishes "real defect" from "looks-defective." Reinforces the verify-before-claim behavioral pattern at the review surface.

### Based On Assumption
LLM reviewers will pattern-match to surface anti-patterns rather than execute the code mentally; without explicit trace-required framing, the model will flag based on appearance. The fix is to redirect attention from the pattern to the trace.

## Effectiveness

### Evidence of Effectiveness
- Promoted to Principle 1 — primacy effect.
- The accompanying `review-exemplars.yaml` corpus shows true positives (real bugs with traceable paths) vs false positives (suspicious-looking but unreachable).
- Reinforced in three places: principles, agent prompts, review-policy threat model.

### Potential Weaknesses
- "Trace the execution" is an instruction; the model can fabricate a trace that's plausible but incorrect. There's no automated verifier that the trace is real.
- For complex codebases the trace may require reading many files the reviewer may not have time to read.
- The principle conflicts with throughput when the reviewer has limited context budget.

### Comparable Approaches
Similar to OpenSpec's "calibrated severity" but more demanding — Evidence-First requires *trace*, not just severity calibration. Superpowers has analogous "verify before claim" patterns but at the developer rather than reviewer surface.

## Theory Linkage

Anchors AI-SDLC's **error-theory** in the architectural direction at the review surface: reviewer failures are framed as architectural (insufficient trace depth) rather than psychological. Combined with the prompt-layer "this looks wrong" interception, the framework treats reviewer errors as both psychological (the trigger thought) and architectural (the principle structure that demands trace).
