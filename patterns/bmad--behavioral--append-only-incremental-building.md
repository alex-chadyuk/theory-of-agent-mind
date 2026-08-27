# Pattern: Append-Only Incremental Building

## Metadata
- **Framework**: BMAD-METHOD
- **Domain**: behavioral
- **Pattern Type**: incremental-delivery
- **Rigidity**: mandatory
- **Date Cataloged**: 2026-03-31

## Source Evidence

### Primary Source
- **File**: src/bmm-skills/4-implementation/bmad-quick-dev/workflow.md
- **Lines**: 36-41
- **Quote**:
> This uses **step-file architecture** for disciplined execution:
>
> - **Micro-file Design**: Each step is self-contained and followed exactly
> - **Just-In-Time Loading**: Only load the current step file
> - **Sequential Enforcement**: Complete steps in order, no skipping
> - **State Tracking**: Persist progress via spec frontmatter and in-memory variables
> - **Append-Only Building**: Build artifacts incrementally

### Additional Occurrences

**PRD create workflow** (src/bmm-skills/2-plan-workflows/bmad-create-prd/workflow.md, lines 24):
> - **Append-Only Building**: Build documents by appending content as directed to the output file

**Create epics workflow** (src/bmm-skills/3-solutioning/bmad-create-epics-and-stories/workflow.md, line 19):
> - **Append-Only Building**: Build documents by appending content as directed to the output file

**Implementation readiness report** (src/bmm-skills/3-solutioning/bmad-check-implementation-readiness/steps/step-03-epic-coverage-validation.md, lines 121-141):
> Append to {outputFile}:
> ```markdown
> ## Epic Coverage Validation
> ### Coverage Matrix
> [...]
> ### Coverage Statistics

**Quick-dev frozen sections** (src/bmm-skills/4-implementation/bmad-quick-dev/step-03-implement.md, line 12):
> - Content inside `<frozen-after-approval>` in `{spec_file}` is read-only. Do not modify.

**Dev-story story file modification rules** (src/bmm-skills/4-implementation/bmad-dev-story/workflow.md, lines 8):
> - Only modify the story file in these areas: Tasks/Subtasks checkboxes, Dev Agent Record (Debug Log, Completion Notes), File List, Change Log, and Status

**Spec change log** (src/bmm-skills/4-implementation/bmad-quick-dev/step-04-review.md, lines 42):
> Read the `## Spec Change Log` in `{spec_file}` and strictly respect all logged constraints when amending the non-frozen sections

## Pattern Description

BMAD enforces incremental, append-only artifact construction across all workflows. Documents are built by appending sections as each step completes, rather than generating complete documents in a single pass. This pattern has several important manifestations:

1. **Append-only building**: Each workflow step appends its output to the growing document. The implementation readiness report, for example, grows section by section: document discovery, PRD analysis, epic coverage, UX alignment, quality review, final assessment.

2. **Frozen sections**: Once approved, certain sections become read-only (marked with `<frozen-after-approval>` tags). Only the human can modify frozen content. This prevents implementation-phase agents from revising specifications to match what they built rather than what was specified.

3. **Restricted modification zones**: The dev-story agent can only modify specific sections of the story file (checkboxes, Dev Agent Record, File List, Change Log, Status). The story's requirements, acceptance criteria, and tasks remain immutable.

4. **Change logging**: When non-frozen sections must be amended (due to review findings), the change log records what was changed, why, and what constraints must be respected going forward.

## Underlying Theory

LLMs have two tendencies that append-only building counteracts:
1. **Retroactive rationalization**: When implementation diverges from spec, agents may modify the spec to match the implementation rather than fixing the implementation
2. **Context loss during regeneration**: Regenerating a complete document risks losing carefully crafted sections from earlier steps

By making artifact construction append-only and freezing approved sections, BMAD ensures that each phase's decisions remain stable constraints for subsequent phases. The change log creates an audit trail when amendments are genuinely needed, preventing silent specification drift.

## Mechanism

### Structure
- Documents initialized with templates at workflow start
- Each step appends its output section to the document
- Frontmatter tracks which steps have completed (`stepsCompleted` array)
- Approved sections are frozen via `<frozen-after-approval>` tags
- Change log records any necessary amendments to non-frozen sections

### Enforcement
- "Append-Only Building" listed as a core principle in workflow architecture blocks
- `<frozen-after-approval>` tags create read-only zones
- Dev-story restricts modification to specific sections only
- Change log with mandatory fields (triggering finding, what was amended, known-bad state avoided, KEEP instructions)
- Frontmatter state tracking makes progress auditable

### Variations
- **PRD/epics/readiness workflows**: Append sections to output file, track via `stepsCompleted`
- **Quick-dev**: Frozen spec sections with change log for amendments
- **Dev-story**: Restricted modification zones (checkboxes, record, file list, change log, status)
- **Code review**: Findings appended to story file in structured format; deferred items appended to deferred-work file

## Cross-References

### Relies On Assumptions
- LLMs may retroactively modify specifications to rationalize implementation divergence
- Regenerating documents risks losing prior work
- Audit trails are necessary for tracking specification evolution
- Freezing approved content prevents specification drift

### Protected By Interceptions
- `<frozen-after-approval>` tags create physical barriers to modification
- Restricted modification zones in dev-story prevent out-of-scope changes
- Change log with mandatory fields makes amendments auditable
- KEEP instructions during spec revision preserve positive preservation

### Composes With Patterns
- Step-file sequential reasoning (each step appends its output)
- Context window pressure management (incremental building avoids regenerating large documents)
- Spec revision loop (amendments follow change log protocol)

### Instances Across Frameworks
- **Superpowers**: No direct equivalent; plans are generated in full and then executed
- **Get-Shit-Done**: No explicit append-only building; uses plan-check-replan loop instead
- BMAD's frozen sections with change log protocol is unique across all analyzed frameworks
