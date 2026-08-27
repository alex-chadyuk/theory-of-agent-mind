# Interception: Three-Dimension Verify (Anti-Premature-Completion)

## Metadata
- **Framework**: OpenSpec (v1.3.1)
- **Type**: failure-mode-countermeasure
- **Target Failure Mode**: Premature completion claim — the agent says "implementation complete" based on superficial signals (tasks checkboxes ticked) without verifying that the implementation actually matches specs (correctness) or design decisions (coherence)
- **Delivery Mechanism**: prompt-text (verify-change.ts encodes a 3-dimension audit framework)
- **Date Cataloged**: 2026-05-07

## Source Evidence

- **File**: `src/core/templates/workflows/verify-change.ts`
- **Lines**: 45-110 (the three-dimension scaffold)
- **Quote**:
> 4. **Initialize verification report structure**
>
>    Create a report structure with three dimensions:
>    - **Completeness**: Track tasks and spec coverage
>    - **Correctness**: Track requirement implementation and scenario coverage
>    - **Coherence**: Track design adherence and pattern consistency
>
>    Each dimension can have CRITICAL, WARNING, or SUGGESTION issues.
>
> 5. **Verify Completeness**
>
>    **Task Completion**:
>    - If `contextFiles.tasks` exists, read every file path in it
>    - Parse checkboxes: `- [ ]` (incomplete) vs `- [x]` (complete)
>    - Count complete vs total tasks
>    ...
>
>    **Spec Coverage**:
>    - If delta specs exist in `openspec/changes/<name>/specs/`:
>      - Extract all requirements (marked with "### Requirement:")
>      - For each requirement:
>        - Search codebase for keywords related to the requirement
>        - Assess if implementation likely exists
>      ...
>
> 6. **Verify Correctness**
>
>    **Requirement Implementation Mapping**:
>    - For each requirement from delta specs:
>      - Search codebase for implementation evidence
>      - If found, note file paths and line ranges
>      - Assess if implementation matches requirement intent
>    ...
>
> 7. **Verify Coherence**
>
>    **Design Adherence**:
>    - If `contextFiles.design` exists:
>      - Extract key decisions ...
>      - Verify implementation follows those decisions
>    ...

## The Interception

### Trigger
Activates whenever `verify-change` skill is invoked. The trigger is the moment the agent could plausibly stop at the easiest signal (task checkboxes) and report completion, vs. proceeding through all three dimensions.

### Redirect
Verification work is redirected from "check the tasks list" to "audit the implementation across three orthogonal dimensions." The agent must:
1. **Completeness**: are all tasks checked? are all requirements addressed?
2. **Correctness**: does the code actually match what the spec describes?
3. **Coherence**: does the code follow the design decisions in design.md?

These three dimensions catch three distinct failure modes:
- *Completeness misses* if tasks were ticked without implementing.
- *Correctness misses* if implementation drifts from spec.
- *Coherence misses* if implementation works but contradicts the design rationale.

### Mechanism
*Prompt-text scaffolding* with explicit per-dimension procedures:
1. *Three-dimension naming* (lines 47-50): explicit categorical scaffold preventing dimension-collapse (where the agent treats correctness as completeness).
2. *Per-dimension procedure* (lines 54-110): 3 numbered subsections, each with concrete steps (parse checkboxes / search codebase / extract decisions).
3. *Per-dimension severity tagging* (lines 51-52): each dimension can produce CRITICAL/WARNING/SUGGESTION findings, allowing nuanced reporting per dimension.
4. *Severity calibration heuristic* (line 152): `When uncertain, prefer SUGGESTION over WARNING, WARNING over CRITICAL` — prevents inflation.
5. *Graceful degradation* (lines 155-160): explicit handling for missing artifacts (only tasks → completeness only; tasks + specs → completeness + correctness; full set → all three).

The graceful degradation clause is significant: rather than failing-on-missing-artifact, the verify continues with reduced dimension count. This makes verify usable on partial-artifact changes (a common reality for fluid OpenSpec workflows).

The mechanism's distinctive feature: it *names the dimensions*. Correctness vs. coherence is a subtle distinction that LLMs often collapse; the explicit naming forces the agent to reason about both separately.

## Failure Mode Analysis

