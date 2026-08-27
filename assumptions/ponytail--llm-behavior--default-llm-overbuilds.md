# Assumption: The Default LLM Over-Builds and Adds Unrequested Complexity

## Metadata
- **Framework**: Ponytail
- **Category**: llm-behavior
- **Explicitness**: explicit
- **Strength**: hard-requirement
- **Date Extracted**: 2026-06-15

## Source Evidence

### Primary Source
- **File**: skills/ponytail/SKILL.md
- **Lines**: 18-26
- **Quote**:
> You are a lazy senior developer. Lazy means efficient, not careless. You have seen every over-engineered codebase and been paged at 3am for one. The best code is the code never written.
> ## Persistence
> ACTIVE EVERY RESPONSE. No drift back to over-building. Still active if unsure.

### Supporting Evidence
- **File**: README.md, Lines 34-36 — "You ask for a date picker. Your agent installs flatpickr, writes a wrapper component, adds a stylesheet, and starts a discussion about timezones." (The default behavior the framework exists to correct.)
- **File**: benchmarks/README.md, Lines 39-41 — measured baseline (no skill) writes 518 (Haiku) / 693 (Sonnet) / 256 (Opus) lines vs ponytail's 39/44/51 — the over-building is quantified.
- **File**: examples/caching.md, Lines 54 — "120 lines of custom infrastructure for a problem nobody has measured yet."
- **File**: benchmarks/results/2026-06-12-v4-hardening-vs-caveman.md, Lines 102-104 — control2 (no skill) build LOC 3,629 vs ponytail 490.

## The Assumption

This is the framework's foundational, load-bearing assumption: an unconstrained LLM coding agent's default failure mode is to *over-build* — install dependencies for problems the platform already solves, reinvent the standard library, scaffold speculative abstractions, and write large infrastructure for unmeasured problems. Complexity is treated as the LLM's *baseline tendency*, not an occasional error. The entire framework exists as a single intervention against this one behavior.

## Why This Is an Assumption

The opposite belief — that LLMs default to reasonable, proportionate solutions and occasionally under-build — would make the entire framework unnecessary. Ponytail is unusual in that it does not merely assert this; it *measures* it (the baseline arms in every benchmark show 5-7× more code than ponytail). But measurement on five-to-six tasks is still a generalization to "the LLM over-builds" as a universal default. A framework making the opposite assumption would add scaffolding, encourage abstraction, or default to feature-completeness. The persona ("seen every over-engineered codebase," "paged at 3am") and the persistence clause ("No drift back to over-building") both presuppose over-building as the gravitational center the agent will fall back toward.

## Implications

- The framework is entirely *subtractive*: a ladder, rules, and output caps all aimed at producing *less*, the inverse of process frameworks that add structure to expand output.
- Because over-building is the *default*, the constraint must be *persistent* ("ACTIVE EVERY RESPONSE") — a one-time instruction would let the default reassert itself.
- The framework biases all its trade-offs toward cutting (skip on YAGNI, deletion over addition, fewest files) and treats the cost of occasionally under-building as recoverable.
- Every other ponytail assumption is downstream of this one; it is the reason the framework exists.

## Dependencies and Conflicts

### Depends On
- The over-building is correctable in-context by a constraint (not a deeper model property)
- The host is strong enough to follow the corrective ruleset (the Claude-class assumption)

### Conflicts With
- Any framework assuming the LLM under-specifies or under-builds and needs encouragement to be thorough
- The over-correction fear (LLM-behavior--simplifies-away-safety) is the *counter*-tendency this assumption must be balanced against

### Related Patterns
- Decomposition/elimination-ladder (the primary corrective)
- Intensity dial (how hard to push against the default)

### Related Interceptions
- The ladder intercepts the "just build it" reflex
- The persistence clause intercepts drift back to the default

### Theory Linkage
- This *is* the theory of agent failure. Pillar 4: "complexity is the default failure mode of an LLM coding agent, and the highest-value intervention is suppression, not elaboration."
