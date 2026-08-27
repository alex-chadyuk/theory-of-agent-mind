# Interception: Question Limit (Clarify Command)

## Metadata
- **Framework**: Spec Kit
- **Type**: behavioral-guardrail
- **Target Failure Mode**: LLMs conducting unbounded clarification sessions that exhaust user patience
- **Delivery Mechanism**: prompt-text
- **Date Cataloged**: 2026-03-31

## Source Evidence

- **File**: templates/commands/clarify.md
- **Lines**: 92
- **Quote**:
> Maximum of 5 total questions across the whole session.

- **File**: templates/commands/clarify.md
- **Lines**: 131-135
- **Quote**:
> Stop asking further questions when:
> - All critical ambiguities resolved early (remaining queued items become unnecessary), OR
> - User signals completion ("done", "good", "no more"), OR
> - You reach 5 asked questions.

## The Interception

### Trigger
Always-on during the clarify command execution. The hard cap activates when the question count reaches 5, regardless of how many ambiguities remain unresolved. The trigger is the count, not the content — even high-impact unresolved categories cannot increase the budget.

### Redirect
When the limit is reached (or approached), remaining unresolved categories are flagged as "Deferred" in the coverage summary table (line 170-171) with rationale. The agent must also "explicitly flag them under Deferred with rationale" (line 182) if quota reached with high-impact categories remaining. The redirect transforms questions the agent cannot ask into documented deferrals.

### Mechanism
Hard numeric cap enforced by prompt text with three termination conditions (early resolution, user signal, count limit). The cap operates on the "whole session" — not resettable within a single clarify invocation. Clarification retries for a single question do not count as new questions (line 178), preventing disambiguation follow-ups from consuming budget.

## Failure Mode Analysis

### What Goes Wrong Without This
The clarify command could become an unbounded interview, asking 10-20 questions about every taxonomy category. Users disengage, provide increasingly terse or irritated answers, and abandon the specification process entirely. The workflow stalls at the clarification phase indefinitely.

### How Common Is This Failure
Common. The framework constructs an elaborate prioritization system (Impact * Uncertainty heuristic, line 100) specifically to rank questions under budget pressure. Without the limit, the prioritization would be unnecessary — the framework could simply ask all questions. The existence of the prioritization system is evidence that the limit is expected to force hard choices.

### Model Specificity
Applies to all LLMs. Over-questioning is universal in helpful assistants. The sequential presentation rule (one question at a time, line 103) may be partially model-specific — some models handle multi-question prompts poorly, losing track of which questions have been answered.

## Layering

### Layer Depth
First-order behavioral constraint. Operates in parallel with the NEEDS CLARIFICATION limit (3 markers in specify) — the two limits form a budget chain across the pipeline.

### Related Interceptions
- NEEDS CLARIFICATION limit (parallel constraint in the specify phase)
- Reasonable defaults override (reduces demand on the question budget)
- Taxonomy-based coverage scan (ensures the limited questions cover the highest-impact areas)
- Anti-over-questioning countermeasure (parent defense)

### Guards Pattern
- `spec-kit--cognitive--uncertainty-bounding`
- `spec-kit--cognitive--recommendation-first-questioning`

### Based On Assumption
- `spec-kit--llm-behavior--llms-over-ask-for-clarification`
- `spec-kit--user-interaction--users-accept-recommendation-shortcuts`

## Effectiveness

### Evidence of Effectiveness
The recommendation system (lines 104-126) is explicitly designed to maximize the value of each question. By providing a recommended answer with reasoning, the framework enables users to accept defaults quickly ("yes" or "recommended"), extracting maximum information with minimal user effort. This suggests the limit was tested and found workable only when combined with the recommendation shortcut.

### Potential Weaknesses
Five questions may be insufficient for genuinely complex features with multiple interacting subsystems. The framework addresses this by allowing re-runs of `/speckit.clarify` ("recommend whether to proceed to /speckit.plan or run /speckit.clarify again later," line 171), effectively making the limit per-session rather than per-feature. However, each re-run resets context, potentially losing the prioritization state from the previous session.

### Comparable Approaches
BMAD uses elicitation loops with no explicit numeric cap but relies on persona-appropriate questioning depth. Get-Shit-Done calibrates questioning through discovery levels. Superpowers limits questioning through phase structure (brainstorming is separate from specification). Spec Kit's hard cap is the most explicit constraint.
