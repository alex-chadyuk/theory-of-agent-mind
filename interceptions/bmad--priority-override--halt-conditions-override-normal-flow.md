# Interception: HALT Conditions Override Normal Flow

## Metadata
- **Framework**: BMAD-METHOD
- **Type**: priority-override
- **Target Failure Mode**: LLM continuing execution past critical decision points or failure states
- **Delivery Mechanism**: prompt-text
- **Date Cataloged**: 2026-03-31

## Source Evidence

- **File**: src/bmm-skills/4-implementation/bmad-dev-story/workflow.md
- **Lines**: 284-286
- **Quote**:
> <action if="new dependencies required beyond story specifications">HALT: "Additional dependencies need user approval"</action>
> <action if="3 consecutive implementation failures occur">HALT and request guidance</action>
> <action if="required configuration is missing">HALT: "Cannot proceed without necessary configuration files"</action>

- **File**: src/bmm-skills/4-implementation/bmad-dev-story/workflow.md
- **Lines**: 9-13
- **Quote**:
> Absolutely DO NOT stop because of "milestones", "significant progress", or "session boundaries". Continue in a single execution until the story is COMPLETE (all ACs satisfied and all tasks/subtasks checked) UNLESS a HALT condition is triggered or the USER gives other instruction.
> Do NOT schedule a "next session" or request review pauses unless a HALT condition applies.

## The Interception

### Trigger
Multiple specific conditions across the workflow: new dependencies beyond spec, 3 consecutive failures, missing configuration, regression test failures, file list incompleteness, and definition-of-done validation failures.

### Redirect
HALT conditions override normal flow in both directions: (1) they force stopping when the LLM would continue through problems, and (2) they prevent stopping when the LLM would prematurely pause for "milestones" or "session boundaries." The LLM can only stop for HALT conditions or explicit user instruction.

### Mechanism
A bidirectional priority system. HALT conditions are the ONLY legitimate reasons to stop execution (preventing premature stopping for false reasons), and they are MANDATORY stop points (preventing continued execution past real problems). This creates a tightly bounded stopping policy.

## Failure Mode Analysis

### What Goes Wrong Without This
Two opposing failure modes: (1) LLMs stop too early, claiming "significant progress" or "session boundaries" as reasons to pause before completion, leaving work half-done across sessions; (2) LLMs continue past critical failure points (3 consecutive failures, missing dependencies) and produce increasingly degraded output.

### How Common Is This Failure
Both failure modes are very frequent. Premature stopping is especially common in models trained with RLHF that have learned to check in with users frequently. Failure to stop is common when models are in "completion mode."

### Model Specificity
Premature stopping is particularly common in Claude (which tends to be cautious and check-in-oriented). Failure to stop past errors is more common in GPT-4 and similar models in agentic mode.

## Layering

### Layer Depth
First-order interception that creates the stopping policy for the entire dev-story workflow.

### Related Interceptions
- "3 consecutive implementation failures" circuit breaker (failure-mode-countermeasure)
- "NEVER mark a task complete unless ALL conditions are met" prevents the LLM from claiming completion prematurely
- Step 9 completion gates provide final validation before allowing story completion

### Guards Pattern
Guards the execution continuity pattern -- ensuring the LLM neither stops too early nor continues past critical failures.

### Based On Assumption
LLMs lack reliable judgment about when to stop. They will invent plausible-sounding reasons to pause (session boundaries, milestones) and ignore real reasons to stop (accumulated failures). The framework assumes the stopping policy must be externally defined rather than left to LLM judgment.

## Effectiveness

### Evidence of Effectiveness
The explicit list of false stopping reasons ("milestones", "significant progress", "session boundaries") suggests these were observed in practice and enumerated as prohibited. The bidirectional nature (must stop for HALT, must not stop for non-HALT) creates a complete stopping policy.

### Potential Weaknesses
The enumerated HALT conditions may not cover all legitimate reasons to stop. A novel failure mode not listed in the HALT conditions would leave the LLM without clear guidance on whether to continue.

### Comparable Approaches
Get-Shit-Done uses fix-attempt limits as stopping points. Superpowers does not have explicit HALT conditions. BMAD's bidirectional stopping policy (must stop + must not stop) is architecturally distinctive.
