# Pattern: Ceiling-Comment as Deferred-Debt Option Contract

## Metadata
- **Framework**: Ponytail
- **Domain**: economic
- **Pattern Type**: deferred-cost-tracking / option-value
- **Rigidity**: mandatory (the comment rule; the ledger is a tool)
- **Date Cataloged**: 2026-06-15

## Source Evidence

### Primary Source
- **File**: skills/ponytail/SKILL.md
- **Lines**: 50
- **Quote**:
> Mark deliberate simplifications with a `ponytail:` comment (`// ponytail: this exists`), simple reads as intent, not ignorance. Shortcut with a known ceiling (global lock, O(n²) scan, naive heuristic)? The comment names the ceiling and the upgrade path: `# ponytail: global lock, per-account locks if throughput matters`.

### Additional Occurrences
- Framework report 113 (ponytail-debt skill): "Greps the repo for `ponytail:` comment markers and builds a debt ledger (file:line, ceiling, upgrade trigger); flags `no-trigger` shortcuts that 'silently rot.' Optionally persists to `PONYTAIL-DEBT.md`."
- `README.md:161`: "`/ponytail-debt` | Harvest the `ponytail:` shortcuts you've deferred into a ledger, so 'later' doesn't become 'never'."
- `benchmarks/results/2026-06-12-v4-hardening-vs-caveman.md:84-86`: per-arm verification that every ceiling comment names its upgrade path (e.g. "global lock→per-account locks (F), no token TTL→add TTL (E)").
- `scripts/check-rule-copies.js:42-48`: `naive heuristic` is one of the 5 byte-protected invariants — the ceiling-comment rule is load-bearing.
- `README.md:53`: "Every shortcut ponytail takes is marked in the code with a `ponytail:` comment naming its upgrade path."

## Pattern Description

Every deliberate shortcut Ponytail takes is marked in-code with a `ponytail:` comment that names two things: the *ceiling* (where the shortcut breaks down — "global lock," "O(n²) scan," "naive heuristic") and the *upgrade path* (what to do when you hit the ceiling — "per-account locks if throughput matters"). This converts each deferral into a self-documenting *option contract*: the cheap version is shipped now, and the cost of upgrading later is bounded and pre-described.

The `ponytail-debt` skill closes the loop: it greps the repo for these markers and harvests them into a ledger (file:line, ceiling, upgrade trigger), explicitly flagging shortcuts that have *no* trigger as ones that "silently rot." This is deferred-cost *tracking* — the framework's mechanism for ensuring that "later doesn't become never."

Economically, the ceiling comment is what makes Ponytail's deferral (don't build the full version now) *safe* rather than reckless. Without it, a skipped feature is invisible technical debt; with it, the debt is labeled, located, triggered, and harvestable. The cost of recording it is near-zero (a one-line comment at write time); the value is the preserved option to upgrade cheaply later.

## Underlying Theory

The belief: deferral is only economically sound if the deferred cost remains *visible and bounded*. An LLM agent that simply ships the lazy version creates hidden debt — a future developer hits the ceiling with no warning and no upgrade path, and the saving turns into a liability. By forcing the ceiling + upgrade path into the code at creation time (when the agent *knows* the trade-off it just made, at near-zero marginal cost), the framework captures the deferral's option value without the hidden-debt risk.

This is the *option contract* framing: shipping the cheap version is buying an option to upgrade later. The `ponytail:` comment is the strike price and expiry — it tells the future holder exactly when (the trigger) and how (the upgrade path) to exercise. The `ponytail-debt` ledger is the portfolio view. A "no-trigger" shortcut is an option with no exercise condition — it "silently rots" because nobody knows when to act, which is why the ledger flags it.

## Mechanism

### Structure
- At write time: `ponytail: <ceiling>, <upgrade path> if <trigger>`.
- At review time: `ponytail-debt` greps + tabulates (file:line, ceiling, trigger) + flags no-trigger entries.

### Enforcement
- The comment rule is mandatory (`SKILL.md:50`), v4-hardened, and `naive heuristic` is a drift-guard invariant.
- v4 acceptance criterion 4 (`results/...v4...md:84-86`) verifies per-arm that ceiling comments name upgrade paths.
- `ponytail-debt` is an on-demand audit, not automatic — the human chooses when to harvest.

### Variations
- **Plain marker** (`// ponytail: this exists`): for simplifications without a known ceiling — just signals intent.
- **Ceiling marker** (`# ponytail: global lock, per-account locks if throughput matters`): for shortcuts with a known breaking point — names ceiling + trigger.
- The ledger can persist to `PONYTAIL-DEBT.md` or be ephemeral.

## Cross-References

### Relies On Assumptions
- The agent knows, at write time, the ceiling and upgrade path of the shortcut it just took.
- Recording the trigger in-code is near-free and preserves the upgrade option.
- A no-trigger shortcut silently rots (the failure mode being prevented).

### Protected By Interceptions
- The `naive heuristic` drift-guard invariant protects the ceiling-comment rule from erosion.
- `ponytail-debt`'s no-trigger flagging intercepts the silent-rot failure.

### Composes With Patterns
- `ponytail--economic--diminishing-returns-defer-optimization.md` (the ceiling comment is the option-recording half of deferral)
- `ponytail--economic--trust-gradient-automation-boundary.md` (the comment is the human-audit surface)
- `ponytail--economic--never-written-code-zero-marginal-cost.md` (deferral's safety mechanism)

### Instances Across Frameworks
- **AI-SDLC** (`ai-sdlc--economic--earned-autonomy-ledger.md`) and **PRD-Taskmaster** track ledgers, but of *autonomy/tasks*, not *deferred simplifications*. **Open-Spec** (`open-spec--economic--bulk-archive-agentic-resolution-spend.md`) defers resolution work. Ponytail's distinctive move is the in-code ceiling comment as an *option contract* — naming the breaking point and the trigger at creation time, then harvesting via `ponytail-debt`. No other KB framework formalizes deferred-simplification debt as a greppable, triggered, harvestable ledger.

### Theory Linkage
Serves the suppression theory's safety boundary: aggressive minimization (don't build the full version) is only economically rational if the deferred cost stays visible and bounded. The ceiling comment + debt ledger are what convert "skipping" from hidden debt into a tracked, triggered, exercisable option — making Ponytail's deferral defensible rather than reckless.

## Economic Attributes
- **Cost Tier**: low — a one-line comment at write time; the ledger is an on-demand grep.
- **When to Skip**: A shortcut with no meaningful ceiling needs only the plain marker, not a trigger. Trivial simplifications may need no comment at all. The ledger is harvested only when the user wants a debt view.
- **Tradeoff**: Spends a one-line comment (near-zero) at creation to preserve the option to upgrade cheaply later and keep the deferred cost visible. Sacrifices: a small amount of code real estate and the agent's effort to articulate the ceiling/trigger. The payoff is large — it is the mechanism that makes deferral safe, converting invisible technical debt into a bounded, triggered, harvestable option. A no-trigger shortcut forfeits the option's value (rots silently), which is why the ledger flags it.
