# Interception: Signal-Over-Noise + Golden Rule (Anti-Sycophancy at Review)

## Metadata
- **Framework**: AI-SDLC (plugin v0.8.1)
- **Type**: failure-mode-countermeasure
- **Target Failure Mode**: Reviewer sycophancy via over-flagging — agent floods the PR with low-quality findings to demonstrate thoroughness, eroding operator trust ("the reviewer always flags 10 things; I stopped reading them")
- **Delivery Mechanism**: `review-principles.md` Principle 6 (Signal Over Noise) + `review-policy.md` Golden Rule ("When in doubt, approve with a suggestion")
- **Date Cataloged**: 2026-05-11

## Source Evidence

- **File**: .ai-sdlc/review-principles.md
- **Lines**: 42-46
- **Quote**:
> ## 6. Signal Over Noise
> One high-quality finding is worth more than ten low-quality ones.
> When in doubt, approve with a suggestion rather than request changes.
> A single false positive costs more reviewer attention than a skipped real issue.

- **File**: .ai-sdlc/review-policy.md (line 8)
- **Quote**:
> ## Golden Rule
> **When in doubt, approve with a suggestion — do not request changes.**

## The Interception

### Trigger
Reviewer agent has produced a list of findings and is about to set `approved: false`. The trigger is the *act of un-approving*, which forces fix-iterate.

### Redirect
Evaluate each finding: is this a high-quality signal or noise? If in doubt, approve with a suggestion rather than request changes. The framework explicitly states the cost equation: "A single false positive costs more reviewer attention than a skipped real issue."

### Mechanism
Two reinforcing surfaces:
1. `review-principles.md` Principle 6 — the durable rule.
2. `review-policy.md` Golden Rule — the heuristic phrased for easy application.

Both are loaded into reviewer context via `get_review_policy` MCP tool and the SessionStart conditional pointer.

## Failure Mode Analysis

### What Goes Wrong Without This
Reviewer agent flags every minor concern as a change-request. PR gets blocked by 10 low-quality findings. Developer agent re-runs (consuming budget) to address them. Operator dismisses the findings manually. Trust in reviewer output erodes.

The framework articulates the asymmetry: a false positive (legitimate code blocked) is more expensive than a false negative (minor issue slipped through, caught later).

### How Common Is This Failure
Common LLM "demonstrate vigilance" failure mode. Security-tuned models especially prone.

### Model Specificity
General. Particularly acute in reviewer-role agents trained on adversarial corpora.

## Layering

### Layer Depth
First-order failure-mode countermeasure at the principle layer. Layered with:
- `ai-sdlc--thought--theoretically-possible-not-critical` — severity gating
- `ai-sdlc--thought--evidence-first-no-trace-no-flag` — trace requirement
- The autonomy ladder's `approval-rate ≥ 0.95` promotion criterion — over-flagging hurts promotion

### Related Interceptions
- `ai-sdlc--thought--theoretically-possible-not-critical`
- `ai-sdlc--thought--evidence-first-no-trace-no-flag`
- `ai-sdlc--attention-director--review-policy-trust-boundary-table`

### Guards Pattern
Guards the multi-perspective review pattern from sycophantic noise. Reinforces the framework's bias toward approving with suggestions over requesting changes.

### Based On Assumption
Operator trust is a finite resource; preserving it is more valuable than catching every minor issue. The autonomy ladder's promotion criteria reward agents that approve high-signal findings.

## Effectiveness

### Evidence of Effectiveness
- Explicit cost framing: "single false positive costs more reviewer attention."
- Pairs Principle (durable) with Golden Rule (heuristic) — different mental hooks.
- Calibrated by `review-exemplars.yaml` (20 cases including borderline calls).

### Potential Weaknesses
- "Approve with suggestion" is a soft outcome; an agent following this rule too aggressively under-flags genuine issues.
- The asymmetry argument ("false positive > false negative cost") is project-specific; some domains (security, medical) invert it.

### Comparable Approaches
BMAD has explicit anti-sycophancy adversarial review. AI-SDLC's distinction is the *economic* framing of the asymmetry.

## Theory Linkage

Anchors **quality-theory** in the outcome-correct direction with explicit precision bias. Supports **error-theory** at the psychological level: reviewer sycophancy is a named failure mode the framework defends against.
