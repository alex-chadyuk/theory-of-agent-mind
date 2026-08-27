# Interception: Output Cap — Anti-Prose-Rationalization Countermeasure

## Metadata
- **Framework**: Ponytail (v4.5.0)
- **Type**: failure-mode-countermeasure
- **Target Failure Mode**: Prose bloat regression — minimal code followed by long "what I skipped and why" essays, re-spending the tokens the minimal code saved (a regression the framework *introduced* in v1 and fixed in v2)
- **Delivery Mechanism**: prompt-text (quantitative cap)

## Source Evidence

- **File**: skills/ponytail/SKILL.md
- **Lines**: 53-61
- **Quote**:
> Code first. Then at most three short lines: what was skipped, when to add it.
> No essays, no feature tours, no design notes. [...]
> Pattern: `[code] → skipped: [X], add when [Y].`

## The Interception

### Trigger
Post-code output composition — the agent is about to write explanatory prose after delivering minimal code. Always-on for the output channel.

### Redirect
Code first; then at most three short lines (what was skipped, when to add it), in the fixed pattern `[code] → skipped: [X], add when [Y]`. No essays, no feature tours, no design notes. The redirect bounds the output channel quantitatively (≤3 lines) and structurally (fixed pattern).

### Mechanism
Prompt-text with a hard numeric cap and an output template. Differs from the thought-interception sibling (`explanation-longer-than-code-delete-it`) by framing: that entry is the *reasoning* redirect ("delete the explanation"); this entry is the *measured countermeasure* — the specific v2 fix for the v1 prose-bloat regression, documented in the benchmark lineage.

## Failure Mode Analysis

### What Goes Wrong Without This
Exactly the v1 result: "ponytail wrote minimal code, then long 'skipped on purpose' essays. Prose ate the code savings" — caveman won total tokens by ~4% despite ponytail writing 2.2× less code (results/2026-06-12-caveman-vs-ponytail.md:21-22). The minimization win is erased at the output layer.

### How Common Is This Failure
Measured: it was a real regression the framework caused in v1. The act of minimizing *invites* explaining the minimization, so the failure is systematically induced by the framework's own primary behavior — making this a partial meta-countermeasure (it guards against the prose-side overflow of the minimization drive).

### Model Specificity
Claude-class. The llama3.2 model fails this hardest: it "adds extra prose justifying its choices — paying the complexity cost without getting the minimalism benefit" (results/2026-06-15-llama3.2-local.md:46).

## Layering

### Layer Depth
First-order on the output channel, with a meta flavor (it counters the prose-side manifestation of the over-build drive that the ladder counters on the code side). Guarded by the requested-explanation carve-out so it doesn't delete asked-for prose.

### Related Interceptions
- `ponytail--thought--explanation-longer-than-code-delete-it` (the reasoning-redirect view of the same text)
- `ponytail--behavioral-guardrail--requested-explanation-not-debt` (the carve-out preventing over-fire)
- `ponytail--failure-mode-countermeasure--anti-deliberation-reflex-clause` (the other half of the v2 fix batch)

### Guards Pattern
Guards the laziness objective on the output side; protects the token/cost metric from prose inflation.

### Based On Assumption
A minimization-instructed LLM compensates by over-explaining; the explanatory urge is the over-build drive redirected to natural language and must be capped as hard as the code.

## Effectiveness

### Evidence of Effectiveness
Direct before/after: v2 (adding the cap) moved ponytail from −4% behind caveman on tokens to −1.3% ahead; v3 verdict marks "Deliverable prose" and "Total tokens" as ponytail wins (results/2026-06-12-caveman-vs-ponytail.md:40, :62-63). One of the clearest "rule fixed a measured regression" cases.

### Potential Weaknesses
"Three short lines" / "longer than the code" are gameable (terse-but-excessive prose, or padding code). The requested-explanation carve-out is an escape hatch an agent could over-claim.

### Comparable Approaches
No KB workflow framework caps explanation — they require rationale and per-phase notes. Ponytail uniquely treats the agent's explanatory output as a cost center, fixing it via a measured numeric cap.
