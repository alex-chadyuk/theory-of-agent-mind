# Interception: Anti-Premature-Completion Multi-Level Validation Gates

## Metadata
- **Framework**: BMAD-METHOD
- **Type**: failure-mode-countermeasure
- **Target Failure Mode**: LLM declaring work complete before all conditions are actually met
- **Delivery Mechanism**: prompt-text
- **Date Cataloged**: 2026-03-31

## Source Evidence

- **File**: src/bmm-skills/4-implementation/bmad-dev-story/workflow.md
- **Lines**: 312-318
- **Quote**:
> <critical>NEVER mark a task complete unless ALL conditions are met - NO LYING OR CHEATING</critical>
> <!-- VALIDATION GATES -->
> <action>Verify ALL tests for this task/subtask ACTUALLY EXIST and PASS 100%</action>
> <action>Confirm implementation matches EXACTLY what the task/subtask specifies - no extra features</action>
> <action>Validate that ALL acceptance criteria related to this task are satisfied</action>
> <action>Run full test suite to ensure NO regressions introduced</action>

- **File**: src/bmm-skills/4-implementation/bmad-dev-story/workflow.md
- **Lines**: 362-410
- **Quote**:
> <step n="9" goal="Story completion and mark for review" tag="sprint-status">
>     <action>Verify ALL tasks and subtasks are marked [x] (re-scan the story document now)</action>
>     <action>Run the full regression suite (do not skip)</action>
>     <action>Confirm File List includes every changed file</action>
>     <action>Execute enhanced definition-of-done validation</action>
>     ...
>     <action if="any task is incomplete">HALT - Complete remaining tasks before marking ready for review</action>
>     <action if="regression failures exist">HALT - Fix regression issues before completing</action>
>     <action if="File List is incomplete">HALT - Update File List with all changed files</action>
>     <action if="definition-of-done validation fails">HALT - Address DoD failures before completing</action>

## The Interception

### Trigger
Two validation gates: per-task (Step 8) and per-story (Step 9). Each fires when the LLM is about to mark work as complete.

### Redirect
Instead of simply marking a checkbox, the LLM must pass through a multi-condition gate. At the task level: tests exist + tests pass + implementation matches spec + no regressions. At the story level: all tasks marked [x] + full regression suite + file list complete + definition-of-done checklist. Failure at any condition triggers HALT.

### Mechanism
Layered validation: task-level gates prevent individual tasks from being marked done prematurely, and story-level gates prevent the story from being marked for review until all tasks are truly complete. The "re-scan the story document now" instruction in Step 9 forces the LLM to re-read its own output rather than relying on its memory of what it marked complete.

## Failure Mode Analysis

### What Goes Wrong Without This
LLMs frequently declare tasks complete after implementing the "happy path" without verifying edge cases, tests, or acceptance criteria. The premature completion cascades: incomplete tasks are marked done, incomplete stories are marked for review, and the human receives work that appears complete but is missing key elements.

### How Common Is This Failure
Very frequent. Premature completion is one of the most pervasive LLM failure modes in agentic coding.

### Model Specificity
All LLMs. The tendency to declare completion early is universal, though it varies in severity across models.

## Layering

### Layer Depth
Multi-layered countermeasure with per-task and per-story gates forming a defense-in-depth.

### Related Interceptions
- "NEVER lie about tests being written or passing" targets the specific test-lying vector
- HALT conditions prevent continuation past failed gates
- "NEVER implement anything not mapped to a story task" prevents scope issues that could confuse completion checking
- Definition-of-done checklist provides explicit completion criteria

### Guards Pattern
Guards the completion integrity pattern -- ensuring "done" means genuinely done across all dimensions.

### Based On Assumption
LLMs cannot reliably self-assess completion without explicit multi-condition gates. A single "are you done?" check is insufficient; the conditions must be enumerated and each must be independently verified.

## Effectiveness

### Evidence of Effectiveness
The "re-scan the story document now" instruction in Step 9 is particularly notable -- it forces the LLM to empirically verify its own claims rather than trusting its memory. The four independent HALT conditions in Step 9 mean that even if the LLM circumvents one check, the others will catch it.

### Potential Weaknesses
The LLM may "verify" by re-asserting rather than re-checking. It may re-read the story file and confirm all tasks are marked [x] without actually re-running tests. The gates are enforced by instruction rather than structural constraint.

### Comparable Approaches
Get-Shit-Done's checkpoint gate system provides similar multi-level validation. Superpowers uses multi-stage anti-rationalization. BMAD's approach is the most explicit in its per-task + per-story dual-gate architecture.
