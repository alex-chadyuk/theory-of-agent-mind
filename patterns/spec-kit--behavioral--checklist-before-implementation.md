# Pattern: Checklist-Before-Implementation Gate

## Metadata
- **Framework**: Spec Kit
- **Domain**: behavioral
- **Pattern Type**: verify-before-claim
- **Rigidity**: strongly-recommended
- **Date Cataloged**: 2026-03-31

## Source Evidence

### Primary Source
- **File**: templates/commands/implement.md
- **Lines**: 54-80
- **Quote**:
> 2. **Check checklists status** (if FEATURE_DIR/checklists/ exists):
>    - Scan all checklist files in the checklists/ directory
>    - For each checklist, count: Total items, Completed items, Incomplete items
>    - Create a status table...
>    - **If any checklist is incomplete**:
>      - Display the table with incomplete item counts
>      - **STOP** and ask: "Some checklists are incomplete. Do you want to proceed with implementation anyway? (yes/no)"
>      - Wait for user response before continuing

### Additional Occurrences
- **templates/commands/specify.md, lines 126-215**: Specification quality validation runs automatically after spec generation, checking against a quality checklist
- **templates/commands/specify.md, lines 172-179**: `If items fail: 1. List the failing items and specific issues 2. Update the spec to address each issue 3. Re-run validation until all items pass (max 3 iterations)`

## Pattern Description

Before the implement command begins any code generation, it scans all checklist files in the feature's `checklists/` directory and presents a pass/fail status table. If any checklist has incomplete items, the command STOPS and asks the user for explicit permission to proceed. This creates a soft gate: the user can override it, but cannot accidentally skip it.

A parallel pattern exists in the specify command: after generating a specification, a quality validation checklist automatically runs, and the agent must iterate up to 3 times to fix failing items before reporting completion.

## Underlying Theory

Implementation is the most expensive phase in terms of token usage and potential rework. Catching specification defects before implementation is significantly cheaper than finding them after code has been generated. The checklist gate materializes the "shift left" principle -- problems identified during specification review cost less to fix than problems discovered during implementation or testing.

The human override option ("proceed anyway?") reflects pragmatism: not all checklist items are equally critical, and some projects may intentionally skip certain quality dimensions for speed.

## Mechanism

### Structure
1. Implement command runs prerequisite script to find FEATURE_DIR
2. Check if `FEATURE_DIR/checklists/` directory exists
3. For each `.md` file in checklists/: count `- [ ]` (incomplete) and `- [X]`/`- [x]` (complete)
4. Build status table: Checklist | Total | Completed | Incomplete | Status (PASS/FAIL)
5. If any FAIL: STOP, display table, ask user "proceed anyway?"
6. If user says no: halt execution
7. If user says yes OR all PASS: proceed to implementation

### Enforcement
- The **STOP** instruction is explicit in the implement.md command
- The status table makes the gap visible -- the user sees exact counts of incomplete items
- The specify command's validation loop is automatic (not user-interactive) with a 3-iteration cap

### Variations
- **implement.md**: Interactive gate -- user can override with "yes"
- **specify.md**: Automatic remediation loop -- agent fixes issues up to 3 times before reporting
- Checklists themselves are optional (created by `/speckit.checklist`), so the gate only triggers if checklists exist

## Cross-References

### Relies On Assumptions
- That checklist items are meaningful predictors of implementation readiness
- That incomplete checklists indicate specification defects worth addressing before implementation

### Protected By Interceptions
- The STOP instruction prevents silent bypass of incomplete checklists
- The human override preserves user agency while ensuring awareness

### Composes With Patterns
- spec-kit--cognitive--checklists-as-unit-tests-for-english (the checklists being checked)
- spec-kit--organizational--linear-pipeline-with-soft-gates (the checklist gate is one of several soft gates)
- spec-kit--behavioral--template-before-generation (the specify validation is template-driven)

### Instances Across Frameworks
- Superpowers has pipeline-with-hard-gates (no user override)
- Get-Shit-Done uses checkpoint-pause-protocol but for progress tracking, not quality validation

### Theory Linkage
Implements quality gating -- a control point where quality criteria must be met (or explicitly waived) before proceeding. The soft gate (user can override) reflects the Spec Kit philosophy of being "moderately prescriptive with advisory extensions."

## Economic Attributes
- **Cost Tier**: low -- checking checklists costs minimal tokens compared to implementation
- **When to Skip**: Automatically skipped when no checklists exist (the gate is conditional)
- **Tradeoff**: The gate adds a decision point that may slow the pipeline, but prevents expensive rework from specification defects reaching implementation
