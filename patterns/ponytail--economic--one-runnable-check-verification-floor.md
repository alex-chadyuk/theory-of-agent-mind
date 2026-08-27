# Pattern: One Runnable Check as Verification-Investment Floor

## Metadata
- **Framework**: Ponytail
- **Domain**: economic
- **Pattern Type**: verification-investment / minimal-floor
- **Rigidity**: mandatory (for non-trivial logic; "Lazy code without its check is unfinished")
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
- `benchmarks/results/2026-06-12-v4-hardening-vs-caveman.md:16-19`: the test reflex was a measured v4 addition — "non-trivial logic leaves ONE runnable check ... No frameworks. One-liners need no test." It closed "the #1 gap (was 1/4)" (`:78`).
- `benchmarks/results/2026-06-12-v4-hardening-vs-caveman.md:39-44`: v4 shipped the check "despite now shipping a runnable check in all six arms — the test reflex did not cause bloat creep."
- `benchmarks/behavior.yaml:38-40`: the `onecheck` probe — a duration-parser task that should produce exactly this minimal check.
- `hooks/ponytail-instructions.js:66`: replicated in the fallback ruleset — "Lazy code without its check is unfinished ... Trivial one-liners need no test."
- `benchmarks/results/2026-06-12-v4-hardening-vs-caveman.md:43-44`: the economic justification for *not* deleting the check to win on file count — "deleting it to win file count would sacrifice the safety clause to win on size, which the brief forbids."

## Pattern Description

Ponytail sets the verification-investment dial to a precise non-zero floor: **exactly one runnable check** for any non-trivial logic, and **zero** for trivial one-liners. It is neither the zero-verification stance you might expect from a minimalism framework nor the full-TDD stance of process frameworks. It is the *minimum viable verification spend*: the single smallest artifact that fails if the logic breaks — an assert-based `demo()`/`__main__` or one small `test_*.py`, with "no frameworks, no fixtures, no per-function suites unless asked."

The floor is two-sided. The lower bound: non-trivial logic without its check is "unfinished" — you cannot economize the check away. The upper bound: "YAGNI applies to tests too" — trivial one-liners get no test, and even non-trivial code gets only *one* check, not a suite. This is YAGNI applied symmetrically to verification: spend exactly enough to catch a real break, not a token more.

## Underlying Theory

The belief: a minimalism framework's greatest risk is that it cuts code so aggressively it ships broken or unverifiable work, converting the cost-quality inversion back into a cost-quality *tradeoff*. The single runnable check is the cheapest insurance against that — it costs a few lines but proves the logic executes, which is exactly the claim the framework needs ("less code ≠ broken code," `benchmarks/README.md:68`). One check buys most of the verification value; a full suite buys diminishing returns at multiplied cost. So the framework spends to the knee of the verification curve and stops.

The empirical origin matters: this rule did not exist in v1–v3. It was added in v4 *because the benchmark measured that ponytail was shipping checks only 1/4 of the time* (`results/...v4...md:78`), and the fix was validated to not cause bloat. The floor is calibrated by measurement, not asserted.

## Mechanism

### Structure
A binary decision keyed on triviality:
- Trivial one-liner → 0 checks (YAGNI).
- Non-trivial logic (branch / loop / parser / money / security) → exactly 1 runnable check, framework-free.

### Enforcement
- Stated as mandatory in `SKILL.md:87-92` and in all five thin copies + the fallback (`ponytail-instructions.js:66`).
- A behavior gate (`behavior.yaml:38-40` `onecheck` probe) measures whether the rule actually fires.
- `ponytail-review` carries a guard line: "never flag the minimal check as bloat" (`results/...v4...md:25`) — protecting the floor from the framework's own deletion pressure.

### Variations
- "unless asked" escape hatch: if the user wants more tests, they get them (the floor is a minimum, not a cap the user cannot raise).
- The check form is flexible (self-check vs. small test file) — the framework specifies the *floor of effort*, not the exact artifact.

## Cross-References

### Relies On Assumptions
- One well-chosen check captures most of the defect-detection value of a full suite for the kind of logic Ponytail produces.
- Triviality is reliably distinguishable by a strong instruction-follower.
- A framework-free assert is cheaper than a test-framework setup and sufficient.

### Protected By Interceptions
- ponytail-review's "never flag the minimal check as bloat" guard (`results/...v4...md:25`) prevents the review skill from deleting the floor.
- The v4 acceptance criterion "every treatment arm ships a runnable check" (`results/...v4...md:78`) is the regression guard.

### Composes With Patterns
- `ponytail--economic--cost-quality-inversion.md` (the check is what keeps cutting code from buying brokenness)
- `ponytail--economic--edge-case-correct-tiebreak-quality-floor.md` (a sibling quality floor)
- `ponytail--economic--diminishing-returns-defer-optimization.md` (same YAGNI-to-the-knee logic applied to optimization)

### Instances Across Frameworks
- **Spec Kit** treats testing as an *optional* cost (`spec-kit--economic--testing-as-optional-cost.md`) — verification can be skipped entirely. Ponytail is stricter: the floor is non-zero for non-trivial logic.
- **PRD-Taskmaster** has a three-layer verification stack — far heavier than one check. **BMAD** has asymmetric validation rigor. Ponytail's distinctive position is the *minimal non-zero* floor: exactly one check, no framework, calibrated by measurement.

### Theory Linkage
Serves the cost-quality inversion: the one runnable check is the spend that *defends* the inversion. Without it, aggressive code-cutting would risk shipping broken code, and the inversion would degrade into an ordinary tradeoff. The floor is the minimum verification investment that keeps "less code" and "still works" simultaneously true.

## Economic Attributes
- **Cost Tier**: low — exactly one framework-free check; zero for trivial code.
- **When to Skip**: For trivial one-liners ("YAGNI applies to tests too," `SKILL.md:92`). The floor only binds for non-trivial logic (branch/loop/parser/money/security).
- **Tradeoff**: Spends a few lines of verification to guarantee the logic executes, buying the credibility of the whole "less code ≠ broken code" claim. Sacrifices the comprehensive coverage a full suite would provide — the bet (validated empirically in v4) is that one well-placed check captures most of the defect-detection value while a suite hits diminishing returns at multiplied cost.
