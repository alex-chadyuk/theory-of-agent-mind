# Assumption: For Triage, LLM Is a Presenter — the Math Belongs Outside

## Metadata
- **Framework**: AI-SDLC
- **Category**: llm-behavior
- **Explicitness**: explicit
- **Strength**: hard-requirement
- **Date Extracted**: 2026-05-11

## Source Evidence

### Primary Source
- **File**: `ai-sdlc-plugin/commands/triage.md`
- **Lines**: 1-15
- **Quote**:
> ---
> name: triage
> description: Score and triage an issue with the RFC-0008 admission composite (PPA + pillar breakdown). Auto-detects GitHub or Backlog.md.
> argument-hint: <issue-id>
> allowed-tools: Read, Grep, Glob, Bash, mcp__backlog__task_view
> model: haiku
> ---
>
> Triage issue `$ARGUMENTS` by running it through `@ai-sdlc/orchestrator`'s admission composite — the RFC-0008 §A.6 implementation (`P_admission = SA × D-pi_adjusted × ER × (1 + HC)` with pillar breakdown and tension flags). The orchestrator does the math; this skill's job is to detect the tracker, resolve the right config root, invoke `cli-admit`, and present the result with full provenance.

### Supporting Evidence
- **File**: framework report — Slash Command inventory:
> | `triage.md` | `triage` | `cli-admit` (RFC-0008 admission composite) | Scores issue with `P_admission = SA × D-pi_adjusted × ER × (1 + HC)`; auto-detects GitHub or Backlog.md. `model: haiku`. |

- The `model: haiku` declaration is the only model-pinning in the entire plugin (other agents declare `model: inherit`).

## The Assumption

AI-SDLC explicitly models a behavioural split: when the task is *judgement* (reviewing code, scoring DoR gates), it deserves an inherited (operator-tier) model; when the task is *presenting deterministic results with provenance*, it deserves the cheapest viable model (Haiku). The framework's bet: a calibrated Haiku call is *better* than a Sonnet/Opus call here because the math is already done — adding higher-tier reasoning would inject variability without adding value.

## Why This Is an Assumption

The alternative is to use the same model tier everywhere, accepting the cost. AI-SDLC explicitly pins Haiku for triage — the *only* slash command in the plugin that hardcodes a model. This embeds a behavioural assumption: **a smarter model would be tempted to second-guess the deterministic composite score**. The framework's positioning ("The orchestrator does the math; this skill's job is to detect the tracker, resolve the right config root, invoke `cli-admit`, and present the result with full provenance") frames the LLM as a *presenter* role, not a *judge* role. The framework is using model tiering as a calibration mechanism: lower-tier models are less likely to override the deterministic answer with their own reasoning.

## Implications

- `triage.md` is the framework's reference implementation of the "presenter, not judge" pattern.
- The triage skill MUST call `cli-admit` (deterministic) and present its JSON output — it cannot reason its way to a score independently.
- The provenance.json is emitted FIRST in the operator-facing output so "cross-repo confusion is impossible to miss" (a calibration against LLM tendency to bury the most important context).
- The framework's "Don't apply labels automatically — confirm first" rule preserves the operator-in-the-loop for any state change downstream of the score.
- The notes section warns: "If `pnpm --filter @ai-sdlc/dogfood admit` is unavailable… Do not fall back to a prose heuristic" — explicitly forbidding the LLM from substituting its own scoring.

## Dependencies and Conflicts

### Depends On
- `cli-admit` being reliably available (the no-fallback rule depends on this).
- Haiku being capable enough to present structured JSON faithfully without re-interpreting it.

### Conflicts With
- The "use the smartest model you have for every task" pattern.
- Frameworks where the LLM does *both* the math and the presentation.

### Related Patterns
- Presenter-not-judge role pattern.
- Cost-asymmetry-applied-to-model-tier pattern (Haiku for low-judgement tasks).
- No-fallback-to-prose-heuristic pattern (the deterministic source is the only source).

### Related Interceptions
- The `model: haiku` pin is itself an interception against unnecessary reasoning depth.
- The "Do not fall back to a prose heuristic" instruction is a behavioural-guardrail against LLM substitution.

### Theory Linkage
Linked to the **economic theory** (cost-quality-tradeoff): tiering applied at the per-skill level, with the cheaper tier preferred where it suffices. Linked to the **error theory**: a smarter model is modelled as *more* likely to introduce error in deterministic-substitution tasks, by overriding the deterministic answer with its own reasoning.
