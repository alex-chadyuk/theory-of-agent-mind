# Interception: DoR Gate Refuses Dispatch on `needs-clarification`

## Metadata
- **Framework**: AI-SDLC (plugin v0.8.1)
- **Type**: attention-director
- **Target Failure Mode**: Dispatch under uncertainty — orchestrator picks up a task whose acceptance criteria are vague or whose scope is ambiguous; the developer subagent has to guess intent mid-execution and produces work that doesn't match operator expectations
- **Delivery Mechanism**: `evaluationMode: enforce` in dor-config.yaml + Stage A (deterministic) + Stage B (LLM refinement-reviewer) + the slash command body refuses to proceed on `Needs Clarification` status
- **Date Cataloged**: 2026-05-11

## Source Evidence

- **File**: ai-sdlc-plugin/commands/execute.md
- **Lines**: 180 (excerpt from earlier read)
- **Quote**:
> If `Needs Clarification` (RFC-0011 §7.3 + Phase 4 / AISDLC-115.5), refuse — the Definition-of-Ready gate flagged the task as not yet executable. Print the refusal message naming the blocked gates and point the operator at the DoR clarification thread (look for the `<!-- ai-sdlc:dor-comment -->` marker in the task body or issue comments). The operator must address the questions, edit the task, and re-run `/ai-sdlc dor-recheck <task-id>` (or wait for the auto-recheck on body edit) before `/ai-sdlc execute` can proceed. Do NOT bypass — the Definition-of-Ready gate is the contract that issues entering execution have been judged actionable.

- **File**: .ai-sdlc/dor-config.yaml (referenced in framework report)
- **Quote**: `evaluationMode: enforce` (flipped from warn-only on 2026-05-03)

## The Interception

### Trigger
`/ai-sdlc execute <task-id>` invocation. The slash command reads the task status. If status is `Needs Clarification` (set by the DoR refinement-reviewer at Stage B), the dispatch is refused.

### Redirect
Print refusal message naming the blocked gates. Direct operator to the `<!-- ai-sdlc:dor-comment -->` marker. Operator must edit the task to address the questions, then re-run `/ai-sdlc dor-recheck <task-id>` (or wait for auto-recheck on body edit).

### Mechanism
Two-stage gate:
1. **Stage A** (deterministic): regex / link / structure checks <100ms, free. Decides for the easy cases.
2. **Stage B** (LLM): refinement-reviewer agent scores semantic gates (scope bounded? done-state describable?). The only LLM call in the DoR pipeline.

When Stage B verdict is `needs-clarification`, the task gets the status and a comment with the refinement-reviewer's questions. `/ai-sdlc execute` refuses dispatch until status changes.

## Failure Mode Analysis

### What Goes Wrong Without This
Orchestrator dispatches a task with vague ACs ("make the error handling better"). Developer subagent guesses what "better" means. Returns implementation. Reviewers either approve a guess that doesn't match operator intent or flag a guess that matched intent but doesn't match the original ambiguous text. Operator must triage.

VISION.md's cost-asymmetry argument: "AI decisions made under uncertainty mid-execution are expensive and often wrong." DoR makes decisions upfront.

### How Common Is This Failure
The framework treats this as the *headline* failure mode. RFC-0011 is dedicated to DoR. The framework moved `evaluationMode` from `warn-only` to `enforce` on 2026-05-03, signaling growing confidence in the gate.

### Model Specificity
General. Any model under-clarifies when prompts are ambiguous.

## Layering

### Layer Depth
First-order attention-director at the dispatch boundary. Layered with:
- The orchestrator's admission filter chain (DorReadiness filter)
- The CI-side `dor-ingress.yml` workflow (auto-fires on issue create/edit)
- The auto-recheck mechanism (on body edit)

### Related Interceptions
- `ai-sdlc--failure-mode-countermeasure--two-stage-dor-deterministic-then-llm` — the architectural pattern
- `ai-sdlc--priority-override--admission-filter-chain-order` — the filter chain
- `ai-sdlc--attention-director--dor-comment-marker-discoverability` — the operator-facing path

### Guards Pattern
Guards the cost-asymmetry economic pattern: cheap upfront clarification beats expensive mid-execution guessing.

### Based On Assumption
Decisions under uncertainty are expensive; clarification is cheap. The framework's investment in DoR reflects this asymmetry.

## Effectiveness

### Evidence of Effectiveness
- RFC-0011 is the dedicated specification.
- `evaluationMode: enforce` flipped on 2026-05-03 indicates accumulated confidence.
- DoR corpus aggregator (`cli-deps-corpus aggregate`) provides calibration evidence.
- Comment-loop mechanism allows ongoing operator dialogue.

### Potential Weaknesses
- Stage B is LLM-driven; can have false-positive `needs-clarification` verdicts (over-asking).
- The refusal cascades to all dependents waiting on the task.
- Operator must navigate a refinement comment thread, which has its own UX cost.

### Comparable Approaches
Spec Kit has "constitution as cascade anchor" similar in spirit. AI-SDLC's distinction is the two-stage A-then-B design with explicit cost framing.

## Theory Linkage

Anchors **specification-theory** in the formal-translation direction: human intent becomes executable via structured DoR rather than ad-hoc dialogue. Anchors **economic-theory** in the upfront-investment direction.
