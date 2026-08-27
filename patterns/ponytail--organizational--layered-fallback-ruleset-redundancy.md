# Pattern: Layered Fallback Ruleset Redundancy

## Metadata
- **Framework**: Ponytail (v4.5.0)
- **Domain**: organizational
- **Pattern Type**: knowledge-accumulation (degraded-mode redundancy)
- **Rigidity**: mandatory
- **Date Cataloged**: 2026-06-15

## Source Evidence

### Primary Source
- **File**: hooks/ponytail-instructions.js
- **Lines**: 39-69, 80-85
- **Quote**:
> function getFallbackInstructions(mode) {
>   return 'PONYTAIL MODE ACTIVE — level: ' + mode + '\n\n' +
>     'You are a lazy senior developer. Lazy means efficient, not careless. The best code is the code never written.\n\n' +
>     ...
> }
> ...
>   try {
>     return 'PONYTAIL MODE ACTIVE — level: ' + effectiveMode + '\n\n' +
>       filterSkillBodyForMode(fs.readFileSync(SKILL_PATH, 'utf8'), effectiveMode);
>   } catch (e) {
>     return getFallbackInstructions(effectiveMode);
>   }

### Additional Occurrences
- **hooks/ponytail-instructions.js:39-69** — the fallback is a complete, hardcoded re-statement of the persona, ladder, rules, output cap, and "When NOT to be lazy" carve-out — a *third* full copy of the ruleset (after SKILL.md and AGENTS.md).
- The fallback preserves all five drift-guard invariant phrases (`'input validation at trust boundaries'`, `'ONE runnable check'`, etc. at lines 64-66), so even the degraded copy carries the load-bearing rules.
- **docs/agent-portability.md:20** — Copilot CLI has its own fallback tier: "Fallback instruction mode remains: per-project from `AGENTS.md`... or globally from `~/.copilot/copilot-instructions.md`."

## Pattern Description

The injection builder has a `try/catch`: it normally reads the live SKILL.md and filters it, but if SKILL.md is unreadable (missing, permission error, path resolution failure), it returns `getFallbackInstructions(mode)` — a **complete hardcoded copy of the ruleset baked into the JavaScript itself**. The framework therefore guarantees that *some* version of the constraint reaches the agent even when its primary runtime source can't be loaded.

This is one layer of a broader redundancy. The ruleset exists in *three* full forms (the runtime SKILL.md, the canonical compact AGENTS.md, and the hardcoded JS fallback) plus host-level fallbacks (Copilot's project/global instruction files). The fallback is deliberately *self-contained* — it imports nothing, reads no file, and is a literal string — so it cannot itself fail the way a file-read can. What the fallback includes (and omits) is itself a statement of the *minimum viable ruleset* the author considers non-negotiable (framework report:197): it keeps the persona, full ladder, core rules, output cap, and the full "When NOT to be lazy" carve-out.

## Underlying Theory

The belief is that the framework's entire value depends on the ruleset *actually reaching the agent*, so the delivery must be robust to its own infrastructure failing. A single point of failure (read SKILL.md, or nothing) would mean that a path bug, a packaging error, or a permission issue silently turns ponytail off — and because the constraint is invisible when present, its *absence* would also be invisible. The agent would just quietly revert to over-building with no error.

Layered redundancy converts a hard failure into a graceful degradation: if the rich source is unavailable, a slightly-less-rich but complete copy still binds. This mirrors the framework's own "Still active if unsure" philosophy (default toward keeping the constraint on) applied at the *infrastructure* level — the fail-safe direction is *constraint present*, never *constraint absent*. The fact that the fallback re-states the carve-outs and the invariant phrases shows the author treats the safety-floor rules as the most essential to preserve under degradation, not just the minimization rules.

## Mechanism

### Structure
```
LAYER 1 (primary): read + filter SKILL.md  →  rich, mode-filtered ruleset
    on read failure ↓
LAYER 2 (fallback): getFallbackInstructions(mode)  →  hardcoded complete ruleset (no I/O)
LAYER 3 (host-level, Copilot): AGENTS.md / ~/.copilot/copilot-instructions.md
DEGRADATION DIRECTION: always toward "constraint present", never "off"
```

### Enforcement
- Structural `try/catch` in the shared builder — every injection point inherits the fallback because they all call `getPonytailInstructions`.
- The fallback is a literal string with no dependencies, so it is itself failure-proof (nothing to read).
- The drift-guard's invariant check ensures the load-bearing phrases that the fallback also contains stay consistent with the source.

### Variations
- **Builder-level fallback** (Layer 2): the hardcoded JS ruleset on SKILL.md read failure.
- **Host-level fallback** (Layer 3): Copilot's instruction-file fallback when the full plugin path isn't available.
- **Default-mode fallback**: `getDefaultMode()` falls through to `full` when env/config are absent — the same fail-toward-constraint logic for *mode* rather than *content*.

## Cross-References

### Relies On Assumptions
- The ruleset reaching the agent is the framework's entire value; its delivery must survive infrastructure failure.
- A silently-absent constraint is the worst failure (invisible reversion to over-building).
- A self-contained hardcoded copy cannot fail the way a file-read can.

### Protected By Interceptions
- This pattern *is* itself an interception layer (framework report:215: "the fallback ruleset is itself an interception layer... guarantees a degraded-but-present constraint even when the runtime source is unreadable").

### Composes With Patterns
- `ponytail--organizational--shared-context-injection-builder` (the builder whose catch branch this is)
- `ponytail--organizational--drift-guard-invariant-canary` (keeps the fallback's invariant phrases aligned)
- `ponytail--cognitive--default-to-constraint-under-uncertainty` (the same fail-toward-constraint philosophy, here at the infra layer)

### Instances Across Frameworks
- Few KB frameworks ship a *hardcoded degraded copy* of their own ruleset as a read-failure fallback; most assume their artifact files are present. This redundancy is distinctive to ponytail's "the constraint must never silently vanish" stance.
- **ai-sdlc** has fail-closed gates (refuse on missing context) — the *opposite* failure direction: ai-sdlc halts on missing input, ponytail degrades-but-continues. The contrast reflects ponytail being a soft behavioral constraint (better-on than off) vs ai-sdlc being a hard governance gate (better-stopped than wrong).

### Theory Linkage
Serves a **graceful-degradation / availability theory**: an invisible behavioral constraint must fail toward *present-but-degraded* rather than *silently-absent*, because absence is undetectable. It is the infrastructure-level expression of the framework's "still active if unsure" persistence philosophy.

## Economic Attributes
- **Cost Tier**: low — the fallback is a static string; it only executes on the rare read failure.
- **When to Skip**: never — the redundancy costs nothing in the common path (the `try` succeeds) and only activates on failure.
- **Tradeoff**: gains delivery robustness and a documented minimum-viable ruleset at the cost of maintaining a third copy of the rules (mitigated by the drift-guard keeping the invariants aligned).
