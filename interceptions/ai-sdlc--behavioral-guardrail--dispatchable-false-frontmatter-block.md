# Interception: `dispatchable: false` Frontmatter Block

## Metadata
- **Framework**: AI-SDLC (plugin v0.8.1)
- **Type**: behavioral-guardrail
- **Target Failure Mode**: Autonomous dispatch of human-only tasks — orchestrator picks up tasks like operator-soak-monitoring, investigation, or diagnosis (which require human judgment) and spawns a developer subagent that produces nonsensical output and wastes subscription budget
- **Delivery Mechanism**: backlog task frontmatter field `dispatchable: false` + Dispatchability admission filter in orchestrator
- **Date Cataloged**: 2026-05-11

## Source Evidence

- **File**: pipeline-cli/src/orchestrator/filters/dispatchability.ts
- **Lines**: 4-30 (header comments)
- **Quote**:
> Catches tasks the operator has permanently marked as non-dispatchable via
> `dispatchable: false` in task frontmatter. This replaces the overloaded
> "awaiting external signal", not "permanently not LLM-dispatchable").
> ...
> dispatchable: false           # explicit opt-out; default true (back-compat)
> dispatchableReason: "Operator soak phase — no code work"  # optional advisory

- **File**: ai-sdlc/CLAUDE.md ("Non-dispatchable tasks" section)
- **Quote**:
> Tasks that are **never** meant to be picked up by the autonomous orchestrator's developer subagent (soak phases, operator-only monitoring steps, investigation/diagnosis tasks) should carry `dispatchable: false` in their frontmatter. This prevents the orchestrator from wasting subscription time dispatching a subagent for work that requires human judgment.

## The Interception

### Trigger
The orchestrator's admission filter chain (filters/chain.ts) evaluates each candidate task. When the candidate's frontmatter has `dispatchable: false`, the Dispatchability filter rejects with `not-dispatchable: ${reason}`.

### Redirect
The task is skipped — not retried, not deferred, not escalated. The orchestrator picks the next task in its priority queue. The Dispatchability filter is placed AFTER DependencyReadiness and BEFORE DorReadiness, so non-dispatchable tasks skip the DoR log scan entirely (a real cost saving).

### Mechanism
Frontmatter parse → admission filter chain → boolean check → rejection envelope. The filter is pure (reads only the pre-parsed `dispatchable` bool + advisory reason; no I/O). The `dispatchableReason` is surfaced to the operator-facing TUI (`cli-deps frontier --format table` annotates non-dispatchable frontier entries).

## Failure Mode Analysis

### What Goes Wrong Without This
Orchestrator picks up a task titled "investigate flaky test in PR #143." Spawns developer subagent. The developer reads the task, sees no code work, returns `outcome: blocked`. Orchestrator retries (the failure-pattern catalogue's `VerificationFailure` mode has budget=2). Two more subagents wasted. Operator finally intervenes.

### How Common Is This Failure
Common enough that the framework adds a permanent opt-out frontmatter field with its own filter and its own admission-chain ordering. Provenance: AISDLC-243.

### Model Specificity
N/A — this is an admission filter, not a model-side defense.

## Layering

### Layer Depth
First-order interception in the admission chain. Layered with:
- `blocked.reason` (existing, for temporary holds — distinguishes from permanent non-dispatchability)
- The frontier CLI annotation (operator visibility)
- `events.jsonl` records `OrchestratorBlockedByDispatchability` per rejected candidate

### Related Interceptions
- `ai-sdlc--attention-director--frontier-annotates-non-dispatchable` — the operator visibility surface
- `ai-sdlc--priority-override--admission-filter-chain-order` — the chain ordering rule
- `ai-sdlc--failure-mode-countermeasure--orchestrator-budget-enforcement` — the broader budget framework

### Guards Pattern
Guards the autonomous-dispatch pattern from picking up tasks that require human judgment. Reinforces the framework's distinction between "code work" (dispatchable) and "investigation / soak / monitoring" (non-dispatchable).

### Based On Assumption
Backlog tasks form a heterogeneous set; some are LLM-tractable, others are human-only. The framework refuses to assume all tasks are dispatchable; the default is `true` for backward compatibility but operators can opt specific tasks out permanently.

## Effectiveness

### Evidence of Effectiveness
- Hermetic tests at `pipeline-cli/src/orchestrator/filters/dispatchability.ts.test.ts`.
- Filter chain order tested (`chain.test.ts`).
- Operator visibility via the frontier CLI annotation.
- Events.jsonl records every rejection for audit.

### Potential Weaknesses
- Operator must remember to add the field; default is dispatchable. A new "investigation" task created via natural prompt would be picked up unless the operator adds `dispatchable: false`.
- The field is interpreted as a strict boolean; ambiguous values (e.g., string "false") are not handled.
- No automatic classifier — relies on operator judgment to mark.

### Comparable Approaches
PRD-Taskmaster has analogous task classification but at create time. AI-SDLC's distinction is the *permanent* mark via frontmatter, distinct from the temporary `blocked.reason`.

## Theory Linkage

Supports **autonomy-theory** in the graduated-autonomy direction: the framework recognises that some tasks need humans and provides the operator-controlled opt-out rather than forcing the orchestrator to discover non-dispatchability empirically.
