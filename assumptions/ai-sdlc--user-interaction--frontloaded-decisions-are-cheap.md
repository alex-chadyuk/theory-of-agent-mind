# Assumption: Operator Decisions Made Upfront Are Cheap and Mostly Correct

## Metadata
- **Framework**: AI-SDLC
- **Category**: user-interaction
- **Explicitness**: explicit
- **Strength**: hard-requirement
- **Date Extracted**: 2026-05-11

## Source Evidence

### Primary Source
- **File**: `ai-sdlc/VISION.md`
- **Lines**: 28-33
- **Quote**:
> ## 2. The cost-asymmetry argument
>
> The Decision Engine's leverage move is **frontloading the operator's thinking**. The economic argument:
>
> - **Operator decisions made upfront are cheap and (mostly) correct.** The operator has full context, time to think, and access to stakeholders.
> - **AI decisions made under uncertainty mid-execution are expensive and often wrong.** The AI lacks context, has limited reasoning depth per decision, and amplifies errors downstream.

### Supporting Evidence
- **File**: `spec/rfcs/RFC-0011-definition-of-ready-gate.md`, §1 Summary — the DoR gate is the operationalisation of this assumption.

- **File**: `.ai-sdlc/dor-config.yaml`, `evaluationMode: enforce` — refuses dispatch on `needs-clarification` verdicts (forcing the operator to resolve upfront).

## The Assumption

AI-SDLC holds the user-side complement of the LLM-behaviour assumption: **operator decisions made upfront are *both* cheap (the operator has time and context) *and* mostly correct (the operator can ask stakeholders, take time, think carefully)**. The framework treats operator upfront cognition as a near-free resource compared to mid-flight LLM cognition. This claim about user behaviour is the user-side of the cost-asymmetry argument.

## Why This Is an Assumption

The alternative belief — "operator upfront decisions are expensive (operator time is the bottleneck) and roughly as error-prone as agent decisions (operators rush, miss context, defer to the agent)" — would justify a very different framework: maximise agent autonomy, minimise operator load, accept agent errors as cheaper to fix than to prevent. AI-SDLC explicitly takes the opposite view. The bet is that the operator-decision quality curve sits significantly above the agent-decision quality curve at every reasonable point on the time axis — a strong claim that would benefit from empirical study the framework hasn't published. The framework's faith here is what justifies the DoR gate's operator-overhead cost: forcing the operator to resolve clarifying questions IS the leverage move, not a tax.

## Implications

- The DoR gate is heavyweight on operator-side time — it expects the operator to respond to clarification comments before dispatch — and AI-SDLC justifies this by claiming the upfront cost is small relative to the post-hoc cost of catching agent errors.
- `evaluationMode: enforce` was flipped from `warn` on 2026-05-03 — the framework is now production-committed to this user-behaviour assumption.
- The Operator TUI (RFC-0023) is built around surfacing decisions, not surfacing code — the user surface is calibrated for decision-making.
- The framework's adopter promise ("You frontload thinking. We execute deterministically.") is the contract this assumption gives rise to.
- The Charter scope explicitly excludes hosted services and model endorsements (DP-5 + Scope) — leaving model/cost choices to the operator, on the bet that operators decide well.

## Dependencies and Conflicts

### Depends On
- Operators having access to stakeholders, time, and context when authoring issues (an organisational claim).
- Operators being willing to defer dispatch when the DoR gate blocks them (a behavioural claim).

### Conflicts With
- The "vibe-coding" culture where the operator's value-add is rapid iteration with the agent in the loop.
- Frameworks that minimise operator overhead at the cost of accepting more agent errors.

### Related Patterns
- Cost-asymmetry-leverage pattern (frontload cheap operator cognition, defer expensive agent cognition).
- Refuse-on-needs-clarification pattern in DoR.
- Decision-steward-role-redefinition pattern.

### Related Interceptions
- The DoR gate's "Needs Clarification" verdict is an interception against the operator skipping the upfront step.
- The Vision document's Anti-pattern table is a thought-interception against operators succumbing to "just keep iterating, the AI will figure it out."

### Theory Linkage
Linked to the **specification theory**: AI-SDLC operationalises a formal-translation model where upfront specification IS the operator's main job. Linked to the **economic theory** (cost-quality-tradeoff): the cheap human cycle is preferred over the expensive agent retry.
