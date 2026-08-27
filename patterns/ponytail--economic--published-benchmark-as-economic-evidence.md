# Pattern: Published Head-to-Head Benchmark as Primary Economic Evidence

## Metadata
- **Framework**: Ponytail
- **Domain**: economic
- **Pattern Type**: verification-investment / cost-evidence
- **Rigidity**: strongly-recommended (the framework leads with it; it is the marketing and the proof)
- **Date Cataloged**: 2026-06-15

## Source Evidence

### Primary Source
- **File**: benchmarks/README.md
- **Lines**: 3, 33-59
- **Quote**:
> Three arms (no skill, [caveman](...), ponytail), three models, five everyday tasks, **10 runs per cell, median reported**. Code LOC is counted from fenced code blocks; tokens, cost, and latency come straight from the API.
> [...]
> | arm | Haiku | Sonnet | Opus |
> | baseline (no skill) | 518 | 693 | 256 |
> | caveman | 116 | 120 | 67 |
> | **ponytail** | **39** | **44** | **51** |

### Additional Occurrences
- `benchmarks/promptfooconfig.yaml:11-41`: the eval matrix is 3 arms × 3 models × 5 tasks, with two metrics per cell (`code_loc`, `correct`). This is a real, runnable, reproducible cost-measurement rig — not a claim.
- `README.md:53`: "Reproduce it yourself: `npx promptfoo eval -c benchmarks/promptfooconfig.yaml`." — the framework stakes its credibility on the user re-running the cost numbers.
- `benchmarks/results/2026-06-12-v4-hardening-vs-caveman.md:107-108`: exact telemetry — "Agent tokens, total | 430,697 | 290,546 | **229,370 (-47% vs control2)**" and "Agent wall time, total | 2,749s | 1,596s | **821s (3.3x)**."
- `benchmarks/results/2026-06-12-caveman-vs-ponytail.md:1-3`: explicit honesty about measurement noise — "n=1 per cell — durations carry noise."
- `benchmarks/README.md:79`: a forward-looking economic note — single-shot benchmark cost is *worse* than production, because production prompt-caches the injection.

## Pattern Description

Ponytail is the only framework in the KB whose central artifact is a **head-to-head economic benchmark** measuring the three resource axes it claims to optimize: lines of code (output-token proxy), USD cost, and wall-clock latency. Most frameworks *assert* their economics ("planning is 95% of the work," "model tiering saves cost"); Ponytail *measures* them, against two competing arms (a no-skill baseline and the competing caveman skill), across three model tiers, with 10 runs per cell and the median reported.

The benchmark is not decoration — it is the framework's epistemology. Every behavioral rule in `SKILL.md` that exists today exists because the benchmark surfaced a measured regression (prose bloat → output cap; deliberation latency → reflex clause; missing tests → one-runnable-check). The framework treats its own economic claims as falsifiable and continuously re-measured. It even publishes a *negative* result (llama3.2 non-transfer) and a *residual* failure (task-A naive stats), which is unusually candid economic reporting.

## Underlying Theory

The motivating belief: economic claims about LLM agents are cheap to assert and expensive to verify, and most are never verified. By spending the verification effort up front — building a deterministic LOC counter, a functional-correctness gate, adversarial safety probes, and a 3×3×5 matrix — Ponytail buys credibility that an unmeasured claim cannot. The benchmark is an *amortized investment*: built once, it pays out every time a skeptic re-runs it, every time a rule change is proposed (it can be measured before/after), and every time the README cites a number.

A second belief: the cost numbers must be measured *the way a user pays* — tokens/cost/latency "straight from the API" (`benchmarks/README.md:3`), agent totals including thinking tokens (`results/2026-06-12-caveman-vs-ponytail.md:1-2`). Self-reported LOC would be gameable; API telemetry is not.

## Mechanism

### Structure
- 3 arms (baseline / caveman / ponytail) × 3 models (Haiku / Sonnet / Opus) × 5 tasks = 45 cells, 10 runs each, median reported.
- Two metrics per cell: `loc.js` (size, always-passes measurement) + `correctness.js` (functional gate).
- A separate `behavior.yaml` eval (3 probes) proves the *qualitative* rules fire.
- A separate harder benchmark (`results/2026-06-12-v4-hardening-vs-caveman.md`) for production-grade tasks (6 tasks A–F) with adversarial probes and git-measured extension cost.

### Enforcement
- CI does not run the API benchmark (it needs a key), but the *graders* are unit-tested (`tests/behavior.test.js`) so the eval is trustworthy without spending money.
- `npx promptfoo eval` is published as a one-liner so the numbers are independently reproducible.
- The README "Numbers" section is kept synchronized to the latest same-model dataset (`results/...v4...md:113-114`: "The README 'Numbers' section now cites this same-model dataset and retires the older 5-task v3 figures").

### Variations
- **Cloud/API benchmark** (promptfoo, paid, Claude models): the headline numbers.
- **Local benchmark** (`benchmark-local.py`, free, Ollama): a zero-cost variant for users without an API key — itself an economic accommodation, and the vehicle for the negative llama3.2 result.

## Cross-References

### Relies On Assumptions
- API telemetry (tokens/cost/latency) is the honest measure of what a user pays.
- LOC is a valid proxy for output-token spend and defect surface.
- The benchmark tasks are representative of real over-building.

### Protected By Interceptions
- The paired `correct` metric prevents the LOC win from being a broken-code artifact.
- The adversarial probes prevent the size win from hiding a safety regression.

### Composes With Patterns
- `ponytail--economic--cost-quality-inversion.md` (this is the apparatus that proves the inversion)
- `ponytail--economic--self-qa-investment.md` (the benchmark is part of the framework's heavy spend on QA-ing its own ruleset)
- `ponytail--organizational--benchmark-driven-iterative-refinement.md` (benchmark findings drive rule changes)

### Instances Across Frameworks
- **Unique in the KB.** No other analyzed framework publishes head-to-head, reproducible, multi-model cost benchmarks (LOC + USD + seconds). AI-SDLC publishes some internal measurements but not a competing-arm public benchmark. This is Ponytail's signature economic move.

### Theory Linkage
Serves Ponytail's empirical theory of agent behavior: rather than asserting how agents fail and what fixes it, the framework *measures* the failure modes (prose bloat, deliberation latency, naive algorithms) and *measures* whether each rule fixes them. The benchmark is the framework's substitute for a theory of agency — it lets observed cost deltas, not intuition, drive the ruleset.

## Economic Attributes
- **Cost Tier**: high (one-time) — building a 3×3×5 reproducible eval with deterministic + functional + adversarial graders is a substantial engineering investment; running it costs real API spend.
- **When to Skip**: A user adopting Ponytail never has to run the benchmark; it is the *author's* investment, not the user's. The local Ollama variant exists for users who want to verify at zero API cost. Skip the cloud run if you trust the published medians.
- **Tradeoff**: The author spends heavy one-time engineering + recurring API cost to manufacture falsifiable, reproducible economic evidence. In exchange the framework gains credibility no asserted claim can match, and a feedback loop that lets every rule change be cost-justified before shipping. The risk it accepts: a public benchmark can be re-run by a skeptic and *disproven* (as it was on llama3.2) — the framework chose to expose itself to that rather than assert unfalsifiably.
