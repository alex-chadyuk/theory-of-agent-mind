# Theory: Quality Is Outcome-Correctness, Defined and Re-Proven by a Published Benchmark

## Metadata
- **Framework**: Ponytail
- **Theory Type**: quality-theory
- **Spectrum Position**: strongly outcome-correct — and uniquely *measured*: the benchmark is not evidence *about* the quality definition, the benchmark *is* the quality definition
- **Date Extracted**: 2026-06-15

## The Theory

Ponytail defines "done" as the fewest lines that pass correctness and safety probes — and it operationalizes that definition as a literal, runnable, published benchmark. Where most outcome-correct frameworks *assert* that their output is good and gesture at functional tests, Ponytail *measures* on every axis it claims to optimize (LOC, USD, latency) and *re-measures* whenever a rule changes. The benchmark is the framework's epistemology: every behavioral rule in SKILL.md exists because a measured regression surfaced a gap (prose bloat → output cap; deliberation latency → reflex clause; missing tests → one-runnable-check; naive algorithms → edge-case-correct tie-break). Quality is not "did you follow the right process" (Ponytail has almost no process) — it is "did the artifact come out smaller *and* still pass the correctness gate *and* still pass the adversarial safety probes." The framework carries the lightest possible *process* floor — exactly one runnable check for non-trivial logic, "YAGNI applies to tests too" — and invests its entire verification budget in two outcome instruments: the paired LOC+correctness benchmark that proves "less code ≠ broken code," and the behavior/adversarial probes that prove the cutting never breached the safety floor. Quality is the delta the benchmark measures, and the framework re-earns that delta on every release.

## Spectrum Positioning

### The Spectrum
- `process-correct` (followed the right steps — TDD, gates, reviews) ←——————→ `outcome-correct` (produced the right result — functional tests, goal-backward verification, measured deltas)

### This Framework's Position

Strongly outcome-correct, and distinctively *measured rather than asserted*. Ponytail has no process to be correct about — no pipeline, no gates, no review stages on user code. Its definition of done is an *outcome*: fewest lines that still execute correctly and survive the safety probes.

Evidence:

1. **The benchmark is the quality definition, not a quality claim.** `cost-quality-inversion` documents the two-metric proof: `loc.js` (size) and `correctness.js` (functional execution) measured on the *same generated artifact*, so the thesis "less code ≠ broken code" is proven by execution, not assertion. "A broken one-liner that scores great on LOC will fail on correctness."

2. **It is published, reproducible, and re-run on every rule change.** `published-benchmark-as-economic-evidence` — the only framework in the KB that ships head-to-head, multi-model, reproducible benchmarks (`npx promptfoo eval`). The benchmark is "the framework's substitute for a theory of agency — it lets observed cost deltas, not intuition, drive the ruleset."

3. **A minimal but non-zero process floor: exactly one runnable check.** `one-runnable-check-is-the-quality-gate` operationalizes "done": non-trivial logic ships exactly one framework-free check, trivial one-liners ship none ("YAGNI applies to tests too"). This is the only *process* requirement, and it is calibrated by measurement (added in v4 after the benchmark showed checks shipped only 1/4 of the time).

4. **The quality *floors* are outcome guards on the economizing.** `edge-case-correct-tiebreak-quality-floor` ("two same-size options → take the edge-case-correct one") and the one-runnable-check are the lower bounds that keep the cost-quality inversion honest. They define where cutting stops being free and starts trading quality away.

5. **Candid negative results are treated as first-class quality data.** The benchmark publishes a *failure* (llama3.2 non-transfer) and a *residual* (task-A naive spike stats persisting despite the robust-variant rule). An asserting framework would hide these; a measuring one reports them.

### What the Opposite Would Look Like

A process-correct framework (Superpowers) would define quality as faithful execution of a prescribed process — TDD Iron Law, two-stage review with mandated ordering, verify-before-claim — and would punish process violations more harshly than outcome failures (delete-and-restart). It would not publish a LOC benchmark because size is not its quality axis; "done" would mean "all gates passed," not "smallest artifact that executes." It would have no notion that *fewer lines* could be a quality *improvement* — quality would be orthogonal to size. Ponytail inverts this: it has almost no process to violate, and its single quality question is an outcome measured on the artifact itself.

