# Assumption: The Cascade to Contain Is Slow Decay — Deferred Shortcuts Rotting and Ruleset-Copy Drift

## Metadata
- **Framework**: Ponytail
- **Category**: threat-model
- **Explicitness**: explicit
- **Strength**: strong-default
- **Date Extracted**: 2026-06-15

## Source Evidence

### Primary Source
- **File**: skills/ponytail-debt/SKILL.md
- **Lines**: 11-13, 35-36
- **Quote**:
> Every deliberate ponytail shortcut is marked with a `ponytail:` comment naming its ceiling and upgrade path. This collects them into one ledger so a deferral can't quietly become permanent.
> [...] Flag the rot risk: any `ponytail:` comment that names no upgrade path or trigger gets a `no-trigger` tag, those are the ones that silently rot.

### Supporting Evidence
- **File**: README.md, Lines 161 — "/ponytail-debt | Harvest the `ponytail:` shortcuts you've deferred into a ledger, so 'later' doesn't become 'never'."
- **File**: scripts/check-rule-copies.js (per framework report frameworks/ponytail.md:183) — byte-compares the 5 thin copies against AGENTS.md and asserts 5 rule-invariant phrases survive verbatim, preventing the *ruleset copies* from drifting apart.
- **File**: .github/workflows/test.yml (per framework report:183) — CI runs the drift guard, automating cascade-prevention for the framework's own prose.

## The Assumption

The framework's cascade model is about *slow decay*, not fast runtime failure. Two slow cascades are explicitly contained: (1) a deferred shortcut "silently rotting" into a permanent fixture because "later means never" — contained by the `ponytail:` marker + debt ledger + `no-trigger` flag; and (2) the framework's own ruleset copies *drifting apart* across 13 host adapters — contained by the byte-comparing drift guard and invariant-phrase canaries. The framework assumes these gradual divergences are the cascades worth engineering against; runtime cascade failures (an error propagating through a system) are not addressed.

## Why This Is an Assumption

Most cascade-handling targets *runtime* propagation (one failure triggering others mid-execution). Ponytail assumes the cascades that matter for *its* domain are temporal and organizational: technical debt accreting unseen, and a single-source-of-truth fragmenting across copies. This is consistent with the framework's nature — it is a behavioral constraint and a distribution of text, so its characteristic failure modes are debt-accretion (in user code) and copy-drift (in its own distribution), not runtime cascades. A framework with a runtime-cascade assumption would add error-propagation guards; ponytail instead adds a *ledger* and a *byte-comparator*. The bet: in this domain, slow decay is the real systemic risk, and making it *visible* (harvestable debt, canary phrases) is sufficient containment.

## Implications

- The `ponytail:` marker exists partly *as* cascade containment: it converts an invisible decaying shortcut into a tracked, harvestable, flaggable ledger row.
- The `no-trigger` tag specifically identifies the highest-rot-risk shortcuts (those with no documented upgrade path) — the ones most likely to silently become permanent.
- The drift guard treats the 13-adapter fan-out as a divergence risk and contains it with byte-equality + invariant-phrase assertions, run in CI.
- Runtime cascade handling is *absent*: the framework has no mechanism for an execution-time failure propagating; that is outside its threat model.

## Dependencies and Conflicts

### Depends On
- State-externalized-into-codebase (the markers the debt ledger harvests)
- Single-source-of-truth distribution (the thing the drift guard protects)

### Conflicts With
- Runtime-cascade threat models that guard against execution-time error propagation
- A framework that lets deferred decisions live only in memory/chat (no durable ledger)

### Related Patterns
- Debt-ledger knowledge-accumulation pattern
- Single-source-of-truth + invariant-canary (drift guard) pattern

### Related Interceptions
- The `no-trigger` flag intercepts the debt-rot cascade
- The drift guard intercepts the ruleset-copy-divergence cascade

### Theory Linkage
- Defines the framework's cascade theory as *slow/temporal*: the systemic risks are debt-accretion and distribution-drift, both contained by making the slow divergence visible and checkable.
