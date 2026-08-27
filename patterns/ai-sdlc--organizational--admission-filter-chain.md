# Pattern: Admission Filter Chain (8-Filter Short-Circuit)

## Metadata
- **Framework**: AI-SDLC (pipeline-cli + orchestrator)
- **Domain**: organizational
- **Pattern Type**: parallel-safety (with pipeline component)
- **Rigidity**: mandatory
- **Date Cataloged**: 2026-05-11

## Source Evidence

### Primary Source
- **File**: pipeline-cli/src/orchestrator/filters/chain.ts
- **Lines**: 1-30, 132-225
- **Quote**:
> Walks the filters in the order RFC §4.3 specifies and short-circuits on the first failure. The chain is pure — it returns the trace + the verdict; the loop is responsible for emitting the matching event + requeueing the candidate for the next tick.
>
> Order is significant:
>   - OrphanParent runs first — constant-time graph lookup, most decisive
>     (an orphan parent isn't real dispatch work at all).
>   - AlreadyInFlight runs second — catches mid-dispatch duplicates before
>     the costlier dep/blast-radius checks.
>   - DependencyReadiness runs third — in-memory graph walk (~µs), the
>     most common blocking condition in practice. A dep-blocked task also
>     overlapping a blast-radius should report the dep block (more
>     actionable for the operator), so dep runs BEFORE blast-radius.
>   - BlastRadiusOverlap (AISDLC-231) runs AFTER DependencyReadiness and
>     BEFORE Dispatchability — it serialises tasks that overlap with
>     in-flight file sets.
>   - Dispatchability runs after BlastRadiusOverlap and before DorReadiness
>     so permanently non-dispatchable tasks skip the DoR log scan.
>   - DoR readiness is a single log file scan (~ms).
>   - ExternalDependencies is a single JSON file read + frontmatter scan.
>   - Blocked (AISDLC-223) runs last per AC #3.

### Additional Occurrences

**8 filter files**: `pipeline-cli/src/orchestrator/filters/{orphan-parent, already-in-flight, dependency-readiness, blast-radius-overlap, dispatchability, dor-readiness, external-dependencies, blocked}.ts` plus colocated `.test.ts` files.

**Filter trace format** (`chain.ts` lines 233-253): every evaluated candidate emits a human-readable filter trace:
```
[orchestrator] filter trace for AISDLC-NN:
  - Orphan-parent check: passed
  - Already-in-flight check: passed
  - Dependency check: failed (awaiting AISDLC-X)
  → skipped, awaiting dependency
```

**Per-failure events** (`OrchestratorBlockedByDependency`, `OrchestratorBlockedByBlastRadiusOverlap`, etc.): each filter failure emits a distinct event so operators can grep by failure class.

## Pattern Description

Before dispatching any backlog task, the autonomous orchestrator runs the candidate through a chain of 8 admission filters in a strict order. Each filter is a pure function with `(graph, taskId, …) → FilterResult`. The chain **short-circuits on the first failure** — the first filter to return `passed: false` determines the rejection reason; subsequent filters are skipped.

The 8 filters in order:

1. **OrphanParent** — constant-time graph lookup; an orphan parent isn't dispatchable work
2. **AlreadyInFlight** — open PR + worktree sentinel + subprocess detection; catches duplicates
3. **DependencyReadiness** — in-memory graph walk; the most common blocker in practice
4. **BlastRadiusOverlap** — serialises tasks overlapping with in-flight file sets (AISDLC-231)
5. **Dispatchability** — `dispatchable: false` frontmatter check (AISDLC-243)
6. **DorReadiness** — DoR calibration log scan
7. **ExternalDependencies** — external deps file + cleared keys check
8. **Blocked** — operator-set `blocked:` frontmatter (AISDLC-223)

The order is **not arbitrary** — it is justified by two principles:

- **Cost-ascending** (cheap filters first): constant-time graph lookup → in-memory walks (µs) → file scans (ms)
- **Actionability** (more informative failure first): when a task is both dep-blocked AND blast-radius-overlapping, report the dep block because it's "the root cause visible to the operator"; the overlap is deferred until deps clear

## Underlying Theory

The framework's belief: **deciding to dispatch a task is itself a non-trivial decision that benefits from explicit, ordered, single-responsibility checks rather than a monolithic "should we run this?" call.** Without the chain:

- An LLM "should we dispatch this?" call would be non-deterministic, expensive, and hard to debug
- A single boolean predicate would lose the ordering information operators need
- Naive ordering would surface less-actionable failures (e.g., blast-radius overlap) when the root cause (dep block) is more useful

The pattern reflects two convergent disciplines:

1. **Defensive admission**: the orchestrator should refuse dispatch by default — every filter must explicitly pass. The chain is fail-closed by construction.
2. **Operator legibility**: the filter trace is a debugging surface. An operator reading `OrchestratorBlockedByDependency` events knows exactly which filter rejected the candidate and why; they don't need to reason about ordering.

The ordering rationale ("dep before blast-radius so root cause is reported") is itself a metacognitive choice — the framework reasons about which failure is more *actionable* to surface, not just which is more *expensive* to check.

## Mechanism

### Structure

```
For each frontier candidate:
  trace = []
  for filter in [orphan, in-flight, dep, blast-radius, dispatchability, dor, external-deps, blocked]:
    result = filter.check(graph, taskId, opts)
    trace.append(result)
    if !result.passed:
      emit OrchestratorBlockedBy<filter> event with trace
      log filter trace to stderr
      return { passed: false, trace, failure: result }
  return { passed: true, trace, failure: null }

If passed → dispatch via executePipeline()
If not passed → requeue for next tick
```

### Enforcement

- The chain is implemented as a single function `runFilterChain()` with explicit ordering; no filter can be skipped or reordered without editing the chain itself
- Each filter has colocated `.test.ts` covering its predicate logic
- The `formatFilterTrace()` function emits a human-readable trace that operators can grep for
- Per-failure events (`OrchestratorBlockedByDependency`, `OrchestratorBlockedByBlastRadiusOverlap`, …) are typed enums so the event stream is consumable
- Pre-loaded data (`taskLabels`, `taskBlocked`, `taskDispatchable`) keeps the chain I/O-free per candidate; the loop loads once and passes the bundle to the chain

### Variations

- **Cost-ascending filters** (orphan, in-flight, dep) run first
- **Blast-radius overlap** (AISDLC-231) is positioned for actionability — after deps so dep failures take precedence
- **Dispatchability** (AISDLC-243) is positioned before DoR so non-dispatchable tasks skip the (more expensive) log scan
- **Blocked** (AISDLC-223) runs last per the AC of its introducing task — operator-set blocks are a last-resort signal

## Cross-References

### Relies On Assumptions
- Admission is enumerable as a small set of orthogonal checks
- Each check is fast enough (constant-time, in-memory, single file read) to run on every candidate every tick
- Ordering by cost-ascending + actionability is more useful than alphabetical or arbitrary ordering
- The orchestrator should be fail-closed (every filter must pass)

### Protected By Interceptions
- Schema validation at orchestrator startup catches malformed filter inputs
- Each filter has fail-safe semantics: invalid inputs route to the conservative branch (e.g., uncomputable blast-radius → admit unconditionally with explicit "degrade-open" note)
- Test coverage on each filter prevents regression-by-refactor

### Composes With Patterns
- `ai-sdlc--organizational--orchestrator-reconciliation-loop`
- `ai-sdlc--cognitive--two-stage-deterministic-then-semantic` (filters are the deterministic stage; LLM-dispatch is the semantic stage)
- `ai-sdlc--organizational--dispatch-frontier-from-graph`
- `ai-sdlc--cognitive--cli-does-math-llm-presents`

### Instances Across Frameworks
- **OpenSpec** has CLI-JSON admission patterns but not an 8-filter chain
- **Spec Kit** has constitution-as-cascade-anchor but not parallel-safety filters
- **PRD-Taskmaster** has a single preflight check, not a chain
- AI-SDLC's 8-filter chain is the most elaborate admission system in the analyzed KB

### Theory Linkage
Serves **autonomy-theory** (graduated-autonomy): the chain is the boundary between "candidate exists" and "candidate dispatches". The agent's autonomy starts only after every filter passes. Also serves **error-theory** (architectural side): the chain treats admission as a structural defence against duplicate dispatch, dep violation, and blast-radius collision.

## Economic Attributes
- **Cost Tier**: low (cheap filters, runs on every candidate every tick)
- **When to Skip**: never — short-circuit on first failure means the cost ceiling is the cheapest filter
- **Tradeoff**: gains structural admission discipline + operator-legible failure events at the cost of 8 separate filter implementations + test files
