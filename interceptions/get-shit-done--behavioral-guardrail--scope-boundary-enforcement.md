# Interception: Scope Boundary Enforcement

## Metadata
- **Framework**: get-shit-done
- **Type**: behavioral-guardrail
- **Target Failure Mode**: Agent fixes unrelated issues, expanding scope beyond the current task
- **Delivery Mechanism**: prompt-text
- **Date Cataloged**: 2026-03-29

## Source Evidence

- **File**: agents/gsd-executor.md
- **Lines**: 170-176
- **Quote**:
> SCOPE BOUNDARY:
> Only auto-fix issues DIRECTLY caused by the current task's changes. Pre-existing warnings, linting errors, or failures in unrelated files are out of scope.
> - Log out-of-scope discoveries to `deferred-items.md` in the phase directory
> - Do NOT fix them
> - Do NOT re-run builds hoping they resolve themselves

## The Interception

### Trigger
The agent discovers issues during task execution that are NOT caused by the current task's changes — pre-existing warnings, linting errors in other files, test failures in unrelated modules.

### Redirect
Agent must NOT fix these issues. Instead, it logs them to `deferred-items.md` in the phase directory and continues with the current task. The explicit "Do NOT fix them" and "Do NOT re-run builds hoping they resolve themselves" prohibitions prevent two specific escape patterns.

### Mechanism
Prompt-text guardrail in the executor agent definition. Uses explicit NEVER-language and provides a specific alternative action (log to deferred-items.md) rather than just prohibiting the behavior.

## Failure Mode Analysis

### What Goes Wrong Without This
The agent notices a linting warning while implementing auth, fixes the warning, which reveals another issue in the same file, which leads to refactoring the file, which breaks an import in another file, which... The agent enters an expanding fix chain that consumes the entire context window without completing the original task. Each individual fix seems reasonable, but the cumulative scope drift means the plan task is never finished.

### How Common Is This Failure
Very common. LLMs exhibit "helpful overreach" — fixing everything they see, even when not asked. This is especially problematic in brownfield codebases with existing warnings or tech debt. The "Do NOT re-run builds hoping they resolve themselves" clause suggests the authors observed agents repeatedly running builds, finding new issues, and trying to fix them in an expanding loop.

### Model Specificity
Applies to all LLMs, particularly those trained on helpful/harmless alignment objectives that reward fixing problems. More capable models may be better at respecting scope boundaries but are also more capable of finding tangential issues.

## Layering

### Layer Depth
First-order interception with a secondary guard ("Do NOT re-run builds hoping they resolve themselves") catching a specific evasion pattern.

### Related Interceptions
- Fix attempt limit (3 attempts per task — guards within-scope fixes too)
- Deviation rule escalation (Rule 4 boundary applies to in-scope deviations)

### Guards Pattern
- Atomic commit per task (scope boundary keeps commits focused)
- Deviation rule judgment (scope boundary is a prerequisite for deviation classification)

### Based On Assumption
- Pre-existing issues are not the agent's responsibility during task execution
- Scope discipline is necessary for reliable autonomous execution
- Build re-runs can create expanding issue chains

## Effectiveness

### Evidence of Effectiveness
The "Do NOT re-run builds hoping they resolve themselves" clause is very specific — it implies a repeatedly observed pathology where agents run builds, find pre-existing errors, try to fix them, re-run, find more, and loop. The deferred-items.md logging provides an alternative outlet for the agent's helpful instinct.

### Potential Weaknesses
1. Classification of "directly caused by current task" requires judgment — the agent may not correctly attribute which changes caused which errors
2. Some pre-existing issues may actually block the current task (circular dependency with Rule 3 auto-fix)
3. No external enforcement — relies on agent compliance with prompt text

### Comparable Approaches
- Superpowers uses "anti-scope-creep YAGNI enforcement" via spec reviewer — a different mechanism (review after the fact) rather than real-time scope enforcement.
