# Pattern: Intensity Dial (Single-Axis Behavioral Gain Control)

## Metadata
- **Framework**: Ponytail (v4.5.0)
- **Domain**: cognitive
- **Pattern Type**: goal-reasoning (parameterized constraint strength)
- **Rigidity**: strongly-recommended
- **Date Cataloged**: 2026-06-15

## Source Evidence

### Primary Source
- **File**: skills/ponytail/SKILL.md
- **Lines**: 63-74
- **Quote**:
> ## Intensity
>
> | Level | What change |
> |-------|------------|
> | **lite** | Build what's asked, but name the lazier alternative in one line. User picks. |
> | **full** | The ladder enforced. Stdlib and native first. Shortest diff, shortest explanation. Default. |
> | **ultra** | YAGNI extremist. Deletion before addition. Ship the one-liner and challenge the rest of the requirement in the same breath. |

### Additional Occurrences
- **SKILL.md:71-74** — one worked example ("Add a cache...") rendered at all three levels, showing the *same* decision dialed to three strengths (lite: "Done, cache added. FYI..."; full: "`@lru_cache(maxsize=1000)`..."; ultra: "No cache until a profiler says so.").
- **hooks/ponytail-config.js:17-18** — `VALID_MODES = ['off','lite','full','ultra','review']`; `RUNTIME_MODES = ['off','lite','full','ultra']` — the dial is the runtime axis, `off` is its zero.
- **hooks/ponytail-instructions.js:11-37** — `filterSkillBodyForMode` injects only the active level's table row and example, so the dial setting changes *which* text the agent sees.
- **skills/ponytail-help/SKILL.md:14-22** — the levels table presented as the user-facing control surface.

## Pattern Description

The constraint's *strength* is a single tunable parameter — `lite < full < ultra` (with `off` as zero) — that scales how aggressively the same underlying ladder binds, without changing the ladder itself. It is a gain knob: at `lite` the agent builds what's asked and merely *names* the lazier alternative (user decides); at `full` the ladder is *enforced* (the default); at `ultra` the agent becomes a "YAGNI extremist" who challenges the requirement before building. The same cognitive procedure runs at every setting — only the bindingness varies.

This is a deliberate reduction of a multi-dimensional preference ("how much should I simplify? how proactive should I be about deletion? should I question requirements?") to *one* ordered axis. The worked cache example makes the single-axis design legible: one decision, three intensities, monotonically more aggressive. The dial is also a *context-budget* mechanism — `filterSkillBodyForMode` injects only the active level's specifics, so dialing the constraint also dials the injected ruleset's size.

## Underlying Theory

The belief is that the *right amount* of simplification is **user- and context-dependent**, and that a single fixed constraint strength would be wrong for some users (too aggressive for someone who wants the full build; too timid for someone who wants extremist minimalism). Rather than expose many independent toggles (which would be over-engineering — config for things that rarely change, contradicting the framework's own rules), ponytail collapses the preference into one ordered scalar the user can set once.

The single-axis design is itself a ponytail-minimal choice: the README FAQ "Does it need a config? No." signals resistance to configuration surface, so the *one* knob that does exist is deliberately the only one. The ordering (lite→full→ultra) encodes that the dimensions of "aggression" are correlated — a user who wants more deletion also wants more requirement-challenging — so they can be co-varied on a single axis without loss. This amplifies user control over the constraint while keeping the control surface minimal, and it lets the agent reason about its mandate as a single resolved level rather than a matrix of independent settings.

## Mechanism

### Structure
```
axis: off < lite < full < ultra   (monotonic aggression)
resolution: env PONYTAIL_DEFAULT_MODE > config defaultMode > full
within session: /ponytail <level> overrides, persists to flag, until changed/session-end
effect at each level (SAME ladder, scaled bindingness):
    lite  → build asked; name lazier alt; user picks         (advisory)
    full  → ladder enforced; shortest diff + explanation     (default, prescriptive)
    ultra → deletion before addition; challenge requirement  (extremist)
injection: filterSkillBodyForMode shows only the active level's row + example
```

### Enforcement
- The level is persisted (flag file / session entry) and consumed by the injection builder, which filters the ruleset to that level.
- The dial is "strongly-recommended" not "mandatory" because the *default* (`full`) is what binds unless the user changes it — the dial's existence is structural, but using non-default settings is the user's choice.

### Variations
- **lite** is qualitatively different: it inverts ship-and-question into *name-and-let-user-pick* (advisory rather than prescriptive). full/ultra are prescriptive at increasing strength.
- **off** is the zero (no constraint); **review** is a separate "independent mode" (a skill invocation), explicitly *not* on the intensity axis (framework report:223).

## Cross-References

### Relies On Assumptions
- The right simplification strength is user/context-dependent, not universal.
- The dimensions of "aggression" are correlated enough to collapse onto one axis.
- Minimizing configuration surface (one knob) is better than exposing many toggles.

### Protected By Interceptions
- The "When NOT to be lazy" carve-out (SKILL.md:76-92) applies at *every* level — even `ultra` cannot dial away safety/validation, so the gain knob has a floor.

### Composes With Patterns
- `ponytail--cognitive--elimination-ladder-first-match-search` (the procedure the dial scales)
- `ponytail--behavioral--ship-and-question-in-one-response` (its lite/full/ultra variants are the dial in action)
- `ponytail--organizational--mode-flag-file-state-machine` (persists the dial setting)
- `ponytail--organizational--shared-context-injection-builder` (filters injection by dial setting)

### Instances Across Frameworks
- **open-spec** `open-spec--cognitive--calibrated-severity-selection.md` — calibrating intensity of response; ponytail's is a user-set global dial rather than a per-finding calibration.
- Most KB frameworks have fixed-strength rules (a gate either applies or doesn't); ponytail's user-tunable single-axis strength is distinctive — closer to a "temperature" for behavioral aggression.

### Theory Linkage
Serves the **economy-of-output theory** with a user-sovereignty qualifier: the *amount* of economy is the user's to set, but the *direction* (toward less) is fixed. Also serves a **minimal-configuration theory** (collapse preferences to one axis rather than expose a config matrix) — itself an application of the framework's anti-over-engineering stance to its own control surface.

## Economic Attributes
- **Cost Tier**: low — one resolved scalar; filtering the injected text to the active level *reduces* injection cost.
- **When to Skip**: the default (`full`) is used if the user never touches the dial; `off` disables.
- **Tradeoff**: gains user-tunable constraint strength with a minimal control surface; sacrifices fine-grained independent control of the constraint's dimensions (by design — they are co-varied on one axis).
