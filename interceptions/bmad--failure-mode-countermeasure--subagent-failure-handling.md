# Interception: Subagent Failure Handling (Proceed with Remaining Layers)

## Metadata
- **Framework**: BMAD-METHOD
- **Type**: failure-mode-countermeasure
- **Target Failure Mode**: Total workflow failure when one review subagent crashes or times out
- **Delivery Mechanism**: prompt-text
- **Date Cataloged**: 2026-03-31

## Source Evidence

- **File**: src/bmm-skills/4-implementation/bmad-code-review/steps/step-02-review.md
- **Lines**: 27
- **Quote**:
> **Subagent failure handling**: If any subagent fails, times out, or returns empty results, append the layer name to `{failed_layers}` (comma-separated) and proceed with findings from the remaining layers.

- **File**: src/bmm-skills/4-implementation/bmad-code-review/steps/step-03-triage.md
- **Lines**: 42-43
- **Quote**:
> If `{failed_layers}` is non-empty, report which layers failed before announcing results. If zero findings remain after dropping dismissed AND `{failed_layers}` is non-empty, warn the user that the review may be incomplete rather than announcing a clean review.

## The Interception

### Trigger
During code review Step 2, when one of the three parallel review subagents (Blind Hunter, Edge Case Hunter, Acceptance Auditor) fails, times out, or returns empty results.

### Redirect
Instead of failing the entire review or retrying the failed subagent indefinitely, the workflow records the failure and continues with results from the remaining layers. The triage step later warns the user about the incomplete review rather than presenting partial results as complete.

### Mechanism
A degraded-mode protocol: (1) record the failed layer name, (2) proceed with available results, (3) report the gap to the user during triage. The downstream warning ("review may be incomplete rather than announcing a clean review") prevents a clean-looking result when the review was actually partial.

## Failure Mode Analysis

### What Goes Wrong Without This
Multi-subagent workflows can fail entirely when one subagent crashes, causing the parent to HALT with no results. This wastes the successful subagents' findings and blocks the workflow. Alternatively, the parent might silently ignore the failure and present partial results as complete, giving false confidence.

### How Common Is This Failure
Moderate. Subagent failures occur due to model rate limits, context length exceeded errors, timeout limits, and parsing failures. In a three-subagent review, the probability of at least one failure is non-trivial.

### Model Specificity
All LLM platforms that support subagent spawning. More common in environments with strict timeout or rate limits.

## Layering

### Layer Depth
First-order countermeasure addressing infrastructure-level failures.

### Related Interceptions
- Quick-dev step-04 generates review prompt files as a fallback when subagents are unavailable
- The "warn the user" in triage prevents false confidence from incomplete reviews
- Three parallel review layers provide redundancy -- even with one failure, two layers still produce findings

### Guards Pattern
Guards the review reliability pattern -- ensuring the review process degrades gracefully rather than failing catastrophically.

### Based On Assumption
Subagent failures are inevitable in production environments. The framework assumes that a partial review with transparency about gaps is more valuable than a failed review with no results.

## Effectiveness

### Evidence of Effectiveness
The downstream integration (triage step modifies its "clean review" messaging based on `{failed_layers}`) shows thoughtful design -- the failure isn't just handled, it's propagated to the user's decision-making context.

### Potential Weaknesses
If the most critical review layer fails (e.g., the Acceptance Auditor for a spec-heavy change), proceeding with the remaining layers may give false assurance. The framework treats all layer failures equally rather than distinguishing between critical and non-critical review layers.

### Comparable Approaches
Neither Get-Shit-Done nor Superpowers explicitly address subagent failure handling. This is specific to BMAD's multi-subagent review architecture.
