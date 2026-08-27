# Pattern: Subtractive / Negative-Space Reasoning

## Metadata
- **Framework**: Ponytail (v4.5.0)
- **Domain**: cognitive
- **Pattern Type**: goal-reasoning / metacognition
- **Rigidity**: mandatory
- **Date Cataloged**: 2026-06-15

## Source Evidence

### Primary Source
- **File**: skills/ponytail/SKILL.md
- **Lines**: 20, 32, 46
- **Quote**:
> The best code is the code never written.
> ...
> 1. **Does this need to exist at all?** Speculative need = skip it, say so in one line. (YAGNI)
> ...
> - Deletion over addition. Boring over clever, clever is what someone decodes at 3am.

### Additional Occurrences
- **AGENTS.md:3** — "The best code is the code never written." (canonical)
- **AGENTS.md:19** — "Deletion over addition."
- **README FAQ** (per framework report:17) — "Does it scale? The code you never wrote scales infinitely."
- **skills/ponytail-review/SKILL.md:14** — "The diff's best outcome is getting shorter."
- **skills/ponytail-audit/SKILL.md:33-34** — output ends with `net: -<N> lines, -<M> deps possible.` — the *negative* delta is the metric.
- **SKILL.md:69** (ultra) — "YAGNI extremist. Deletion before addition."

## Pattern Description

Ponytail reasons primarily about **what not to build** — it treats non-existence as the default and existence as the thing requiring justification. This inverts the normal generative stance of a coding agent (which reasons forward from a requirement to an artifact). Here the agent reasons about the negative space: the first ladder rung asks whether the thing should exist at all, the rules privilege deletion over addition, and the review/audit skills score success as a *negative* line count (`net: -N lines`).

This is a distinct cognitive stance, not merely an outcome of the ladder. The agent is asked to hold "absence" as the baseline against which all proposed code is a deviation to be defended. The mental model is subtractive: start from zero, and only add what survives interrogation — rather than additive: start from the requirement, and trim what's excessive. The review skill's metric makes this explicit: the *only* number that matters is how much was removed.

## Underlying Theory

The belief is that complexity is the **default failure mode** of an LLM coding agent — the agent's natural gradient is toward producing more (more code, more abstractions, more files), because generation is what it does. An additive stance ("build the requirement, then trim") leaves the agent anchored on its first elaborate draft and trimming at the margins. A subtractive stance ("default is nothing, justify each addition") resets the anchor to zero, so the burden of proof falls on every line.

Without this inversion, even a minimization-instructed agent tends to produce a full solution and then shave it — leaving the bulk intact. Negative-space reasoning amplifies the agent's ability to recognize that the highest-value move is often *removal* or *non-creation*, which the framework believes the agent will not spontaneously prioritize because removal produces no visible "work product."

## Mechanism

### Structure
```
baseline = nothing  (not: baseline = the obvious full solution)
for each proposed unit of code/dependency/abstraction:
    must justify its existence against "does this need to exist?"
    unjustified → delete / never create
success metric = magnitude of what was removed/avoided (net: -N)
```

### Enforcement
- Encoded as a value statement ("best code is code never written") repeated across SKILL.md, AGENTS.md, README, and all five thin copies (drift-guard ensures these survive verbatim, `scripts/check-rule-copies.js`).
- Operationalized by the review/audit skills, whose terminal output is a negative line delta — the framework's only success metric is subtractive.
- Reinforced by the `ultra` level which makes "deletion before addition" the headline.

### Variations
- **Generative context** (SKILL.md): applied as YAGNI before writing — avoid creating.
- **Review context** (ponytail-review): applied to an existing diff — find what to delete.
- **Audit context** (ponytail-audit): applied repo-wide — rank biggest cut first.
- **Debt context** (ponytail-debt): tracks deliberate omissions so the negative space stays auditable.

## Cross-References

### Relies On Assumptions
- The agent's default gradient is toward over-production (more code = more apparent value).
- Removal/non-creation is genuinely the highest-value move in most coding situations the agent faces.
- A subtractive metric (negative LOC) is a valid proxy for solution quality (bounded by the "When NOT to be lazy" floor).

### Protected By Interceptions
- "When NOT to be lazy" (SKILL.md:76-92) prevents subtraction from removing load-bearing safety/validation.
- ponytail-review:53-54 — "never flag the minimal check as bloat" stops the subtractive stance from deleting the one runnable check.

### Composes With Patterns
- `ponytail--cognitive--elimination-ladder-first-match-search` (rung 1 is the entry point for subtractive reasoning)
- `ponytail--behavioral--deletion-oriented-tagged-review` (the review/audit operationalization)
- `ponytail--cognitive--intent-marking-via-ponytail-comment` (makes the deliberately-absent visible)

### Instances Across Frameworks
- **claude-code** `claude-code--cognitive--no-premature-abstraction-self-interrogation.md` — a partial instance (avoid building abstractions early).
- No KB SDLC framework treats *negative* output as the success metric; they measure progress additively (tasks completed, ACs met). This makes ponytail's subtractive metric near-unique — an inversion worth flagging.

### Theory Linkage
Serves the **economy-of-output theory** as its philosophical core. Where SDLC frameworks instantiate a quality-via-process theory (good = correctly produced), ponytail instantiates a quality-via-absence theory (good = nothing-to-maintain). "The code you never wrote scales infinitely" is the theory stated as a slogan.

## Economic Attributes
- **Cost Tier**: low — reasoning about non-creation is cheap and saves downstream maintenance.
- **When to Skip**: when explicitly-requested work mandates the addition (SKILL.md:79-81).
- **Tradeoff**: gains minimal, maintainable output at the risk of under-building if the floor clauses are not respected.
