# Interception: RebaseConflict Handler (Budget 1 + Delegate to /ai-sdlc rebase)

## Metadata
- **Framework**: AI-SDLC (plugin v0.8.1)
- **Type**: failure-mode-countermeasure
- **Target Failure Mode**: `git rebase origin/main` fails for the worker because a sibling PR merged while the worker was implementing — conflict markers appear in the worktree and the worker can neither push (PR would open behind `main`) nor make a unilateral guess (semantic conflicts risk silent regression)
- **Delivery Mechanism**: declarative handler in `orchestrator-failure-patterns.yaml` + `rebase-conflict.ts` handler that delegates to the existing `/ai-sdlc rebase` (AISDLC-105) flow / `rebase-resolver` subagent
- **Date Cataloged**: 2026-05-11

## Source Evidence

- **File**: .ai-sdlc/orchestrator-failure-patterns.yaml
- **Lines**: 30-33
- **Quote**:
> - mode: RebaseConflict
>   budget: 1
>   escalateImmediately: false
>   description: 'git rebase origin/main exits non-zero with conflict markers. Invoke /ai-sdlc rebase (AISDLC-105) to attempt mechanical resolution.'

Supporting (handler implementation):
- **File**: pipeline-cli/src/orchestrator/playbook/handlers/rebase-conflict.ts
- **Lines**: 1-71
- **Quote**:
> Detection: `git rebase origin/main` exits non-zero AND the worktree tree contains `<<<<<<< HEAD` conflict markers in at least one file.
>
> Remediation: invoke the existing `/ai-sdlc rebase` helper (AISDLC-105) which automates mechanical conflicts (CHANGELOG `Unreleased`, test additions, prettier drift) and re-signs the attestation only when `contentHash` changed. Phase 2 wires the existing tool — no new conflict-resolution logic.
>
> Budget: 1 — `/ai-sdlc rebase` already has its own internal 3-attempt iteration cap; the playbook just kicks it off once and lets the existing escalation surface own the rest.

## The Interception

### Trigger
A worker push or pre-push rebase fails with stderr matching either `could not apply|CONFLICT|Failed to merge in the changes` OR the conflict-marker regex `<<<<<<<\s+HEAD`. The handler's `detect()` predicate fires.

### Redirect
Invoke `deps.redispatch(taskId)`, which re-runs the worker's pipeline. Inside that re-dispatch, Step 5 (or `/ai-sdlc rebase` if operator-driven) spawns the **`rebase-resolver`** subagent. The resolver applies the five mechanical rules (CHANGELOG `Unreleased` overlaps, test additions to same describe, non-overlapping code additions, prettier drift, push-policy) and escalates on the four enumerated semantic cases (modify-vs-delete, overlapping code conflicts, post-resolution verification failure, iteration-cap exceeded). On `approved` outcome → state `DONE`; on any other outcome → `budget-exhausted` (escalate per AISDLC-105's own escalation surface).

### Mechanism
Per-mode handler with **budget: 1** at the playbook level — the playbook does NOT retry inline because `/ai-sdlc rebase` carries its own 3-attempt iteration cap (`rebase-resolver` Stage 3 loop). The handler is a thin wrapper that:
1. detects the failure signature in stderr,
2. logs the dispatch,
3. calls `deps.redispatch(ctx.taskId)` and inspects the returned `outcome`,
4. translates `approved` → `recovered` (`nextState: 'DONE'`) and everything else → `budget-exhausted`.

If no `redispatch` is injected (e.g., tests), it returns `inapplicable` and lets the runner escalate.

## Failure Mode Analysis

### What Goes Wrong Without This
The worker either:
- **Pushes anyway** (`--no-verify` or skipping rebase) — PR opens BEHIND `main`, auto-merge cannot proceed, operator does a manual rebase. CLAUDE.md quantifies this as "2x CI cycles + manual operator action + delay before merge" per occurrence.
- **Picks a side on a semantic conflict** — silent regression that may surface as a runtime bug many commits later.
- **Stops and reports** — operator becomes the rebase bottleneck across all parallel workers; the 80% of conflicts that are mechanical (CHANGELOG, prettier drift) consume operator time anyway.

