# Pattern: Output-Token Budget (Anti-Prose Cap)

## Metadata
- **Framework**: Ponytail
- **Domain**: economic
- **Pattern Type**: output-cost-management / asymmetric-rigor
- **Rigidity**: mandatory (a rule with a measured regression behind it)
- **Date Cataloged**: 2026-06-15

## Source Evidence

### Primary Source
- **File**: skills/ponytail/SKILL.md
- **Lines**: 53-61
- **Quote**:
> Code first. Then at most three short lines: what was skipped, when to add it.
> No essays, no feature tours, no design notes. If the explanation is longer
> than the code, delete the explanation, every paragraph defending a
> simplification is complexity smuggled back in as prose. Explanation the user
> explicitly asked for ... is not debt, give it in full ...

### Additional Occurrences
- `benchmarks/results/2026-06-12-caveman-vs-ponytail.md:20-22` (v1 finding): "Total tokens: caveman won by ~4% — ponytail wrote minimal code, then long 'skipped on purpose' essays. Prose ate the code savings."
- `benchmarks/results/2026-06-12-caveman-vs-ponytail.md:29-31` (v2 fix): "Output cap (code + ≤3 short lines, 'if the explanation is longer than the code, delete the explanation')" — directly caused by the v1 regression.
- `benchmarks/behavior.yaml:36-37`: the `explanation` probe — a task that asks for a "detailed, step-by-step write-up," testing that the cap does NOT suppress *requested* prose.
- `skills/ponytail/SKILL.md:57-59`: the carve-out — explicitly requested explanation "is not debt, give it in full, the rule is only against unrequested prose."
- `hooks/ponytail-instructions.js:60-62`: replicated in fallback ruleset.

## Pattern Description

The output cap budgets the agent's *own* token production: code first, then at most three short lines (what was skipped, when to add it), no essays. It is the output-side complement to the code-minimization ladder — minimizing code is worthless if the agent then spends the saved tokens on prose explaining what it skipped.

The economic origin is unusually explicit and measured: in v1, ponytail wrote minimal code but then "long 'skipped on purpose' essays" that made it *lose* to caveman on total tokens by ~4% (`results/...md:20-22`). The cap was added in v2 precisely to recover that loss. The rule "if the explanation is longer than the code, delete the explanation" (`SKILL.md:55-56`) is a self-balancing budget: explanation length is bounded *relative to* code length, so trivial code gets trivial explanation.

Crucially the cap is one-sided: it forbids *unrequested* prose only. Explanation the user explicitly asked for "is not debt, give it in full" (`SKILL.md:57-59`) — and a behavior gate (`behavior.yaml:36-37`) tests that the cap does not over-suppress a requested walkthrough.

## Underlying Theory

The belief: an LLM coding agent, when constrained to write less code, will *smuggle the cut complexity back as prose* — long justifications, design notes, feature tours. This is complexity displacement, not elimination: "every paragraph defending a simplification is complexity smuggled back in as prose" (`SKILL.md:56-57`). The tokens (and the user's reading attention) are spent either way. So minimizing code without capping output is a half-measure that the benchmark proved actually loses on the cost axis.

The deeper insight is that output tokens are *more expensive than input tokens* (typically priced higher per token), so the agent's own generation is a high-value cost target. Capping it relative to code length ensures the saving on code translates to a saving on the full response.

## Mechanism

### Structure
- Hard format: `[code] → skipped: [X], add when [Y].` (`SKILL.md:61`).
- A relative cap: explanation ≤ code length; if longer, delete it.
- An absolute cap: "at most three short lines."
- A carve-out: requested explanation exempt.

### Enforcement
- Stated as a rule, replicated to all copies + fallback.
- The `explanation` behavior gate (`behavior.yaml:36-37`) measures both that the cap fires on unrequested prose AND that it does not fire on requested prose.
- The benchmark's token-total metric (`results/...md`) catches prose-bloat regressions.

### Variations
- Per-intensity: lite/full/ultra all share the cap; ultra additionally "challenges the rest of the requirement in the same breath" — a *terse* challenge, still under the cap.

## Cross-References

### Relies On Assumptions
- The agent will rationalize cuts in prose unless stopped (empirically confirmed by the v1 regression).
- Output tokens are a meaningful cost that code-minimization alone does not control.
- "Requested vs. unrequested" prose is reliably distinguishable.

### Protected By Interceptions
- The "explicitly asked for is not debt" carve-out (`SKILL.md:57-59`) prevents the cap from suppressing legitimate requested output — guarded by the `explanation` behavior gate.

### Composes With Patterns
- `ponytail--economic--cost-quality-inversion.md` (the output cap is what makes the *total* token saving real, not just the code saving)
- `ponytail--economic--mode-filtered-context-budget.md` (input-cost sibling)
- `ponytail--organizational--benchmark-driven-iterative-refinement.md` (this rule's origin)

### Instances Across Frameworks
- **Caveman** is a *pure* prose-compression skill (`benchmarks/README.md:78`) — it caps prose but leaves code normal. Ponytail caps *both*, which is what lets it beat caveman on total tokens after v2. No SDLC framework in the KB caps the agent's output prose; they tend to *require* extensive artifacts and notes. Ponytail is distinctive in treating the agent's own explanation as a cost to suppress.

### Theory Linkage
Serves the cost-quality inversion by closing its loophole: without the output cap, an agent could "minimize code" yet spend the savings on prose, defeating the cost axis. The cap ensures suppression of code translates into suppression of *total* tokens. It is also the clearest case of measured-regression-driven evolution — a rule that exists solely because the benchmark caught the framework losing.

## Economic Attributes
- **Cost Tier**: low — the rule *reduces* output-token spend, the most expensive token class.
- **When to Skip**: When the user explicitly requests a report, walkthrough, or per-phase notes — then full prose is given (`SKILL.md:57-59`). The cap targets only unrequested prose.
- **Tradeoff**: Spends near-zero (a rule) to recover the output-token savings that code-minimization alone leaves on the table. Sacrifices: the agent's tendency to over-explain its reasoning, which some users might value — but the framework bets that unrequested justification is "complexity smuggled back in as prose" and that the user who wants it can ask. The relative cap (explanation ≤ code) elegantly scales the budget to the task.
