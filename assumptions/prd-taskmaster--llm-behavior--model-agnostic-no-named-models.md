# Assumption: Model-Agnostic — No Behavior Tuned to Specific Models

## Metadata
- **Framework**: PRD-Taskmaster
- **Category**: llm-behavior
- **Explicitness**: implicit-absence
- **Strength**: background-assumption
- **Date Extracted**: 2026-05-07

## Source Evidence

### Primary Source
- **File**: prd-taskmaster/SKILL.md, prd-taskmaster/SKILL.md.pre-codify, prd-taskmaster/script.py
- **Lines**: (entire bodies)
- **Quote**:
> (None of these files name a specific LLM model — no "Claude 3.5", "Sonnet 4", "Opus", "GPT-4", "Haiku". The skill is platform-named for "Claude Code" but model-agnostic about WHICH Claude.)

### Supporting Evidence
- **File**: prd-taskmaster/scripts/setup-taskmaster.sh — the *only* model name in the entire repo: `"model": "claude-sonnet-4"` written as a placeholder into a fallback `.taskmaster/config.json` that the v3 flow does not use.
- **File**: prd-taskmaster/templates/CLAUDE.md.template, Lines 21-25 — "Using with Claude Code CLI: This file is named `CLAUDE.md` and will be automatically read by Claude Code when working in this project directory." — platform-named, not model-named.
- **File**: prd-taskmaster/README.md, Lines 41-119 — installation instructions are split between "Claude Code CLI" and "Codex (Untested)"; both are agent platforms, not specific models.
- **File**: prd-taskmaster/SKILL.md, frontmatter — `name: prd-taskmaster`, no model declaration.

## The Assumption

PRD-Taskmaster assumes whatever model the user is running (Sonnet, Opus, Haiku, Codex's underlying model, future models) will execute the workflow indistinguishably. The framework does not name models, does not detect them, does not condition behavior on them, and does not warn the user when capabilities might be insufficient. By absence, it asserts that its design is robust across the LLM-capability range that ships behind Claude Code / Codex.

## Why This Is an Assumption

Peer frameworks (BMAD with implicit tiers, Claude Code with auto-routing, get-shit-done with explicit per-stage selection) DO model the LLM as multiple-tiered. PRD-Taskmaster's silence on this is a position. A framework that did the opposite would (a) declare a minimum-capability model, (b) tune emphasis level to model strength, (c) feature-detect to choose Sonnet vs Opus for the heavy planning steps. The single-Sonnet-4 placeholder in the legacy `setup-taskmaster.sh` is the only fingerprint of model awareness in the codebase, and it sits in a file the v3 flow doesn't even use.

## Implications

- A user on Haiku gets the same SKILL.md as a user on Opus and is expected to produce the same 12-section PRD.
- The framework cannot adapt its emphasis density to model capability (e.g. add more "MANDATORY" markers for weaker models).
- It is portable across model versions over time — including Anthropic releasing new Claude Sonnet/Opus, the SKILL doesn't need to change.
- It cannot leverage model-specific features (Opus extended thinking, Sonnet's structured-output stability, Haiku's speed) — all uniform.
- If a future model is BAD at JSON parsing or numbered-procedure following, the framework's structure-based compliance bet collapses without warning.

## Dependencies and Conflicts

### Depends On
- The platform (Claude Code, Codex) selects an appropriate model.
- Modern Claude-class models follow numbered procedures + JSON parsing reliably.
- Model variation is small enough that uniform instructions work across the lineup.

### Conflicts With
- Frameworks with explicit model-tiering (BMAD, get-shit-done).
- Workflows that need per-stage model swaps.
- Cost-conscious deployments where Haiku-vs-Opus matters.

### Related Patterns
- AI-judgment / script-mechanics separation as model-independent shape.
- JSON-marshaled outputs as model-agnostic substrate.

### Related Interceptions
- None — there are no interceptions conditioned on model identity.

### Theory Linkage
- **compliance-theory** (structure-based, model-independent): structural constraints work the same way regardless of model identity, so the framework can avoid model-specific tuning.
- **economic / cost-quality-tradeoff**: declined — the framework treats model capability as a uniform constant, foregoing cost-quality optimization opportunities.