The handler shifts this to the `rebase-resolver` subagent so the 80% mechanical case is automated and only the 20% semantic case becomes operator work.

### How Common Is This Failure
Documented as the *driving motivation* for `rebase-resolver.md` (lines 27-32): the orchestrator did "6+ manual rebase + conflict-resolution rounds across PRs #113, #114, #115. AISDLC-88's PR #115 alone needed three rebase rounds (CHANGELOG → modify-vs-delete → prettier-drift CI failure). All mechanical, all delegable." This is the most empirically grounded failure-mode entry in the catalogue.

### Model Specificity
N/A — the handler is mechanical detection on stderr. The mechanical-vs-semantic classification is delegated to the resolver subagent (any reviewer-capable model).

## Layering

### Layer Depth
First-order with budget. Layered with the broader `orchestrator-budget-per-mode` interception and a *nested* internal iteration cap inside the resolver (3 attempts), giving two levels of bounded recovery.

### Related Interceptions
- `ai-sdlc--failure-mode-countermeasure--orchestrator-budget-per-mode` — parent budget catalogue
- `ai-sdlc--failure-mode-countermeasure--mechanical-vs-semantic-80-20-split` — the resolver's classification logic this handler delegates to
- `ai-sdlc--behavioral-guardrail--rebase-resolver-three-attempt-cap` — the nested cap inside the resolver
- `ai-sdlc--behavioral-guardrail--rebase-before-push-mandate` — the discipline that makes rebase-on-stale a recoverable rather than fatal state
- `ai-sdlc--thought--when-in-doubt-escalate-semantic-conflict` — the resolver-side judgment rule

### Guards Pattern
Guards `ai-sdlc--behavioral--rebase-before-push-mandatory` — without recoverable rebase handling, the mandatory-rebase rule would become a frequent escalation path. Also guards `ai-sdlc--organizational--pattern-c-worktree-isolation`: parallel worktrees inevitably produce sibling rebase conflicts, and this handler is the recovery path that keeps parallel execution viable.

### Based On Assumption
Most rebase conflicts in this codebase are mechanical (80%) and a small enumerable set of patterns covers them; the residue is semantic and must be human-resolved. Codified in `ai-sdlc--agent-capability--agents-can-classify-conflict-mechanical-vs-semantic`.

## Effectiveness

### Evidence of Effectiveness
- Empirical grounding: PR #113/#114/#115 batch (2026-05-01) explicitly named as the motivating dataset in `rebase-resolver.md`.
- The handler defers to an already-proven helper (`/ai-sdlc rebase`) with its own test suite (`rebase-resolver.test.mjs`).
- Budget of 1 is deliberate — the resolver's internal 3-attempt cap is what bounds work, so the outer playbook doesn't double-count attempts.

### Potential Weaknesses
- `detect()` matches on stderr substring patterns; novel rebase failure phrasings (e.g., a future git version) could miss the predicate.
- The handler assumes a `deps.redispatch` is available — in degraded test environments it returns `inapplicable` and the orchestrator must escalate.
- Mechanical-vs-semantic classification is inside the resolver, so a resolver hallucination (treating a semantic conflict as mechanical) bypasses this handler entirely.

### Comparable Approaches
Most CI systems treat rebase conflicts as terminal (push fails → operator resolves). AI-SDLC's distinction is the **catalogue + delegated mechanical handler**: it concedes the framework cannot judge intent but claims it can mechanically resolve the high-frequency well-known patterns, restricting human attention to the residue.

## Theory Linkage

Supports **error-theory** (architectural side): rebase failures are framed as a structural-merge problem with an enumerable mechanical solution space, not an agent-judgment problem. Also supports **autonomy-theory** (graduated-autonomy): the resolver is granted autonomy over the mechanical 80% but not the semantic 20%, with the playbook handler as the gate that routes between them.
