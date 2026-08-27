# Pattern: Diminishing-Returns Awareness (Defer Optimization Until Measured)

## Metadata
- **Framework**: Ponytail
- **Domain**: economic
- **Pattern Type**: effort-allocation / diminishing-returns
- **Rigidity**: strongly-recommended (a ladder rung + multiple rules)
- **Date Cataloged**: 2026-06-15

## Source Evidence

### Primary Source
- **File**: skills/ponytail/SKILL.md
- **Lines**: 74
- **Quote**:
> - ultra: "No cache until a profiler says so. When it does: `@lru_cache`. A hand-rolled TTL cache class is a bug farm with a hit rate."

### Additional Occurrences
- `skills/ponytail/SKILL.md:32`: rung 1 — "Speculative need = skip it." Deferring until the need is real.
- `skills/ponytail/SKILL.md:92`: "Trivial one-liners need no test, YAGNI applies to tests too." — diminishing returns applied to the *verification* spend.
- `examples/caching.md:54`: "120 lines of custom infrastructure for a problem nobody has measured yet."
- `examples/caching.md:60`: "**Unsure?** Ship without it. Add it when you measure the problem. (YAGNI)"
- `examples/caching.md:71-72`: "Infrastructure problems get infrastructure, not a homemade class." — match effort to *measured* scale, not anticipated.
- `skills/ponytail/SKILL.md:50`: the `ponytail:` ceiling comment names "the upgrade path" — optimization is *deferred with a trigger*, not refused. E.g. `# ponytail: global lock, per-account locks if throughput matters`.
- `benchmarks/results/2026-06-12-v4-hardening-vs-caveman.md:66-68`: task F "kept integer cents + a global lock with the ceiling comment naming the per-account-lock upgrade" — deferred optimization, documented trigger.

## Pattern Description

Ponytail explicitly models *when more effort stops paying* and refuses to spend until a measurement proves the spend is warranted. The canonical statement is the ultra cache example: "No cache until a profiler says so" (`SKILL.md:74`) — optimization is gated on *measured* need, not anticipated need. The framework's stance is that premature optimization is doubly wasteful: it costs tokens/code/maintenance *now* to solve a problem that may never materialize, and the hand-rolled solution is itself a defect source ("a bug farm with a hit rate").

Critically, this is not a refusal to ever optimize — it is *deferral with a named trigger*. The `ponytail:` ceiling comment (`SKILL.md:50`) records the upgrade path so that when the measurement does justify the spend, the path is already documented. The framework distinguishes three regimes by *measured* scale: unsure → ship nothing; hot pure function → one-line stdlib; *real* distributed need → real infrastructure (`examples/caching.md:60-72`). Effort is matched to evidence, not to imagination.

The same diminishing-returns logic governs the test floor ("YAGNI applies to tests too," `SKILL.md:92`): one check captures most of the verification value; a full suite hits diminishing returns.

## Underlying Theory

The belief: an LLM coding agent optimizes for *anticipated* load (it builds the thread-safe LRU TTL cache class "for later") rather than *measured* load, and anticipated load is almost always wrong — usually overestimated. Every unit of anticipatory optimization is effort spent against a probability-weighted future benefit that is typically near zero, while its cost (code, bugs, maintenance) is certain. Deferring until a profiler/measurement speaks converts an uncertain-benefit/certain-cost gamble into a certain-benefit/justified-cost decision.

The deeper economic principle is *option value*: by deferring and recording the trigger, the framework keeps the option to optimize later (cheap, because the upgrade path is documented) while avoiding the cost of exercising it prematurely. The `ponytail:` comment is the option contract.

## Mechanism

### Structure
A measurement gate on optimization spend:
1. Need not measured → don't build it (YAGNI, rung 1).
2. Simple measured need → cheapest stdlib option (one line).
3. Real measured need (profiler/scale) → real infrastructure.
Plus: record the deferred-optimization trigger in a `ponytail:` ceiling comment.

### Enforcement
- The ladder's rung 1 ("does this need to exist?") is the first gate.
- The ceiling-comment rule (`SKILL.md:50`) is a v4 hardening addition, verified per-arm in `results/...v4...md:84-86` (e.g. "global lock→per-account locks (F)").
- The ultra example operationalizes "no X until measured."

### Variations
- **lite**: names the optimization the user *could* add but doesn't measure-gate it (user decides).
- **full**: defers + names the trigger.
- **ultra**: aggressively refuses until profiled.

## Cross-References

### Relies On Assumptions
- Anticipated load is usually wrong (overestimated); measured load is the only reliable signal.
- Deferring is cheap and reversible *if the trigger is recorded*; premature building is costly and creates defects.
- A `ponytail:` comment preserves the option to optimize later.

### Protected By Interceptions
- The ceiling-comment rule prevents deferral from becoming silent omission — the trigger is documented so "later" stays findable (harvested by `ponytail-debt`).
- "When NOT to be lazy" prevents deferral of *required* (not speculative) capability.

### Composes With Patterns
- `ponytail--economic--never-written-code-zero-marginal-cost.md` (the limit case of deferral)
- `ponytail--economic--ceiling-comment-deferred-debt-ledger.md` (the option-recording mechanism)
- `ponytail--economic--one-runnable-check-verification-floor.md` (same diminishing-returns logic on tests)

### Instances Across Frameworks
- **Open-Spec** (`open-spec--economic--deferred-workspace-investment.md`) and **PRD-Taskmaster** (`prd-taskmaster--economic--front-loaded-spec-investment.md`) make deferral decisions, but those defer *workspace/spec* effort, not *optimization*. Ponytail's distinctive move is gating *performance optimization* on measurement ("no cache until a profiler says so") and recording the trigger in-code. This is YAGNI-for-performance with an option-preserving mechanism, which no other KB framework formalizes.

### Theory Linkage
Serves the suppression theory at the optimization layer: the default agent over-optimizes for imagined load. Deferring until measured is the highest-ROI stance because it avoids certain cost against uncertain benefit. The ceiling comment makes deferral safe by preserving option value, distinguishing Ponytail's "defer" from mere "skip."

## Economic Attributes
- **Cost Tier**: low — the default action is to *not* spend on optimization until evidence justifies it.
- **When to Skip**: When the need is already measured (a profiler/scale signal exists), spend immediately at the appropriate tier (stdlib for simple, infrastructure for real). When the optimization is explicitly requested.
- **Tradeoff**: Trades immediate optimization (and its certain cost + defect risk) for deferral against measured evidence, preserving the option to optimize via the recorded trigger. Sacrifices: peak performance on day one for code that *might* need it — the bet is that the profiler usually says "you didn't need it," and when it does say otherwise, the documented upgrade path makes the deferred spend cheap to exercise.
