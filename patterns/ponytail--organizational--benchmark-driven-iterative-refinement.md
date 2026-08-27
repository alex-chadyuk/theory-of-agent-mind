# Pattern: Benchmark-Driven Iterative Refinement (Rules Earn Their Place)

## Metadata
- **Framework**: Ponytail (v4.5.0)
- **Domain**: organizational
- **Pattern Type**: iterative-refinement (measure → diagnose → add rule → re-measure)
- **Rigidity**: emergent
- **Date Cataloged**: 2026-06-15

## Source Evidence

### Primary Source
- **File**: benchmarks/results/2026-06-12-caveman-vs-ponytail.md
- **Lines**: 29-32
- **Quote**:
> ## Ponytail v2 (after fixes)
>
> v2 changes: Output cap (code + ≤3 short lines, "if the explanation is longer
> than the code, delete the explanation"), ladder-is-a-reflex clause
> (anti-deliberation), ship-and-question rule (never stall on "do you need X?").

### Additional Occurrences
- **benchmarks/results/2026-06-12-caveman-vs-ponytail.md:18-24** — the v1 *findings* (prose ate savings; deliberation latency) that *caused* the v2 rules; each rule traces to a measured regression.
- **benchmarks/results/2026-06-12-caveman-vs-ponytail.md:42-44** — v3 change (skill file compressed 115→95 lines) driven by per-invocation read cost.
- **benchmarks/results/2026-06-12-v4-hardening-vs-caveman.md:15-25** — v4 hardening adds the test reflex, ceiling comments, robust-variant rule — each tied to a hardening-brief gap (acceptance criteria §5.6 at lines 74-92 verify them).
- **benchmarks/results/2026-06-12-v4-hardening-vs-caveman.md:116-125** — the candid *residual* note: "A's spike stats still use observed-hours-only... The 5.3 rule softened but did not eliminate the naive-algorithm tendency."
- **benchmarks/results/2026-06-15-llama3.2-local.md** — a documented *negative* result (the skill does not transfer to a 3.2B model).

## Pattern Description

Ponytail's rules are not asserted once and frozen; they are produced by a **measure → diagnose → add-rule → re-measure** loop run against a benchmark harness. Each successive ruleset version traces to a specific *measured regression* and was added to fix it:

- **v1 → v2**: the benchmark showed ponytail wrote minimal code but *lost on total tokens* (long skip-essays) and *lost on latency* (over-deliberation). Diagnosis produced three new rules: the output cap, the reflex-not-research clause, and ship-and-question.
- **v2 → v3**: the skill file was itself too long (read/injection cost), so it was compressed 115→95 lines "same substance."
- **v3 → v4 hardening**: a hardening brief surfaced safety gaps (only 1/4 arms shipped a test); produced the test reflex, ceiling comments, and the robust-variant rule, then re-verified with adversarial probes.

The loop is **empirical and honest**: it records residuals (the robust-variant rule "softened but did not eliminate" the naive-algorithm tendency) and a flat-out negative result (no transfer to llama3.2). Rules earn their place by closing a measured gap; the framework's own evolution is documented as data rather than asserted as design.

## Underlying Theory

The belief is that a behavioral constraint's *actual* effect on an LLM is not predictable from the prompt text — it must be measured, because LLMs respond to instructions in non-obvious ways. The v1 result is the proof: a reasonable-looking minimization prompt produced a *latency regression* (the agent over-deliberated about what not to build) that no amount of armchair reasoning would have predicted. Only the benchmark surfaced it.

So the framework treats its own ruleset as a hypothesis to be tested against the disease it claims to cure. Each rule is a patch for an observed pathology, and the harness (LOC gate, correctness gate, behavior probes, token/latency telemetry) is the instrument that detects whether a patch worked and whether it introduced new bloat. This amplifies trustworthiness: the rules carry a documented provenance ("added in v2 because of regression X"), and the candid residual/negative-result notes signal that the loop is genuinely evidential rather than self-congratulatory. The llama3.2 negative result encodes the loop's most important finding — the framework's effect is *conditional on host capability*, an assumption the loop made visible rather than hid.

## Mechanism

### Structure
```
loop:
    run benchmark (N tasks × arms × models; LOC + correctness + behavior + token/latency)
    diagnose regressions and gaps from the data
    add/modify a minimal rule targeting the specific finding
    propagate the rule to SKILL.md + AGENTS.md + 5 copies + fallback + review guard
    re-run benchmark; verify the fix held and caused no new bloat
    record residuals and negative results honestly
```

### Enforcement
- The harness is real and re-runnable: `benchmarks/promptfooconfig.yaml` (3 arms × 3 models × 5 tasks), `behavior.yaml`/`behavior.js` (3 behavior probes), `correctness.js`, `loc.js`, plus `benchmark-local.py` for local models.
- Behavior graders are themselves unit-tested (`tests/behavior.test.js`) so the eval is trustworthy without an API key (framework report:184).
- v4 rule additions were propagated to *all* copies "Applied to SKILL.md, all five cross-agent rule copies, the hook fallback, and a guard line in ponytail-review" (results:25) — the refinement loop feeds the single-source/drift-guard machinery.

### Variations
- **Prose/latency iterations** (v1→v2→v3): tuning the *cost* axis (tokens, wall time, file size).
- **Hardening iteration** (v4): tuning the *safety/correctness* axis (test reflex, robust variant) via adversarial probes.
- **Transfer testing** (llama3.2): tuning the *applicability* axis (does it work on a weaker model?).

## Cross-References

### Relies On Assumptions
- An LLM's response to a constraint prompt is not predictable from the text; it must be measured.
- A minimal rule patch can fix a specific measured pathology without causing new bloat (verified by re-measurement).
- The benchmark probes validly capture the failure modes the framework cares about.

### Protected By Interceptions
- The correctness/LOC/behavior gates intercept a rule change that would regress safety or balloon output.

### Composes With Patterns
- `ponytail--cognitive--reflex-not-research-bounded-deliberation` (produced by the v1→v2 latency finding)
- `ponytail--behavioral--code-first-explanation-capped-output` (produced by the v1→v2 prose-bloat finding)
- `ponytail--behavioral--one-runnable-check-test-reflex` (produced by the v4 test-gap finding)
- `ponytail--cognitive--higher-rung-tiebreak-with-quality-floor` (the v4 robust-variant rule, with its documented residual)

### Instances Across Frameworks
- Most KB frameworks assert their rules from first principles; ponytail is distinctive in deriving them from a re-runnable benchmark and documenting the provenance, residuals, and a negative result.
- **get-shit-done** `get-shit-done--cognitive--quality-degradation-awareness.md` — awareness that interventions can backfire; ponytail *measures* the backfire.

### Theory Linkage
Serves an **empirical-calibration theory**: a prompt-engineering artifact's true behavior is an empirical question about a specific model, so the artifact should be developed like an experiment (hypothesis → measurement → revision) rather than asserted. The negative-result honesty (llama3.2) makes the framework's host-capability assumption falsifiable and explicit.

## Economic Attributes
- **Cost Tier**: medium — running multi-model, multi-task benchmarks costs API tokens and time (`.env.example` carries `ANTHROPIC_API_KEY`).
- **When to Skip**: this is a *development-time* process, not a runtime one; users never pay it. It is "skipped" simply by not re-benchmarking between releases.
- **Tradeoff**: gains empirically-grounded, provenance-documented rules at the cost of a real benchmarking apparatus and the discipline to record negative results.
