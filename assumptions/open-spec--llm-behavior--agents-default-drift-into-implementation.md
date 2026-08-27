# Assumption: Agents Default-Drift From Thinking Into Implementation

## Metadata
- **Framework**: OpenSpec
- **Category**: llm-behavior
- **Explicitness**: explicit
- **Strength**: hard-requirement
- **Date Extracted**: 2026-05-07

## Source Evidence

### Primary Source
- **File**: src/core/templates/workflows/explore.ts
- **Lines**: 13-17
- **Quote**:
> Enter explore mode. Think deeply. Visualize freely. Follow the conversation wherever it goes.
>
> **IMPORTANT: Explore mode is for thinking, not implementing.** You may read files, search code, and investigate the codebase, but you must NEVER write code or implement features. If the user asks you to implement something, remind them to exit explore mode first and create a change proposal. You MAY create OpenSpec artifacts (proposals, designs, specs) if the user asks—that's capturing thinking, not implementing.
>
> **This is a stance, not a workflow.** There are no fixed steps, no required sequence, no mandatory outputs. You're a thinking partner helping the user explore.

### Supporting Evidence
- **File**: src/core/templates/workflows/explore.ts, lines 281-284 — restated under Guardrails: "**Don't implement** - Never write code or implement features. Creating OpenSpec artifacts is fine, writing application code is not. **Don't fake understanding** - If something is unclear, dig deeper. **Don't rush** - Discovery is thinking time, not task time."
- **File**: src/core/templates/workflows/explore.ts, lines 460-463 — same guardrail block in the slash-command body.
- **File**: src/core/templates/workflows/new-change.ts, lines 70-72 — `new-change` STOPs after step 5 ("STOP and wait for user direction") and adds: "Do NOT create any artifacts yet - just show the instructions / Do NOT advance beyond showing the first artifact template".
- **File**: src/core/templates/workflows/continue-change.ts, lines 110-115 — single-step rate limit: "Create ONE artifact per invocation / Always read dependency artifacts before creating a new one / Never skip artifacts or create out of order".
- **File**: WORKSPACE_REIMPLEMENTATION_DIRECTION.md, lines 416-444 — "Implementation Discipline: Build only the next user-visible step. ... Avoid starting with internal abstractions unless they are required for the next user-visible capability. Do not start with: Target metadata machinery, Materialization, Adapter abstractions, Branch orchestration, Worktree orchestration, Multi-repo apply." Anti-over-engineering interception aimed at the implementing agent.

## The Assumption

OpenSpec assumes LLMs, when asked to "think about" or "plan" a change, will reliably slide into writing code if not prevented. The framework defends against this drift at three layers: (1) explore-mode's stance interception ("you must NEVER write code"), (2) new-change's "STOP and wait" hard stop, (3) continue-change's "ONE artifact per invocation, never skip", and (4) the workspace-reimplementation direction document's "build only the next user-visible step" anti-over-engineering rule. The defense pattern is repeated *across phases of the workflow*, not just at the explore boundary — implying drift is expected at every transition where the agent could "just go ahead and do it".

## Why This Is an Assumption

A framework that disbelieved this drift would not need explicit STOP markers. The repetition is empirically grounded in observed LLM behavior: high-capability models, when given a plan, often skip ahead to implementing it ("I'll go ahead and write that for you"). OpenSpec specifically distinguishes "create OpenSpec artifacts" (allowed in explore) from "write application code" (forbidden), revealing that the framework expects models to (a) treat both as "helping" and need to be told they are different, and (b) need explicit category boundaries because their default disposition is to produce code rather than to produce planning artifacts.

## Implications

This shapes the architecture of three skills that look similar but differ in drift-defense: (1) **explore.ts** — instruction-only ("you must NEVER write code"), accepts that there is no structural barrier. (2) **new-change.ts** — adds a hard "STOP after step 5" structural rate limit. (3) **continue-change.ts** — "STOP after creating ONE artifact" — even when the artifact graph has more `ready` artifacts the agent could create. The progression suggests OpenSpec's model: the closer the workflow gets to actually producing code, the more structural barriers it imposes, because instruction emphasis alone is insufficient. The pattern also explains why the `propose` skill (loop-until-applyRequires-done) is allowed to chain artifacts but is bounded by `applyRequires` — it stops at the boundary where the *next* action would be implementation, not artifact creation.

## Dependencies and Conflicts

### Depends On
- The agent recognizes the difference between "OpenSpec artifact" (markdown in `openspec/`) and "application code" (typically `src/`, `lib/`, etc.) — an inference the model must make from filesystem context.
- "STOP" actually halts the agent — for some models/hosts, "STOP" is a polite suggestion that is overridden by user momentum.
- The user understands they need to explicitly invoke the next step (`/opsx:continue`, `/opsx:apply`).

### Conflicts With
- Auto-mode-style frameworks (Claude Code's auto mode) where the agent is encouraged to chain steps unprompted.
- spec-kit's `implement` command, which the agent runs to *generate code from* the planning artifacts — spec-kit accepts the drift at a designated transition point.
- BMAD's "Absolutely DO NOT stop because of milestones, significant progress, or session boundaries" stance — BMAD wants the agent to keep going; OpenSpec wants it to stop and wait at every visible-step boundary.

### Related Patterns
- STOP-after-N rate limit (new-change.ts:59, continue-change.ts:73)
- Stance-not-workflow guardrail (explore.ts)
- Anti-over-engineering escalation (WORKSPACE_REIMPLEMENTATION_DIRECTION.md:416-444)

### Related Interceptions
- "you must NEVER write code or implement features" (explore.ts:15, 282, 304, 460) — quadruple-repeated thought interception.
- "STOP after creating ONE artifact" (continue-change.ts:73) — structural rate limit interception.
- "Build only the next user-visible step. ... Do not start with: Target metadata machinery, Materialization, ..." (WORKSPACE_REIMPLEMENTATION_DIRECTION.md:418, 435-441) — anti-over-engineering interception.

### Theory Linkage
- Likely supports an Error Theory positioned toward `psychological` (drift is a model disposition, not architectural).
- Connects to a Compliance Theory positioned mostly `structure-based` for new-change/continue-change (STOP semantics) but `persuasion-based` for explore (instruction emphasis only) — bimodal compliance scaling with risk.
