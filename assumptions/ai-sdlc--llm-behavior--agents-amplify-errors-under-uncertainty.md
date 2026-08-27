# Assumption: LLMs Make Expensive, Often-Wrong Decisions Under Mid-Execution Uncertainty

## Metadata
- **Framework**: AI-SDLC
- **Category**: llm-behavior
- **Explicitness**: explicit
- **Strength**: hard-requirement
- **Date Extracted**: 2026-05-11

## Source Evidence

### Primary Source
- **File**: `ai-sdlc/VISION.md`
- **Lines**: 26-33
- **Quote**:
> ## 2. The cost-asymmetry argument
>
> The Decision Engine's leverage move is **frontloading the operator's thinking**. The economic argument:
>
> - **Operator decisions made upfront are cheap and (mostly) correct.** The operator has full context, time to think, and access to stakeholders.
> - **AI decisions made under uncertainty mid-execution are expensive and often wrong.** The AI lacks context, has limited reasoning depth per decision, and amplifies errors downstream.
>
> Every "open question" the operator resolves before dispatch is a decision the AI doesn't have to make under pressure (and likely make wrong). This cost asymmetry is the entire game.

### Supporting Evidence
- **File**: `ai-sdlc/VISION.md`, Line 35
> The framework's value-add is therefore **not** "AI writes code." It's "AI executes well-specified contracts deterministically." Those are very different products with very different reliability profiles.

- **File**: `spec/rfcs/RFC-0011-definition-of-ready-gate.md`, Lines 86-88
> A vague issue ("make search faster") will produce code, tests, and a PR — but the code may target the wrong search, the tests may verify the wrong constraint, and the PR may ship a regression that meets a hallucinated AC.

## The Assumption

The framework's organising thesis encodes a strong claim about LLM behaviour: **decisions an LLM is forced to make under mid-execution uncertainty are systematically more expensive and more wrong than decisions a human operator makes upfront with full context**. This is not a hedge — it is the framework's foundational empirical premise (Vision §2, the "cost-asymmetry argument"). Every architectural choice in AI-SDLC traces back to it.

## Why This Is an Assumption

The alternative belief — "LLMs are good enough at mid-execution decision-making that frontloading is unnecessary" — is held implicitly by frameworks that accept fuzzy task specifications and trust the agent to figure it out. AI-SDLC explicitly rejects that, naming it as Anti-pattern #1 ("AI decides architecture mid-implementation") in Vision §7. The bet is that the slope of agent error-rate against uncertainty is steep enough to justify a heavyweight Definition-of-Ready gate, refinement-reviewer Stage B, and operator-as-decision-steward role redefinition. The cost-asymmetry framing is empirically grounded in incidents the framework has logged (e.g., the "make search faster" example from RFC-0011 §2.2 maps to anticipated PM-author failure modes) but the strength of the asymmetry — and whether it's two orders of magnitude or one — is an empirical claim the framework operationalises without measuring.

## Implications

- The Definition-of-Ready (DoR) gate exists at all — it's the architectural commitment to frontloading.
- Stage A is deterministic-first and Stage B is the only LLM call (cost-asymmetry applied internally: cheap deterministic checks first, expensive LLM judgement reserved for genuinely-semantic decisions).
- `refinement-reviewer` evaluates seven gates against the issue body; failing any blocks dispatch.
- The operator is repositioned from "code reviewer" to "decision steward" (Vision §3).
- The framework declines to optimise the "AI writes code from a vague spec" path — that's a non-goal, not a missing feature.
- `evaluationMode: enforce` was flipped from `warn` on 2026-05-03 — the framework is committed to the cost-asymmetry bet at the operator-overhead level.

## Dependencies and Conflicts

### Depends On
- The DoR gate accurately identifying under-specified issues (the refinement-reviewer's judgement).
- Operators being willing to invest upfront thinking time (the user-interaction story).

### Conflicts With
- Frameworks that brand themselves on "minimal spec, agent figures it out" (the broad set of "vibe-coding" assistants).
- `claude-code--agent-capability--coordinator-can-always-synthesize-before-delegating` — Claude Code's broader optimism about mid-flight synthesis.

### Related Patterns
- Two-stage admission filter (DoR Stage A deterministic + Stage B LLM).
- Operator-as-decision-steward role redefinition.
- "Frontload thinking. Execute deterministically." adopter promise.

### Related Interceptions
- The DoR gate itself is a system-level interception against the "vague-issue-amplifies-downstream" failure mode.
- The seven DoR rubric gates (binary-testable ACs, scope-bounded, refs-resolve, done-state-describable, etc.) are per-gate interceptions against specific under-specification patterns.

### Theory Linkage
Linked to the **error theory** — the framework's primary error model is uncertainty-amplification under in-flight pressure. Linked to the **specification theory** — the framework operationalises a `formal-translation` specification model (DoR rubric, refinement-reviewer Stage B). Linked to the **autonomy theory** — autonomy is *conditional on having a frontloaded contract*, not unconditional.
