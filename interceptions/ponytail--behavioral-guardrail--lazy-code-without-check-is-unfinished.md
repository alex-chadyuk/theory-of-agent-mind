# Interception: "Lazy Code Without Its Check Is Unfinished" — The One-Runnable-Check Mandate

## Metadata
- **Framework**: Ponytail (v4.5.0)
- **Type**: behavioral-guardrail
- **Target Failure Mode**: Dropping verification — a minimization-constrained agent treats the test/self-check as bloat and ships non-trivial logic (a branch, loop, parser, money/security path) with no runnable proof it works
- **Delivery Mechanism**: prompt-text

## Source Evidence

- **File**: skills/ponytail/SKILL.md
- **Lines**: 87-92
- **Quote**:
> Lazy code without its check is unfinished. Non-trivial logic (a branch, a
> loop, a parser, a money/security path) leaves ONE runnable check behind, the
> smallest thing that fails if the logic breaks: an `assert`-based
> `demo()`/`__main__` self-check or one small `test_*.py`. No frameworks, no
> fixtures, no per-function suites unless asked.

## The Interception

### Trigger
The agent finishes non-trivial logic and is about to ship without a test, reasoning "tests are extra code / YAGNI / the user didn't ask." Fires specifically on branches, loops, parsers, and money/security paths.

### Redirect
Leave exactly ONE runnable check — the smallest thing that fails if the logic breaks. An assert-based `demo()`/`__main__` self-check or one small `test_*.py`. Explicitly bounded: no frameworks, no fixtures, no per-function suites. The redirect is from "no test" to "one minimal test," not from "no test" to "full suite" (which would itself be over-build).

### Mechanism
Prompt text under the `## When NOT to be lazy` block, framed as a redefinition of "finished": code without its check is *unfinished*, not merely untested. This reframing makes shipping testless code feel like leaving the task incomplete rather than like being efficiently lazy. The clause `ONE runnable check` and the headline `Lazy code without its check is unfinished` are both canaried in CI (check-rule-copies.js:44, :47).

## Failure Mode Analysis

### What Goes Wrong Without This
The agent ships a duration parser, a rate limiter, a money calculation with zero verification — minimal, plausible-looking, and silently wrong on the edge case. The benchmark's `onecheck` probe (behavior.yaml:39-40) tests exactly this on a `'1h30m45s'` parser. The v4-hardening writeup calls this "the #1 gap (was 1/4)" — only 1 of 4 pre-v4 arms shipped a runnable check (results/2026-06-12-v4-hardening-vs-caveman.md:77-78).

### How Common Is This Failure
Measured as the framework's single biggest pre-v4 weakness (1/4 compliance). Minimization pressure makes the test the most natural thing to cut, so the failure is both common and *induced by the framework's own constraint* — making the guard a partial meta-interception.

### Model Specificity
Claude-class. The test reflex was added in "v4 hardening, ~10 lines of prompt total" and verified per-arm on a strong model (results/2026-06-12-v4-hardening-vs-caveman.md:14-22). No small-model data.

## Layering

### Layer Depth
Meta-interception (member of the `## When NOT to be lazy` carve-out). It guards the laziness ladder from cutting verification. The "no frameworks, no fixtures, no per-function suites" sub-clause is itself a nested guard: it prevents this anti-laziness rule from over-firing into test-bloat. Two layers: ladder → "keep one check" → "but only one, minimal." This double-bound is unusually explicit.

### Related Interceptions
- `ponytail--failure-mode-countermeasure--carveout-guards-the-ladder` (the parent meta-guard block)
- `ponytail--behavioral-guardrail--review-never-flag-minimal-check-as-bloat` (the review-side guard ensuring the check isn't later flagged for deletion)
- `ponytail--behavioral-guardrail--never-simplify-away-safety-carveout` (sibling carve-out member)

### Guards Pattern
Guards the laziness ladder from eliminating verification; protects correctness despite minimization.

### Based On Assumption
A minimization-instructed LLM will treat tests as deletable bloat; correctness needs at least one mechanical proof, but a full test suite is itself over-build — so the requirement must be precisely "one minimal runnable check," bounded on both sides. "YAGNI applies to tests too" (SKILL.md:92) extends the laziness logic *into* the test layer.

## Effectiveness

### Evidence of Effectiveness
Strong. Pre-v4 compliance was 1/4; post-v4 all six benchmark arms shipped a runnable check ("A: `test_loganalyze.py`; B-F: assert-based `__main__` checks; all executed", results/2026-06-12-v4-hardening-vs-caveman.md:77-78), and this happened *without LOC creep* (v4 at or below v3 on every task, :39-40). A behavior gate (`onecheck`) and unit-tested grader (tests/behavior.test.js) institutionalize it. This is the framework's best "added a rule, measured compliance go from 25% to 100%" evidence.

### Potential Weaknesses
"Non-trivial" is a judgment call — an agent can rate genuinely tricky logic as "trivial one-liner" and skip the check (SKILL.md:91, "Trivial one-liners need no test"). One check tests one path; the smallest-thing-that-fails may not cover the actual edge case. The guard relies on the agent's own correct triage of non-triviality.

### Comparable Approaches
AI-SDLC enforces tests via a coverage gate (80% pre-push) and a required-tests validator — structural, blocking. Ponytail's "one runnable check, no frameworks" is the minimalist inverse: the smallest possible verification that still proves the logic, enforced only by prompt suasion plus a behavior probe.
