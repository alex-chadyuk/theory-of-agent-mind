# Pattern: Instruction-Following Capability Floor (Negative Result, No Cheap-Model Fallback)

## Metadata
- **Framework**: Ponytail
- **Domain**: economic
- **Pattern Type**: cost-quality-tradeoff (capability floor / absence of degradation path)
- **Rigidity**: emergent (a measured boundary condition, honestly disclosed)
- **Date Cataloged**: 2026-06-15

## Source Evidence

### Primary Source
- **File**: benchmarks/results/2026-06-15-llama3.2-local.md
- **Lines**: 34-46, 64-68
- **Quote**:
> **Ponytail does not transfer to llama3.2.** On 3 of 5 tasks ... ponytail produced *more* code than the no-skill baseline. Total LOC reduction was −5% vs the 80–94% seen on Claude. Response time increased by +27% ...
> [...]
> **Why this happens:** Ponytail is a prompt-engineering skill calibrated on Claude models ... A 3.2B quantised model partially absorbs the ponytail rules and then adds extra prose *justifying* its choices — paying the complexity cost without getting the minimalism benefit.

### Additional Occurrences
- `benchmarks/results/2026-06-15-llama3.2-local.md:39-41`: "Caveman outperformed ponytail on this model (−24% LOC) ... Caveman's rules are simpler prose instructions that a small model can follow more reliably; ponytail's multi-step decision ladder requires a stronger instruction-follower."
- `benchmarks/README.md:27-29`: "the skill works well on instruction-following models (Claude-class) but transfers poorly to small local models where the multi-step decision ladder isn't reliably followed."
- `benchmarks/results/2026-06-15-llama3.2-local.md:66-68`: "For local/small models, expect significantly smaller — or even negative — gains until instruction-following capability reaches a threshold comparable to Claude Haiku or better."
- Framework report 198: "the assumption that the host is a strong instruction-follower (Claude-class)."

## Pattern Description

Ponytail's entire economic value is contingent on a *capability floor*: the host model must be a strong enough instruction-follower (empirically, Claude Haiku-class or better) to actually execute the multi-step decision ladder. Below that floor — demonstrated on llama3.2 (3.2B, Q4) — the skill *inverts its own economics*: it produces MORE code (−5% vs the −80–94% on Claude) and runs SLOWER (+27% vs the 3–6× speedup), because the weak model "partially absorbs the ponytail rules and then adds extra prose justifying its choices — paying the complexity cost without getting the minimalism benefit."

This is the limiting case of the skill-read-tax floor: on a sub-floor model, the *entire intervention* is net-negative. The skill imposes its fixed cost (a complex ruleset to read and partially follow) but delivers none of its variable benefit (the minimization the model can't reliably execute).

Critically, the framework provides **no cheap-model fallback or degradation path**. There is no "lite ladder for weak models," no simplified ruleset that small models can follow. The framework's response is binary: use a model above the floor, or don't use Ponytail. This is the economic dual of the no-model-tiering absence — Ponytail doesn't route *between* tiers, and it also doesn't *degrade gracefully* below its floor; it simply stops working.

## Underlying Theory

The belief: a multi-step conditional decision procedure (the 6-rung ladder, the carve-outs, the output cap) is a demanding instruction-following task. Models trained specifically to follow detailed system instructions (Claude-class) execute it; a small quantized model cannot hold the whole procedure and instead pattern-matches fragments, producing the worst outcome — the overhead of the rules without the discipline. The framework knowingly trades *universality* for *depth*: it is calibrated to extract large gains from capable models rather than small gains from all models.

The honest disclosure of this floor is itself an economic stance: rather than claim universal applicability (which a llama3.2 user would disprove and feel cheated by), the framework names its operating range. This protects the credibility of the headline numbers ("accurate for the models tested," `results/...md:66`) by scoping them.

A revealing comparison: caveman (simpler prose rules) *does* transfer to the weak model. Ponytail's richer ladder is what raises its capability floor — depth has a cost in transferability.

## Mechanism

### Structure
A capability threshold (≈ Claude Haiku instruction-following) below which net economics invert. No graduated fallback — binary above/below the floor.

### Enforcement
- Not enforced — disclosed. The local benchmark (`benchmark-local.py`) exists partly to let users *measure* whether their model clears the floor.
- The README and results scope the claims to "the models tested (Haiku, Sonnet, Opus)."

### Variations
- **Above floor (Claude-class)**: full economics (−80–94% LOC, 3–6× faster).
- **Below floor (llama3.2-class)**: inverted economics (+code, +latency); caveman's simpler rules would be the better choice.

## Cross-References

### Relies On Assumptions
- The multi-step ladder requires strong instruction-following to execute.
- Below the floor, the model pays the ruleset's cost without delivering its benefit.
- Users on weak models are better served by simpler skills (caveman) or none.

### Protected By Interceptions
- None — this is a disclosed limitation. The local benchmark is the diagnostic.

### Composes With Patterns
- `ponytail--economic--no-model-tiering-absence.md` (the floor is the *one* model-dependence; no tiering routes around it)
- `ponytail--economic--skill-read-tax-floor-awareness.md` (the floor is the extreme net-negative case)
- `ponytail--economic--cost-quality-inversion.md` (the inversion holds only above the floor)

### Instances Across Frameworks
- Most KB frameworks (PRD-Taskmaster, Spec Kit) implicitly assume a competent host model but do not *measure and disclose* a failure floor. Ponytail is distinctive in (a) running a negative-result benchmark on a weak model, (b) publishing it candidly, and (c) explaining *why* its richer ladder transfers worse than a simpler competing skill. This is unusually honest economic boundary-marking — and a rare published negative result.

### Theory Linkage
Serves the framework's empirical/credibility theory by scoping the cost-quality inversion: the inversion is real *above* a capability floor and *inverts* below it. The absence of a degradation path reflects a depth-over-universality bet — Ponytail extracts large gains from capable models rather than diluting its ladder to work everywhere.

## Economic Attributes
- **Cost Tier**: N/A above the floor (the value pattern); net-negative below it (cost without benefit).
- **When to Skip**: Skip Ponytail entirely (use `off`, or a simpler skill like caveman) when the host model is below Claude Haiku-class instruction-following. The free local benchmark lets a user check.
- **Tradeoff**: Trades universality for depth — the rich multi-step ladder extracts large gains from strong models but is unusable on weak ones, with no graceful degradation. Gains: maximal savings on capable models. Sacrifices: any value on sub-floor models, where the intervention is net-negative. The framework accepts this and discloses it rather than diluting the ladder to chase weak-model transferability (which would erode the capable-model gains that are its whole point).
