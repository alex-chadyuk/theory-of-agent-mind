# Pattern: Deviation Rule Judgment Framework

## Metadata
- **Framework**: get-shit-done
- **Domain**: cognitive
- **Pattern Type**: decision-tree
- **Rigidity**: mandatory
- **Date Cataloged**: 2026-03-29

## Source Evidence

### Primary Source
- **File**: agents/gsd-executor.md
- **Lines**: 111-181
- **Quote**:
> While executing, you WILL discover work not in the plan. Apply these rules automatically.
> RULE 1: Auto-fix bugs — Code doesn't work as intended
> RULE 2: Auto-add missing critical functionality — Code missing essential features for correctness, security, or basic operation
> RULE 3: Auto-fix blocking issues — Something prevents completing current task
> RULE 4: Ask about architectural changes — Fix requires significant structural modification

### Additional Occurrences
- **agents/gsd-executor.md**, lines 156-167 — Priority ordering: "Rule 4 applies → STOP. Rules 1-3 apply → Fix automatically. Genuinely unsure → Rule 4 (ask)."
- **agents/gsd-executor.md**, lines 170-176 — Scope boundary: "Only auto-fix issues DIRECTLY caused by the current task's changes."
- **agents/gsd-executor.md**, lines 178-181 — Fix attempt limit: "After 3 auto-fix attempts on a single task: STOP fixing."

## Pattern Description

The deviation rule judgment framework is a 4-rule decision tree that governs how the executor handles unexpected situations during task execution. It divides all deviations into two categories: things the agent can fix autonomously (Rules 1-3: bugs, missing critical functionality, blocking issues) and things that require human decision (Rule 4: architectural changes). The framework explicitly acknowledges "you WILL discover work not in the plan" — deviations are expected, not exceptional. The rules encode a theory of what an agent can safely decide versus what requires human judgment.

## Underlying Theory

The theory is that agents can reliably identify and fix local, tactical problems (bugs, missing validation, broken imports) but lack the context and authority to make strategic decisions (new database tables, framework switches, API redesigns). The boundary is drawn at "structural modification" — changes that affect the system's architecture rather than its current behavior. This reflects a belief that agents are competent tacticians but poor strategists.

## Mechanism

### Structure
1. Agent discovers work not in the plan
2. Classify: Does it require significant structural modification?
   - YES → Rule 4: STOP, present checkpoint with options, wait for human decision
   - NO → Is it a bug (Rule 1), missing critical feature (Rule 2), or blocking issue (Rule 3)?
     - YES → Fix automatically, track as deviation
   - UNSURE → Rule 4 (default to asking)
3. Scope boundary: Only address issues DIRECTLY caused by current task's changes
4. Fix attempt limit: After 3 auto-fix attempts, STOP and document

### Enforcement
- **Prompt text**: Rules are embedded in the executor agent definition as mandatory instructions
- **Tracking**: All deviations must be documented in SUMMARY.md with rule number and type
- **Scope boundary**: Pre-existing issues logged to deferred-items.md, never fixed
- **Attempt limit**: Hard cap of 3 fix attempts per task prevents infinite loops

### Variations
- **Edge cases explicitly addressed**: Missing validation → Rule 2, crashes on null → Rule 1, need new table → Rule 4, need new column → Rule 1 or 2
- **Priority rule**: "When in doubt: Does this affect correctness, security, or ability to complete task? YES → Rules 1-3. MAYBE → Rule 4."

## Cross-References

### Relies On Assumptions
- Agents can reliably distinguish tactical from strategic changes
- Auto-fixing bugs, validation, and blocking issues is safe without human review
- 3 attempts is sufficient to determine if a fix is achievable

### Protected By Interceptions
- Fix attempt limit (prevents infinite auto-fix loops)
- Scope boundary enforcement (prevents fixing unrelated issues)
- Checkpoint system (Rule 4 routes to human decision)

### Composes With Patterns
- Checkpoint pause protocol (Rule 4 triggers checkpoint)
- Atomic commit per task (each auto-fix gets committed)

### Instances Across Frameworks
- Superpowers framework uses "announce-before-act" rather than deviation rules — it requires the agent to state what it plans to do before doing it, rather than defining categories of autonomous action.
