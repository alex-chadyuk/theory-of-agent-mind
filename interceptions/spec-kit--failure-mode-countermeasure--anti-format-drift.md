# Interception: Anti-Format-Drift Defense

## Metadata
- **Framework**: Spec Kit
- **Type**: failure-mode-countermeasure
- **Target Failure Mode**: LLMs generating inconsistently formatted tasks that break parsing and tracking
- **Delivery Mechanism**: template-design
- **Date Cataloged**: 2026-03-31

## Source Evidence

- **File**: templates/commands/tasks.md
- **Lines**: 139-169
- **Quote**:
> Every task MUST strictly follow this format:
> ```text
> - [ ] [TaskID] [P?] [Story?] Description with file path
> ```
>
> - CORRECT: `- [ ] T001 Create project structure per implementation plan`
> - WRONG: `- [ ] Create User model` (missing ID and Story label)
> - WRONG: `T001 [US1] Create model` (missing checkbox)
> - WRONG: `- [ ] [US1] Create User model` (missing Task ID)
> - WRONG: `- [ ] T001 [US1] Create model` (missing file path)

- **File**: templates/tasks-template.md
- **Lines**: 15-19
- **Quote**:
> ## Format: `[ID] [P?] [Story] Description`
>
> - **[P]**: Can run in parallel (different files, no dependencies)
> - **[Story]**: Which user story this task belongs to (e.g., US1, US2, US3)
> - Include exact file paths in descriptions

- **File**: templates/tasks-template.md
- **Lines**: 47-98
- **Quote**: (Full sample task phases with correct format examples throughout)

## The Interception

### Trigger
Activates during task generation whenever the agent produces a task line. Each task is checked against the canonical format. Additionally, the template itself contains approximately 50 sample tasks (lines 47-160) that reinforce the correct format through volume of examples.

### Redirect
Non-conforming tasks are caught by the format mandate and corrected. The four WRONG examples target the four most common deviations. The template's sample tasks (which must be replaced, not imitated) demonstrate the format in context across multiple phases and story types.

### Mechanism
Combined template-design and prompt-text. The tasks-template.md provides structural scaffolding with format specification, sample tasks, and phase organization. The tasks command (tasks.md) adds the MUST mandate with correct/wrong examples and a format validation step in the report. The volume of correctly formatted examples in the template (approximately 50 lines of sample tasks) creates strong in-context learning pressure toward the correct format.

## Failure Mode Analysis

### What Goes Wrong Without This
Tasks drift in format as the list grows: early tasks have IDs, later ones omit them; some have file paths, others have vague descriptions; checkboxes appear inconsistently. This breaks the implement command's progress tracking (which depends on `- [ ]` / `- [X]` patterns), makes dependency references unreliable (tasks without IDs cannot be referenced), and produces tasks too vague for an LLM to execute independently (tasks without file paths lack specificity).

### How Common Is This Failure
Common. Format drift in long-form generation is a well-documented LLM behavior — models lose structural consistency as output length increases. The framework addresses this with both template-level examples (many correctly formatted tasks) and command-level mandates (MUST format with error examples). The template's comment "DO NOT keep these sample tasks in the generated tasks.md file" (line 44) suggests agents sometimes copy sample tasks instead of replacing them, indicating the volume of examples creates its own failure mode.

### Model Specificity
Applies to all LLMs. Format drift correlates with output length and context window pressure. Models with larger effective context windows may exhibit less drift, but all are susceptible. No evidence of model-specific tuning.

## Layering

### Layer Depth
Dual-layer defense: template-level in-context learning (50+ correctly formatted examples) and command-level mandate (format specification with error examples). The report-step format validation adds a third verification layer.

### Related Interceptions
- Task format mandate (behavioral guardrail component)
- Checklist status check (depends on consistent checkbox format)
- Anti-premature-completion (task completion tracking depends on format consistency)

### Guards Pattern
- `spec-kit--behavioral--incremental-story-delivery`

### Based On Assumption
- `spec-kit--agent-capability--commands-fit-single-context-window`

## Effectiveness

### Evidence of Effectiveness
The dual deployment (template examples + command mandate) addresses format drift from two directions: the template provides positive exemplars through in-context learning, while the command provides negative exemplars through error correction. The report step's format validation provides a final verification. The implement command's dependency on checkbox format creates natural consequences for format violations — broken formatting visibly breaks progress tracking.

### Potential Weaknesses
The sample tasks in the template create a large volume of text that the agent must process, potentially consuming context window budget better spent on the actual feature's tasks. The "DO NOT keep these sample tasks" warning suggests agents sometimes fail to distinguish sample from real tasks. The format validation in the report step is self-assessed, not externally verified.

### Comparable Approaches
Get-Shit-Done uses structured task files with wave-based formatting but less explicit error correction. BMAD uses sprint ticket formats with flexible structure. Superpowers uses task files with minimal format requirements. Spec Kit's approach is the most prescriptive, with the most extensive example-based format enforcement.
