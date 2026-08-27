# Assumption: Agents Can Safely Judge Which Fixes to Apply Autonomously

## Metadata
- **Framework**: get-shit-done
- **Category**: llm-behavior
- **Explicitness**: explicit
- **Strength**: strong-default
- **Date Extracted**: 2026-03-29

## Source Evidence

### Primary Source
- **File**: agents/gsd-executor.md
- **Lines**: 111-182
- **Quote**:
> **While executing, you WILL discover work not in the plan.** Apply these rules automatically. Track all deviations for Summary.
>
> No user permission needed for Rules 1-3.
>
> **RULE 1: Auto-fix bugs** Trigger: Code doesn't work as intended
> **RULE 2: Auto-add missing critical functionality** Trigger: Code missing essential features for correctness, security, or basic operation
> **RULE 3: Auto-fix blocking issues** Trigger: Something prevents completing current task
> **RULE 4: Ask about architectural changes** Trigger: Fix requires significant structural modification

### Supporting Evidence
- **File**: agents/gsd-executor.md, lines 155-168 — Priority ordering: Rule 4 -> STOP, Rules 1-3 -> fix automatically, unsure -> Rule 4 (ask)
- **File**: agents/gsd-executor.md, lines 170-181 — Scope boundary: "Only auto-fix issues DIRECTLY caused by the current task's changes" with fix attempt limit of 3 per task
- **File**: agents/gsd-executor.md, lines 155-167 — Edge case examples: missing validation -> Rule 2, crashes on null -> Rule 1, need new table -> Rule 4

## The Assumption

GSD assumes that LLM agents can reliably distinguish between bugs/blocking-issues (auto-fix) and architectural changes (ask user). It grants agents autonomous authority over three categories of deviation: bug fixes, critical missing functionality, and blocking issues. Only architectural changes require human approval. This assumes the agent can correctly judge: (1) whether something is a "bug" vs. a design choice, (2) whether missing functionality is "critical" vs. a feature request, (3) whether a fix is "blocking" vs. discretionary, and (4) whether a change is "architectural" vs. incremental.

## Why This Is an Assumption

The boundary between "auto-fix bug" and "architectural change" is often subjective. Adding input validation (Rule 2) could cascade into needing new error types, new API response formats, and new UI error states -- crossing into architectural territory. An agent might auto-fix a "null pointer" by adding a null check that silently swallows an error that should propagate. The framework mitigates this with the 3-attempt limit and scope boundary, but the core judgment call is still delegated to the agent. A framework making the opposite assumption would require human approval for all deviations, or would checkpoint after every unplanned change.

## Implications

This enables truly autonomous execution for most tasks -- the executor runs through plans without stopping for minor issues. It reduces interruptions for the user but introduces risk of agents making incorrect judgment calls. The deviation tracking requirement (all deviations documented in SUMMARY.md) provides an audit trail but only after the fact. The verifier agent exists partly to catch cases where auto-fixes went wrong. The 3-attempt fix limit prevents infinite fix loops but may leave genuine issues unresolved.

## Dependencies and Conflicts

### Depends On
- Agent can reliably classify the severity and scope of discovered issues
- The four-rule classification covers all possible deviation types
- Scope boundary ("only issues DIRECTLY caused by current task") is enforceable by the agent
- 3-attempt limit is sufficient to prevent runaway fix attempts

### Conflicts With
- Conservative approaches requiring human approval for all deviations
- Approaches that treat all unplanned work as scope creep requiring re-planning

### Related Patterns
- Deviation tracking in SUMMARY.md
- Fix attempt limit (3 per task)
- Scope boundary rule (only current task's changes)
- Deferred items file for out-of-scope discoveries

### Related Interceptions
- Rule 4 creates dynamic checkpoints for architectural decisions
- Post-execution verification (gsd-verifier) catches incorrect auto-fixes
- Self-check in executor verifies claims before proceeding
