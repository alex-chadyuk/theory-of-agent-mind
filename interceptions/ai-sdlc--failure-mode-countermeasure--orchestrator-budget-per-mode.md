# Interception: Per-Failure-Mode Budget Catalogue (9 Named Modes)

## Metadata
- **Framework**: AI-SDLC (plugin v0.8.1)
- **Type**: failure-mode-countermeasure
- **Target Failure Mode**: Retries-without-progress across all 9 named orchestrator failure modes — without budgeted retries each handler could spin indefinitely, consuming worker slots and API budget
- **Delivery Mechanism**: `.ai-sdlc/orchestrator-failure-patterns.yaml` declarative catalogue with `budget` and `escalateImmediately` fields per mode + schema-validated at orchestrator startup
- **Date Cataloged**: 2026-05-11

## Source Evidence

- **File**: .ai-sdlc/orchestrator-failure-patterns.yaml
- **Lines**: 20-58
- **Quote**:
> version: v1
> patterns:
>   - mode: SecretScanBlocked
>     budget: 2
>     escalateImmediately: false
>     description: 'git push rejected with `push declined due to repository rule violations` + `Secret Scanning` mention. ...'
>   - mode: PushRaceWithMergeQueue
>     budget: 3
>     ...
>   - mode: RebaseConflict
>     budget: 1
>     ...
>   - mode: VerificationFailure
>     budget: 2
>     ...
>   - mode: ReviewerMajorOrCritical
>     budget: 2
>     ...
>   - mode: EnvHookFailure
>     budget: 1
>     ...
>   - mode: AttestationVerifyMismatch
>     budget: 1
>     ...
>   - mode: LongRunningPRBlocksWorker
>     budget: 1
>     ...
>   - mode: StackedPRBaseSquashed
>     budget: 1
>     ...

## The Interception

### Trigger
The orchestrator's playbook-runner detects a failure that matches one of the 9 named patterns (via per-handler `detect()` predicates). The runner consults the catalogue for the budget.

### Redirect
For each mode:
- `budget: N` — handler can attempt remediation N times before the runner escalates.
- `escalateImmediately: true` — skip the remediation loop and go straight to `needs-human-attention`.
- `description` — human-readable failure mode for operator surfacing.

Beyond budget, the runner emits an `OrchestratorEscalated` event and labels the PR `needs-human-attention`.

### Mechanism
- YAML catalogue is the declarative source.
- Schema validation at orchestrator startup (`orchestrator-failure-patterns.v1.schema.json`) — refuses to start on violation.
- Per-mode handler files (`pipeline-cli/src/orchestrator/playbook/handlers/*.ts`) implement `detect()` and `remediate()`.
- The runner enforces "attempts < budget" before invoking remediate.

## Failure Mode Analysis

### What Goes Wrong Without This
Worker hits a rebase conflict, retries indefinitely. Worker slot occupied forever. Orchestrator never picks up new tasks. Operator sees the orchestrator "running" but making no progress.

The budget catalogue treats each named failure as a finite-retry mode with explicit escalation criteria.

### How Common Is This Failure
Each of the 9 modes has explicit provenance (e.g., RebaseConflict cites PRs #113-115). The framework treats failure-mode enumeration as a load-bearing engineering artifact.

### Model Specificity
N/A — orchestrator-level concern.

## Layering

### Layer Depth
First-order architectural countermeasure with declarative source. Meta-layered with:
- Schema validation at startup (refuses bad YAML)
- Per-handler tests (`handlers/*.test.ts`)
- The runner's escalation labeling

### Related Interceptions
- `ai-sdlc--behavioral-guardrail--rebase-resolver-three-attempt-cap` — RebaseConflict handler's internal cap
- `ai-sdlc--failure-mode-countermeasure--long-running-pr-park-after-2h` — LongRunningPRBlocksWorker
- `ai-sdlc--failure-mode-countermeasure--stacked-pr-base-squashed-cherry-pick` — StackedPRBaseSquashed
- `ai-sdlc--failure-mode-countermeasure--reviewer-major-critical-respawn` — ReviewerMajorOrCritical

### Guards Pattern
Guards the autonomous-loop progress invariant. Each mode has a known budget; the system cannot loop forever.

### Based On Assumption
Failure modes are enumerable; budgets are tunable per-mode. Generic retry caps would over-retry cheap modes and under-retry expensive ones. Per-mode budgets are the correct economic model.

## Effectiveness

### Evidence of Effectiveness
- 9 named modes covering most observed failure surfaces.
- Schema-validated YAML (refuses bad config).
- Per-handler test coverage.
- Override-via-YAML enables per-project tuning without code change.

### Potential Weaknesses
- 9 modes may not cover all failures; unmatched failures fall through to a generic escalation.
- Budget values are static; some modes might benefit from adaptive backoff.
- The catalogue is in YAML which agents cannot modify (good — but operator must edit by hand for tuning).

### Comparable Approaches
BMAD has a single "three-failure circuit breaker" — coarser-grained. AI-SDLC's distinction is per-mode budgets with declarative override.

## Theory Linkage

Anchors **error-theory** in the architectural direction at the highest level: failure is enumerable, budgeted, and surfaced. Anchors **economic-theory** at the orchestration level: every retry mode has a budget.
