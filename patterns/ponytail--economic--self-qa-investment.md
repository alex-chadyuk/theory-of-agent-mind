# Pattern: Self-QA Investment — Rigor Budget Spent on the Framework's Own Ruleset

## Metadata
- **Framework**: Ponytail
- **Domain**: economic
- **Pattern Type**: verification-investment / quality-assurance
- **Rigidity**: mandatory (CI-enforced for the drift guard)
- **Date Cataloged**: 2026-06-15

## Source Evidence

### Primary Source
- **File**: scripts/check-rule-copies.js
- **Lines**: 42-48 (per framework report)
- **Quote** (the 5 byte-protected rule invariants):
> `naive heuristic`, `ONE runnable check`, `flimsier algorithm`, `input validation at trust boundaries`, `Lazy code without its check is unfinished`

### Additional Occurrences
- Framework report 183: the drift guard "byte-compares the 5 thin copies against the canonical body of AGENTS.md ... and asserts 5 'rule invariant' phrases survive verbatim in **both** SKILL.md and AGENTS.md ... CI runs it (`.github/workflows/test.yml:25`)."
- `benchmarks/behavior.yaml:1-22`: 3 behavior probes proving the ruleset *behaves*, not just *carries the text* — "does the ruleset actually produce its refined behaviors (not just carry the text)?"
- `benchmarks/behavior.yaml:9`: "The grader (behavior.js) is proven separately by tests/behavior.test.js, which needs no API key." — the QA apparatus is itself QA'd, at zero API cost.
- Framework report 184-186: behavior gates + correctness/LOC gates + 8 unit/smoke tests.
- `AGENTS.md` meta-line (framework report 196): "this file also applies to agents working on the ponytail repo itself. Especially to them." — the framework holds *itself* to its own minimalism.

## Pattern Description

Ponytail spends a substantial, multi-layer verification budget — but aimed largely at **its own ruleset**, not at the user's code. The QA apparatus has five layers (framework report 181-188):

1. **Drift guard** (`check-rule-copies.js`): byte-compares the 5 thin-copy rule files against the canonical AGENTS.md body, and asserts 5 load-bearing phrases survive *verbatim* in both SKILL.md and AGENTS.md. This is single-source-of-truth enforcement for the framework's *prose*.
2. **Behavior gates**: 3 probes that test whether the ruleset *produces* its intended behaviors (a baseline should fail, ponytail should pass — "that delta is the point").
3. **Correctness + LOC gates**: prove "less code ≠ broken code."
4. **8 unit/smoke tests**: hooks, adapters, graders.
5. **The `ponytail:` comment + debt ledger**: runtime self-documentation of shortcuts.

The graders themselves are unit-tested so the eval is trustworthy without an API key (`behavior.yaml:9`). The framework's verification spend is therefore recursive: it QAs its ruleset, and QAs the QA.

## Underlying Theory

The belief: a behavioral constraint distributed as text across 13 host adapters has a specific, high-probability failure mode — *drift*. A rule edited in one copy but not others, or a load-bearing phrase accidentally softened, silently degrades the constraint. Because the framework's entire value is the precise wording of the suppression instruction, prose drift is an existential bug. So the framework spends rigor protecting the *exact text* (byte-comparison + invariant canaries) rather than protecting the user's deliverable.

The behavior gates encode a second belief: carrying the rule text is not the same as the rule *firing*. A model might have the "one runnable check" rule in context yet not produce a check. So the framework measures behavior, not just presence — the gates exist because "that delta is the point" (`behavior.yaml:21-22`).

This is the framework eating its own dogfood: it holds its own repo to its own minimalism ("Especially to them," AGENTS.md), and it proves its claims rather than asserting them.

## Mechanism

### Structure
- **Invariant canary**: a short list of load-bearing phrases asserted present (not full-text-equal) — cheaper and more robust than full diffing, and pinpoints *which* rule eroded.
- **Single-source-of-truth**: one canonical body, many byte-checked copies.
- **Behavior delta**: baseline-fails / ponytail-passes probes.
- **Grader-of-grader**: behavior.js proven by behavior.test.js.

### Enforcement
- CI runs the drift guard + npm test (`.github/workflows/test.yml:25`), so a drifted copy fails the build.
- The 5 invariants are checked on every CI run.

### Variations
- The behavior eval needs an API key; the grader test does not — so the *cheap* layer (grader correctness) runs in CI while the *expensive* layer (behavior probes) is run manually.

## Cross-References

### Relies On Assumptions
- Prose drift across 13 adapters is the dominant failure mode of a text-distributed constraint.
- Carrying a rule ≠ firing it (hence behavior gates).
- The 5 invariant phrases are the load-bearing core whose erosion would break the framework.

### Protected By Interceptions
- The invariant canary *is* the interception protecting the suppression rules (including the quality floors: `flimsier algorithm`, `ONE runnable check`, `input validation at trust boundaries`).

### Composes With Patterns
- `ponytail--economic--asymmetric-rigor-process-vs-suppression.md` (self-QA is the heavy half of the asymmetry)
- `ponytail--economic--published-benchmark-as-economic-evidence.md` (the benchmark is part of the self-QA apparatus)
- `ponytail--economic--edge-case-correct-tiebreak-quality-floor.md` (protected by the `flimsier algorithm` invariant)

### Instances Across Frameworks
- **Open-Spec** (`open-spec--economic--skill-command-corpus-duplication.md`) and **PRD-Taskmaster** invest in keeping duplicated content consistent. Ponytail's distinctive move is the **invariant-canary**: rather than full-text byte-equality alone, it names the *specific load-bearing phrases* whose survival it asserts — concentrating QA spend on the prose that actually carries the framework's economic claims. And it spends QA on *behavior* (does the rule fire?), which most frameworks do not.

### Theory Linkage
Serves the framework's empirical/credibility theory: the product *is* the precise ruleset and its proven effect, so the verification budget belongs on the ruleset (drift guard) and its measured behavior (gates + benchmark). This is the rigor half of the asymmetric-rigor pattern, and the mechanism that keeps the cost-quality inversion claim defensible over time.

## Economic Attributes
- **Cost Tier**: high (author-borne, one-time + CI-recurring) — building a drift guard, behavior gates, correctness graders, grader-tests, and a benchmark is a serious verification investment.
- **When to Skip**: The user never pays this; it is entirely author/CI-borne. The behavior probes (API-paid) are skipped in CI and run manually; only the free grader-tests + drift guard run on every commit.
- **Tradeoff**: Spends heavy author/CI effort to guarantee the ruleset stays consistent across 13 adapters and actually fires. Sacrifices: none on the user side. The author trades upfront engineering for long-term protection against silent drift — the failure mode that would invisibly degrade the framework's entire value. The invariant-canary design buys most of the protection at a fraction of full-diffing's brittleness.