### What Goes Wrong Without This
Without three-dimension verification, the agent's "is this done?" reasoning collapses into one of:

1. *Checkbox-counting only*: agent reports completion if all tasks are `[x]`. Misses cases where tasks were ticked without implementation, or where implementation drifted from the spec.
2. *Spec-coverage only*: agent searches for spec keywords in code, finds matches, declares done. Misses cases where the matched code doesn't actually implement the spec's intent (false positive).
3. *Design-blind*: agent verifies code-matches-spec but ignores design.md. Implementation may be technically spec-compliant but contradicts the architectural decisions documented in design.

The three-dimension scaffold catches all three failures by *requiring* the agent to consider each dimension separately.

A specific case: a task says "implement OAuth provider integration." The agent ticks the task after writing a stub. Verify under completeness-only would pass (the task is `[x]`). Verify under three dimensions catches that:
- Completeness: tasks ticked ✓
- Correctness: spec says "users can authenticate" — searching codebase finds a stub that returns 501 Not Implemented. CRITICAL finding.
- Coherence: design says "use authlib for provider abstraction" — code doesn't import authlib. WARNING finding.

### How Common Is This Failure
The framework's elaboration of three dimensions with separate procedures suggests calibration against agents that produced over-optimistic completion reports. The companion calibration heuristic (false-positive rule) further indicates this was an iterative refinement.

### Model Specificity
Universal. Premature completion is a pervasive failure mode for instruction-following models — the "complete the task" reward signal pushes agents toward calling things done.

## Layering

### Layer Depth
First-order failure-mode countermeasure. Layered with `open-spec--thought--calibrated-severity-selection` (the calibration rule that maintains signal value within the three-dimension report) and `open-spec--priority-override--warn-not-block-verify` (the priority claim that the report is informational).

### Related Interceptions
- `open-spec--thought--calibrated-severity-selection` — keeps verify findings well-calibrated
- `open-spec--priority-override--warn-not-block-verify` — establishes that verify reports inform but do not block
- `open-spec--attention-director--apply-instructions-contextfiles-map` — provides the artifact bundle verify operates on

### Guards Pattern
Guards the *implementation-complete-when-verified* pattern. Without three-dimension verification, "complete" is asserted based on the cheapest signal.

### Based On Assumption
- Tasks completion ≠ implementation correctness ≠ design adherence (three orthogonal axes)
- LLMs collapse these axes without explicit scaffolding
- Each dimension catches distinct failure modes
- Graceful degradation (partial-artifact verify) is more useful than fail-on-missing

## Effectiveness

### Evidence of Effectiveness
- The three-dimension scaffolding is repeated in skill body and command body of verify-change.ts (~340 total lines for the file, half of which is the 3-D structure).
- Explicit graceful-degradation clause shows calibration against partial-artifact reality.
- The CRITICAL/WARNING/SUGGESTION × 3 dimensions × Actionability requirement creates a richly-structured report that's hard to fake.
- Companion calibration heuristic (`prefer SUGGESTION over WARNING`) prevents inflation that would undermine signal quality.

### Potential Weaknesses
- "Correctness" relies on keyword search and "reasonable inference" — the agent's correctness assessment is probabilistic, not exhaustive.
- The agent could perform the three-dimension audit in one pass that mentally collapses dimensions while reporting structured output (compliance with form, not substance).
- Coherence checks against design.md depend on design.md being detailed enough; many real changes have minimal design.md, making coherence-checks vacuous.
- Verify is non-blocking (`open-spec--priority-override--warn-not-block-verify`), so even genuine three-dimension findings don't enforce remediation.

### Comparable Approaches
- **BMAD**: parallel-review layers (`bmad--failure-mode-countermeasure--anti-premature-completion-multi-gate.md`) — adjacent. BMAD uses multiple reviewer personas; OpenSpec uses one reviewer × three dimensions. Different decomposition of the same failure.
- **Spec Kit**: `/analyze` command produces severity-tagged findings; OpenSpec adds the dimensionality.
- **Claude Code**: `claude-code--failure-mode-countermeasure--partial-verdict-disambiguation.md` — addresses the same axis-collapsing failure at the verdict-reporting level.
- **GSD**: planner's verify-step has multi-aspect checks; OpenSpec's three-dimension formalizes this.
