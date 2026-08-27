# Assumption: Context Budget Is Scarce — Inject Only the Active Mode's Rules

## Metadata
- **Framework**: Ponytail
- **Category**: agent-capability
- **Explicitness**: implicit-structural
- **Strength**: strong-default
- **Date Extracted**: 2026-06-15

## Source Evidence

### Primary Source
- **File**: hooks/ponytail-instructions.js
- **Lines**: 11-37
- **Quote**:
> // Only the intensity table rows and worked examples are mode-specific, and
> // both are keyed by a mode name (lite/full/ultra). A bullet whose label is
> // not a mode [...] is a normal rule and must be kept verbatim.
> return withoutFrontmatter.split(/\r?\n/).filter((line) => { ... if (labelMode) return labelMode === effectiveMode; ... })

### Supporting Evidence
- **File**: benchmarks/results/2026-06-12-caveman-vs-ponytail.md, Lines 42-44 — v3 change: "SKILL.md 115 → 95 lines, same substance — the minimalism skill should not be 2× caveman's length. Cuts read cost per invocation and injection cost per session." The framework actively compresses its own ruleset.
- **File**: skills/ponytail/SKILL.md, Lines 53-59 — the output cap manages the agent's *own* output context too: "If the explanation is longer than the code, delete the explanation."

## The Assumption

The framework treats the agent's context window as a scarce, costed resource and deliberately injects only the rules relevant to the *active* intensity level, stripping the intensity-table rows and worked examples that belong to other modes. It also compressed its own skill file (115→95 lines) explicitly to cut injection cost, and caps the agent's output prose. The underlying assumption is that every token injected has a cost — in dollars, latency, and dilution of attention — and that a leaner ruleset both costs less and is followed better.

## Why This Is an Assumption

A framework that did not treat context as scarce would inject the entire ruleset (all modes, all examples) unconditionally and rely on the model to attend to the relevant parts. Ponytail instead spends engineering effort (the `filterSkillBodyForMode` parser) to inject a strict subset. This encodes a belief that injected-but-irrelevant text is not free: it costs tokens and may degrade adherence. The belief is self-consistent with the framework's whole philosophy — minimalism applied to its own footprint — but it is still a bet that mode-filtering improves outcomes enough to justify the parsing logic, rather than mere fastidiousness.

## Implications

- The injected ruleset is mode-specific, so the model never sees off-mode examples that might confuse the active behavior.
- The framework dog-foods its own minimalism: it shrinks its skill file and filters its own context, treating its ruleset like any other code that should be lean.
- Combined with the prompt-caching assumption, this produces a "small *and* cached" injection — the cheapest possible footprint.
- The output cap extends the scarcity principle to the *output* side: the agent must not spend the user's reading-context on unrequested prose.

## Dependencies and Conflicts

### Depends On
- The model attends better to a focused ruleset than a comprehensive one (a prompt-sensitivity assumption)
- Prompt-caching keeps even the filtered injection cheap

### Conflicts With
- A "more context is always safer" stance — ponytail bets that off-mode rules are net-negative
- Frameworks that inject large standing rulebooks unconditionally

### Related Patterns
- Mode-filtering / context-budget pattern
- Self-applied minimalism (the framework shrinks its own ruleset)

### Related Interceptions
- The output cap intercepts prose-bloat partly to conserve context (the user's, and the session's)

### Theory Linkage
- Reflects the same theory it preaches: complexity (here, ruleset size) is a cost to be minimized; the framework applies its own elimination ladder to itself.
