# Interception: Never Create Mental Todo Lists from Future Steps

## Metadata
- **Framework**: BMAD-METHOD
- **Type**: behavioral-guardrail
- **Target Failure Mode**: LLM cognitively pre-loading future work, distorting current-step execution
- **Delivery Mechanism**: prompt-text
- **Date Cataloged**: 2026-03-31

## Source Evidence

- **File**: src/bmm-skills/3-solutioning/bmad-check-implementation-readiness/workflow.md
- **Lines**: 34
- **Quote**:
> NEVER create mental todo lists from future steps

- **File**: src/bmm-skills/3-solutioning/bmad-create-epics-and-stories/workflow.md
- **Lines**: 38
- **Quote**:
> NEVER create mental todo lists from future steps

This rule appears in the Critical Rules section of all workflow files that use step-file architecture.

## The Interception

### Trigger
When the LLM encounters references to future steps (e.g., "Step 5 will validate") in the current step file and begins to plan or optimize for those future steps.

### Redirect
The LLM must process only the current step without forward-planning. Any awareness of future steps must not influence execution of the current step.

### Mechanism
Prohibition against a specific cognitive behavior pattern. Unlike most guardrails which prohibit actions (loading files, skipping steps), this one prohibits a form of *thinking* -- creating internal representations of future work. It targets the LLM's planning tendency at the cognitive level rather than the behavioral level.

## Failure Mode Analysis

### What Goes Wrong Without This
When an LLM forms expectations about future steps, it distorts current-step execution in several ways: (1) it may shortcut current work that it knows will be "validated later," (2) it may over-invest in areas it knows will be revisited, (3) it uses context window space on planning representations that serve no purpose for the current step, (4) it may produce output shaped by anticipated future needs rather than current requirements.

### How Common Is This Failure
Moderate to frequent. LLMs with strong planning abilities (particularly chain-of-thought prompted models) will naturally create mental models of upcoming work.

### Model Specificity
More pronounced in models with strong planning abilities. Claude and GPT-4 are particularly prone to forward-planning.

## Layering

### Layer Depth
Second-order interception -- it guards against circumventing the "NEVER load multiple step files" rule by prohibiting the cognitive equivalent of loading future steps.

### Related Interceptions
- "NEVER load multiple step files simultaneously" is the first-order version (prohibits the action)
- This interception prohibits the cognitive equivalent (creating internal representations)
- Together they form a defense-in-depth against context pre-loading

### Guards Pattern
Guards the JIT context loading pattern by closing the cognitive loophole in the file-loading prohibition.

### Based On Assumption
LLMs can form internal representations of content they haven't loaded, based on contextual clues. Prohibiting file loading is insufficient if the LLM can still plan around future steps from partial information.

## Effectiveness

### Evidence of Effectiveness
This is a notably sophisticated interception -- it addresses a cognitive behavior rather than a file operation, suggesting the framework developers observed the file-loading prohibition being circumvented through mental modeling.

### Potential Weaknesses
Extremely difficult to verify compliance. There is no observable difference between an LLM that has formed a mental todo list and one that hasn't, unless the distortion affects observable output. This guardrail may function more as a prompt engineering technique (reducing forward-planning tendencies) than a verifiable constraint.

### Comparable Approaches
Neither Get-Shit-Done nor Superpowers include an explicit prohibition against mental todo lists. This appears unique to BMAD and reflects a deeper understanding of LLM cognitive patterns during sequential task execution.
