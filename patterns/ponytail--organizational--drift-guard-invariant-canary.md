# Pattern: Drift-Guard / Invariant-Canary (Review-Gate on the Framework's Own Prose)

## Metadata
- **Framework**: Ponytail (v4.5.0)
- **Domain**: organizational
- **Pattern Type**: review-gate (self-applied, CI-enforced)
- **Rigidity**: mandatory
- **Date Cataloged**: 2026-06-15

## Source Evidence

### Primary Source
- **File**: scripts/check-rule-copies.js
- **Lines**: 37-59
- **Quote**:
> // SKILL.md is the runtime source of truth and is longer than the compact body,
> // so it cannot be byte-compared. ponytail: canary, not full equality. Assert the
> // load-bearing rules survive verbatim in both the source and AGENTS.md. Changing
> // a rule's wording trips this, which is the reminder to propagate it everywhere.
> const INVARIANTS = [
>   'naive heuristic',                       // ceiling-comment rule
>   'ONE runnable check',                    // test reflex
>   'flimsier algorithm',                    // robust-variant rule
>   'input validation at trust boundaries',  // the "not lazy about" clause
>   'Lazy code without its check is unfinished', // one-check promoted to headline
> ];

### Additional Occurrences
- **scripts/check-rule-copies.js:19-35** — the byte-comparison half: each of the five Tier-D copies must equal the AGENTS.md canonical body (frontmatter stripped), else "drifted from AGENTS.md" and CI fails.
- **scripts/check-rule-copies.js:50-59** — each invariant phrase must appear in *both* `skills/ponytail/SKILL.md` *and* `AGENTS.md`.
- **.github/workflows/test.yml:25** (per framework report:183) — CI runs the drift guard.
- **scripts/check-rule-copies.js:39** — the guard itself carries a `ponytail:` comment ("canary, not full equality") with an upgrade path ("generate the copies from SKILL.md if this ever misses a real drift") — the framework dogfoods its own marker convention on its own QA tooling.

## Pattern Description

A CI-enforced script that guards the framework's *own ruleset* against internal drift, in two complementary ways:

1. **Byte-equality check** (the strict copies): the five instruction-only thin copies (Cursor/Windsurf/Cline/Copilot/Kiro) must be byte-identical to the canonical AGENTS.md body after stripping host-specific frontmatter. Any character of divergence fails the build.

2. **Invariant-canary check** (the long source): because the runtime SKILL.md is longer than AGENTS.md and *can't* be byte-compared, the guard instead asserts that five specific load-bearing phrases — chosen as proxies for the framework's most important rules (ceiling-comment, test reflex, robust-variant, trust-boundary validation, the one-check headline) — survive *verbatim* in **both** SKILL.md and AGENTS.md. If an edit rewords one of those rules in one file but not the other, the canary trips.

This is a review-gate, but pointed at the framework's own prose rather than at user code. It is the structural enforcement layer beneath the single-source-of-truth pattern: SOT says "don't duplicate behavior," the drift-guard makes the unavoidable duplication (the Tier-D copies) and the two-source split (SKILL.md vs AGENTS.md) machine-verifiable.

## Underlying Theory

The belief is that a multi-copy ruleset **drifts silently** under ordinary maintenance: someone edits SKILL.md to refine a rule, forgets to propagate it to AGENTS.md and the five copies, and the framework now ships subtly different behavior on different hosts. Prose can't be unit-tested the way code can, so the framework converts the most important prose into testable invariants.

The two-tier design is a precise response to a precise constraint: where full byte-equality is *possible* (the compact copies all share one body), use it; where it's *impossible* (the long source vs the compact source genuinely differ in length), fall back to asserting that the load-bearing *substance* survives in both. The five chosen invariants are not arbitrary — they are the rules the author considers most critical (notably, *two* of the five are the one-runnable-check rule, signaling its priority). The canary's comment names its own limitation and upgrade path ("not full equality... generate the copies from SKILL.md if this ever misses a real drift"), so the guard is honest about being a heuristic. The pattern amplifies the framework's own consistency claim by making "the rules are the same everywhere" a CI gate rather than a hope.

## Mechanism

### Structure
```
canonical = AGENTS.md body  (strip the "Yes, this file also applies..." coda + frontmatter)

# Part 1: byte-equality
for copy in [cursor, windsurf, cline, copilot, kiro]:
    assert normalize(copy) == canonical     # else: drifted, fail

# Part 2: invariant canary
for phrase in INVARIANTS (5 load-bearing rule fragments):
    for source in [SKILL.md, AGENTS.md]:
        assert phrase in source              # else: missing invariant, fail

exit 1 if any failure  → CI red
```

### Enforcement
- Runs in CI on every change (`.github/workflows/test.yml`), so a drifting copy or a reworded invariant blocks merge.
- Fully deterministic (filesystem reads + string compares); no LLM, no API key needed — the gate is trustworthy and cheap.
- The error messages prescribe the fix ("Update the copied rule text, AGENTS.md, or SKILL.md so the shared rules match").

### Variations
- **Strict variant** (Part 1): exact byte-equality for the homogeneous copies.
- **Canary variant** (Part 2): substring-presence for the heterogeneous source/copy pair — a deliberate weaker check where strict equality is structurally impossible.

## Cross-References

### Relies On Assumptions
- Multi-copy prose drifts silently under normal maintenance unless machine-checked.
- A small set of verbatim invariant phrases is a sufficient proxy for "the substantive rules are intact."
- The most critical rules can be identified in advance and pinned (the author pins five, weighting the test-reflex with two).

### Protected By Interceptions
- This pattern *is* the interception protecting `ponytail--organizational--single-source-of-truth-thin-adapters`.

### Composes With Patterns
- `ponytail--organizational--single-source-of-truth-thin-adapters` (the policy this gate enforces)
- `ponytail--organizational--layered-fallback-ruleset-redundancy` (the fallback is a *third* copy of the rules; the canary's invariants are the ones it must preserve)
- `ponytail--cognitive--intent-marking-via-ponytail-comment` (the guard dogfoods the marker)

### Instances Across Frameworks
- **ai-sdlc** `ai-sdlc--organizational--declarative-governance-as-yaml-resource.md` and its content-hash patterns — machine-checking governance artifacts; ponytail uniquely machine-checks its *own prose persona* for drift.
- No other KB framework guards the *consistency of its own instruction text* as a CI gate — this is a distinctive meta-level QA pattern. Most frameworks gate *user* artifacts.

### Theory Linkage
Serves a **self-consistency / anti-drift theory** applied reflexively: a portable behavioral framework's correctness *is* the consistency of its prose across hosts, so that prose must be testable. It is the rare case of a framework treating its own instructions as a verifiable artifact subject to a review-gate.

## Economic Attributes
- **Cost Tier**: low — deterministic string checks in CI, no LLM cost.
- **When to Skip**: never within this framework; it is what makes the portability claim credible.
- **Tradeoff**: gains machine-verified cross-host consistency at the cost of maintaining the invariant list (which must be updated if a load-bearing rule is intentionally reworded).
