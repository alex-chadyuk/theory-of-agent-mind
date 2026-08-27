# Pattern: One Runnable Check (Minimal Test Reflex)

## Metadata
- **Framework**: Ponytail (v4.5.0)
- **Domain**: behavioral
- **Pattern Type**: test-first / verify-before-claim
- **Rigidity**: mandatory
- **Date Cataloged**: 2026-06-15

## Source Evidence

### Primary Source
- **File**: skills/ponytail/SKILL.md
- **Lines**: 87-92
- **Quote**:
> Lazy code without its check is unfinished. Non-trivial logic (a branch, a
> loop, a parser, a money/security path) leaves ONE runnable check behind, the
> smallest thing that fails if the logic breaks: an `assert`-based
> `demo()`/`__main__` self-check or one small `test_*.py`. No frameworks, no
> fixtures, no per-function suites unless asked. Trivial one-liners need no
> test, YAGNI applies to tests too.

### Additional Occurrences
- **AGENTS.md:24** — "Lazy code without its check is unfinished: non-trivial logic leaves ONE runnable check behind, the smallest thing that fails if the logic breaks (an assert-based demo/self-check or one small test file; no frameworks, no fixtures). Trivial one-liners need no test."
- **scripts/check-rule-copies.js:45,47** — *two* of the five CI-asserted invariants are this rule: `'ONE runnable check'` and `'Lazy code without its check is unfinished'`. The most-protected single rule in the framework.
- **hooks/ponytail-instructions.js:66** — preserved in fallback.
- **skills/ponytail-review/SKILL.md:53-54** — "A single smoke test or `assert`-based self-check is the ponytail minimum, not bloat, never flag it for deletion." (the review skill is told to protect it)
- **benchmarks/results/2026-06-12-v4-hardening-vs-caveman.md:21,77-78** — "Test reflex (5.1)" added in v4; acceptance criterion #2 "Every treatment arm ships a runnable check — pass... This was the #1 gap (was 1/4)."

## Pattern Description

Non-trivial logic must leave behind exactly **one** runnable verification — "the smallest thing that fails if the logic breaks." The form is deliberately minimal: an `assert`-based `demo()`/`__main__` self-check or a single small `test_*.py`. The rule explicitly forbids the heavyweight version (no test frameworks, no fixtures, no per-function suites unless asked) and applies YAGNI to tests themselves (trivial one-liners need no test).

This is ponytail's calibrated form of test-first/verify-before-claim. Where SDLC frameworks mandate full suites and CI gates, ponytail mandates the *minimum viable* check — one assertion that would fail if the core logic is wrong. The threshold for "needs a check" is "non-trivial logic (a branch, a loop, a parser, a money/security path)"; below that threshold, the check itself would be over-engineering.

The framing "Lazy code without its check is unfinished" reclassifies the check from optional-extra to definition-of-done: a minimal solution is not complete until it carries its one proof of correctness.

## Underlying Theory

The belief is that minimization has a dangerous failure mode: an agent told to write *less* will drop the test along with the bloat, treating verification as cuttable. The v4 benchmark caught exactly this — only 1 of 4 treatment arms shipped a runnable check before the rule was added (results:78, "the #1 gap"). Minimization without a correctness floor produces code that is short *and unverified*, which is worse than verbose-and-tested.

The "ONE check, no frameworks" calibration is itself an application of the ladder to testing: a full test suite is over-engineering for a small piece of logic, but *zero* tests is under-engineering. The minimum that proves the logic works is the right amount — the same satisficing logic the framework applies to production code. The rule amplifies the agent's ability to write a quick self-check while suppressing both the impulse to skip it (minimization gone too far) and the impulse to over-build a test harness (minimization not applied to tests).

## Mechanism

### Structure
```
after writing logic:
    is it non-trivial? (branch / loop / parser / money / security)
        yes → emit ONE runnable check:
                 assert-based demo()/__main__  OR  one small test_*.py
                 NO frameworks, NO fixtures, NO per-function suites (unless asked)
        no (trivial one-liner) → no test (YAGNI applies to tests)
```

### Enforcement
- Prose rule, the most heavily CI-protected (two of five invariants in `check-rule-copies.js`).
- Empirically gated: a dedicated benchmark probe (`behavior.yaml`/`behavior.js` "one-runnable-check" gate, framework report:184) checks that ponytail ships the check where a baseline drops it.
- Cross-cuts the review skill: ponytail-review is explicitly forbidden from flagging the minimal check as deletable bloat — a guard added in the same v4 hardening.
- Not hook-enforced at runtime; relies on the model.

### Variations
- **Threshold-gated**: applies only to non-trivial logic; trivial one-liners are exempt.
- **Form-flexible**: `assert`-based `__main__`/`demo()` self-check OR one small `test_*.py` — whichever is smaller for the context.
- **Escalatable**: "unless asked" — the user can request a fuller suite, which exits the minimal-check reflex.

## Cross-References

### Relies On Assumptions
- An agent told to minimize will drop the test unless told the check is part of "done."
- A single well-chosen assertion is sufficient to catch a breaking logic change.
- A full test framework is over-engineering for small logic (testing is subject to the same YAGNI).

### Protected By Interceptions
- "Lazy code without its check is unfinished" reframes the check as mandatory, intercepting the drop-the-test failure.
- ponytail-review:53-54 intercepts the *review* skill from deleting the check — preventing the framework's own audit pass from undoing this rule.

### Composes With Patterns
- `ponytail--behavioral--carve-out-when-not-to-be-lazy` (the check is one item on the not-lazy list)
- `ponytail--cognitive--elimination-ladder-first-match-search` (the "no frameworks, one check" calibration is the ladder applied to testing)
- `ponytail--organizational--benchmark-driven-iterative-refinement` (this rule was produced by the v4 measured gap)

### Instances Across Frameworks
- **bmad** `bmad--behavioral--verify-before-claim-definition-of-done.md` — same "not done until verified" stance, but ponytail uniquely caps the verification at *one minimal* check rather than a full DoD.
- **prd-taskmaster** `prd-taskmaster--behavioral--verify-before-claim-blind-validator.md` — heavier verification; ponytail is the minimal counterpart.
- **get-shit-done** `get-shit-done--cognitive--tdd-detection-heuristic.md` — a heuristic for *when* to test; ponytail's threshold ("non-trivial logic") is its version.
- **superpowers** `superpowers--behavioral--verify-before-claim.md`.

### Theory Linkage
Serves a **quality floor under the economy-of-output theory**: minimization is permitted everywhere except verification, where the floor is "one runnable check." It is the single point where ponytail's reduction philosophy concedes that *some* output (the check) is non-negotiable because un-verified minimal code is the worst outcome.

## Economic Attributes
- **Cost Tier**: low — one assertion or one small test file, no framework setup.
- **When to Skip**: trivial one-liners (no branch/loop/parser/money/security path); when the user asked for no test.
- **Tradeoff**: gains a correctness guarantee at minimal token cost; the v4 data shows it added the check to all six arms with no measurable bloat creep (results:39-44).
