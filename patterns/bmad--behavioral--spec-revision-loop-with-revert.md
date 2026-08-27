# Pattern: Spec Revision Loop with Revert

## Metadata
- **Framework**: BMAD-METHOD
- **Domain**: behavioral
- **Pattern Type**: recovery
- **Rigidity**: mandatory
- **Date Cataloged**: 2026-03-31

## Source Evidence

### Primary Source
- **File**: src/bmm-skills/4-implementation/bmad-quick-dev/step-04-review.md
- **Lines**: 31-50
- **Quote**:
> 3. Process findings in cascading order. If intent_gap or bad_spec findings exist, they trigger a loopback -- lower findings are moot since code will be re-derived. If neither exists, process patch and defer normally. Increment `{specLoopIteration}` on each loopback. If it exceeds 5, HALT and escalate to the human.
>    - **intent_gap** -- Root cause is inside `<frozen-after-approval>`. Revert code changes. Loop back to the human to resolve. Once resolved, read fully and follow `./step-02-plan.md` to re-run steps 2-4.
>    - **bad_spec** -- Root cause is outside `<frozen-after-approval>`. Before reverting code: extract KEEP instructions for positive preservation (what worked well and must survive re-derivation). Revert code changes. Read the `## Spec Change Log` in `{spec_file}` and strictly respect all logged constraints when amending. Append a new change-log entry recording: the triggering finding, what was amended, the known-bad state avoided, and the KEEP instructions.
>    - **patch** -- Auto-fix. These are the only findings that survive loopbacks.
>    - **defer** -- Append to `{deferred_work_file}`.
>    - **reject** -- Drop silently.

### Additional Occurrences

**Code review status loopback** (src/bmm-skills/4-implementation/bmad-code-review/steps/step-04-present.md, lines 91-93):
> - If all `decision-needed` and `patch` findings were resolved [...]: set `{new_status}` = `done`.
> - If `patch` findings were left as action items, or unresolved issues remain: set `{new_status}` = `in-progress`.

**Dev-story review continuation** (src/bmm-skills/4-implementation/bmad-dev-story/workflow.md, lines 188-226):
> <step n="3" goal="Detect review continuation and extract review context">
>     <action>Check if "Senior Developer Review (AI)" section exists in the story file</action>
>     [...]
>     <output>Will prioritize review follow-up tasks (marked [AI-Review]) before continuing with regular tasks.</output>

## Pattern Description

BMAD implements a structured recovery loop when code review reveals problems. The key innovation is the cascading classification system that determines how to respond to different categories of issues:

1. **Intent gap** (frozen-section problem): The spec's intent was incomplete. Code must be reverted. The human must clarify intent. Then steps 2-4 (plan, implement, review) re-execute.

2. **Bad spec** (non-frozen-section problem): The spec was clear but wrong. Code is reverted, but first KEEP instructions are extracted to preserve what worked. The spec is amended with a change log entry, then steps 3-4 (implement, review) re-execute.

3. **Patch** (trivial fix): Auto-fixed without looping. Only patches survive loopbacks.

4. **Defer** (pre-existing): Not this story's problem. Appended to deferred-work file.

5. **Reject** (noise): Dropped silently.

The cascading priority is crucial: if intent gaps or bad specs exist, patches are moot because the code will be re-derived. The 5-iteration loop limit prevents infinite revision cycles.

## Underlying Theory

When code review reveals problems, the instinctive response is to patch the code. But some problems have their root cause in the specification, not the code. Patching code that was correctly derived from a bad spec produces code that deviates from the spec -- creating a maintenance hazard where the spec and code disagree.

BMAD distinguishes between root causes: spec-level problems require spec-level fixes (with code re-derivation), while code-level problems can be patched directly. The KEEP instructions mechanism acknowledges that even when code must be reverted, some implementation decisions were good and should survive re-derivation.

The 5-iteration limit reflects a practical judgment: if the spec-implement-review loop has not converged after 5 iterations, the problem requires human intelligence that the automated loop cannot provide.

## Mechanism

### Structure
1. Three parallel review layers produce findings
2. Findings are classified into 5 categories (cascading priority)
3. Intent gaps: revert code -> human resolves -> re-run steps 2-4
4. Bad spec: extract KEEPs -> revert code -> amend spec with change log -> re-run steps 3-4
5. Patches: auto-fix
6. Defers: append to deferred-work file
7. Rejects: drop silently
8. Loop counter increments on each loopback; HALT at 5

### Enforcement
- Cascading classification prevents wasting effort on patches when spec-level fixes are needed
- Loop counter prevents infinite revision cycles
- KEEP instructions prevent loss of good implementation decisions during revert
- Change log creates audit trail of spec amendments
- Logged constraints must be "strictly respected" in subsequent amendments

### Variations
- **Quick-dev**: Full cascading classification with intent_gap/bad_spec/patch/defer/reject and loop counter
- **Code review (story mode)**: Binary outcome (done or in-progress) with findings written to story file
- **Dev-story review continuation**: Detects prior review results and prioritizes review follow-up tasks

## Cross-References

### Relies On Assumptions
- Some code problems have root causes in the specification, not the code
- Patching code that correctly follows a bad spec creates maintenance hazards
- Good implementation decisions should survive spec-level reverts (KEEP instructions)
- Five iterations is a reasonable convergence limit for spec-implement-review loops

### Protected By Interceptions
- 5-iteration loop limit prevents infinite cycles
- Cascading classification prevents wasted effort on lower-priority issues
- Change log prevents repeating past mistakes during re-derivation
- KEEP instructions prevent loss of positive implementation decisions

### Composes With Patterns
- Parallel review layers (produce the findings being classified)
- Append-only incremental building (change log maintains audit trail)
- HALT condition escalation (5-iteration limit triggers human escalation)
- Frozen sections (determine whether root cause is intent_gap or bad_spec)

### Instances Across Frameworks
- **Superpowers**: delete-and-restart is a coarser version of the same idea (discard and redo rather than patch) but without cascading classification or KEEP instructions
- **Get-Shit-Done**: plan-check-replan-loop replans at a higher level; BMAD's spec revision loop operates at the implementation-review boundary with finer classification
- BMAD's cascading classification with KEEP instructions is unique in distinguishing root causes and preserving positive work during reverts
