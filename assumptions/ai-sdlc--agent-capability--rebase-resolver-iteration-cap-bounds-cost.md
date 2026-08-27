# Assumption: A Fixed Iteration Cap Is the Right Termination Condition for Retry Loops

## Metadata
- **Framework**: AI-SDLC
- **Category**: agent-capability
- **Explicitness**: explicit
- **Strength**: strong-default
- **Date Extracted**: 2026-05-11

## Source Evidence

### Primary Source
- **File**: `ai-sdlc-plugin/agents/rebase-resolver.md`
- **Lines**: 233-243
- **Quote**:
> ### Escalation 4 — Iteration cap exceeded
>
> 3 rebase attempts and main is still moving faster than you can rebase
> (each attempt finishes only to find a new sibling commit landed on
> main). This usually signals a high-traffic period; the operator
> should retry later or coordinate with the sibling-PR authors.
>
> **Action:** abort, return:
>
> ```
> escalationReason: "iteration-cap-exceeded: 3 rebase attempts could not converge"
> ```

### Supporting Evidence
- **File**: `ai-sdlc-plugin/agents/rebase-resolver.md`, Lines 76-78 (Step 3 — rebase loop)
> 3. **rebase** — Loop bounded at **3 attempts**. On clean rebase, break. On conflict, attempt mechanical resolution per the rules below; if a rule cannot apply, abort and escalate.

- **File**: `.ai-sdlc/orchestrator-failure-patterns.yaml`, all 9 entries carry a `budget: N` integer.

- **File**: `pipeline-cli/src/orchestrator/playbook/state-machine.ts` (named in framework report) — the orchestrator's failure-pattern state machine uses these budgets.

## The Assumption

The framework treats fixed integer iteration caps (3 rebase attempts, 2 reviewer-fix attempts, 2 secret-scan retries, etc.) as the *correct* form of termination condition for retry loops involving LLM judgement. The implicit belief: an LLM-driven loop that hasn't converged within N attempts will not converge with N+1; further attempts waste subscription time and risk unbounded execution cost. Each failure-pattern entry in `orchestrator-failure-patterns.yaml` carries an integer `budget` that is the cap before escalation to a human.

## Why This Is an Assumption

The alternative termination conditions are (a) exponential backoff with a time budget rather than an iteration budget, (b) success-rate-conditioned retries (keep retrying if the most recent attempt was qualitatively better), (c) unbounded retries with operator interrupt. AI-SDLC picks the simplest possible cap: a small constant. This bets that LLM convergence behaviour is approximately *binary* over short loops — either the model figures it out in a few attempts or it never will. The framework's provenance log supports this with the AISDLC-101/88/100.1 batch ("the orchestrator did 6+ manual rebase + conflict-resolution rounds" — implying the operator's tolerance for retries is roughly 6 before frustration, and the agent's effective ceiling is much lower at 3 for the mechanical 80%). It is `strong-default` because the cap could be tuned per-task in principle but is hardcoded in practice.

## Implications

- Every retry loop carries a small integer cap (typically 1-3). The pattern is uniform.
- The `orchestrator-failure-patterns.yaml` schema validates that every pattern has a `budget` — schemas refuse to start the orchestrator without it (framework report: "Schema-validated at orchestrator startup — schema-violation = orchestrator refuses to start").
- The framework's failure-routing is "loop N times, then escalate to operator." There is no "try harder" mode.
- The 3-attempt cap on rebase explicitly models the failure pattern as "main moving faster than the agent can rebase" — diagnosing the operator's environment, not the agent's competence.

## Dependencies and Conflicts

### Depends On
- LLM convergence being approximately binary over short loops (an empirical claim).
- Operators being available to handle escalations within reasonable latency.

### Conflicts With
- Frameworks that retry until a quality metric meets a threshold (unbounded).
- The "Just keep iterating, the AI will figure it out" anti-pattern explicitly named in VISION §7.

### Related Patterns
- Budget-bounded retry pattern across the orchestrator playbook.
- Escalate-to-human pattern when budget exhausts.
- Per-failure-mode-specific budgets (some patterns retry once, others up to 3 times — the cap is calibrated per failure type).

### Related Interceptions
- Iteration caps are themselves interceptions against an "agent will retry forever" failure mode.
- Schema validation at orchestrator startup refuses to run without explicit budgets.

### Theory Linkage
Linked to the **error theory**: the framework models LLM convergence as binary — psychological / cognitive failures don't resolve with more attempts of the same instructions. Linked to the **autonomy theory**: bounded iteration caps are the framework's commitment that no autonomous loop runs unbounded; escalation is always at most N attempts away.
