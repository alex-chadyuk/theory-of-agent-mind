# Assumption: LLM Self-Reported Confidence Is a Reliable Escalation Signal

## Metadata
- **Framework**: AI-SDLC
- **Category**: llm-behavior
- **Explicitness**: explicit
- **Strength**: strong-default
- **Date Extracted**: 2026-05-11

## Source Evidence

### Primary Source
- **File**: `ai-sdlc-plugin/agents/refinement-reviewer.md`
- **Lines**: 215-229
- **Quote**:
> ## Confidence tiering — RFC §5.5 / Q4
>
> The `confidence` field on each gate verdict drives downstream behavior:
>
> - `high` — the body unambiguously meets / fails the bar. Orchestrator acts on the verdict.
> - `medium` — defensible verdict but a calibration spot-check would help. Orchestrator acts AND silently flags the verdict for the weekly review.
> - `low` — genuinely ambiguous. Orchestrator escalates to a human triager; do not auto-act.
>
> Do not be afraid of `medium` — it's the bulk of real-world verdicts. Reserve `low` for the cases where the issue body really doesn't tell you enough to decide.

### Supporting Evidence
- **File**: `ai-sdlc-plugin/agents/refinement-reviewer.md`, Lines 287-292
> If you cannot produce a valid JSON output for any reason, output the shape with `verdict: "fail"`, `confidence: "low"`, and `finding` explaining the failure mode — the orchestrator escalates low-confidence fails to a human triager, which is the safe default.

- **File**: `ai-sdlc-plugin/agents/refinement-reviewer.md`, Lines 78-81 — failure cascade:
> If you genuinely cannot decide (the body is ambiguous or you lack context), return `verdict: "fail"` with `confidence: "low"` — the orchestrator reads `low` confidence as "escalate to human triager" per RFC §5.5 / Q4.

## The Assumption

The framework assumes an LLM can produce a *meaningful, calibrated* self-confidence value on a three-tier scale (`high`/`medium`/`low`) — and that this self-reported confidence is reliable enough to drive escalation decisions. The orchestrator routes `low`-confidence verdicts to humans automatically. The framework also assumes the LLM will use `medium` accurately (not hide everything as `high` or panic-tag everything as `low`) — "Do not be afraid of `medium`" addresses a predicted miscalibration.

## Why This Is an Assumption

LLM self-confidence is empirically known to be poorly calibrated for fine-grained judgements. AI-SDLC mitigates this by collapsing confidence into three coarse buckets (high/medium/low) AND by explicitly instructing the model on what each bucket means and what action the orchestrator will take. The "Do not be afraid of `medium`" line is doing real work: the framework predicts the LLM will distort the confidence distribution if not coached, and pre-corrects. This is `strong-default` because the framework hedges with `medium` triggering a "silent flag for the weekly review" — confidence reports aren't fully trusted, but they're trusted enough to action.

## Implications

- The `refinement-reviewer` agent returns a `confidence` field on every gate verdict; the orchestrator routes based on it.
- A specific failure-mode coaching line ("Do not be afraid of `medium`") tells us the framework anticipates LLM miscalibration in a specific direction.
- The fall-back behaviour ("If you cannot produce a valid JSON output for any reason, output the shape with `verdict: 'fail'`, `confidence: 'low'`") routes parse-failures to humans by default — a fail-safe.
- The two-stage DoR architecture relies on this assumption: Stage A is deterministic; Stage B's LLM verdict is the only non-deterministic gate, and its confidence value is the routing signal.

## Dependencies and Conflicts

### Depends On
- The LLM honestly reporting confidence rather than aiming for `high` to "complete the task."
- A weekly calibration spot-check loop catching systematic miscalibration.

### Conflicts With
- Frameworks that explicitly distrust LLM self-reports (e.g., those that never expose confidence as an actionable signal).
- The empirical literature on LLM overconfidence.

### Related Patterns
- Three-tier confidence pattern (high/medium/low as coarse buckets).
- Confidence-driven routing pattern (orchestrator behaviour conditioned on self-reported confidence).
- Coaching-against-distortion pattern ("Do not be afraid of `medium`").

### Related Interceptions
- The instruction "If you cannot produce a valid JSON output for any reason, output the shape with `confidence: low`" is a thought interception that converts parse-failure into human-triage rather than agent-loops.

### Theory Linkage
Linked to the **autonomy theory**: the framework's escalation gradient is conditioned on LLM self-reported confidence — bounded autonomy. Linked to the **compliance theory**: the framework persuades the LLM to be honest about uncertainty by explicitly safe-pathing the low-confidence response (no penalty for `low`).
