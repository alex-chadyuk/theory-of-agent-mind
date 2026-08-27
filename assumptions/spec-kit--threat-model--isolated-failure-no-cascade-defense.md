# Assumption: Command Failures Are Isolated Events Without Cascade Propagation

## Metadata
- **Framework**: spec-kit
- **Category**: threat-model
- **Explicitness**: implicit-absence
- **Strength**: background-assumption
- **Date Extracted**: 2026-03-31

## Source Evidence

### Primary Source
- **File**: templates/commands/implement.md
- **Lines**: 157-162
- **Quote**:
> - Report progress after each completed task
> - Halt execution if any non-parallel task fails
> - For parallel tasks [P], continue with successful tasks, report failed ones
> - Provide clear error messages with context for debugging
> - Suggest next steps if implementation cannot proceed

### Supporting Evidence
- **File**: templates/commands/specify.md, lines 99-100 -- Only error handling is: `If empty: ERROR "No feature description provided"`. No guidance for what happens if the shell script fails, if the template cannot be loaded, or if the spec validation loop fails to converge.
- **File**: templates/commands/plan.md, lines 67-70 -- Constitution check can produce "ERROR if violations unjustified" but there is no rollback, no partial-result preservation, no circuit-breaker mechanism.
- **File**: templates/commands/analyze.md, lines 99-125 -- Analysis produces severity levels (CRITICAL/MAJOR/MINOR) but there is no enforcement mechanism for what happens when CRITICAL issues are found -- the command merely reports.
- Absence: No command template references retry logic, rollback procedures, partial state cleanup, or cascade failure detection.

## The Assumption

Spec Kit implicitly treats each command failure as an isolated event. If /speckit.specify fails, the user simply re-runs it. If /speckit.plan produces a constitution violation, the user fixes the plan and re-runs. There is no concept of failure cascading through the artifact chain: a subtly wrong specification does not trigger downstream alerts during planning, and a flawed plan does not trigger upstream re-validation of the spec. The analyze command provides cross-artifact consistency checking but only when explicitly invoked -- it is not automatically triggered by downstream artifact changes.

The only cascade defense is the artifact dependency chain itself: downstream commands read upstream artifacts, so a fundamentally broken specification will visibly fail during planning. But subtle errors (a missing edge case in the spec, an ambiguous requirement that gets resolved differently in planning vs. implementation) can propagate silently through the entire pipeline.

## Why This Is an Assumption

Error propagation is a known risk in multi-stage pipelines. Get-Shit-Done explicitly models cascade failures with circuit breakers (3-attempt limits, STOP escalation). Superpowers models cascade risk through its subagent distrust pattern ("finished suspiciously quickly"). Spec Kit's silence on cascade failure suggests either the framework considers the risk low (specifications are reviewed by humans, so errors are caught at review gates) or the framework has not yet matured to address this concern (version 0.4.4.dev0).

## Implications

Users bear full responsibility for detecting when an upstream error has polluted downstream artifacts. The framework provides no alerting for "this plan may be based on a stale/modified specification" or "these tasks were generated from a plan that has since been modified." The analyze command can detect some cross-artifact inconsistencies but must be explicitly invoked. A user who modifies a specification after generating a plan has no mechanism to know that the plan is now potentially invalid.

## Dependencies and Conflicts

### Depends On
- Human review at each pipeline stage catches errors before they cascade
- The artifact cascade's requirement for upstream artifacts provides some natural error visibility
- The analyze command is available as a manual cascade-checking tool

### Conflicts With
- Get-Shit-Done's circuit-breaker patterns (3-attempt limits, STOP escalation)
- Superpowers' subagent distrust pattern (independent verification of outputs)
- Best practices in pipeline design that include cascade detection and rollback

### Related Patterns
- Artifact cascade (the pipeline through which errors could propagate)
- Linear pipeline with soft gates (gates are advisory, not blocking)

### Related Interceptions
- None. No interception exists for cascade failure detection or propagation alerting.

### Theory Linkage
- Reflects an error theory that positions errors as individual-stage problems rather than systemic pipeline risks. The framework's primary defense against cascading errors is its heavy investment in specification quality -- if the spec is right, downstream artifacts should be right.
