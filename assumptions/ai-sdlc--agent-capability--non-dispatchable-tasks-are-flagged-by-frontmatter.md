# Assumption: Not All Tasks Are LLM-Dispatchable, and a Frontmatter Flag Suffices to Express That

## Metadata
- **Framework**: AI-SDLC
- **Category**: agent-capability
- **Explicitness**: explicit
- **Strength**: hard-requirement
- **Date Extracted**: 2026-05-11

## Source Evidence

### Primary Source
- **File**: `ai-sdlc/CLAUDE.md`, "Non-dispatchable tasks (`dispatchable: false`) — AISDLC-243" section
- **Quote**:
> Tasks that are **never** meant to be picked up by the autonomous orchestrator's developer subagent (soak phases, operator-only monitoring steps, investigation/diagnosis tasks) should carry `dispatchable: false` in their frontmatter. This prevents the orchestrator from wasting subscription time dispatching a subagent for work that requires human judgment.
>
> ```yaml
> dispatchable: false                          # required to opt out of dispatch
> dispatchableReason: "Operator soak phase — no code work; operator monitors stability"
> ```
>
> - **Default is `true`** — omitting the field means the task IS dispatchable (backward-compatible).
> - **`blocked.reason`** is for temporary holds (awaiting external signal, soak windows that may eventually need code follow-up). Use `dispatchable: false` for tasks that are **permanently** not LLM-dispatchable.

### Supporting Evidence
- **File**: `pipeline-cli/src/orchestrator/filters/dispatchability.ts` — the filter that enforces this.
- **File**: `ai-sdlc-plugin/agents/refinement-reviewer.md`, "Dispatchability heuristic" section — the refinement-reviewer can *suggest* `dispatchable: false` based on title/body pattern matching but does not write it.

## The Assumption

The framework explicitly assumes there exists a class of tasks (soak phases, operator monitoring, investigations, diagnosis tasks) that **cannot** be made LLM-dispatchable by improving the spec — they require human judgement, operator presence, or monitoring intrinsic to their nature. The framework expresses this with a binary `dispatchable: false` frontmatter flag, with optional `dispatchableReason` for documentation. The implicit belief: there's a categorical, not gradient, distinction between "code work" and "human-judgement work."

## Why This Is an Assumption

This is a *capability limit* assertion: not all work the agent could TRY to dispatch is work the agent should. AI-SDLC could have left this to the operator to manually skip; instead it commits to declarative opt-out via frontmatter, with deterministic filter enforcement. The framework's reasoning ("This prevents the orchestrator from wasting subscription time dispatching a subagent for work that requires human judgment") shows it has a clear model of work that is non-LLM-dispatchable by nature, not by lack of specification. The refinement-reviewer can *suggest* the flag based on title-pattern heuristics ("Soak", "Investigate", "Diagnose", "Operator-only"), but the operator must apply it — recognising the framework cannot reliably classify novel cases.

## Implications

- The `Dispatchability` filter runs in the orchestrator admission chain AFTER `DependencyReadiness` and BEFORE `DorReadiness` — non-dispatchable tasks skip the DoR LLM call entirely (cost optimisation).
- `cli-deps frontier --format table` annotates non-dispatchable frontier entries with `[non-dispatchable]` so operators can see them at a glance.
- The refinement-reviewer's dispatchability heuristic uses pattern matching but is confidence-gated — only suggests `dispatchable: false` for clear cases.
- The framework treats `dispatchable: false` as PERMANENT (use `blocked.reason` for temporary holds).
- Events: `OrchestratorBlockedByDispatchability` is emitted per-tick per-rejected-candidate.

## Dependencies and Conflicts

### Depends On
- Operators understanding the dispatchable / blocked.reason distinction.
- The refinement-reviewer's pattern heuristics being calibrated (false positives waste operator attention).

### Conflicts With
- Frameworks that assume every well-specified task is LLM-executable.

### Related Patterns
- Declarative-frontmatter-as-policy pattern.
- Heuristic-suggests / operator-applies pattern (the refinement-reviewer suggests but does not write).
- Cost-saving-by-pre-filter pattern (dispatchability filter runs before the expensive DoR step).

### Related Interceptions
- `dispatchability.ts` filter is the structural interception against the orchestrator dispatching non-code tasks.
- The refinement-reviewer's heuristic is a thought-interception against the operator forgetting to mark a soak phase.

### Theory Linkage
Linked to the **novelty theory**: AI-SDLC recognises a class of tasks (soak, monitoring, investigation) that *cannot* be made dispatchable by adaptive treatment — they're permanently in the human-only space. Linked to the **autonomy theory**: this is a categorical autonomy boundary, not a graduated one.
