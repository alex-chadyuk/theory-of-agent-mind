# Pattern: Off and Review Modes (Full Opt-Out and Read-Only One-Shot)

## Metadata
- **Framework**: Ponytail
- **Domain**: economic
- **Pattern Type**: automation-boundary / opt-out
- **Rigidity**: mandatory (the modes exist as discrete config states)
- **Date Cataloged**: 2026-06-15

## Source Evidence

### Primary Source
- **File**: hooks/ponytail-config.js
- **Lines**: 16-18
- **Quote**:
> const DEFAULT_MODE = 'full';
> const VALID_MODES = ['off', 'lite', 'full', 'ultra', 'review'];
> const RUNTIME_MODES = ['off', 'lite', 'full', 'ultra'];

### Additional Occurrences
- `skills/ponytail/SKILL.md:24-25`: "Off only: 'stop ponytail' / 'normal mode'." — the off-switch.
- `skills/ponytail-help/SKILL.md:55-56`: "Set `\"off\"` to disable auto-activation on session start, activate manually with `/ponytail` when wanted."
- `hooks/ponytail-instructions.js:8`: `const INDEPENDENT_MODES = new Set(['review']);` — review is treated as an independent (non-intensity) mode.
- `hooks/ponytail-instructions.js:74-76`: `if (INDEPENDENT_MODES.has(configuredMode))` returns a thin pointer to the `/ponytail-review` skill rather than the full ruleset.
- Framework report 223: "The `review` mode is a valid config/runtime mode ... but is not exposed in the user-facing intensity table ... `/ponytail-review` is a skill invocation."

## Pattern Description

Ponytail provides two boundary states outside the lite/full/ultra economy dial:

1. **off** — full opt-out. The framework imposes *zero* economization cost: no ruleset injection (beyond a possible quiet flag), no behavioral constraint, no skill-read tax. This is the user reclaiming the unconstrained baseline. It can be set transiently ("stop ponytail" / "normal mode") or as a standing default (`config.json {defaultMode: "off"}`, `PONYTAIL_DEFAULT_MODE=off`) so the framework auto-activates *nothing* and waits to be summoned by `/ponytail`.

2. **review** — a read-only, one-shot mode. Internally tracked as a mode but kept *off* the intensity axis: when active, the injection is a thin pointer ("Behavior defined by /ponytail-review skill," `ponytail-instructions.js:75`) rather than the full ruleset. It spends a one-time analytical pass (produce a delete-list) and persists no behavioral change.

Economically, off is the *zero-cost / zero-benefit* corner of the dial, and review is a *bounded one-shot spend* (analyze a diff, apply nothing) that does not commit the session to a standing posture.

## Underlying Theory

The belief: a framework that is always-on must offer a clean, cheap exit, or it becomes a tax the user cannot escape. The off mode is the framework respecting its own minimalism — if the user doesn't want the constraint, the cheapest thing is to impose nothing at all (no injection, no tax). Making off a *standing default* (not just a transient command) lets a user who wants Ponytail only occasionally pay zero cost by default and summon it on demand — the inverse of the full default.

The review mode reflects a separate insight: *analysis* and *standing behavioral mode* are different economic commitments. A user who wants a one-time over-engineering review of a diff should not have to flip their whole session into a persistent intensity level. So review is decoupled from the intensity axis — it is a bounded, applies-nothing spend that leaves the session's standing posture untouched. The thin-pointer injection (rather than the full ruleset) keeps even the *context cost* of entering review minimal.

## Mechanism

### Structure
- 5 config-valid modes; 4 runtime (intensity) modes + 1 independent (review).
- off: no constraint; transient or standing default.
- review: independent mode, thin-pointer injection, one-shot, applies nothing.

### Enforcement
- `normalizeMode` (`ponytail-config.js:20-24`) accepts only the 4 runtime modes; `normalizeConfigMode` (`:26-30`) accepts all 5 — review is config-valid but not a runtime intensity.
- `INDEPENDENT_MODES` set (`ponytail-instructions.js:8`) routes review to the thin pointer.
- off is honored by the activation hook (no full injection) and the help card.

### Variations
- off can be transient ("stop ponytail") or persistent (`defaultMode: "off"`).
- review is one-shot per invocation, not a sticky session level.

## Cross-References

### Relies On Assumptions
- An always-on framework needs a zero-cost exit to be acceptable.
- One-time analysis is a different commitment than a standing behavioral mode.
- Some users want Ponytail occasionally, not by default.

### Protected By Interceptions
- The "stop ponytail" / "normal mode" detection (`ponytail-mode-tracker.js`, per framework report) guarantees the off-switch is always reachable from a prompt.

### Composes With Patterns
- `ponytail--economic--intensity-dial-as-economy-interface.md` (off/review are the boundary states of the dial)
- `ponytail--economic--read-only-report-skills-apply-nothing.md` (review routes to the read-only review skill)
- `ponytail--economic--trust-gradient-automation-boundary.md` (off = no autonomy granted; review = analysis only)

### Instances Across Frameworks
- **PRD-Taskmaster** (`prd-taskmaster--economic--four-mode-autonomy-ladder.md`) and **Spec Kit** (`spec-kit--economic--configurable-automation-boundary.md`) offer configurable autonomy but not a clean "impose nothing" off state for an always-on constraint. Ponytail's distinctive move is the *standing-default off* (auto-activate nothing) plus a *thin-pointer review* mode decoupled from the intensity axis — minimizing even the cost of being in a non-economizing state.

### Theory Linkage
Serves the framework's self-applied minimalism: an always-on intervention must make *not using it* free, and must not force a standing behavioral commitment for a one-time analysis. Off is the zero-cost exit; review is the bounded one-shot. Both keep the framework from becoming an inescapable or over-committing tax.

## Economic Attributes
- **Cost Tier**: off = zero (no injection, no tax); review = low (a single analytical pass, applies nothing).
- **When to Skip**: Use off when the constraint isn't wanted (or as a standing default for occasional users). Use review for a one-time diff over-engineering check without committing the session to an intensity level.
- **Tradeoff**: off trades all economization benefit for zero cost — the user reclaims the unconstrained baseline. review trades a standing behavioral posture for a bounded, non-committal one-shot analysis. The thin-pointer injection for review keeps even the entry cost minimal. The risk of off is simply losing the savings; it is fully reversible via `/ponytail`.
