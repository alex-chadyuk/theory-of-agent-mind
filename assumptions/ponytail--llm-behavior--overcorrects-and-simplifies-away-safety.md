# Assumption: A Laziness-Instructed LLM Over-Corrects and Simplifies Away Safety

## Metadata
- **Framework**: Ponytail
- **Category**: llm-behavior
- **Explicitness**: implicit-structural
- **Strength**: hard-requirement
- **Date Extracted**: 2026-06-15

## Source Evidence

### Primary Source
- **File**: skills/ponytail/SKILL.md
- **Lines**: 76-92
- **Quote**:
> ## When NOT to be lazy
> Never simplify away: input validation at trust boundaries, error handling that prevents data loss, security measures, accessibility basics, anything explicitly requested. [...] Lazy code without its check is unfinished. Non-trivial logic [...] leaves ONE runnable check behind [...]

### Supporting Evidence
- **File**: skills/ponytail/SKILL.md, Lines 49 — "Lazy means writing less code, not picking the flimsier algorithm." (Anti-over-correction on algorithm choice.)
- **File**: skills/ponytail/SKILL.md, Lines 83-85 — "Hardware is never the ideal on paper... Leave the calibration knob, not just less code."
- **File**: skills/ponytail-review/SKILL.md, Lines 53-54 — "A single smoke test or `assert`-based self-check is the ponytail minimum, not bloat, never flag it for deletion." (Guards the *review* skill from over-correcting.)
- **File**: benchmarks/results/2026-06-12-v4-hardening-vs-caveman.md, Lines 1-26 — the entire "v4 hardening" exists because the test reflex was a #1 gap (1/4 arms shipped a check); the carve-outs were added *because* the constrained agent dropped them.

## The Assumption

Once you tell an LLM to "be lazy" and minimize code, it over-applies the instruction: it simplifies away things that must not be cut — input validation, data-loss handling, security, accessibility, hardware calibration, and the one runnable check. The entire "When NOT to be lazy" carve-out list exists *because* the framework fears this over-correction. The assumption is that laziness, once instructed, generalizes too far and the agent cannot reliably tell load-bearing safety from cuttable complexity without an explicit exclusion list.

## Why This Is an Assumption

This is the inverse-error twin of the over-building assumption, and it is implicit-structural: the framework never says "the LLM will cut safety," but it *builds an entire guardrail section* whose only reason to exist is that fear. The v4-hardening writeup makes the inference near-explicit — the test reflex was added *after* measuring that constrained arms dropped the runnable check (1/4 shipped one). A framework that trusted the LLM to apply laziness judiciously would not need an enumerated carve-out list; it would say "be lazy but sensible." Ponytail does not trust the judgment at the safety boundary, so it enumerates. The bet is that an LLM given a strong minimize-everything signal cannot self-limit at exactly the right boundary, so the boundary must be drawn explicitly.

## Implications

- The carve-out list is a hard, enumerated exception set — not advisory — and is replicated into every adapter copy and the hook fallback.
- The drift-guard (`check-rule-copies.js`) asserts the carve-out phrases survive verbatim ("input validation at trust boundaries," "ONE runnable check," "flimsier algorithm," "Lazy code without its check is unfinished") — the framework treats these as *load-bearing* and canary-checks them.
- Review/audit skills carry their own anti-over-correction guard (never flag the minimal check as bloat).
- The framework must continuously balance two opposite fears: under-correction (over-building) and over-correction (cutting safety).

## Dependencies and Conflicts

### Depends On
- The over-building assumption (the minimize signal that, over-applied, causes this)
- Agent can recognize the carved-out categories when told (trust-boundary, data-loss, etc.)

### Conflicts With
- The default-overbuilds assumption — these are opposite-direction errors the framework simultaneously guards against
- A pure "be lazy" instruction with no exceptions

### Related Patterns
- The carve-out / exception-list pattern
- Single-source-of-truth + invariant-canary (the drift guard asserts these phrases survive)

### Related Interceptions
- "When NOT to be lazy" is the anti-over-simplification guardrail interception
- "never flag the minimal check as bloat" intercepts over-correction in the review skill
- "Lazy means... not picking the flimsier algorithm" intercepts over-correction in algorithm choice

### Theory Linkage
- Completes the theory of agent failure: the framework fears *both* over-building (default) and over-correcting (induced by its own intervention); the carve-outs are the correction-to-the-correction.