## Evidence

### Assumptions Explained

- **[ponytail--development-workflow--one-runnable-check-is-the-quality-gate](../assumptions/ponytail--development-workflow--one-runnable-check-is-the-quality-gate.md)** — "Done" is operationalized: one runnable check is both *necessary* (code without it is "unfinished") and *sufficient* (no suites, no fixtures). The minimal process floor on an otherwise outcome-defined quality.
- **[ponytail--development-workflow--code-first-deliverable](../assumptions/ponytail--development-workflow--code-first-deliverable.md)** — The deliverable is the artifact, not a documentary trail; quality is judged on the code, not on process evidence.
- **[ponytail--user-interaction--user-wants-less-code](../assumptions/ponytail--user-interaction--user-wants-less-code.md)** — "Lower is better" on every reported metric (LOC/deps/files/tokens) — the outcome axis the benchmark scores.

### Patterns Explained

- **[ponytail--economic--cost-quality-inversion](../patterns/ponytail--economic--cost-quality-inversion.md)** — The keystone: for the over-building regime, cost and quality co-move, proven by the paired LOC+correctness benchmark. Quality is not traded against size; the two-metric proof is the quality definition.
- **[ponytail--economic--published-benchmark-as-economic-evidence](../patterns/ponytail--economic--published-benchmark-as-economic-evidence.md)** — The apparatus: 3 arms × 3 models × 5 tasks, reproducible, with negative results published. The benchmark IS the epistemology.
- **[ponytail--economic--one-runnable-check-verification-floor](../patterns/ponytail--economic--one-runnable-check-verification-floor.md)** — The minimum non-zero verification spend: "spend to the knee of the verification curve and stop."
- **[ponytail--economic--edge-case-correct-tiebreak-quality-floor](../patterns/ponytail--economic--edge-case-correct-tiebreak-quality-floor.md)** — A zero-cost quality floor: when size is tied, correctness is mandatory.
- **[ponytail--economic--self-qa-investment](../patterns/ponytail--economic--self-qa-investment.md)** — The framework's heavy spend on QA-ing its *own* ruleset (drift-guard + unit-tested graders), so the quality apparatus is itself trustworthy.

### Interceptions Explained

- **[ponytail--behavioral-guardrail--lazy-code-without-check-is-unfinished](../interceptions/ponytail--behavioral-guardrail--lazy-code-without-check-is-unfinished.md)** — Intercepts the over-correction that drops the test; the floor of "done."
- **[ponytail--behavioral-guardrail--edge-case-correct-not-flimsier-algorithm](../interceptions/ponytail--behavioral-guardrail--edge-case-correct-not-flimsier-algorithm.md)** — Intercepts the perverse incentive toward flimsy-but-short code.
- **[ponytail--behavioral-guardrail--review-never-flag-minimal-check-as-bloat](../interceptions/ponytail--behavioral-guardrail--review-never-flag-minimal-check-as-bloat.md)** — Protects the quality floor from the framework's own deletion pressure.

## Explanatory Power

### What This Theory Predicts

1. **The framework should publish reproducible outcome metrics**, not assert them — and re-run them on rule changes.
2. **There should be almost no process requirements**, because quality is outcome-defined; the one process floor (a runnable check) should be the minimal viable one.
3. **Quality floors should be outcome guards on the cost-cutting**, not independent process steps — they should activate only where cutting threatens correctness.
4. **Negative results should be published**, because a measuring framework cannot selectively report.
5. **The framework should spend disproportionately on verifying its own measurement apparatus** (graders, drift-guard), because the benchmark's credibility is the quality theory's credibility.

### Predictions Confirmed

- `npx promptfoo eval` is published; README numbers are kept synced to the latest dataset; rules trace to measured regressions (`published-benchmark-as-economic-evidence`).
- The only process floor is the one runnable check; "YAGNI applies to tests too" (`one-runnable-check-verification-floor`).
- The carve-outs and tie-break activate only at the boundary where cutting threatens correctness (`edge-case-correct-tiebreak-quality-floor`).
- llama3.2 non-transfer and task-A residual are published as first-class data (`published-benchmark-as-economic-evidence`).
- Graders are unit-tested so the eval is trustworthy without an API key; the drift-guard byte-checks the ruleset (`self-qa-investment`).

