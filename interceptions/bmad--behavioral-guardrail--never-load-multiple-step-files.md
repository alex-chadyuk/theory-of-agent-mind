# Interception: Never Load Multiple Step Files Simultaneously

## Metadata
- **Framework**: BMAD-METHOD
- **Type**: behavioral-guardrail
- **Target Failure Mode**: Context overload from loading too much instructional content at once
- **Delivery Mechanism**: prompt-text
- **Date Cataloged**: 2026-03-31

## Source Evidence

- **File**: src/bmm-skills/3-solutioning/bmad-check-implementation-readiness/workflow.md
- **Lines**: 28
- **Quote**:
> NEVER load multiple step files simultaneously

- **File**: src/bmm-skills/4-implementation/bmad-quick-dev/workflow.md
- **Lines**: 51
- **Quote**:
> **NEVER** load multiple step files simultaneously

- **File**: src/bmm-skills/3-solutioning/bmad-create-epics-and-stories/workflow.md
- **Lines**: 32
- **Quote**:
> NEVER load multiple step files simultaneously

This rule appears verbatim in every workflow.md file across all 22 workflows in the framework.

## The Interception

### Trigger
Any moment when the LLM might attempt to read ahead to future step files, either proactively or in response to a reference in the current step.

### Redirect
The LLM is blocked from loading any step file other than the current one. It must complete the current step entirely before loading the next.

### Mechanism
An unconditional NEVER rule repeated in the "Critical Rules (NO EXCEPTIONS)" section of every workflow. The rule is reinforced by the companion instruction "NEVER create mental todo lists from future steps" which prevents even cognitive pre-loading of future work.

## Failure Mode Analysis

### What Goes Wrong Without This
LLMs will proactively read ahead to understand the full workflow, consuming context window space with instructions that are not yet relevant. This causes: (1) context window exhaustion before implementation is complete, (2) confusion about which step's instructions to follow when multiple steps are loaded, (3) premature optimization where the LLM skips current steps based on knowledge of future ones.

### How Common Is This Failure
Very frequent. LLMs naturally try to gather maximum context before acting, and tool-using models will eagerly read all available files.

### Model Specificity
All LLMs, but especially problematic for models with strong planning tendencies (Claude, GPT-4) that attempt to understand full workflows before executing.

## Layering

### Layer Depth
First-order interception, but serves as a foundational constraint that enables the entire JIT step-loading architecture.

### Related Interceptions
- "NEVER create mental todo lists from future steps" prevents cognitive pre-loading
- "NEVER skip steps or optimize the sequence" prevents bypass
- Sequential enforcement ("FOLLOW SEQUENCE") is the positive counterpart
- "ALWAYS read entire step file before execution" ensures thorough processing of current step

### Guards Pattern
Guards the JIT context loading pattern -- the core architectural innovation of BMAD's step-file micro-architecture.

### Based On Assumption
LLMs have finite context windows that must be managed as a scarce resource. Loading all instructions at once wastes context on instructions that are not yet relevant, degrading performance on the current task.

## Effectiveness

### Evidence of Effectiveness
The rule is present in every single workflow file, suggesting it was identified early as critical and systematically propagated. Its universal application indicates the failure mode was observed across all workflow types.

### Potential Weaknesses
An LLM may still form implicit expectations about future steps from contextual clues in the current step (e.g., variable names that suggest future use). The rule prevents explicit loading but cannot prevent all forms of anticipatory reasoning.

### Comparable Approaches
Get-Shit-Done uses a similar context management strategy with its checkpoint-gate system. Superpowers does not use step-file architecture and manages context differently. BMAD's approach is the most explicit about the single-step constraint, likely because its architecture relies most heavily on JIT loading.
