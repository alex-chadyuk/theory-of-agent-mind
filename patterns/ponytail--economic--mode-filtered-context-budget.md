# Pattern: Mode-Filtered Injection + Prompt-Caching as Context Budgeting

## Metadata
- **Framework**: Ponytail
- **Domain**: economic
- **Pattern Type**: context-budgeting / input-token-cost-management
- **Rigidity**: mandatory (the filter runs on every injection)
- **Date Cataloged**: 2026-06-15

## Source Evidence

### Primary Source
- **File**: hooks/ponytail-instructions.js
- **Lines**: 11-37
- **Quote**:
> // Only the intensity table rows and worked examples are mode-specific, and
> // both are keyed by a mode name (lite/full/ultra). A bullet whose label is
> // not a mode ... is a normal rule and must be kept verbatim.
> return withoutFrontmatter
>   .split(/\r?\n/)
>   .filter((line) => { ... if (labelMode) return labelMode === effectiveMode; ... return true; })

### Additional Occurrences
- `benchmarks/README.md:79`: "Cost reflects single-shot calls that re-send the skill every time. In real sessions the skill is injected once and prompt-cached, so the cost gap widens further in ponytail's favor."
- `benchmarks/results/2026-06-12-caveman-vs-ponytail.md:69-71`: "Remaining ~3.6k floor tax vs baseline on trivial tasks is mostly the benchmark's explicit SKILL.md read — production sessions get rules injected by the SessionStart hook and don't pay it."
- `benchmarks/results/2026-06-12-caveman-vs-ponytail.md:42-44` (v3): "SKILL.md 115 → 95 lines, same substance ... Cuts read cost per invocation and injection cost per session." — the framework actively shrinks its own injected text to lower input cost.
- `hooks/ponytail-instructions.js:82`: the filtered body is the injected payload — `filterSkillBodyForMode(fs.readFileSync(SKILL_PATH...), effectiveMode)`.

## Pattern Description

Ponytail manages the *input-token* cost of its own ever-present injection through three composing mechanisms:

1. **Mode-filtered injection** (`ponytail-instructions.js:11-37`): before injecting the ruleset, `filterSkillBodyForMode` strips the intensity-table rows and worked examples belonging to *other* modes, keeping only the active level's specifics plus the universal rules. A `full`-mode session never pays input tokens for the lite/ultra rows or the ultra cache example.

2. **Prompt-caching amortization** (`benchmarks/README.md:79`): in production the ruleset is injected once and prompt-cached, so per-turn re-injection is near-free — the cost is paid once, not every turn. The README explicitly notes the *benchmark understates* the production saving because the benchmark re-sends the skill every single-shot call.

3. **Self-shrinking source** (`results/...md:42-44`): the SKILL.md itself was compressed 115→95 lines "same substance," explicitly to cut "read cost per invocation and injection cost per session."

Together these keep the standing cost of an always-on framework as low as possible — Ponytail eats its own dogfood by minimizing the very text it injects.

## Underlying Theory

The belief: an always-on persistent ruleset is a recurring *input*-token cost, and an unmanaged one would undercut the framework's whole value proposition (you cannot credibly claim 47–77% output savings while silently inflating input cost). So the framework treats its own injected context as a budget to minimize. Mode-filtering reasons that a given session only ever runs at one intensity, so injecting the other modes' rows is pure waste — exactly the kind of speculative inclusion the ladder forbids. Prompt-caching reasons that the same standing text need only be billed once. Self-shrinking reasons that "the minimalism skill should not be 2× caveman's length" (`results/...md:43`).

This is the framework applying its own YAGNI to itself: don't inject what this session won't use; don't re-bill what's already cached; don't ship a 115-line ruleset when 95 carries the same substance.

## Mechanism

### Structure
- **Filter**: line-by-line, keep universal rules, keep only the active mode's table row + example, drop the rest (`ponytail-instructions.js:19-36`).
- **Cache**: rely on host prompt-caching of the SessionStart-injected block (Claude/Codex/Copilot); per-turn injection (OpenCode/pi) is cheaper than it looks because cached.
- **Shrink**: keep the source file itself minimal (the v3 compression).

### Enforcement
- The filter runs on every `getPonytailInstructions` call (`ponytail-instructions.js:78-82`).
- A unit test (`tests/`, per framework report) guards `filterSkillBodyForMode` behavior.
- SessionStart-once injection (Tier A) avoids the per-call "skill read tax" the benchmark shows (`results/...md:69-71`).

### Variations
- **Tier A (Claude/Codex/Copilot)**: inject once at SessionStart, filtered — lowest standing cost.
- **Tier B (OpenCode/pi)**: inject per-turn but prompt-cached — slightly higher but amortized.
- **Tier C/D (Gemini/thin copies)**: always-on context file (AGENTS.md) loaded by the host — the compact canonical form is itself the shrink.

## Cross-References

### Relies On Assumptions
- A session runs at a single intensity, so other-mode rows are dead weight.
- Hosts prompt-cache standing context (so per-turn injection is near-free).
- Shorter injected text meaningfully reduces input cost.

### Protected By Interceptions
- The filter's careful comment (`:16-18`) guards against accidentally stripping a *rule* whose label looks like a mode — protecting correctness of the budget optimization.

### Composes With Patterns
- `ponytail--economic--intensity-dial-as-economy-interface.md` (the dial setting drives the filter)
- `ponytail--economic--output-token-budget-anti-prose.md` (output-cost sibling — this is the input-cost side)
- `ponytail--economic--skill-read-tax-floor-awareness.md` (the floor-tax awareness this mitigates)

### Instances Across Frameworks
- **Open-Spec** (`open-spec--economic--per-request-context-injection.md`) and **PRD-Taskmaster** (`prd-taskmaster--economic--codification-context-budget-trade.md`) also manage per-request injection cost. Ponytail's distinctive twist is *mode-filtering* — stripping content irrelevant to the active intensity — and its explicit acknowledgment that the benchmark *overstates* its input cost because production caches it.

### Theory Linkage
Serves the cost-quality inversion on the *input* side: the framework would be hypocritical if it cut output tokens while bloating its own injected input. Mode-filtering + caching + self-shrinking are the framework practicing its own minimalism on its standing cost.

## Economic Attributes
- **Cost Tier**: low — the optimizations *reduce* a cost (input tokens) that the framework would otherwise incur on every session/turn.
- **When to Skip**: The filter is cheap and always runs. Self-shrinking is a one-time author action. Prompt-caching depends on the host supporting it; on a host without caching, per-turn injection (Tier B) costs more, which is why Tier A injects once.
- **Tradeoff**: Spends a small amount of filter logic (and authorial effort to keep the source minimal) to reduce recurring input-token cost. Sacrifices: the agent at a given intensity never sees the *other* modes' examples in context — acceptable since it cannot act on them. The "floor tax" (~3k tokens to read the skill on trivial tasks) is the residual cost the framework cannot fully eliminate but pushes onto the cached SessionStart path.
