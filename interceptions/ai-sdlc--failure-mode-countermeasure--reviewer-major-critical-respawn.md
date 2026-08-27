# Interception: ReviewerMajorOrCritical — Respawn Dev With Combined Feedback (Budget 2)

## Metadata
- **Framework**: AI-SDLC (plugin v0.8.1)
- **Type**: failure-mode-countermeasure
- **Target Failure Mode**: Reviewer feedback that goes unaddressed — three parallel reviewers (code, test, security) return findings; without an orchestration mechanism their feedback would either be merged manually or ignored
- **Delivery Mechanism**: orchestrator-failure-patterns.yaml `ReviewerMajorOrCritical` mode with budget=2 + `executeFixReview()` in orchestrator + MAX_REVIEW_FIX_ATTEMPTS=2 cap
- **Date Cataloged**: 2026-05-11

## Source Evidence

- **File**: .ai-sdlc/orchestrator-failure-patterns.yaml
- **Lines**: 38-41
- **Quote**:
> - mode: ReviewerMajorOrCritical
>   budget: 2
>   escalateImmediately: false
>   description: 'Aggregated reviewer verdict has any critical or major finding. Re-spawn dev with combined reviewer feedback.'

- **File**: ai-sdlc-plugin/commands/execute.md (Step 9 reference)
- **Quote**: "Step 9 iterate — `executeFixReview()` re-spawns developer with combined feedback (capped at MAX_REVIEW_FIX_ATTEMPTS=2)."

## The Interception

### Trigger
The Step 8 aggregator combines findings from the three reviewers. Any `severity: critical | major` finding fires the handler.

### Redirect
Re-spawn the developer subagent with combined reviewer feedback. The developer addresses the findings, re-runs verification, re-commits, re-pushes (going back through the full pipeline). Reviewer fan-out re-runs. If after 2 fix attempts the reviewers still find critical/major, escalate to `needs-human-attention`.

### Mechanism
Combination of:
1. Pure-aggregator at Step 8 that produces a unified findings list.
2. `executeFixReview()` orchestrator function that re-spawns the developer with the findings as context.
3. The MAX_REVIEW_FIX_ATTEMPTS=2 cap encoded both in code and in the failure-patterns catalogue.

## Failure Mode Analysis

### What Goes Wrong Without This
Reviewers flag issues; without a fix-iterate mechanism the operator must:
- Read each finding manually.
- Re-prompt the developer or fix manually.
- Re-run reviewers manually.

For autonomous orchestration this would break the loop. The respawn handler keeps the loop autonomous up to budget.

### How Common Is This Failure
Every PR where reviewers find anything substantive. The respawn handler is the dominant correction path.

### Model Specificity
N/A — orchestrator-level.

## Layering

### Layer Depth
First-order architectural countermeasure within the broader budget pattern. Layered with:
- The reviewer's own severity gating (no `failureScenario` = not critical)
- The Golden Rule biasing reviewers toward approve-with-suggestion
- The MAX_REVIEW_FIX_ATTEMPTS=2 cap

### Related Interceptions
- `ai-sdlc--failure-mode-countermeasure--orchestrator-budget-per-mode` — parent pattern
- `ai-sdlc--thought--theoretically-possible-not-critical` — what the reviewer is supposed to *not* trigger this on
- `ai-sdlc--failure-mode-countermeasure--signal-over-noise-golden-rule` — reviewer-side anti-noise pair

### Guards Pattern
Guards the iterative-refinement pattern in the review surface. Reinforces "reviewers find, dev fixes, reviewers re-check."

### Based On Assumption
Reviewer feedback is actionable; the developer can address it in 2 attempts. Beyond 2 attempts something else is wrong (calibration drift, ambiguous task, etc.) that warrants human attention.

## Effectiveness

### Evidence of Effectiveness
- Budget=2 explicit in two places (code + YAML).
- Per-handler test coverage.
- The respawn keeps the autonomous loop running.

### Potential Weaknesses
- Combined feedback can be too long; developer subagent must triage.
- Iterative respawns consume API budget.
- Reviewer over-flagging amplifies cost via respawn cycles.

### Comparable Approaches
Most frameworks have iterative review but not with budget caps at the orchestration level. AI-SDLC's distinction is the explicit budget + handler.

## Theory Linkage

Supports **autonomy-theory** in the graduated-autonomy direction: respawn-with-budget keeps the loop autonomous while preserving escalation. Supports **economic-theory** at the iteration cap level.
