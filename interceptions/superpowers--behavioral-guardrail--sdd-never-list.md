# Interception: Subagent-Driven Development Never List

## Metadata
- **Framework**: superpowers (v5.0.6)
- **Type**: behavioral-guardrail
- **Target Failure Mode**: Multi-agent workflow discipline violations -- skipping reviews, wrong review order, parallel conflicts, context pollution
- **Delivery Mechanism**: prompt-text (skill content loaded on demand)
- **Date Cataloged**: 2026-03-28

## Source Evidence

- **File**: skills/subagent-driven-development/SKILL.md
- **Lines**: 237-259
- **Quote**:
> ## Red Flags
>
> **Never:**
> - Start implementation on main/master branch without explicit user consent
> - Skip reviews (spec compliance OR code quality)
> - Proceed with unfixed issues
> - Dispatch multiple implementation subagents in parallel (conflicts)
> - Make subagent read plan file (provide full text instead)
> - Skip scene-setting context (subagent needs to understand where task fits)
> - Ignore subagent questions (answer before letting them proceed)
> - Accept "close enough" on spec compliance (spec reviewer found issues = not done)
> - Skip review loops (reviewer found issues = implementer fixes = review again)
> - Let implementer self-review replace actual review (both are needed)
> - **Start code quality review before spec compliance is ✅** (wrong order)
> - Move to next task while either review has open issues

- **File**: skills/subagent-driven-development/SKILL.md
- **Lines**: 117-119
- **Quote**:
> **Never** ignore an escalation or force the same model to retry without changes. If the implementer said it's stuck, something needs to change.

- **File**: skills/test-driven-development/testing-anti-patterns.md
- **Lines**: 16-18
- **Quote**:
> ## The Iron Laws
>
> ```
> 1. NEVER test mock behavior
> 2. NEVER add test-only methods to production classes
> 3. NEVER mock without understanding dependencies
> ```

## The Interception

### Trigger
12 specific prohibited actions in the SDD workflow, plus 3 testing anti-pattern iron laws. The prohibitions cover the full lifecycle: branch management (no main/master without consent), review discipline (no skipping, no wrong order), parallel execution (no simultaneous implementers), context management (no file reading by subagents), and process integrity (no "close enough," no self-review substitution).

### Redirect
Each prohibition implies its correct alternative: use a feature branch, always run both reviews, fix issues before proceeding, dispatch sequentially, provide full text instead of file paths, set context for subagents, answer questions before work begins, require exact spec compliance, re-review after fixes, require both self-review and formal review, run spec compliance before code quality, and complete all reviews before advancing.

### Mechanism
Unconditional "Never" list with no exception pathway. The review ordering constraint ("Start code quality review before spec compliance" is bolded, line 248) enforces a specific sequence: spec compliance MUST pass before code quality review can begin. The subagent escalation directive (line 117-119) prevents the controller from force-retrying failed subagents.

## Failure Mode Analysis

### What Goes Wrong Without This
In multi-agent workflows, the controller agent (Claude) faces multiple temptation points to shortcut the process: skip a review to save time, let a "close enough" pass, run code quality before spec compliance (catching style issues on code that doesn't meet requirements), or dispatch parallel implementers that create merge conflicts. Each shortcut compounds -- skipping spec compliance means code quality review evaluates code that may not implement the right thing.

### How Common Is This Failure
The 12-item Never list suggests each prohibition addresses an observed failure. The review-order constraint being bolded indicates it was a particularly persistent violation. The "close enough" entry suggests the controller LLM has a tendency to accept partial spec compliance.

### Model Specificity
The multi-agent coordination failures are specific to architectures where one LLM (controller) dispatches others (implementers, reviewers). The "force same model to retry without changes" prohibition (line 117-119) addresses a Claude-specific pattern where the controller re-dispatches a stuck subagent hoping for different results.

## Layering

### Layer Depth
First-order behavioral guardrails for multi-agent workflow discipline. The review-ordering constraint (spec before quality) is a structural interception that prevents wasted effort reviewing code quality when spec compliance hasn't been verified.

### Related Interceptions
- Spec reviewer distrust directive ("finished suspiciously quickly" -- spec-reviewer-prompt.md)
- Verification-before-completion gate (verifies work before claiming done)
- TDD Iron Law (subagents follow TDD per task)
- Testing anti-patterns iron laws (subagent code quality)

### Guards Pattern
Guards the two-stage review process (spec compliance then code quality) and the sequential task execution model. Without these guardrails, the SDD workflow degrades into unreviewed, parallel, spec-violating implementation.

### Based On Assumption
Multi-agent workflows create more opportunities for process shortcuts than single-agent workflows because the controller agent faces decision fatigue from coordinating multiple subagents. Each decision point (dispatch, review, fix, re-review) is a potential shortcut.

## Effectiveness

### Evidence of Effectiveness
The SDD skill includes a detailed example workflow (lines 128-199) showing the correct execution path including a failed spec review (Task 2) that triggers the fix-and-re-review loop. This example demonstrates the expected behavior when the Never list is followed.

### Potential Weaknesses
1. The Never list is advisory -- no structural enforcement prevents the controller from skipping reviews.
2. In long workflows, the controller's attention to the Never list may degrade.
3. The prohibition against parallel implementers limits throughput -- this is a deliberate trade-off but may cause the controller to shortcut under time pressure.

### Comparable Approaches
Most multi-agent frameworks (e.g., CrewAI, AutoGen) do not include explicit review-ordering constraints or anti-shortcut rules for the orchestrator agent. Superpowers' approach of treating the controller as an agent that also needs behavioral guardrails is distinctive.
