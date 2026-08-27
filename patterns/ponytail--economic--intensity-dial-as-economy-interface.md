# Pattern: Intensity Dial as the User's Economy Interface (lite/full/ultra)

## Metadata
- **Framework**: Ponytail
- **Domain**: economic
- **Pattern Type**: cost-quality-tradeoff / autonomy-dial
- **Rigidity**: mandatory (the dial exists; choosing a level is the user's only knob)
- **Date Cataloged**: 2026-06-15

## Source Evidence

### Primary Source
- **File**: skills/ponytail/SKILL.md
- **Lines**: 64-74
- **Quote**:
> | Level | What change |
> | **lite** | Build what's asked, but name the lazier alternative in one line. User picks. |
> | **full** | The ladder enforced. Stdlib and native first. Shortest diff, shortest explanation. Default. |
> | **ultra** | YAGNI extremist. Deletion before addition. Ship the one-liner and challenge the rest of the requirement in the same breath. |
> Example: "Add a cache for these API responses."
> - lite: "Done, cache added. FYI: `functools.lru_cache` covers this in one line if you'd rather not own a cache class."
> - full: "`@lru_cache(maxsize=1000)` on the fetch function. Skipped custom cache class, add when lru_cache measurably falls short."
> - ultra: "No cache until a profiler says so. ..."

### Additional Occurrences
- `skills/ponytail/SKILL.md:25-26`: "Default: **full**. Switch: `/ponytail lite|full|ultra`."
- `skills/ponytail-help/SKILL.md:16-21`: the level table restated for the user.
- `hooks/ponytail-config.js:16-18`: `DEFAULT_MODE = 'full'`; `RUNTIME_MODES = ['off', 'lite', 'full', 'ultra']` — the dial is a 4-position (plus `review`) state machine.
- `hooks/ponytail-config.js:58-78`: resolution order — env var > config file > 'full'. The dial has a persistent default.

## Pattern Description

Ponytail exposes exactly one economic control surface to the user: the intensity level. It is a single-axis "aggressiveness of economization" dial with three (plus off) detents:

- **lite** — minimum aggressiveness: the agent builds what was asked and only *names* the cheaper alternative in one line; the human makes the cost decision.
- **full** (default) — the ladder is enforced; the agent applies the cheapest-that-works rung and surfaces what it skipped.
- **ultra** — maximum aggressiveness: the agent defaults to *not building*, deletes before adding, and challenges whether the requirement should exist at all.

Unlike the multi-knob economy interfaces of other frameworks (BMAD's separate model/ceremony/review dials; PRD-Taskmaster's autonomy + template + concurrency knobs), Ponytail collapses all of cost-quality, autonomy, and verification-aggressiveness into this *one* dial. Turning it up spends less (less code, less cost, less latency) and grants the agent more autonomy to economize on the user's behalf; turning it down spends more but keeps the human in the cost loop.

## Underlying Theory

The belief: the user knows how much they trust the agent to economize *on a given codebase* better than the framework does, but should not be burdened with many separate knobs. A single dial that conflates "how hard to cut" with "how much autonomy to grant the cutter" is the minimal viable economy interface — itself an application of Ponytail's own minimalism to its configuration surface ("Does it need a config file? No," `README.md:179-180`).

The dial also encodes a *trust gradient* that doubles as an autonomy gradient (see the automation-boundary entry): at lite the human is the decision-maker and the agent is advisory; at ultra the agent is authorized to unilaterally not-build and to argue back. The economic content is that each step up moves cost decisions from the human (expensive attention) to the agent (cheap tokens), and moves output down.

## Mechanism

### Structure
A 4-state (off / lite / full / ultra) + 1-independent (review) finite state machine, persisted in a flag file, defaulting to `full`. The same cache example is shown at all three levels (`SKILL.md:71-74`) so the dial's economic effect is concrete: lite owns a cache class, full uses a one-line stdlib decorator, ultra ships *no* cache.

### Enforcement
- `ponytail-mode-tracker.js` parses `/ponytail <level>` from each prompt and updates the flag file.
- The injected ruleset is *filtered to the active level* (`ponytail-instructions.js:11-37`), so only the active detent's specifics load — the dial setting controls the context budget too (see `ponytail--economic--mode-filtered-context-budget.md`).
- Level persists until changed or session end (`SKILL.md:97-98`).

### Variations
- **off**: full opt-out — no economization at all (see `ponytail--economic--off-and-review-opt-out-modes.md`).
- **review**: an independent read-only mode, not on the intensity axis (`ponytail-config.js:17`, treated separately in `ponytail-instructions.js:8`).
- The default can be pinned per-environment (env var) or per-machine (config file), so a user can set their standing economy posture once (`ponytail-help/SKILL.md:43-58`).

## Cross-References

### Relies On Assumptions
- Users can meaningfully choose an aggressiveness level for a codebase.
- One dial is sufficient — cost, autonomy, and verification-aggressiveness can be co-controlled without separate knobs.
- A strong instruction-follower will actually change behavior across the three levels.

### Protected By Interceptions
- "When NOT to be lazy" (`SKILL.md:76-92`) applies at *all* levels, so even ultra cannot cut safety — the dial bounds aggressiveness within a quality floor.
- "User insists → build it" (`SKILL.md:80-81`) lets the human override the dial per-decision.

### Composes With Patterns
- `ponytail--economic--trust-gradient-automation-boundary.md` (the dial IS the autonomy boundary)
- `ponytail--economic--mode-filtered-context-budget.md` (the dial controls injected context)
- `ponytail--economic--cost-quality-inversion.md` (each level slides along the inversion)

### Instances Across Frameworks
- **BMAD** uses *multiple* separate dials (model tier, ceremony level, review depth). **PRD-Taskmaster** has a 4-mode autonomy ladder + template choice. **Spec Kit** has a configurable automation boundary + optional layers. Ponytail is distinctive in collapsing the entire economy interface into *one* three-position dial — consistent with its own minimalism.

### Theory Linkage
Serves the suppression theory: the dial is how the user tells the agent *how much* to suppress. It also reflects the "one config knob, no config file" minimalism the framework practices on itself.

## Economic Attributes
- **Cost Tier**: variable — lite is highest-cost (builds what's asked), full is medium, ultra is lowest (defaults to not building).
- **When to Skip**: Set to `off` to disable entirely (high-cost, no economization). Use `lite` when the agent's judgment about a specific codebase is untrusted and the human wants the cost decision. Use `ultra` on a codebase that has "wronged you personally" (`README.md:142`) — i.e., known to be bloated.
- **Tradeoff**: Each step up the dial trades human cost-control (expensive attention spent approving cuts) for agent autonomy (cheap tokens making cuts) and reduces output. Stepping down recovers human oversight at the cost of more code/tokens/latency. The single-dial design trades fine-grained control (you cannot separately tune model/review/ceremony) for radical simplicity.
