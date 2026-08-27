# Interception: Checklist Status Check Before Implementation

## Metadata
- **Framework**: Spec Kit
- **Type**: attention-director
- **Target Failure Mode**: LLMs proceeding to implementation with unvalidated or incomplete quality checks
- **Delivery Mechanism**: prompt-text
- **Date Cataloged**: 2026-03-31

## Source Evidence

- **File**: templates/commands/implement.md
- **Lines**: 54-80
- **Quote**:
> **Check checklists status** (if FEATURE_DIR/checklists/ exists):
> - Scan all checklist files in the checklists/ directory
> - For each checklist, count:
>   - Total items: All lines matching `- [ ]` or `- [X]` or `- [x]`
>   - Completed items: Lines matching `- [X]` or `- [x]`
>   - Incomplete items: Lines matching `- [ ]`
> [...]
> - **If any checklist is incomplete**:
>   - Display the table with incomplete item counts
>   - **STOP** and ask: "Some checklists are incomplete. Do you want to proceed with implementation anyway? (yes/no)"
>   - Wait for user response before continuing

## The Interception

### Trigger
Activates early in the implement command (step 2), before any implementation work begins. The trigger is the existence of a `checklists/` directory in the feature directory. If checklists exist, the agent must scan, count, and report their status before proceeding.

### Redirect
If any checklist has incomplete items, the agent must STOP and ask the user for explicit permission to proceed. This creates a mandatory pause-and-consent step that forces the user to acknowledge quality gaps before implementation begins. The status table provides visibility into exactly which checklists and how many items are incomplete.

### Mechanism
Prompt text specifying a detailed checklist scanning algorithm with regex patterns for checkbox states, status table generation, and conditional branching based on pass/fail status. The STOP-and-ask behavior creates a human-in-the-loop gate that cannot be bypassed by the agent — only user consent allows proceeding.

## Failure Mode Analysis

### What Goes Wrong Without This
The agent proceeds directly to implementation without considering whether specification quality has been validated. Requirements with known ambiguities, missing edge cases, or inconsistencies generate code that must later be rewritten when the quality issues are discovered. The specification quality investment (checklists) is wasted because its results are never consulted.

### How Common Is This Failure
Common. LLMs are action-oriented and prefer to produce code rather than review quality documents. Without explicit instruction to check checklists, the agent would skip directly from loading the task list to executing tasks. The detailed scanning algorithm (regex patterns, status table format) suggests that a simpler instruction ("review checklists") was insufficient to produce reliable behavior.

### Model Specificity
Applies to all LLMs. The tendency to skip verification steps in favor of primary task execution is universal. No evidence of model-specific tuning.

## Layering

### Layer Depth
First-order attention director that gates implementation. The user-consent mechanism adds a process-level defense — even if the agent somehow proceeded past the STOP, the user interaction would reveal the oversight.

### Related Interceptions
- Anti-premature-completion countermeasure (parent defense: checklists are part of the anti-premature-completion strategy)
- Task format mandate (depends on consistent checkbox format for progress tracking)
- Specification Quality Validation in specify command (creates the initial requirements checklist)

### Guards Pattern
- `spec-kit--behavioral--template-before-generation`
- `spec-kit--cognitive--checklists-as-unit-tests-for-english`

### Based On Assumption
- `spec-kit--development-workflow--specification-quality-prevents-implementation-rework`
- `spec-kit--user-interaction--user-as-pipeline-orchestrator`

## Effectiveness

### Evidence of Effectiveness
The conditional design (check only if checklists exist) ensures the gate does not block projects that chose not to use checklists, respecting the framework's advisory philosophy. The explicit pass/fail table with item counts provides actionable information rather than a simple yes/no gate. The user-consent mechanism ensures the human remains in control of the quality/speed tradeoff.

### Potential Weaknesses
The gate is advisory — the user can say "yes" and proceed despite incomplete checklists, and there is no subsequent check. The agent's checklist scanning relies on regex pattern matching (`- [ ]` vs `- [X]`), which could be fooled by malformed checklist items. Also, if no checklists were created (the user never ran `/speckit.checklist`), the gate is entirely skipped, meaning projects that omit checklist generation have no quality gate before implementation.

### Comparable Approaches
Superpowers uses brainstorming gates that must pass before implementation. Get-Shit-Done uses checkpoint gates at every pipeline stage. BMAD uses definition-of-done verification. Spec Kit's checklist-based gate is unique in being both optional (checklists are user-created) and consent-based (user can override).
