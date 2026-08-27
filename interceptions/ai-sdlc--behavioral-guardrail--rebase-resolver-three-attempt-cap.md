# Interception: Rebase-Resolver 3-Attempt Iteration Cap

## Metadata
- **Framework**: AI-SDLC (plugin v0.8.1)
- **Type**: behavioral-guardrail
- **Target Failure Mode**: Retries-without-progress loop — rebase-resolver keeps re-attempting against a moving `main` (high-traffic period) and never converges; or keeps re-attempting mechanical resolution of a conflict that's actually semantic
- **Delivery Mechanism**: prompt-text (rebase-resolver.md) + structural enforcement in the subagent loop
- **Date Cataloged**: 2026-05-11

## Source Evidence

- **File**: ai-sdlc-plugin/agents/rebase-resolver.md
- **Lines**: 75-83
- **Quote**:
> 3. **rebase** — Loop bounded at **3 attempts**. On clean rebase, break.
>    On conflict, attempt mechanical resolution per the rules below; if a
>    rule cannot apply, abort and escalate.

- **Lines**: 232-242 (Escalation 4)
- **Quote**:
> ### Escalation 4 — Iteration cap exceeded
> 3 rebase attempts and main is still moving faster than you can rebase
> (each attempt finishes only to find a new sibling commit landed on
> main). This usually signals a high-traffic period; the operator
> should retry later or coordinate with the sibling-PR authors.
>
> **Action:** abort, return:
> escalationReason: "iteration-cap-exceeded: 3 rebase attempts could not converge"

## The Interception

### Trigger
The rebase loop body executing for the 4th time (i.e., 3 prior attempts have all failed). Each failure adds an attempt; the cap fires when attempts == 3 and the loop would continue.

### Redirect
Abort the rebase (`git rebase --abort`), return `outcome: escalated` with `escalationReason: "iteration-cap-exceeded"`. The operator's runbook then handles the case (retry later, coordinate with sibling-PR authors).

### Mechanism
Prompt-level loop structure: "Loop bounded at **3 attempts**." The agent is expected to count its own attempts and exit at the cap. Reinforced by the explicit "Escalation 4" case in the prompt's escalation section.

## Failure Mode Analysis

### What Goes Wrong Without This
Rebase-resolver keeps rebasing while main moves under it. Each rebase succeeds in resolution but then fails when a new sibling commit lands during the verify step. The agent could loop indefinitely, consuming model context and CI cycles, while the operator has no signal that anything is wrong.

### How Common Is This Failure
The framework anticipates this via the explicit cap — the rebase-resolver's design documents "high-traffic periods" as the trigger scenario. Less common in single-developer mode, common enough in autonomous parallel mode to warrant the structural cap.

### Model Specificity
LLMs without explicit termination criteria will retry indefinitely. The 3-attempt cap is the framework's compromise between resilience (multiple attempts to absorb transient sibling commits) and termination (don't loop forever).

## Layering

### Layer Depth
First-order interception. Layered with:
- **Thought interception**: "When in doubt, escalate" (developer.md) catches the failure earlier.
- **Architectural backstop**: the orchestrator's `RebaseConflict` failure-pattern handler has `budget: 1` — the playbook gives up on the rebase mode after one attempt and either escalates or routes to manual intervention.

### Related Interceptions
- `ai-sdlc--thought--when-in-doubt-escalate-semantic-conflict` — the prompt-level escalation rule
- `ai-sdlc--failure-mode-countermeasure--orchestrator-failure-budget-per-mode` — the budget per failure-mode pattern
- `ai-sdlc--failure-mode-countermeasure--mechanical-vs-semantic-80-20-split` — the conflict classification

### Guards Pattern
Guards the autonomous loop's progress invariant — the orchestrator must make forward progress, not spin on the same task. Reinforces the budget-bounded retry pattern.

### Based On Assumption
LLMs without explicit termination signals will retry; bounded budgets are a structural defense against the "retry until success" failure mode.

## Effectiveness

### Evidence of Effectiveness
- Hermetic test at `rebase-resolver.test.mjs`.
- Provenance: PR #115 needed three rebase rounds — the cap is set right at the edge of observed feasibility.
- The cap value (3) was chosen empirically based on the AISDLC-88 batch (rebase-resolver.md lines 27-32).

### Potential Weaknesses
- The cap relies on the agent counting; doesn't enforce structurally.
- The cap is the same regardless of why the attempts failed (mechanical conflict vs main-moving) — different causes might warrant different caps.

### Comparable Approaches
BMAD has a "three-consecutive-failure circuit breaker" with similar semantics. AI-SDLC's distinction is the named escalation reason ("iteration-cap-exceeded") that the orchestrator routes on.

## Theory Linkage

Supports **error-theory** in the architectural direction: bounded retries are the framework's defense against the architectural failure of unbounded loops. Demonstrates the framework's economic-theory commitment: budget every retry mode, never let any subsystem spin without exit.
