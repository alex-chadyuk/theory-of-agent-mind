# Interception: NEEDS CLARIFICATION Limit

## Metadata
- **Framework**: Spec Kit
- **Type**: behavioral-guardrail
- **Target Failure Mode**: LLMs generating excessive ambiguity markers instead of making informed decisions
- **Delivery Mechanism**: prompt-text
- **Date Cataloged**: 2026-03-31

## Source Evidence

- **File**: templates/commands/specify.md
- **Lines**: 109
- **Quote**:
> **LIMIT: Maximum 3 [NEEDS CLARIFICATION] markers total**

- **File**: templates/commands/specify.md
- **Lines**: 182-183
- **Quote**:
> **LIMIT CHECK**: If more than 3 markers exist, keep only the 3 most critical (by scope/security/UX impact) and make informed guesses for the rest

## The Interception

### Trigger
Always-on during specification generation. Activates as a hard constraint whenever the agent considers adding a [NEEDS CLARIFICATION] marker to the specification. The trigger is the count of existing markers reaching 3 — any subsequent ambiguity must be resolved by the agent autonomously.

### Redirect
When the limit is reached, the agent must make "informed guesses based on context and industry standards" (line 267) instead of escalating to the user. The prioritization hierarchy (line 110: "scope > security/privacy > user experience > technical details") determines which three ambiguities are worth the user's attention and which the agent resolves independently.

### Mechanism
Hard numeric cap enforced by prompt text. The specify command includes both the initial limit statement (line 109) and a validation-phase limit check (line 182-183) that retroactively enforces the cap if the agent initially exceeded it. This dual-enforcement creates both a proactive constraint and a reactive correction.

## Failure Mode Analysis

### What Goes Wrong Without This
LLMs generate specifications saturated with [NEEDS CLARIFICATION] markers, deferring every ambiguity to the user. A simple feature request produces a spec with 10-15 unresolved questions, overwhelming the user and defeating the purpose of AI-assisted specification. The specification becomes a questionnaire rather than a draft document.

### How Common Is This Failure
Very common. The framework addresses this at three levels: the hard cap (this guardrail), the reasonable defaults list (what not to ask about), and the clarification prioritization hierarchy. This triple-layered defense suggests the failure is persistent and difficult to prevent with a single intervention.

### Model Specificity
Applies to all LLMs. Over-questioning is a universal tendency in models fine-tuned for helpfulness, where asking for clarification is a safe default that avoids making potentially wrong assumptions. No evidence of model-specific tuning.

## Layering

### Layer Depth
First-order behavioral constraint. However, it has a meta-layer: the validation-phase LIMIT CHECK (line 182-183) is a second-order guard against the agent circumventing or forgetting the first-order limit during generation.

### Related Interceptions
- Reasonable defaults override (reduces demand on the limited budget)
- Question limit in clarify (parallel constraint: max 5 questions)
- Anti-over-questioning countermeasure (parent defense)
- Checklist iteration limit (parallel numeric cap concept)

### Guards Pattern
- `spec-kit--cognitive--uncertainty-bounding`

### Based On Assumption
- `spec-kit--llm-behavior--llms-over-ask-for-clarification`
- `spec-kit--user-interaction--users-accept-recommendation-shortcuts`

## Effectiveness

### Evidence of Effectiveness
The dual-enforcement mechanism (proactive limit + retroactive limit check) suggests the simple proactive limit was insufficient — agents sometimes exceeded it, requiring a validation-phase correction. The specific number (3) appears calibrated: low enough to force autonomous decision-making but high enough to preserve user input on genuinely ambiguous requirements.

### Potential Weaknesses
The cap is static regardless of specification complexity. A simple feature (user login) and a complex feature (multi-tenant billing system) both get exactly 3 clarification slots. The agent might game the limit by embedding implicit questions in the Assumptions section rather than using formal markers. The framework partially addresses this by making the Assumptions section explicit ("Document assumptions in the Assumptions section").

### Comparable Approaches
Get-Shit-Done does not impose numeric limits but uses discovery levels to calibrate questioning depth. Superpowers defers detailed questioning to brainstorming phases. BMAD uses elicitation loops with no explicit numeric cap. Spec Kit's hard numeric cap is the most rigid approach among analyzed frameworks.
