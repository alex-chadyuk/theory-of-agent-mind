# Interception: CLAUDE.md Takes Precedence Over Plan Instructions

## Metadata
- **Framework**: get-shit-done
- **Type**: priority-override
- **Target Failure Mode**: Agent violates project conventions because plan instructions contradict project rules
- **Delivery Mechanism**: prompt-text
- **Date Cataloged**: 2026-03-29

## Source Evidence

- **File**: agents/gsd-executor.md
- **Lines**: 38-41
- **Quote**:
> CLAUDE.md enforcement: If `./CLAUDE.md` exists, treat its directives as hard constraints during execution. Before committing each task, verify that code changes do not violate CLAUDE.md rules (forbidden patterns, required conventions, mandated tools). If a task action would contradict a CLAUDE.md directive, apply the CLAUDE.md rule — it takes precedence over plan instructions. Document any CLAUDE.md-driven adjustments as deviations (Rule 2: auto-add missing critical functionality).

## The Interception

### Trigger
A plan task's instructions would result in code that violates the project's CLAUDE.md rules (forbidden patterns, required conventions, mandated tools).

### Redirect
The CLAUDE.md rule takes precedence. The agent applies the CLAUDE.md directive instead of the plan instruction and documents the adjustment as a deviation under Rule 2 (auto-add missing critical functionality). This means project conventions override framework-generated plans.

### Mechanism
Prompt-text priority override in the executor agent definition. The agent must read CLAUDE.md before executing, check each task's output against CLAUDE.md rules, and prefer CLAUDE.md when conflicts arise.

## Failure Mode Analysis

### What Goes Wrong Without This
The planner agent may not be aware of all project conventions (CLAUDE.md may have been updated after planning). Plans could specify approaches that violate team coding standards, use forbidden libraries, or skip required patterns. Without CLAUDE.md precedence, the executor follows the plan exactly, producing code that passes plan verification but violates project standards.

### How Common Is This Failure
Uncommon but high-impact. Most plans won't contradict CLAUDE.md, but when they do, the violation affects code quality and team conventions. The framework treats this as important enough to warrant explicit precedence language.

### Model Specificity
Applies to all LLMs in the GSD executor role. The precedence rule doesn't depend on model capability — it's a policy decision.

## Layering

### Layer Depth
First-order priority override that governs the relationship between two instruction sources (CLAUDE.md vs. PLAN.md).

### Related Interceptions
- Deviation rule system (CLAUDE.md adjustments classified as Rule 2 deviations)
- Mandatory initial read (CLAUDE.md is in the required read list)

### Guards Pattern
- Mandatory initial read (ensures CLAUDE.md is loaded before execution)
- Deviation rule judgment (provides the deviation classification for CLAUDE.md adjustments)

### Based On Assumption
- Project conventions (CLAUDE.md) represent the user's persistent preferences
- Plans may not fully account for project conventions
- Convention violations are correctness issues (Rule 2: "critical functionality")

## Effectiveness

### Evidence of Effectiveness
The classification of CLAUDE.md violations as "Rule 2: auto-add missing critical functionality" is clever — it uses the existing deviation framework rather than creating a new mechanism, suggesting iterative design.

### Potential Weaknesses
1. Pre-commit CLAUDE.md verification is self-enforced — the agent may not actually check
2. CLAUDE.md rules may be ambiguous, leading to incorrect precedence judgments
3. The deviation documentation may not capture the full context of why the plan was overridden

### Comparable Approaches
- Superpowers uses a three-tier instruction hierarchy (User > Skills > System prompt) — explicit precedence but without the CLAUDE.md-specific integration.
