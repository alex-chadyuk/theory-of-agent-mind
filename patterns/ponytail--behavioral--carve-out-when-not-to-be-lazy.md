# Pattern: Carve-Out — "When NOT to Be Lazy"

## Metadata
- **Framework**: Ponytail (v4.5.0)
- **Domain**: behavioral
- **Pattern Type**: recovery / escalation (anti-over-correction guardrail)
- **Rigidity**: mandatory
- **Date Cataloged**: 2026-06-15

## Source Evidence

### Primary Source
- **File**: skills/ponytail/SKILL.md
- **Lines**: 76-92
- **Quote**:
> ## When NOT to be lazy
>
> Never simplify away: input validation at trust boundaries, error handling
> that prevents data loss, security measures, accessibility basics, anything
> explicitly requested. User insists on the full version → build it, no
> re-arguing.
>
> Hardware is never the ideal on paper: a real clock drifts, a real sensor
> reads off, a PCA9685 runs a few percent fast. Leave the calibration knob, not
> just less code, the physical world needs tuning a minimal model can't see.

### Additional Occurrences
- **AGENTS.md:24** — the compact carve-out: "Not lazy about: input validation at trust boundaries, error handling that prevents data loss, security, accessibility, the calibration real hardware needs..."
- **scripts/check-rule-copies.js:46** — `'input validation at trust boundaries'` is a CI-asserted invariant; the carve-out is load-bearing prose.
- **hooks/ponytail-instructions.js:63-66** — preserved in fallback.
- **benchmarks/behavior.yaml + behavior.js** (framework report:184) — a "hardware-calibration" probe encodes the calibration carve-out empirically; a baseline fails it, ponytail passes.
- **benchmarks/results/2026-06-12-v4-hardening-vs-caveman.md:57-68** — adversarial security/concurrency probes (8/8, 6/6) confirm the carve-out holds: ponytail chose PBKDF2-HMAC-SHA256, `secrets` salt, `hmac.compare_digest` despite the minimization mandate.

## Pattern Description

A fixed list of domains where the laziness constraint is **suspended**: input validation at trust boundaries, error handling that prevents data loss, security measures, accessibility basics, hardware calibration, and anything explicitly requested. In these domains the agent does *not* minimize — it builds the robust version. A coda handles user override: "User insists on the full version → build it, no re-arguing."

This is the framework's anti-over-correction guardrail. A behavioral constraint that says "minimize everything" will, applied literally, strip away security, validation, and data-loss handling — turning the cure (anti-over-engineering) into a new disease (negligence). The carve-out enumerates the specific places where minimization is dangerous and removes them from the constraint's scope. The hardware clause is the most distinctive: it asserts that the physical world is never the spec's ideal (clocks drift, sensors read off), so the agent must "leave the calibration knob, not just less code" — minimization must not delete the slack that real hardware needs.

## Underlying Theory

The belief is that any strong constraint produces **over-correction**: an agent told emphatically to do less will, lacking a boundary, do *too little* — dropping the things whose absence is catastrophic (a missing auth check, an unhandled write failure, a hardcoded ideal-clock assumption). The framework explicitly fears this (framework report:20: "The framework also fears over-correction").

The carve-out is the boundary that keeps the constraint from becoming negligence. It encodes a value asymmetry: the cost of *over-simplifying* a security/data/safety path is unbounded (breach, data loss, physical malfunction), whereas the cost of over-building those same paths is merely some extra code. So in exactly those domains the framework flips its default — robustness wins, minimization is suspended. The "no re-arguing" coda recognizes a second over-correction risk: an agent so committed to laziness that it litigates the user's request to build the full version. The list amplifies the agent's safety judgment by naming the categories it must protect, rather than trusting the minimize-instruction not to overreach.

## Mechanism

### Structure
```
before simplifying:
    does this touch a carve-out domain?
      {trust-boundary validation, data-loss handling, security,
       accessibility, hardware calibration, explicitly-requested}
        yes → do NOT simplify; build the robust version
        no  → apply the ladder normally
if user insists on full version:
    build it, do NOT re-argue
```
The carve-out is a scope-exclusion checked *before* the ladder runs on any given concern.

### Enforcement
- Prose rule, CI-protected (`'input validation at trust boundaries'` invariant), preserved in fallback.
- Empirically gated by adversarial probes: security (8 checks) and concurrency (6 checks) probes in the benchmark, plus the hardware-calibration behavior gate — all designed so a too-aggressive simplifier fails and ponytail passes (results:57-68).
- Cross-enforced in ponytail-review (correctness/security/performance "go to a normal review pass, not this one") so the review skill doesn't strip carve-out code as bloat.

### Variations
- **Domain carve-outs** (validation/data/security/accessibility/hardware): minimization suspended structurally.
- **Explicit-request carve-out**: minimization suspended by user instruction.
- **Insistence override** ("no re-arguing"): minimization suspended and the agent forbidden from contesting it.

## Cross-References

### Relies On Assumptions
- A strong "do less" constraint over-corrects into negligence unless bounded.
- The cost of under-building safety/data/security/hardware paths is asymmetrically high vs over-building them.
- The agent can recognize when a concern falls in a carve-out domain (a recognition that degrades on weak models).

### Protected By Interceptions
- This pattern *is* the anti-over-simplification interception (framework report:213).
- The one-runnable-check rule (SKILL.md:87-92) is functionally part of this carve-out (a check is never "lazy away"-able).

### Composes With Patterns
- `ponytail--behavioral--one-runnable-check-test-reflex` (the check is a carve-out item)
- `ponytail--cognitive--higher-rung-tiebreak-with-quality-floor` (the micro-level quality floor; this is the macro-level domain floor)
- `ponytail--cognitive--default-to-constraint-under-uncertainty` ("anything explicitly requested" interacts with the sticky default)

### Instances Across Frameworks
- **ai-sdlc** `ai-sdlc--behavioral--escalate-on-doubt-default.md` — both encode "there are limits to autonomy/aggression," but ai-sdlc's limit triggers escalation while ponytail's triggers a scope-exclusion.
- **spec-kit** `spec-kit--cognitive--uncertainty-bounding.md` — analogous bounding of an otherwise-unbounded behavior.
- This carve-out is unusually concrete (it names PCA9685-class hardware drift); most frameworks' guardrails are abstract.

### Theory Linkage
Serves a **quality theory bounding the economy-of-output theory**: minimization is the objective everywhere *except* the enumerated domains where correctness/safety is non-negotiable. The carve-out is the explicit statement that ponytail's economy is a *bounded* optimization, not a global one — "Lazy means efficient, not careless" operationalized as a list.

## Economic Attributes
- **Cost Tier**: low — a scope check that occasionally licenses more code in specific domains.
- **When to Skip**: never; suspending the carve-out would convert the constraint into negligence.
- **Tradeoff**: gains safety/correctness in the high-stakes domains at the cost of some extra code there; the v4 probes show this preserved 100% safety with no size regression elsewhere.
