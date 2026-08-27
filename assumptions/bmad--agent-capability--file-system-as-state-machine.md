# Assumption: The File System Is the Agent's State Machine

## Metadata
- **Framework**: BMAD-METHOD
- **Category**: agent-capability
- **Explicitness**: implicit-structural
- **Strength**: hard-requirement
- **Date Extracted**: 2026-03-31

## Source Evidence

### Primary Source
- **File**: src/bmm-skills/4-implementation/bmad-dev-story/workflow.md
- **Lines**: 53-58
- **Quote**:
> <step n="1" goal="Find next ready story and load it" tag="sprint-status">
>     <check if="{{story_path}} is provided">
>       <action>Use {{story_path}} directly</action>
>       <action>Read COMPLETE story file</action>
>       <action>Extract story_key from filename or metadata</action>

### Supporting Evidence
- **File**: src/bmm-skills/4-implementation/bmad-sprint-planning/workflow.md, Lines 24-28
> - `tracking_system` = `file-system`
> - `story_location` = `{implementation_artifacts}`
> - `status_file` = `{implementation_artifacts}/sprint-status.yaml`

- **File**: src/bmm-skills/4-implementation/bmad-dev-story/workflow.md, Lines 337-341
> <action>ONLY THEN mark the task (and subtasks) checkbox with [x]</action>
> <action>Update File List section with ALL new, modified, or deleted files</action>
> <action>Add completion notes to Dev Agent Record summarizing what was ACTUALLY implemented</action>

- **File**: src/bmm-skills/4-implementation/bmad-quick-dev/step-02-plan.md, Lines 28-29
> - **A**: Rename `{wipFile}` to `{spec_file}`, set status `ready-for-dev`. Everything inside `<frozen-after-approval>` is now locked — only the human can change it.

- **File**: src/bmm-skills/4-implementation/bmad-quick-dev/step-03-implement.md, Lines 21-22
> Capture `baseline_commit` (current HEAD, or `NO_VCS` if version control is unavailable) into `{spec_file}` frontmatter before making any changes.

## The Assumption

BMAD assumes that the file system is the primary state persistence mechanism for all agent operations. Sprint status lives in YAML files, story progress is tracked via markdown checkboxes, workflow state is stored in frontmatter, configuration lives in YAML config files, and artifact completion is detected by file existence. There is no database, no external API, no in-memory state store -- the file system IS the state machine.

## Why This Is an Assumption

This is a design choice rooted in a belief about agent capabilities and environment constraints, not an inherent requirement. The opposite assumption would be that agents should use structured state stores (databases, APIs, project management tools like Jira or Linear) for state tracking. A framework making the opposite assumption might integrate with external project management systems, use API calls for status updates, or maintain state in a runtime database. BMAD's file-system-as-state approach assumes that file I/O is reliably available, that agents can parse and update structured files (YAML, markdown) without corruption, and that file-based state is sufficient for tracking multi-step workflows.

## Implications

All state transitions are file operations: updating a checkbox from `[ ]` to `[x]`, changing a status field in YAML, writing frontmatter values, renaming files. This makes the entire project state human-readable and version-controllable (git), but also means state is vulnerable to file corruption, parsing errors, and race conditions if multiple agents access the same files. The `tracking_system = file-system` configuration value reveals this is an acknowledged design decision. It also means all agents must have reliable file read/write capabilities.

## Dependencies and Conflicts

### Depends On
- Agents have reliable file I/O (read, write, rename, delete)
- Agents can correctly parse and update YAML and markdown without corrupting structure
- File system operations are atomic enough to prevent race conditions
- The IDE/runtime provides file access to the agent

### Conflicts With
- Frameworks that integrate with external project management tools (Jira, Linear)
- Architectures that use databases or APIs for state management
- Environments where file I/O is restricted or unreliable

### Related Patterns
- Sprint-status.yaml as central tracking document
- Story files with checkbox-based task tracking
- Frontmatter as workflow state store
- Config.yaml as configuration persistence

### Related Interceptions
- "MUST read COMPLETE sprint-status.yaml file from start to end to preserve order"
- "Save file, preserving ALL comments and structure including STATUS DEFINITIONS"

### Theory Linkage
- File system as the lowest-common-denominator persistence layer across IDE environments