### Predictions Not Yet Tested

- **The benchmark's task set is the framework's blind spot: quality will be unproven on task types absent from the 5–6 benchmark tasks.** Because the quality definition *is* the benchmark, any over-building failure mode not represented in the task suite is unmeasured — the framework would have no evidence its rules help there. Prediction: adding a benchmark task in a domain the current suite omits (e.g., concurrent stateful systems, ML pipelines) would surface a *new* over-correction or over-build regression requiring a new rule, exactly as each prior task-class addition (v4's six A–F tasks) did. Verifiable by extending `promptfooconfig.yaml` with an out-of-distribution task.
- **The one-runnable-check floor predicts a measurable false-confidence rate.** One check "captures most of the defect-detection value," but the theory implies a residual: defects that a single smoke check misses but a suite would catch. Prediction: on a task with multiple independent failure modes, the one-check floor will let a real defect through that the correctness gate's single execution does not exercise — testable by injecting a second-order bug (correct on the demo input, wrong on an unexercised branch) and measuring whether the floor catches it.

## Cross-Framework Comparison

| Framework | Spectrum Position | Key Evidence |
|-----------|------------------|--------------|
| Ponytail | strongly outcome-correct, *measured* | Benchmark IS the quality definition (paired LOC+correctness, published, reproducible, re-run per rule change); one-runnable-check process floor; published negative results |
| Superpowers | strongly process-correct | TDD Iron Law, two-stage review with mandated ordering, delete-and-restart, no outcome metrics |
| Get-Shit-Done | outcome-correct | Goal-backward verification, 4-level artifact depth, functional acceptance criteria |
| AI-SDLC | process-correct with cryptographic outcome floor | DSSE attestation as evidence the process ran; signed artifacts |
| Spec Kit | process-correct (specification-process) | Quality = a quality-checked specification; optional quality layers |
| BMAD | process-correct with outcome backstop | 13-step PRD validation, asymmetric validation rigor |
| Claude Code | adversarial-disconfirmation process | Verify-by-disproof; simplify→test→e2e worker floor |
| OpenSpec | surface-truth without blocking gates | CLI-emitted ground truth, no hard quality gate |
| PRD-Taskmaster | rubric upstream, validators downstream | Rubric scoring + mechanical validators |

Ponytail is the KB's only framework whose quality definition *is a runnable benchmark* rather than a process or an assertion. Get-Shit-Done shares the outcome-correct stance but verifies goal-backward against the spec; Ponytail verifies size-down/correctness-held against a published multi-model eval, and re-earns the result every release.

## Interactions With Other Theories

- **Error Theory (the empirical half predicts this theory)**: Having *derived* the failure quartet from benchmark regressions, the framework defines quality as the *re-measurement* that proves each rule fixed its regression. The error theory says "the agent over-builds"; the quality theory is the instrument that quantified it (5–7× baseline LOC) and verifies the cure.
- **Compliance Theory (this theory verifies that one)**: Persuasion is unfalsifiable in isolation. The benchmark is what *checks whether the rhetoric worked* — did the persona + slogans actually produce smaller, still-correct code? The quality theory is the empirical audit of the compliance theory's claims.
- **Autonomy Theory**: The quality floors *bound* the autonomy. Even at ultra (maximum agent aggression), the one-runnable-check and the safety carve-outs cannot be dialed away — the quality floor is the hard limit on how far autonomous economizing can go.
- **Novelty Theory**: Quality is measured *uniformly* — one benchmark, one correctness gate, one check-floor for every task. There is no per-task-type quality bar, consistent with uniform novelty treatment.
- **Specification Theory**: "Less code ≠ broken code" is what makes ship-and-question safe — the agent can ship a minimal default *because* the correctness gate proves the minimal version still works; the quality theory underwrites the specification theory's willingness to ship-then-ask.
- **Externalization Theory**: The benchmark + drift-guard are externalized, reproducible quality apparatus — the quality judgment lives in `promptfooconfig.yaml` and `check-rule-copies.js`, not in the agent's in-context assertion. Quality is the one place the framework externalizes verification into durable, runnable artifacts.
