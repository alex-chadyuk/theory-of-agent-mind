# Interception: Read COMPLETE Sprint Status File from Start to End

## Metadata
- **Framework**: BMAD-METHOD
- **Type**: attention-director
- **Target Failure Mode**: LLM partially reading YAML files and missing entries
- **Delivery Mechanism**: prompt-text
- **Date Cataloged**: 2026-03-31

## Source Evidence

- **File**: src/bmm-skills/4-implementation/bmad-dev-story/workflow.md
- **Lines**: 63-65
- **Quote**:
> <critical>MUST read COMPLETE sprint-status.yaml file from start to end to preserve order</critical>
> <action>Load the FULL file: {{sprint_status}}</action>
> <action>Read ALL lines from beginning to end - do not skip any content</action>

- **File**: src/bmm-skills/4-implementation/bmad-create-story/workflow.md
- **Lines**: 95-97
- **Quote**:
> <critical>MUST read COMPLETE {sprint_status} file from start to end to preserve order</critical>
> <action>Load the FULL file: {{sprint_status}}</action>
> <action>Read ALL lines from beginning to end - do not skip any content</action>

## The Interception

### Trigger
Any workflow step that reads sprint-status.yaml to discover stories or update status. This instruction fires in dev-story (Step 1), create-story (Step 1), sprint-status, and sprint-planning workflows.

### Redirect
Instead of scanning the YAML file for specific keys or sampling from it, the LLM must read every line from beginning to end. This ensures order preservation (stories are processed in sprint sequence) and completeness (no entries are missed).

### Mechanism
Triple reinforcement: (1) "COMPLETE" emphasizes totality, (2) "from start to end" specifies direction and completeness, (3) "do not skip any content" explicitly prohibits selective reading. The "to preserve order" clause explains the rationale -- story ordering in the YAML file encodes sprint priority.

## Failure Mode Analysis

### What Goes Wrong Without This
LLMs with file-reading capabilities often scan files for relevant keywords rather than reading linearly. For sprint-status.yaml, this produces: (1) stories processed out of sprint order, breaking dependency chains, (2) some stories missed entirely when the LLM stops scanning after finding one match, (3) status overwriting when the LLM doesn't see the current status before writing a new one.

### How Common Is This Failure
Frequent. LLMs naturally optimize for efficiency and will scan rather than read when the file appears to contain structured data they can query.

### Model Specificity
All LLMs, but particularly problematic for models that use tool-based file reading with line limits or chunking.

## Layering

### Layer Depth
First-order interception targeting a specific file-reading behavior.

### Related Interceptions
- "Find the FIRST story (by reading in order from top to bottom)" specifies priority-based selection after full reading
- "Never downgrade status" guards against incorrect status writes that could result from partial reads
- State tracking in frontmatter provides a secondary record of position

### Guards Pattern
Guards the file comprehension pattern -- ensuring the LLM builds a complete mental model of file contents before acting on them.

### Based On Assumption
LLMs will optimize file reading for speed, sacrificing completeness. For state-tracking files where order and completeness matter, this optimization is destructive.

## Effectiveness

### Evidence of Effectiveness
The triple reinforcement and explicit rationale suggest this interception was developed after observing partial-read failures. The same instruction appears across four different workflows, indicating it was identified as a systemic issue rather than a one-off problem.

### Potential Weaknesses
For very large sprint-status files, complete reading consumes significant context window space. The instruction provides no guidance on what to do if the file exceeds context limits.

### Comparable Approaches
Get-Shit-Done uses mandatory-files-to-read with similar completeness requirements. This is a common need in frameworks that use file-based state management.
