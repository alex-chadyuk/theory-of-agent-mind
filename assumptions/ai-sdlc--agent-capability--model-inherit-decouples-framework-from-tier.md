# Assumption: Model Selection Is the Operator's Concern, Not the Framework's (model: inherit)

## Metadata
- **Framework**: AI-SDLC
- **Category**: agent-capability
- **Explicitness**: explicit
- **Strength**: strong-default
- **Date Extracted**: 2026-05-11

## Source Evidence

### Primary Source
- **File**: `ai-sdlc-plugin/agents/developer.md`, `code-reviewer.md`, `test-reviewer.md`, `security-reviewer.md`, `refinement-reviewer.md`, `rebase-resolver.md`, `code-reviewer-codex.md`, `test-reviewer-codex.md` (all 8 subagent definitions)
- **Lines**: frontmatter
- **Quote** (from each):
> model: inherit

### Supporting Evidence
- **File**: framework report
> All eight agents declare `model: inherit` (no model is hardcoded).

- **File**: `ai-sdlc-plugin/commands/triage.md`, line 7 — the lone exception:
> model: haiku

- **File**: `docs/operations/cross-harness-review.md`, "Cost and Latency Comparison" table
> | `code-reviewer` (Claude) | Sonnet 4 (inherit) | 30-90 s | ~$0.01-0.05 |
> | `security-reviewer` (Claude) | Opus 4 (inherit) | 60-180 s | ~$0.05-0.20 |

## The Assumption

AI-SDLC assumes that model selection is an *operator concern*, not an *agent-definition concern*. Every subagent declares `model: inherit`, deferring to whatever Claude Code's session inheritance resolves to (operator-controlled). The only exception is `triage.md` which pins `haiku` — and this is a positive cost-asymmetry move (the orchestrator does the math; the LLM presents the result). The framework treats model tiering as an axis the operator owns and the framework should not pin.

## Why This Is an Assumption

The alternative is the BMAD pattern (`bmad--llm-behavior--model-agnostic-with-implicit-tiers`) where the framework hardcodes a model per agent based on its assessed reasoning needs. AI-SDLC explicitly rejects this. The Charter's DP-5 ("Tool-agnostic via adapters") and the Scope exclusion ("Endorsement of specific AI models or tools") signal the framework will not bind itself to a model tier. This is a recommendation-strength bet on operator judgment over framework prescription — but the framework still encodes implicit tiering preferences in operator-facing documentation (the cost/latency table tells operators that `security-reviewer` runs on Opus 4 when inherited from a typical setup, that Codex `o4-mini` is preferable for review-only workloads).

## Implications

- The framework cannot be benchmarked against a specific model — adopters MUST choose their inherited model.
- Cross-harness review (Codex vs. Claude) is the framework's preferred axis of model differentiation, not within-Claude-tier selection.
- The `security-reviewer` is deliberately kept on Claude (Opus) by NOT shipping a Codex variant — this is the framework's only *negative* model-pinning ("don't run security on o4-mini until the reasoning depth is validated"); it is a recommendation, not enforcement.
- `triage.md` pinning `haiku` is the framework's signalled position that triage is a presentation task, not a judgement task — operators reading the file get an implicit calibration cue.
- The MCP `cli-admit` flow does the math deterministically and the agent presents the result; the `model: haiku` declaration is the framework's "we don't need a smart model here" signal.

## Dependencies and Conflicts

### Depends On
- The platform (Claude Code) honouring `model: inherit` correctly.
- Operators making sensible tier decisions at session level.

### Conflicts With
- `bmad--llm-behavior--model-agnostic-with-implicit-tiers` — BMAD acknowledges tiering but doesn't centralise the choice in the operator's hands.
- The Spec-Kit "agent-agnostic uniform capability" assumption — Spec Kit assumes uniformity, AI-SDLC assumes operator-chosen heterogeneity.

### Related Patterns
- Cross-harness review as the model-differentiation axis.
- Cost-asymmetry-leveraged model pinning (triage = haiku) as a positive cost choice.

### Related Interceptions
- Documentation-only cost/latency table (`docs/operations/cross-harness-review.md`) intercepts the operator's "which model should I run on?" question without hardcoding it.

### Theory Linkage
Linked to the **autonomy theory**: model choice is repositioned from a framework decision (the framework picks the right tier) to an operator decision (the operator picks the tier; the framework respects it). Linked to the **economic theory** (cost-quality-tradeoff): tiering is an operator-tunable parameter rather than a framework-baked one.
