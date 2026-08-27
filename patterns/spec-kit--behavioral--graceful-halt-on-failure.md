# Pattern: Graceful Halt on Failure with User Decision

## Metadata
- **Framework**: Spec Kit
- **Domain**: behavioral
- **Pattern Type**: recovery
- **Rigidity**: mandatory
- **Date Cataloged**: 2026-03-31

## Source Evidence

### Primary Source
- **File**: templates/commands/implement.md
- **Lines**: 157-163
- **Quote**:
> - Report progress after each completed task
> - Halt execution if any non-parallel task fails
> - For parallel tasks [P], continue with successful tasks, report failed ones
> - Provide clear error messages with context for debugging
> - Suggest next steps if implementation cannot proceed
> - **IMPORTANT** For completed tasks, make sure to mark the task off as [X] in the tasks file.

### Additional Occurrences
- **templates/commands/implement.md, lines 74-83**: Checklist gate halts execution if checklists are incomplete, offering user a proceed/stop choice.
- **templates/commands/specify.md, lines 99-100**: ERROR exit on empty input ("No feature description provided").
- **templates/commands/specify.md, line 112**: ERROR exit on missing scenarios ("Cannot determine user scenarios").
- **templates/commands/plan.md, line 70**: "ERROR if violations unjustified" on constitution check failure.
- **templates/commands/implement.md, line 172**: "If tasks are incomplete or missing, suggest running `/speckit.tasks` first to regenerate the task list."

## Pattern Description

Spec Kit's recovery pattern is consistently "halt gracefully and defer to the user." When a command encounters a failure condition, it:

1. **Reports** the failure with context (error message, checklist status table, specific failing condition)
2. **Halts** execution at the failure point (does not attempt automatic recovery)
3. **Suggests** a corrective action or asks the user for a decision
4. **Preserves** progress state (completed tasks marked as [X] in tasks.md)

The pattern has two variants:
- **Hard halt**: ERROR exits that terminate the command entirely (empty input, missing scenarios, constitution violation)
- **Soft halt**: User-choice pauses that offer a proceed/stop decision (incomplete checklists)

Notably absent from this pattern: automatic retry, rollback, self-correction (except the spec validation loop), or degraded-mode execution. The framework does not attempt to recover from failures -- it reports them and waits for human intervention.

## Underlying Theory

The framework trusts the user more than the agent for failure recovery decisions. An agent that automatically retries or works around failures might mask problems or make incorrect recovery decisions. By halting and reporting, the framework ensures the user has full visibility and control over how to proceed after a failure. This is consistent with the framework's positioning as a "moderately prescriptive" tool where the user is the pipeline orchestrator.

## Mechanism

### Structure
```
On failure:
  1. Report failure with context
  2. Mark progress (if applicable)
  3. EITHER:
     a. ERROR exit (hard halt) -> user must re-invoke command
     b. User choice (soft halt) -> user decides proceed/stop
  4. Suggest corrective action
```

### Enforcement
- ERROR messages are embedded in command execution flows as conditional exits
- Checklist gate provides structured proceed/stop interface
- Task completion markers ([X]) in tasks.md provide persistent progress tracking
- "Suggest next steps" language encourages but does not enforce corrective action

### Variations
- **Input validation** (specify, plan): Hard halt on missing prerequisites
- **Quality gate** (implement): Soft halt with user choice on incomplete checklists
- **Progress-preserving** (implement): Completed tasks marked before halt, so re-execution can resume
- **Redirect** (implement): Suggests running a different command (/speckit.tasks) to fix the underlying problem

## Cross-References

### Relies On Assumptions
- spec-kit--user-interaction--user-as-pipeline-orchestrator (user manages recovery)
- spec-kit--threat-model--no-error-recovery-guidance (framework lacks automated recovery)

### Protected By Interceptions
- None specific -- the recovery pattern itself is the defense mechanism

### Composes With Patterns
- spec-kit--behavioral--checklist-before-implementation (checklist gate is a recovery decision point)
- spec-kit--organizational--linear-pipeline-with-soft-gates (recovery decisions happen at gate points)
- spec-kit--economic--handoff-based-human-checkpoints (failures naturally create handoff points)

### Instances Across Frameworks
- **Superpowers**: Delete-and-restart is a more extreme recovery pattern (destroy violating work entirely)
- **Get-Shit-Done**: Deviation rules provide a structured 4-tier recovery model; fix-attempt-limit (3 tries then STOP)
- Spec Kit's recovery is the simplest: halt and defer. No automatic retry, no graduated response.

### Theory Linkage
- Reflects a conservative autonomy theory: the agent does not have authority to make recovery decisions. All non-trivial failures are escalated to the human. This is consistent with "moderately prescriptive" positioning but less autonomous than Get-Shit-Done's deviation rules.
