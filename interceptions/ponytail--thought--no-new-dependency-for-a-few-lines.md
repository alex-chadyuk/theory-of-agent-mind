# Interception: "Never Add a New Dependency for What a Few Lines Can Do"

## Metadata
- **Framework**: Ponytail (v4.5.0)
- **Type**: thought
- **Target Failure Mode**: Dependency reflex — the agent reasons "there's a library for this" and adds a third-party package (and its transitive tree, supply-chain surface, version churn) for something the stdlib, the platform, or a few lines already cover
- **Delivery Mechanism**: prompt-text (the ladder, rungs 2-4)

## Source Evidence

- **File**: skills/ponytail/SKILL.md
- **Lines**: 33-37 (the ladder rungs 2-4), 35 (the explicit clause)
- **Quote**:
> 2. **Stdlib does it?** Use it.
> 3. **Native platform feature covers it?** `<input type="date">` over a picker lib, CSS over JS, DB constraint over app code.
> 4. **Already-installed dependency solves it?** Use it. Never add a new one for what a few lines can do.

## The Interception

### Trigger
The reasoning trajectory "I'll `npm install` / `pip install` X to handle this" — reaching for a new external dependency. The ladder forces this thought through three prior gates (stdlib, native platform, already-installed dep) before a new dependency is even considered.

### Redirect
Walk down the ladder: try stdlib first, then a native platform feature (`<input type="date">` over flatpickr, CSS over JS, DB constraint over app code), then an already-installed dependency, then a few inline lines — and only then a new dependency. Each rung is a redirect target ordered by increasing cost-of-ownership.

### Mechanism
Inline prompt text structured as an ordered first-match search with a concrete worked anti-example (date picker). The native-platform examples are the active ingredient: they give the model specific recognition triggers (a date input, a format call, a validation constraint) where it habitually reaches for a dependency.

## Failure Mode Analysis

### What Goes Wrong Without This
The canonical case is `flatpickr` vs `<input type="date">` (ponytail.md:20, examples/date-picker.md): the agent adds a date-picker library when the browser ships a native one. The review tag `native:` carries the parallel `moment.js imported for one format call. Intl.DateTimeFormat, 0 deps` (review SKILL.md:36). Each needless dependency is permanent attack surface and maintenance debt.

### How Common Is This Failure
Treated as a top-tier default tendency — it occupies three of the six ladder rungs and is the framework's headline example in the README and date-picker vignette. Survives into AGENTS.md:17 ("No new dependency if it can be avoided") and the hook fallback ("No avoidable dependencies", ponytail-instructions.js:54).

### Model Specificity
Claude-class. The native-platform recognition (knowing `<input type="date">` exists) presupposes strong world knowledge; small models that don't reliably recall the native alternative will fail the redirect.

## Layering

### Layer Depth
First-order. The thought is intercepted by being routed through earlier ladder rungs.

### Related Interceptions
- `ponytail--attention-director--ladder-as-precode-checklist` (the ladder mechanism this rule is part of)
- `ponytail--priority-override--ladder-first-match-take-higher-rung` (the intra-ladder precedence governing rung selection)
- `ponytail--audit-grep` patterns (`native:`/`stdlib:` tags hunt installed deps the platform ships)

### Guards Pattern
Guards the ladder's dependency-minimization rungs; protects the "fewest dependencies" success metric.

### Based On Assumption
LLMs default to "there's a package for that" because training data is package-heavy; the true cost of a dependency (transitive tree, supply chain, version churn) is invisible at write time, so it must be priced in by rule. Native platform features are systematically under-used by agents.

## Effectiveness

### Evidence of Effectiveness
The benchmark's `-<M> deps possible` audit metric (audit SKILL.md:34) and the v4 head-to-head measure dependency count as a first-class axis. The correctness gate (correctness.js) proves dependency-free solutions still pass functional probes (ponytail.md:185). The date-picker vignette is the worked before/after.

### Potential Weaknesses
"A few lines" is undefined — an agent can argue a non-trivial reimplementation is "a few lines" (and then ship a flimsy version, which the edge-case rule must catch). Conversely, an over-zealous agent could reinvent a battle-tested library badly; the "When NOT to be lazy" carve-out (security, validation) is the only guard against under-using a *good* dependency, and it is narrow.

### Comparable Approaches
Standard "minimize dependencies" lore, here operationalized as ordered ladder rungs with native-platform recognition examples — more concrete than a generic "avoid bloat" rule.
