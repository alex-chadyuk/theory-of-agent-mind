# Interception: Never Implement Anything Not Mapped to a Story Task

## Metadata
- **Framework**: BMAD-METHOD
- **Type**: behavioral-guardrail
- **Target Failure Mode**: LLM adding unrequested features, refactors, or improvements during implementation
- **Delivery Mechanism**: prompt-text
- **Date Cataloged**: 2026-03-31

## Source Evidence

- **File**: src/bmm-skills/4-implementation/bmad-dev-story/workflow.md
- **Lines**: 288
- **Quote**:
> NEVER implement anything not mapped to a specific task/subtask in the story file

- **File**: src/bmm-skills/4-implementation/bmad-dev-story/workflow.md
- **Lines**: 44-45
- **Quote**:
> Only modify the story file in these areas: Tasks/Subtasks checkboxes, Dev Agent Record (Debug Log, Completion Notes), File List, Change Log, and Status

## The Interception

### Trigger
During implementation (Step 5 of dev-story), when the LLM notices an opportunity to improve, refactor, or extend code beyond what the current task/subtask specifies.

### Redirect
The LLM must restrict implementation strictly to what is specified in the current task/subtask. Any additional work, no matter how beneficial it appears, is prohibited.

### Mechanism
An unconditional NEVER rule combined with a positive constraint that specifies exactly which sections of the story file may be modified. The dual constraint (what you can't do + what you can do) creates a tighter behavioral box than either alone.

## Failure Mode Analysis

### What Goes Wrong Without This
LLMs frequently "improve" code they encounter -- adding error handling that wasn't requested, refactoring patterns they consider suboptimal, or implementing features they anticipate will be needed. This scope creep introduces untested changes, breaks the traceability between story tasks and implemented code, and can cause regressions.

### How Common Is This Failure
Very frequent. LLMs are trained to be maximally helpful, which manifests as unsolicited improvements during code implementation.

### Model Specificity
All LLMs, but particularly strong in models fine-tuned for coding (Copilot, Claude with coding focus) that have internalized "leave code better than you found it" principles.

## Layering

### Layer Depth
First-order interception.

### Related Interceptions
- Task completion validation gate (Step 8) checks that "implementation matches EXACTLY what the task/subtask specifies - no extra features"
- Story file section restrictions limit what the LLM can modify
- Frozen-after-approval content locks prevent spec modification

### Guards Pattern
Guards the scope-control pattern and the traceability between planned work and executed work.

### Based On Assumption
LLMs cannot reliably judge the blast radius of "improvements" made outside the planned scope. Even well-intentioned additions may introduce bugs, violate architectural decisions made elsewhere, or conflict with future planned work.

## Effectiveness

### Evidence of Effectiveness
The dual constraint approach (negative NEVER + positive "only modify these areas") provides both prohibition and explicit permission boundaries, making compliance more achievable than a bare prohibition.

### Potential Weaknesses
An LLM may rationalize that a code change is "required" by the current task when it is actually gold-plating. The boundary between "implementing the task" and "improving encountered code" can be ambiguous in practice.

### Comparable Approaches
Get-Shit-Done's scope boundary enforcement operates at a similar level. Superpowers' SDD NEVER list includes similar anti-scope-creep rules. BMAD's approach is notable for the dual positive/negative constraint and the story-file section restriction mechanism.
