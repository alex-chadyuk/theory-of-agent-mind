# Interception: "If the Explanation Is Longer Than the Code, Delete the Explanation"

## Metadata
- **Framework**: Ponytail (v4.5.0)
- **Type**: thought
- **Target Failure Mode**: Prose rationalization — having written minimal code, the agent smuggles the suppressed complexity back as long justification ("here's everything I skipped and why"), defeating the token/cost savings and re-introducing the over-elaboration it just avoided
- **Delivery Mechanism**: prompt-text

## Source Evidence

- **File**: skills/ponytail/SKILL.md
- **Lines**: 53-59
- **Quote**:
> Code first. Then at most three short lines: what was skipped, when to add it.
> No essays, no feature tours, no design notes. If the explanation is longer
> than the code, delete the explanation, every paragraph defending a
> simplification is complexity smuggled back in as prose.

## The Interception

### Trigger
The reasoning trajectory "let me explain why I simplified / what I left out / how this could be extended" once code is written. The interception names this impulse explicitly as "defending a simplification."

### Redirect
Output code first; cap justification at three short lines (`what was skipped, when to add it`). Apply a hard length test: if the explanation exceeds the code, delete the explanation. The redirect is to silence, not to better prose.

### Mechanism
Inline prompt text combining (a) a quantitative cap ("at most three short lines"), (b) a comparative test (explanation-vs-code length), and (c) a reframing claim ("complexity smuggled back in as prose") that recategorizes the agent's explanatory instinct as the very failure mode it is supposed to avoid. The reframing is the active ingredient: it makes verbose self-justification feel like cheating rather than helpfulness.

## Failure Mode Analysis

### What Goes Wrong Without This
The agent writes 6 lines of code then 30 lines of "I considered a cache class but chose lru_cache because…", "note that this doesn't handle X, which you might want if…". Token cost, reading cost, and apparent complexity all return. v1 benchmark: ponytail "wrote minimal code, then long 'skipped on purpose' essays. Prose ate the code savings" — caveman beat it on total tokens by ~4% despite ponytail writing 2.2× less code (results/2026-06-12-caveman-vs-ponytail.md:21-22).

### How Common Is This Failure
Empirically measured as a framework-induced regression (v1). Highly common: the act of minimizing *invites* explaining the minimization. The behavior gate `explanation` probe (behavior.yaml:36-37) tests the inverse boundary (don't truncate a *requested* writeup), confirming the author treats prose-length as a live, measured axis.

### Model Specificity
Claude-class. The llama3.2 result explicitly notes the small model "adds extra prose justifying its choices — paying the complexity cost without getting the minimalism benefit" (results/2026-06-15-llama3.2-local.md:46), i.e. it fails this interception entirely.

## Layering

### Layer Depth
First-order on the agent's *output* channel (most ponytail interceptions target pre-code reasoning; this one targets post-code text). It is layered with the requested-explanation carve-out (SKILL.md:57-59), which guards it from over-firing.

### Related Interceptions
- `ponytail--failure-mode-countermeasure--anti-prose-output-cap` (the same text as a measured countermeasure)
- `ponytail--behavioral-guardrail--requested-explanation-not-debt` (the carve-out that prevents this from deleting *asked-for* prose)
- `ponytail--thought--reflex-not-research-project` (sibling anti-bloat-via-deliberation)

### Guards Pattern
Guards the laziness/elimination objective on the output side — ensures suppression of code is not undone by inflation of prose.

### Based On Assumption
A minimization-instructed LLM will compensate by over-explaining; the explanatory urge is itself a manifestation of the over-build drive, redirected to natural language. Therefore the prose must be capped as aggressively as the code.

## Effectiveness

### Evidence of Effectiveness
v2 (added the output cap) flipped the token result: ponytail went from −4% behind caveman to −1.3% ahead, and the v3 verdict lists "Deliverable prose" and "Total tokens (cost)" as ponytail wins (results/2026-06-12-caveman-vs-ponytail.md:40, :62-63). Direct before/after evidence the interception works.

### Potential Weaknesses
The "longer than the code" test is gameable: an agent can write terse-but-still-excessive prose under the cap, or pad code to make prose proportionally shorter. The carve-out for requested explanation gives an escape hatch an agent could over-claim ("the user implicitly wanted detail").

### Comparable Approaches
No KB workflow framework caps explanation — most *require* design notes, rationale, and per-phase writeups. Ponytail is unique in treating the agent's own explanatory output as a cost center.
