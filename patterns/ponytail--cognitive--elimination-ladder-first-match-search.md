# Pattern: Elimination Ladder (Ordered First-Match Search)

## Metadata
- **Framework**: Ponytail (v4.5.0)
- **Domain**: cognitive
- **Pattern Type**: decomposition / goal-reasoning
- **Rigidity**: mandatory
- **Date Cataloged**: 2026-06-15

## Source Evidence

### Primary Source
- **File**: skills/ponytail/SKILL.md
- **Lines**: 28-40
- **Quote**:
> ## The ladder
>
> Stop at the first rung that holds:
>
> 1. **Does this need to exist at all?** Speculative need = skip it, say so in one line. (YAGNI)
> 2. **Stdlib does it?** Use it.
> 3. **Native platform feature covers it?** `<input type="date">` over a picker lib, CSS over JS, DB constraint over app code.
> 4. **Already-installed dependency solves it?** Use it. Never add a new one for what a few lines can do.
> 5. **Can it be one line?** One line.
> 6. **Only then:** the minimum code that works.

### Additional Occurrences
- **AGENTS.md:5-12** — the compact canonical encoding of the same six rungs, prefixed "Before writing any code, stop at the first rung that holds".
- **hooks/ponytail-instructions.js:46-52** — the fallback ruleset hardcodes the same six-step ladder, guaranteeing it survives even when SKILL.md is unreadable.
- **skills/ponytail-help/SKILL.md:19** — the help card compresses the ladder into a single line: "YAGNI → stdlib → native → one line → minimum."
- The ladder is the framework's organizing metaphor; every host adapter (`docs/agent-portability.md`) ultimately exists to deliver it.

## Pattern Description

Before writing any code, the agent runs a fixed, **ordered** decision procedure of six rungs, from most aggressive (does this need to exist at all?) to least (minimum code that works), and **stops at the first rung that holds** — i.e., the first solution that works. The rungs are not a checklist to satisfy in full; they are a priority cascade where earlier rungs dominate later ones. Rung 1 (YAGNI) can eliminate the task entirely; rungs 2-4 redirect from custom code to existing capability (stdlib → native platform → installed dependency); rungs 5-6 minimize the code that remains. Only after every earlier rung fails does the agent reach "the minimum code that works."

The structure converts an open-ended "how should I build this?" into a bounded sequence of yes/no eliminations, where "yes" terminates the search. It is a first-match (short-circuit) search over a deliberately-ordered solution space, with the ordering itself encoding the framework's value hierarchy (non-existence > borrowed capability > minimal new code).

## Underlying Theory

Ponytail's theory of agent failure is that the default coding agent **over-builds**: it reaches for custom code, new dependencies, and speculative abstractions when a simpler tier of solution already exists (the canonical `flatpickr` vs `<input type="date">` example). The belief is that an unconstrained agent does not naturally consider the cheaper tiers — it jumps to "write code" without first asking "is there a platform feature?" or "does this need to exist?"

Without the ladder, the agent's solution search is unordered and tends to settle on the first *constructive* idea (build something) rather than the first *minimal* idea. The ordered ladder amplifies a capability the agent has but does not spontaneously prioritize: recognizing that the standard library, the platform, or an already-present dependency frequently solves the problem with zero or one line. By forcing the cheaper rungs to be checked *first* and *in order*, the pattern biases the agent's default toward suppression rather than elaboration.

## Mechanism

### Structure
```
for rung in [1.exists?, 2.stdlib?, 3.native?, 4.installed-dep?, 5.one-line?, 6.minimum-code]:
    if rung solves the problem:
        take this solution
        STOP   # do not evaluate lower rungs
# rung 6 is the terminal fallback (always "holds")
```
Earlier rungs strictly dominate later ones. Rung 1 is the only rung that can produce *zero* output (skip + one-line justification).

### Enforcement
- Prose-encoded in the always-on ruleset (SKILL.md / AGENTS.md), injected every session (SessionStart hook) or every turn (OpenCode/pi per-turn injection).
- Reinforced by the persistence clause ("ACTIVE EVERY RESPONSE", SKILL.md:24) so the ladder is re-applied to every response, not just the first.
- Not gate-enforced: there is no hook or script that verifies the ladder was run. Enforcement is entirely instructional — it relies on the host LLM being a strong instruction-follower (the llama3.2 negative result, `benchmarks/results/2026-06-15-llama3.2-local.md`, shows the ladder fails to bind on a weak model).

### Variations
- **Intensity dial** (SKILL.md:64-74): the ladder is "enforced" at `full`, named-but-deferred-to-user at `lite`, and pushed to extremism at `ultra` (deletion before addition, challenge the requirement). The procedure is the same; the bindingness varies.
- **Tie-break rule** (SKILL.md:39, 49): when two rungs both work, "take the higher one"; when two same-size stdlib options exist, take the edge-case-correct one. These are decision rules layered on top of the first-match search.

## Cross-References

### Relies On Assumptions
- The agent will over-build unless an ordered elimination pass is forced before coding.
- The host LLM is a strong instruction-follower (Claude-class) capable of running a multi-step decision procedure reliably.
- The cheaper tiers (stdlib, native, installed deps) genuinely solve most problems the agent faces.

### Protected By Interceptions
- "The ladder is a reflex, not a research project" (SKILL.md:39) prevents the ladder from becoming slow deliberation.
- "When NOT to be lazy" (SKILL.md:76-92) prevents rung 1/5/6 from eliminating load-bearing safety, validation, or the runnable check.

### Composes With Patterns
- `ponytail--cognitive--reflex-not-research-bounded-deliberation` (caps the cost of running the ladder)
- `ponytail--cognitive--subtractive-negative-space-reasoning` (rung 1 is its sharpest expression)
- `ponytail--cognitive--higher-rung-tiebreak-with-quality-floor` (resolves rung ties)
- `ponytail--behavioral--ship-and-question-in-one-response` (what to do when rung 1 partially applies to a complex request)

### Instances Across Frameworks
- **claude-code** `claude-code--cognitive--no-premature-abstraction-self-interrogation.md` — a single-question version of rung-1/YAGNI reasoning.
- **open-spec** `open-spec--cognitive--stance-not-workflow-cognition.md` — like ponytail, a cognitive stance rather than a workflow; the ladder is ponytail's stance made procedural.
- **spec-kit** `spec-kit--cognitive--what-not-how-separation.md` — adjacent decomposition discipline applied to specs rather than code.

### Theory Linkage
Serves an **economy-of-output theory**: "good output" is defined first by its *absence* (the code never written) and only secondarily by its quality. The ladder is the procedural embodiment of the philosophy "the best code is the code never written" (SKILL.md:20). It inverts the SDLC frameworks' theory (structure to expand activity) into a theory of suppression.

## Economic Attributes
- **Cost Tier**: low (a short pre-coding reasoning pass; bounded by the reflex clause)
- **When to Skip**: when the user explicitly requests the full/complex version ("anything explicitly requested", SKILL.md:79), or in `off` mode.
- **Tradeoff**: gains dramatic output reduction (benchmarks show 34-66% of competing-skill LOC) at the cost of a small per-response deliberation overhead and reliance on a strong host model.
