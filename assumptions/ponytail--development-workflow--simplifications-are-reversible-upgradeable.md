# Assumption: Simplifications Are Reversible and Upgradeable Later

## Metadata
- **Framework**: Ponytail
- **Category**: development-workflow
- **Explicitness**: explicit
- **Strength**: hard-requirement
- **Date Extracted**: 2026-06-15

## Source Evidence

### Primary Source
- **File**: skills/ponytail/SKILL.md
- **Lines**: 50
- **Quote**:
> Shortcut with a known ceiling (global lock, O(n²) scan, naive heuristic)? The comment names the ceiling and the upgrade path: `# ponytail: global lock, per-account locks if throughput matters`.

### Supporting Evidence
- **File**: skills/ponytail/SKILL.md, Lines 32 — "Speculative need = skip it" — premised on being able to "add it when you measure the problem" (examples/caching.md:60).
- **File**: skills/ponytail/SKILL.md, Lines 61 — output pattern: `[code] → skipped: [X], add when [Y].` — every skip names *when to add it back*.
- **File**: skills/ponytail/SKILL.md, Lines 45 — "no scaffolding 'for later', later can scaffold for itself" — the upgrade is assumed cheap when actually needed.
- **File**: benchmarks/results/2026-06-12-v4-hardening-vs-caveman.md, Lines 48-56 — the *extension phase* measures exactly this: surprise upgrade requests extended 74-79% cheaper because ponytail "honored the requested seams."

## The Assumption

Every simplification ponytail takes is assumed to be *reversible*: a lazy version can be upgraded to the full version later, when (and only when) a measured need arrives. The `ponytail:` ceiling/upgrade-path convention, the "add when Y" surfacing, and the "later can scaffold for itself" rule all rest on the belief that deferring complexity is safe because the door to adding it stays open and the upgrade is affordable. The framework treats minimalism as the *starting* point of an upgrade path, not a dead end.

## Why This Is an Assumption

This is the load-bearing justification for aggressive simplification: if simplifications were *not* reversible — if a lazy choice locked in an architecture that couldn't later accommodate the full version — then YAGNI-skipping would be reckless. A framework doubting reversibility would build the general version up front (the over-building ponytail fights) to avoid being trapped. Ponytail bets that (a) most deferred complexity can be added cheaply later, (b) naming the upgrade path keeps the option live, and (c) the cost of an occasional expensive upgrade is lower than the cost of routinely over-building. The v4 extension benchmark is the framework's evidence that the upgrade path is real and cheap — but it is still a bet that this generalizes beyond the tested cases. (Some simplifications genuinely *do* foreclose later options; the framework's confidence here is partly faith.)

## Implications

- The `ponytail:` comment must name the *upgrade trigger*, making the reversal actionable later (the debt skill flags `no-trigger` shortcuts that can't be safely reversed/tracked).
- "later can scaffold for itself" means the agent declines to pre-build for futures it can add when they arrive.
- The framework deliberately honors *seams* (duck-typed registries, `@rule` registries in the v4 extension tasks) so the lazy version stays extensible.
- If a simplification is *not* reversible, the framework has no special handling — it assumes reversibility broadly.

## Dependencies and Conflicts

### Depends On
- The `ponytail:` marker convention keeps the upgrade path documented (state-externalized-into-codebase)
- The debt-ledger harvests deferred upgrades so "later" doesn't become "never"

### Conflicts With
- A "build the general case up front to avoid lock-in" assumption
- Architectures where early simplification forecloses later extension (the framework under-weights this case)

### Related Patterns
- The `ponytail:` ceiling/upgrade-path marker
- Ship-and-question (skip with a named re-add trigger)

### Related Interceptions
- The `no-trigger` flag intercepts shortcuts whose reversibility was never documented
- "add when Y" surfacing intercepts irreversible-feeling silent simplification

### Theory Linkage
- Underpins the whole cost calculus: over-building is wasteful *because* the deferred complexity is cheaply addable later; reversibility is what makes "skip it now" rational rather than reckless.
