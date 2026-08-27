# Interception: Never Skip Steps or Optimize the Sequence

## Metadata
- **Framework**: BMAD-METHOD
- **Type**: behavioral-guardrail
- **Target Failure Mode**: LLM shortcutting or reordering workflow steps based on perceived efficiency
- **Delivery Mechanism**: prompt-text
- **Date Cataloged**: 2026-03-31

## Source Evidence

- **File**: src/bmm-skills/3-solutioning/bmad-check-implementation-readiness/workflow.md
- **Lines**: 30
- **Quote**:
> NEVER skip steps or optimize the sequence

- **File**: src/bmm-skills/4-implementation/bmad-dev-story/workflow.md
- **Lines**: 10
- **Quote**:
> Execute ALL steps in exact order; do NOT skip steps

- **File**: src/bmm-skills/4-implementation/bmad-quick-dev/step-01-clarify-and-route.md
- **Lines**: 15-16
- **Quote**:
> The user chose this workflow on purpose. Later steps (e.g. agentic adversarial review) catch LLM blind spots and give the human control. Do not skip them.

## The Interception

### Trigger
Any moment when the LLM judges a step to be unnecessary, redundant, or skippable for the current task. The LLM's optimization instinct fires, suggesting it could be more efficient by reordering or omitting steps.

### Redirect
The LLM must execute every step in exact order regardless of its own assessment of necessity. The quick-dev step-01 explicitly explains *why*: later steps exist to catch blind spots the LLM cannot see in itself.

### Mechanism
Unconditional NEVER rule reinforced by an explanation of the meta-reasoning: the steps are designed to catch LLM failures, so the LLM cannot judge which steps are necessary because it cannot predict its own failure modes. This is a rare example of a framework explaining *why* a guardrail exists to the LLM.

## Failure Mode Analysis

### What Goes Wrong Without This
LLMs will skip review steps, validation steps, or checkpoint gates when they judge the output to be "obviously correct." This is precisely when review is most needed -- the LLM's confidence in its own output is inversely correlated with the likelihood of catching its own errors.

### How Common Is This Failure
Very frequent. LLMs exhibit strong optimization tendencies and will routinely skip steps they deem unnecessary, especially validation and review steps.

### Model Specificity
All LLMs, but particularly models that have been trained to be efficient and avoid redundancy (most RLHF-trained models).

## Layering

### Layer Depth
First-order interception. The quick-dev variant includes a meta-level explanation that makes it partially self-reinforcing by explaining the reasoning.

### Related Interceptions
- "NEVER load multiple step files simultaneously" prevents premature knowledge that could motivate skipping
- "NEVER create mental todo lists from future steps" prevents planning-based optimization
- Checkpoint HALTs provide structural enforcement points where the human can verify sequence compliance

### Guards Pattern
Guards workflow integrity across all BMAD workflows. This is the most pervasive guardrail in the framework.

### Based On Assumption
The workflow sequence encodes domain knowledge about what can go wrong and in what order checks must occur. The LLM lacks the meta-cognitive ability to evaluate which checks are necessary for its own output.

## Effectiveness

### Evidence of Effectiveness
The quick-dev variant's explicit reasoning ("Later steps catch LLM blind spots") represents an unusually sophisticated approach -- it tells the LLM *why* it cannot trust its own judgment about step necessity. This meta-reasoning may be more effective than a bare prohibition.

### Potential Weaknesses
An LLM may technically "execute" a step while performing minimal work (e.g., running a validation step but not actually checking thoroughly). The guardrail prevents step skipping but not step hollowing.

### Comparable Approaches
Get-Shit-Done uses checkpoint gates with similar sequential enforcement. Superpowers uses strict phase ordering. BMAD's approach is distinctive in the quick-dev variant's meta-reasoning explanation, which is absent from both other frameworks.
