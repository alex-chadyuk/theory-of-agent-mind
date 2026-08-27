# Interception: Never Downgrade Sprint Status

## Metadata
- **Framework**: BMAD-METHOD
- **Type**: priority-override
- **Target Failure Mode**: LLM regressing work-item status during state management
- **Delivery Mechanism**: prompt-text
- **Date Cataloged**: 2026-03-31

## Source Evidence

- **File**: src/bmm-skills/4-implementation/bmad-sprint-planning/workflow.md
- **Lines**: 117-118
- **Quote**:
> **Preservation rule:**
> - If existing `{status_file}` exists and has more advanced status, preserve it
> - Never downgrade status (e.g., don't change `done` to `ready-for-dev`)

- **File**: src/bmm-skills/4-implementation/bmad-sprint-planning/workflow.md
- **Lines**: 119-124
- **Quote**:
> **Status Flow Reference:**
> - Epic: `backlog` -> `in-progress` -> `done`
> - Story: `backlog` -> `ready-for-dev` -> `in-progress` -> `review` -> `done`
> - Retrospective: `optional` <-> `done`

## The Interception

### Trigger
During sprint planning or any workflow that updates sprint-status.yaml. When the LLM is about to write a status value, it must check the current status and ensure the new status is not a regression.

### Redirect
If the computed status would be a downgrade (e.g., overwriting "done" with "ready-for-dev" because a story file was found), the LLM must preserve the existing more-advanced status.

### Mechanism
An explicit state machine definition combined with a preservation rule. The framework provides the exact valid status transitions (backlog -> ready-for-dev -> in-progress -> review -> done) and declares that backward movement through this state machine is forbidden. This makes compliance verifiable: the LLM can compare old and new positions in the defined sequence.

## Failure Mode Analysis

### What Goes Wrong Without This
When sprint-status.yaml is regenerated (e.g., during re-planning), the LLM re-scans story files and assigns statuses based on file detection. A story that was completed ("done") would be downgraded to "ready-for-dev" simply because its story file still exists. This erases progress tracking and can cause completed work to be re-executed.

### How Common Is This Failure
Moderate. Occurs specifically during sprint-status regeneration, which happens periodically.

### Model Specificity
All LLMs. State management across sessions is inherently difficult when the model has no persistent memory.

## Layering

### Layer Depth
First-order interception. The defined state machine provides a structural foundation that other status-related interceptions can reference.

### Related Interceptions
- Sprint status validation mode (step 30) validates all statuses against known values
- Status definitions embedded as YAML comments provide in-file documentation for status semantics
- Legacy status mapping (drafted -> ready-for-dev, contexted -> in-progress) handles backward compatibility

### Guards Pattern
Guards the state management pattern -- ensuring work-item progress is monotonically tracked.

### Based On Assumption
Sprint status represents irreversible real-world progress. Code that was written, reviewed, and completed cannot be "un-done" by a status change. The framework assumes that status regression always indicates an LLM error rather than legitimate intent.

## Effectiveness

### Evidence of Effectiveness
The explicit state machine definition makes compliance mechanically verifiable. The inclusion of legacy status mappings suggests the framework has evolved while maintaining backward compatibility, indicating real-world usage refinement.

### Potential Weaknesses
There may be legitimate reasons to downgrade status (e.g., a completed story needs rework after a major architectural change). The blanket prohibition may be too rigid for edge cases, though the correct-course workflow provides an alternative path.

### Comparable Approaches
Get-Shit-Done does not use a sprint-status tracking system. This interception is specific to BMAD's agile lifecycle management features.
