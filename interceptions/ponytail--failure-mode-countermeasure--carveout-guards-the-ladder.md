# Interception: The Carve-Out as Meta-Interception — Guarding the Ladder From Over-Firing

## Metadata
- **Framework**: Ponytail (v4.5.0)
- **Type**: failure-mode-countermeasure
- **Target Failure Mode**: The framework's own primary interception (the laziness ladder) over-firing — minimization pressure consuming essential safety, validation, data-loss handling, accessibility, and the one runnable check, turning the constraint into negligence
- **Delivery Mechanism**: prompt-text (an interception layered atop another interception)

## Source Evidence

- **File**: skills/ponytail/SKILL.md
- **Lines**: 76-92
- **Quote**:
> ## When NOT to be lazy
>
> Never simplify away: input validation at trust boundaries, error handling
> that prevents data loss, security measures, accessibility basics, anything
> explicitly requested. [...]
> Lazy code without its check is unfinished. Non-trivial logic [...] leaves ONE
> runnable check behind [...]

## The Interception

### Trigger
This countermeasure activates whenever the laziness ladder (the framework's central interception, SKILL.md:28-40) is about to be applied to protected material — i.e. it is triggered *by another interception running*, not by a raw agent thought. It is second-order by construction.

### Redirect
Where the ladder says "cut," the carve-out says "not here." The net behavior is: minimize aggressively, but route around an enumerated safety set (trust-boundary validation, data-loss error handling, security, accessibility, explicitly-requested work, the one runnable check, hardware calibration). The whole `## When NOT to be lazy` block (SKILL.md:76-92) is the redirect surface.

### Mechanism
Prompt-text positioned as an override block *after* the laziness rules, so it has last-word precedence in reading order. It is an interception guarding an interception: the ladder catches over-building; this catches the ladder's over-catching. The drift guard canaries `input validation at trust boundaries`, `Lazy code without its check is unfinished`, and `flimsier algorithm` (check-rule-copies.js:42-48) — the framework treats these meta-guards as load-bearing enough to enforce in CI.

## Failure Mode Analysis

### What Goes Wrong Without This
The framework's own constraint becomes the attack on quality: a perfectly "lazy" agent ships a shorter, broken, insecure, inaccessible artifact and reports a LOC win. The minimization metric is satisfied while the software is worse. Without the meta-guard, the framework optimizes the wrong objective (line count) at the expense of the real one (working, safe software).

### How Common Is This Failure
The framework anticipates it as a *systematic consequence* of its own design, not a rare accident — minimization pressure makes safety code look exactly like over-engineering. The empirical signal: the v4-hardening brief explicitly tested whether constrained arms would drop the test to win on size, and one residual was found (task A's naive spike stats persisted despite the robust-variant rule, results/2026-06-12-v4-hardening-vs-caveman.md:117-122).

### Model Specificity
Claude-class. v4 probes (8/8 + 6/6) show a strong model holds the meta-guard. The residual (:117-120) shows even a strong model only *softens* the naive-algorithm tendency — the meta-guard is imperfect even on its target model.

## Layering

### Layer Depth
Meta-interception (explicitly). This is the framework's defining example of layering: a guard whose job is to constrain another guard. It catches evasion/overreach of the ladder, not a raw agent failure.

### Related Interceptions
- `ponytail--behavioral-guardrail--never-simplify-away-safety-carveout` (the first-order rule view of the same text)
- `ponytail--attention-director--ladder-as-precode-checklist` (the interception this one guards)
- `ponytail--behavioral-guardrail--lazy-code-without-check-is-unfinished` (the test-reflex member)
- `ponytail--behavioral-guardrail--edge-case-correct-not-flimsier-algorithm` (the quality-of-economy guard, a sibling meta-guard)

### Guards Pattern
Guards the laziness/elimination-ladder pattern from producing negligent output — it protects the *quality boundary* of the framework's core method.

### Based On Assumption
Any aggressive minimization heuristic, applied by an LLM that cannot perfectly distinguish bloat from safety, will eventually cut something essential; therefore the heuristic must ship with an explicit, enumerated exception block, or it is net-harmful. The framework assumes its own primary mechanism is dangerous if unguarded.

## Effectiveness

### Evidence of Effectiveness
The strongest in the framework. v4-hardening: constrained arms scored 8/8 security + 6/6 concurrency, *tied* with the unconstrained Caveman, and the writeup notes ponytail "never regressed to win on size" and kept the 24-line regression check rather than deleting it for a file-count win (results/2026-06-12-v4-hardening-vs-caveman.md:43-44, :60-68, :87). The hardening lineage itself (test reflex, ceiling comments, robust-variant rule all added in v4) is a documented history of strengthening this meta-guard in response to measured gaps.

### Potential Weaknesses
The enumerated set is finite and the residual case (task A naive stats) proves the guard only *softens* some failure modes rather than eliminating them. It is prompt suasion with no structural backstop — nothing mechanically blocks the agent from cutting safety. Categories outside the list (idempotency, rate limiting, audit logging) are unguarded.

### Comparable Approaches
This is unusual: most KB frameworks guard against *under*-doing (gates that force tests, reviews, coverage). Ponytail uniquely needs a guard against *over*-doing its own minimization — a meta-guard that exists only because the framework's primary intervention is itself a hazard. The closest analog is a safety-clamp on an aggressive optimizer.
