# Pattern: `dispatchable: false` — Permanent Non-LLM-Dispatchability

## Metadata
- **Framework**: AI-SDLC
- **Domain**: economic
- **Pattern Type**: automation-boundary
- **Rigidity**: mandatory
- **Date Cataloged**: 2026-05-11

## Source Evidence

### Primary Source
- **File**: `pipeline-cli/src/orchestrator/filters/dispatchability.ts`
- **Lines**: 1-45
- **Quote**:
> /**
>  * Filter — Dispatchability detection (AISDLC-243).
>  *
>  * Catches tasks the operator has permanently marked as non-dispatchable via
>  * `dispatchable: false` in task frontmatter. This replaces the overloaded
>  * `blocked.reason` workaround for tasks that are NEVER meant to be picked
>  * up by the orchestrator's developer subagent (soak phases, manual-only
>  * operator steps, investigations that require human judgment, etc.).
>  *
>  * Motivation (2026-05-07): AISDLC-178.7 (operator soak phase, NOT code work)
>  * was picked by the orchestrator twice, dev ran ~20min each time, aborted on
>  * the coverage gate — wasted ~40min subscription time before the operator
>  * added a manual workaround via `blocked.reason`. The `blocked.reason` field
>  * is semantically wrong for the permanent case (it was designed for
>  * "awaiting external signal", not "permanently not LLM-dispatchable").
>  *
>  * Frontmatter shape
>  * =================
>  *
>  * ```yaml
>  * dispatchable: false           # explicit opt-out; default true (back-compat)
>  * dispatchableReason: "Operator soak phase — no code work"  # optional advisory
>  * ```
>  *
>  * Filter position: AFTER DependencyReadiness, BEFORE DorReadiness.
>  * Chain order: OrphanParent → AlreadyInFlight → DependencyReadiness →
>  * Dispatchability → DorReadiness → ExternalDependencies → Blocked.

### Additional Occurrences

**`CLAUDE.md`** — Non-dispatchable tasks section:
> Tasks that are **never** meant to be picked up by the autonomous orchestrator's developer subagent (soak phases, operator-only monitoring steps, investigation/diagnosis tasks) should carry `dispatchable: false` in their frontmatter. This prevents the orchestrator from wasting subscription time dispatching a subagent for work that requires human judgment.
>
> ```yaml
> dispatchable: false                          # required to opt out of dispatch
> dispatchableReason: "Operator soak phase — no code work; operator monitors stability"  # optional advisory
> ```
>
> - **Default is `true`** — omitting the field means the task IS dispatchable (backward-compatible).
> - **`blocked.reason`** is for temporary holds (awaiting external signal, soak windows that may eventually need code follow-up). Use `dispatchable: false` for tasks that are **permanently** not LLM-dispatchable.
> - The `Dispatchability` filter runs AFTER `DependencyReadiness` and BEFORE `DorReadiness` in the orchestrator's admission chain, so non-dispatchable tasks skip the DoR log scan entirely.
> - `cli-deps frontier --format table` annotates non-dispatchable frontier entries with `[non-dispatchable]` so operators can see the full frontier at a glance.
> - Events: `OrchestratorBlockedByDispatchability` is emitted per-tick per-rejected-candidate to events.jsonl.

## Pattern Description

AI-SDLC formalises a permanent automation boundary at the *task* level: any backlog task with `dispatchable: false` in its frontmatter is permanently excluded from autonomous-orchestrator dispatch. This is distinct from `blocked.reason` (which is for *temporary* holds — awaiting an external signal, in a soak window) and is positioned in the admission filter chain *before* the expensive DoR readiness check, so non-dispatchable tasks short-circuit out of admission without paying the DoR cost.

The motivation is documented as a real cost event (AISDLC-178.7): the operator's soak-phase task was picked by the orchestrator twice, the developer subagent ran ~20 minutes each time before aborting on the coverage gate (because there was no code to write), wasting ~40 minutes of subscription time. The operator initially worked around it via `blocked.reason`, but that field's semantics are wrong for the permanent case — it implies "this will eventually unblock," when the truth is "this work is *permanently* not appropriate for the developer subagent."

The framework draws the boundary at *task type*: soak phases, operator-only monitoring steps, investigation/diagnosis tasks. These are tasks where the work itself requires human judgment (interpreting metrics, deciding when stability is "enough," choosing a debugging direction) and there is no code artifact for the LLM to produce. The cost of running the developer subagent on such a task is non-zero and the expected value of the output is negative (the subagent will run, fail, and may produce a misleading commit that the operator must clean up).

## Underlying Theory

The framework treats the developer-subagent as appropriate only for tasks with a *describable code artifact* as the output. Tasks where the output is "operator concludes X after observing Y" or "operator decides to deprioritise Z based on judgment" do not have a code artifact, so dispatching the developer subagent is structurally wasteful — there is no work it can do, and the time it spends discovering this is pure overhead.

The cost being spent: implementation cost of the filter (small — a pure-function predicate), the operator discipline to mark non-dispatchable tasks (small — a one-line frontmatter field), the loss of the (vanishingly small) chance that the LLM *might* have surprising insight on a non-code task.

The cost being saved: subscription time on definitively-wasteful dispatches. AISDLC-178.7 quantified this at ~40 minutes for one task before the workaround; left untreated across many such tasks, the cost compounds.

The risk being taken: the operator may incorrectly mark a task non-dispatchable when it actually *could* benefit from LLM dispatch. The framework hedges this by making `true` the default (omitting the field means the task IS dispatchable, so the operator must opt out explicitly), by including `dispatchableReason` as an advisory field that's surfaced in operator UI (`cli-deps frontier --format table` annotates entries with `[non-dispatchable]`), and by emitting `OrchestratorBlockedByDispatchability` events per-tick so the rejection is visible.

## Mechanism

### Structure
1. Operator authors a task; sets `dispatchable: false` if the task type requires human judgment
2. Orchestrator tick begins; admission filter chain runs in order
3. After OrphanParent → AlreadyInFlight → DependencyReadiness, the Dispatchability filter runs
4. If `dispatchable === false` → filter returns `passed: false` with `kind: 'not-dispatchable'`
5. Task is rejected without paying the DoR log scan cost (which is itself the next filter)
6. `OrchestratorBlockedByDispatchability` event is emitted to `events.jsonl` with the reason

### Enforcement
- Pure function — reads only the pre-parsed `dispatchable` bool, no I/O
- Default is `true` (back-compat) — omitting the field doesn't accidentally disable existing tasks
- Strict boolean gate — any value other than `false` (including the string `"false"`) is treated as dispatchable
- Per-tick events make the rejection observable

### Variations
- **Optional `dispatchableReason`** — operator can leave it blank and a generic default fills in ("marked dispatchable:false in frontmatter")
- **The refinement-reviewer can suggest** `dispatchable: false` for tasks whose titles/bodies match soak/investigation/operator-only patterns — that's an LLM-judged heuristic *external* to this filter, which only reads the already-set frontmatter

## Cross-References

### Relies On Assumptions
- Some tasks structurally cannot benefit from LLM dispatch (operator-only judgment)
- The operator can reliably identify such tasks at authoring time (or via the refinement-reviewer's heuristic suggestion)
- Per-task dispatch decisions should be a frontmatter property, not a runtime computation

### Protected By Interceptions
- Filter chain order positions Dispatchability *before* DoR, so non-dispatchable tasks don't pay the expensive DoR cost
- `OrchestratorBlockedByDispatchability` events are emitted per-tick — the rejection is visible in operator telemetry
- The cli-deps frontier `[non-dispatchable]` annotation surfaces the marker in operator-facing UI

### Composes With Patterns
- `ai-sdlc--economic--earned-autonomy-ledger` (the autonomy ladder is about *how much* autonomy; this pattern is about *which tasks are eligible for any autonomy at all*)
- `ai-sdlc--economic--frontloaded-decisions-as-central-thesis` (the DoR gate's "is this issue actionable?" complements this filter's "is this issue actionable *by the LLM*?")

### Instances Across Frameworks
- **PRD-Taskmaster**: explicit-task-sizing-taxonomy is the closest analogue — tasks are classified by size/type at authoring. PRD-Taskmaster uses size to choose *how* to dispatch; AI-SDLC uses dispatchability to choose *whether* to dispatch.
- **BMAD**: no analogous filter; BMAD assumes every task is LLM-suitable.
- **Most frameworks** in KB: treat task suitability as implicit. AI-SDLC is distinctive in making the boundary an explicit per-task field with documented escape-hatch semantics.

### Theory Linkage
This pattern is a complement to AI-SDLC's **autonomy-theory** — it draws the *outer boundary* of automation eligibility. The earned-autonomy ledger governs *how* an agent can work within the boundary; the dispatchability filter governs *which tasks even cross the boundary in the first place*. Together they implement a graduated-autonomy model with a hard floor (non-dispatchable tasks never reach an agent regardless of the agent's autonomy level).

## Economic Attributes
- **Cost Tier**: low (one frontmatter field, one pure-function predicate, one event emitter)
- **When to Skip**: Cannot skip the filter — it is the cost-saving mechanism. Operators can choose not to use it (leave the default `true`) for projects where all tasks are LLM-suitable.
- **Tradeoff**: Gained — definitive prevention of wasted subscription time on tasks the LLM cannot help with; clean separation from temporary blocks (`blocked.reason`); operator visibility via events.jsonl and frontier annotations. Sacrificed — one extra frontmatter field for the operator to maintain; an edge-case task could be miscategorised and starve the LLM of work it might have helped with. Risked — over-use ("everything is non-dispatchable") could neutralise the autonomous orchestrator entirely; the framework counters this by making the default `true` and surfacing the marker in operator UI so over-application is visible.
