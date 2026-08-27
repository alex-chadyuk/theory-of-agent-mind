# Interception: Task Format Mandate

## Metadata
- **Framework**: Spec Kit
- **Type**: behavioral-guardrail
- **Target Failure Mode**: LLMs generating inconsistently formatted tasks that break downstream parsing and tracking
- **Delivery Mechanism**: prompt-text
- **Date Cataloged**: 2026-03-31

## Source Evidence

- **File**: templates/commands/tasks.md
- **Lines**: 139-169
- **Quote**:
> **CRITICAL**: Tasks MUST be organized by user story to enable independent implementation and testing.
>
> Every task MUST strictly follow this format:
>
> ```text
> - [ ] [TaskID] [P?] [Story?] Description with file path
> ```
>
> **Examples**:
> - CORRECT: `- [ ] T001 Create project structure per implementation plan`
> - CORRECT: `- [ ] T012 [P] [US1] Create User model in src/models/user.py`
> - WRONG: `- [ ] Create User model` (missing ID and Story label)
> - WRONG: `T001 [US1] Create model` (missing checkbox)
> - WRONG: `- [ ] [US1] Create User model` (missing Task ID)
> - WRONG: `- [ ] T001 [US1] Create model` (missing file path)

## The Interception

### Trigger
Always-on during task generation. Every task line produced by the agent must match the specified format. The trigger is any deviation from the five required components: checkbox, Task ID, optional [P] marker, optional [Story] label, and description with file path.

### Redirect
Non-conforming task formats are corrected to the canonical format. The four WRONG examples with parenthetical explanations provide specific correction guidance for the four most common deviation patterns: missing ID, missing checkbox, missing story label, and missing file path.

### Mechanism
Structural template mandate in prompt text. The format is specified both abstractly (the format string) and concretely (four correct examples, four wrong examples with error explanations). The tasks.md report step (line 98) includes "Format validation: Confirm ALL tasks follow the checklist format" as a final verification gate.

## Failure Mode Analysis

### What Goes Wrong Without This
LLMs generate tasks in varied formats: some with checkboxes and some without, some with IDs and some with just descriptions, some with file paths and some vague. This inconsistency breaks the `/speckit.implement` command's parsing logic, which depends on checkbox syntax for progress tracking (marking `[X]` for completed tasks, line 163). Tasks without IDs cannot be referenced in dependency declarations. Tasks without file paths are not "specific enough that an LLM can complete it without additional context" (line 131).

### How Common Is This Failure
Common. LLMs naturally vary their formatting across a long list of generated items, especially when the list is long enough to approach context window boundaries. The four specific WRONG examples suggest these are the most frequently observed deviations. The CRITICAL label and "MUST strictly follow" language indicate this failure has operational consequences.

### Model Specificity
Applies to all LLMs. Format drift is a universal tendency in long-form generation. Models with smaller context windows may exhibit more drift in later items. No evidence of model-specific tuning.

## Layering

### Layer Depth
First-order behavioral constraint. The format validation in the report step (line 98) serves as a second-order verification layer.

### Related Interceptions
- Anti-format-drift countermeasure (parent defense)
- Checklist status check in implement (depends on consistent checkbox format)

### Guards Pattern
- `spec-kit--behavioral--incremental-story-delivery`

### Based On Assumption
- `spec-kit--agent-capability--commands-fit-single-context-window`
- `spec-kit--development-workflow--user-stories-as-independently-testable-increments`

## Effectiveness

### Evidence of Effectiveness
The four correct/wrong example pairs cover the most structurally critical components. The report step's format validation provides a catch-all verification. The implement command's dependency on checkbox format (for progress tracking) creates natural pressure to maintain consistency — broken formatting visibly breaks implementation tracking.

### Potential Weaknesses
The format validation is self-reported by the agent (the same LLM that generated the tasks validates them). There is no external parser or linter that independently verifies format compliance. An agent that generates subtly malformed tasks may also fail to detect the malformation during validation.

### Comparable Approaches
Get-Shit-Done uses numbered task lists with specific format requirements but less extensive example-based correction. BMAD uses ticket-style tasks with flexible formatting. Superpowers uses structured task files but with less format rigidity. Spec Kit's example-based approach with explicit WRONG/CORRECT pairs is the most detailed.
