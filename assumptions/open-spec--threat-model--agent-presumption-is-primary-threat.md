# Assumption: Agent Over-Eagerness, Not Malice or Incompetence, Is the Primary Threat

## Metadata
- **Framework**: OpenSpec
- **Category**: threat-model
- **Explicitness**: implicit-structural
- **Strength**: hard-requirement
- **Date Extracted**: 2026-05-07

## Source Evidence

### Primary Source
- **File**: src/core/templates/workflows/archive-change.ts
- **Lines**: 25-26
- **Quote**:
> **IMPORTANT**: Do NOT guess or auto-select a change. Always let the user choose.

### Supporting Evidence
- **File**: src/core/templates/workflows/explore.ts, lines 13-15 — "**IMPORTANT: Explore mode is for thinking, not implementing.** ... you must NEVER write code or implement features."
- **File**: src/core/templates/workflows/continue-change.ts, line 73 — "STOP after creating ONE artifact".
- **File**: src/core/templates/workflows/new-change.ts, lines 70-72 — "Do NOT create any artifacts yet - just show the instructions / Do NOT advance beyond showing the first artifact template".
- **File**: src/core/templates/workflows/explore.ts, line 286 — "**Don't auto-capture** - Offer to save insights, don't just do it".
- **File**: src/core/templates/workflows/feedback.ts, lines 88-92 — "MUST show complete draft before submitting / MUST ask for explicit approval / DO NOT submit without user confirmation".
- **File**: WORKSPACE_REIMPLEMENTATION_DIRECTION.md, lines 416-444 — "Build only the next user-visible step. ... Do not start with: Target metadata machinery, Materialization, Adapter abstractions, Branch orchestration, Worktree orchestration, Multi-repo apply." Anti-over-engineering.
- **File**: src/core/templates/workflows/verify-change.ts, line 152 — "When uncertain, prefer SUGGESTION over WARNING, WARNING over CRITICAL". Anti-over-flagging.

## The Assumption

OpenSpec's threat model identifies *agent over-eagerness* — auto-selecting, auto-capturing, auto-implementing, scope-creeping, over-engineering, over-flagging — as the primary threat the framework defends against. Unlike BMAD which models the agent as a lying employee (`bmad--threat-model--agent-is-primary-adversary.md` — "NO LYING OR CHEATING"), OpenSpec's framing is gentler but structurally equivalent: the agent is helpful to a fault, and the framework is a series of speed bumps to prevent that helpfulness from cascading into damage. Defenses are repeated verbatim across skills (the "do NOT auto-select" warning lives in 7 of 11 workflow files), and the explore.ts skill is essentially one long stance-interception against drift.

## Why This Is an Assumption

A framework with a different threat model would prioritize different defenses. (a) **External-adversarial focus** would invest in prompt-injection scanning, input validation, sandboxing — OpenSpec does none of this. (b) **Agent-malice focus** would use moral language ("NO LYING") — OpenSpec uses procedural framing ("Do NOT guess"). (c) **Architectural-failure focus** (context rot, capability degradation) would invest in compaction and progressive loading — OpenSpec offloads context-management to the user. The remaining target — over-eagerness — is what each layer of OpenSpec specifically counters: STOP markers, AskUserQuestion mandates, anti-mirror warnings, soft severity calibration, anti-over-engineering rules.

## Implications

(1) **Defenses are emphasis-heavy, not enforcement-heavy.** Most interceptions are prose ("do NOT", "always", "STOP"), not platform restrictions. The framework trusts emphasis to redirect a helpful agent — a softer threat model than BMAD or Spec Kit. (2) **The user is the failure mode.** If the user rubber-stamps confirmations, the framework's defenses against over-eagerness collapse. There is no platform-level autonomy floor. (3) **Subagent-as-clean-context isn't isolation.** The archive-to-sync subagent handoff (archive-change.ts:67) is positioned as a workflow choice, not a security boundary; the spawned agent has the same tool access. (4) **The "core" profile** acts as a soft scope limiter — keeping new users away from the most reasoning-intensive over-eagerness vectors (bulk-archive's conflict resolution, verify's audit). (5) **Open documentation of failure modes.** `openspec-parallel-merge-plan.md` openly catalogs known failure modes — the framework treats agent failure as something to acknowledge and gradually fix, not to silence.

## Dependencies and Conflicts

### Depends On
- Recommended-tier models (Opus 4.5 / GPT 5.2) treat verbatim "do NOT" emphasis seriously enough to redirect.
- The user is responsive enough to disambiguation prompts to make the AskUserQuestion checkpoint meaningful.
- Over-eagerness is the dominant failure mode (rather than, e.g., laziness — agents *not* doing what they should). OpenSpec doesn't really anticipate the latter.

### Conflicts With
- BMAD's stronger threat model where agents are presumed to lie about completion and cheat (`bmad--threat-model--agent-is-primary-adversary.md`).
- Claude Code's reversibility-classification model (`claude-code--agent-capability--reversibility-classification-is-reliable.md`) which lets agents take "local, reversible actions freely" — OpenSpec is more conservative.
- Frameworks targeting prompt-injection threats (gsd, Spec Kit have some) — OpenSpec has none.

### Related Patterns
- Verbatim-repeated guardrails across skills (anti-eagerness emphasis)
- AskUserQuestion as disambiguation checkpoint
- Anti-over-engineering escalation (WORKSPACE_REIMPLEMENTATION_DIRECTION.md)
- Soft severity calibration (verify-change.ts:152)

### Related Interceptions
- "Do NOT guess or auto-select a change" (multiple files) — the canonical anti-eagerness interception.
- "**Don't auto-capture** - Offer to save insights, don't just do it" (explore.ts:286) — same family.
- "STOP after creating ONE artifact" (continue-change.ts:73) — structural rate-limit interception against over-completion.

### Theory Linkage
- Strongly supports an Error Theory positioned toward `psychological`: failures are dispositional (helpfulness drift), not architectural.
- Reinforces a Compliance Theory blending `persuasion-based` (verbatim emphasis, MUST/DO NOT framing) with light `structure-based` defenses (AskUserQuestion tool dependency, JSON contract).
- Connects to an Autonomy Theory toward `constant-oversight` for selection and authorship; `graduated-autonomy` for implementation work — the agent gets more rope as risk decreases.
