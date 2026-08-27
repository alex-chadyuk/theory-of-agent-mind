# Assumption: One Model, Uniform Cost — No Tiering Needed

## Metadata
- **Framework**: PRD-Taskmaster
- **Category**: agent-capability
- **Explicitness**: implicit-absence
- **Strength**: background-assumption
- **Date Extracted**: 2026-05-07

## Source Evidence

### Primary Source
- **File**: prd-taskmaster/SKILL.md
- **Lines**: 1-303
- **Quote**:
> (entire codified SKILL.md contains zero references to model selection, model tiering, "fast model" / "smart model", token budget, cost, Sonnet, Haiku, Opus, GPT-4, or any cost-quality trade-off)

### Supporting Evidence
- **File**: prd-taskmaster/scripts/setup-taskmaster.sh — the only model name in the entire repo is the placeholder `"model": "claude-sonnet-4"` written into a fallback `.taskmaster/config.json` (which the v3 flow does NOT use).
- **File**: prd-taskmaster/templates/CLAUDE.md.template, Lines 250-256 — agent-best-practices section talks about "Use agents to reduce main context consumption" but never about choosing a cheaper model for cheaper work.
- **File**: prd-taskmaster/script.py — the validation engine (`cmd_validate_prd`, 255-498) uses identical scoring/grading regardless of who's writing the PRD or executing it; no cost-sensitive thresholds.
- **File**: prd-taskmaster/SKILL.md, Lines 237-247 — execution mode recommendation ("Sequential / Parallel / Full / Manual") is gated on user-criticality and user-experience, NOT on cost or model capability.

## The Assumption

PRD-Taskmaster assumes a single uniform LLM is doing all the work — discovery, PRD writing, validation interpretation, task execution, blind validation, security review. There is no notion that "writing the PRD" is a heavier judgment task than "running track-time.py", that some calls warrant a stronger model, or that token cost is a budget the framework should help manage. By absence, the framework communicates that model selection is the host platform's problem (Claude Code's auto-routing), not the skill's.

## Why This Is an Assumption

Peer frameworks (BMAD, get-shit-done, Claude Code itself) invest in explicit model tiering: heavier models for planning/review, lighter models for mechanical edits. PRD-Taskmaster could have introduced a "validation runs in cheap mode" pathway, or "discovery on Opus, code-gen on Sonnet" recommendation. It chose not to. The assumption is that the platform-default routing is good enough, OR that a single model is the realistic deployment shape, OR that cost is not a primary concern — any of these reflect a non-trivial belief about how the framework will be used.

## Implications

- The skill cannot price-shift work — every step pays the same per-token rate as every other.
- A user on a budget-constrained model (e.g., Haiku) gets the same SKILL.md and is expected to perform identically to a user on Opus.
- The "Planning is 95% of the work" slogan implicitly trusts the underlying model to do high-quality planning — there is no fallback if the model is too small for the discovery pass.
- The framework cannot adapt to model degradation (context-rot mid-execution) by switching to a fresh smaller model for cleanup tasks.
- This makes the framework portable across model versions but blind to the cost-quality tradeoffs that matter for production deployments.

## Dependencies and Conflicts

### Depends On
- The host platform handles model selection (Claude Code's defaults).
- The user does not need fine-grained cost control.
- The single available model is "good enough" for every step.

### Conflicts With
- BMAD's explicit cheap/expensive agent tiering.
- get-shit-done's per-stage model selection logic.
- Cost-conscious enterprise deployments where token budget is tracked.

### Related Patterns
- AI-judgment / script-mechanics separation does NOT include "AI tiering" — the script-tier is the only cost-saving mechanism.
- Defer-and-marshal (JSON-only outputs) is a token-frugality measure but not a cost-tier choice.

### Related Interceptions
- None — there are no interceptions that gate work on cost or model.

### Theory Linkage
- **error-theory** (architectural): the framework treats failures as content-shaped (vague PRD, missing tests) rather than capability-shaped (model can't reason that hard) — implicitly assuming uniform capability.
- **economic / cost-quality-tradeoff** (Pillar 2): the absence here is itself a position — the framework declines the trade.
