# Assumption: Agent Operations Are Non-Idempotent Unless Explicitly Constrained

## Metadata
- **Framework**: OpenSpec
- **Category**: llm-behavior
- **Explicitness**: explicit
- **Strength**: hard-requirement
- **Date Extracted**: 2026-05-07

## Source Evidence

### Primary Source
- **File**: src/core/templates/workflows/sync-specs.ts
- **Lines**: 134-139
- **Quote**:
> **Guardrails**
> - Read both delta and main specs before making changes
> - Preserve existing content not mentioned in delta
> - If something is unclear, ask for clarification
> - Show what you're changing as you go
> - The operation should be idempotent - running twice should give same result

### Supporting Evidence
- **File**: src/core/templates/workflows/sync-specs.ts, line 278 — verbatim duplicate in the slash-command body's guardrails.
- **File**: src/core/templates/workflows/sync-specs.ts, lines 53-54 — the implementation of idempotency: "**ADDED Requirements:** If requirement doesn't exist in main spec → add it / If requirement already exists → update it to match (treat as implicit MODIFIED)". The "already exists" branch is what makes a second run a no-op.
- **File**: src/core/templates/workflows/sync-specs.ts, line 109 — "**Key Principle: Intelligent Merging**" — the framework asks for *intelligence* AND *idempotency* together, recognizing the tension.
- **File**: openspec-parallel-merge-plan.md, lines 4-6 — the framework explicitly contrasts the agent-driven sync (idempotent-by-instruction) with the deterministic archive path (idempotent-by-construction): "rebuilds main specs by replacing entire requirement blocks". The replace-only deterministic path is naturally idempotent; the agentic intelligent-merge path is not, hence the explicit guardrail.

## The Assumption

OpenSpec assumes that LLM-driven operations are non-idempotent by default — that re-running the same agent task on the same inputs may produce different results — and that idempotency must be explicitly demanded as a constraint. The sync-specs guardrail is the only place in the OpenSpec corpus where idempotency is specifically named. The fact that the framework has to *say* "running twice should give same result" implies the framework expects a default where the agent might double-add, double-modify, or otherwise compound effects on a second run.

## Why This Is an Assumption

This is a behavioral claim about LLM stochasticity and pattern-completion: the model may interpret "ADDED" differently on a second pass when the requirement *already exists in the main spec*, potentially compounding additions or duplicating scenarios. The framework's response — explicitly defining "ADDED + already-exists = implicit MODIFIED" (line 53) plus "preserve existing content" plus "running twice should give same result" — is a layered defense: structural guidance for the common case plus a goal-level constraint for the agent to verify against. A framework that disbelieved this would not need to call out idempotency; deterministic merge code would handle it implicitly.

## Implications

This shapes the sync-specs UX in several ways. (1) **Repeated-run safety is the agent's responsibility, not the CLI's.** There is no CLI-side detection of "you already synced this delta"; the agent must check by reading the main spec first. (2) **The "treat as implicit MODIFIED" rule** (line 53) is the key idempotency primitive — without it, re-syncing a delta where ADDED requirements have already been applied would re-add them as duplicates, which the validator would then flag. (3) **Idempotency tension with intelligence.** Asking the agent to "use your judgment to merge changes sensibly" (line 114) and "be idempotent" (line 139) in the same prompt creates a known-hard task: judgment is non-deterministic; idempotency demands determinism. The framework accepts this tension and pushes resolution to the agent. (4) **Bulk-archive's chronological ordering** (`bulk-archive-change.ts:99 "apply add-oauth then add-jwt (both implemented, chronological order)"`) is itself an idempotency pattern — same inputs always produce the same merge order.

## Dependencies and Conflicts

### Depends On
- The agent reads both delta and main specs before each sync (read-before-write).
- The agent recognizes when a requirement "already exists" in main spec (header-matching capability).
- The recommended-tier model (Opus 4.5 / GPT 5.2) handles the judgment-vs-idempotency tension.
- The validator catches duplicate-header outcomes if idempotency fails.

### Conflicts With
- Programmatic merge tools (e.g., the deterministic archive path) which achieve idempotency by construction.
- Frameworks that wrap agent calls in transactional retries (BMAD's "absolutely DO NOT stop" stance assumes the agent will re-attempt, which IS a form of non-idempotency assumption — but BMAD doesn't ask for idempotency explicitly).
- Spec Kit's "complete future state" model where the second run is just "rewrite the post-merge spec from scratch" — naturally idempotent.

### Related Patterns
- Read-before-write idempotency pattern
- "Already-exists → implicit MODIFIED" upsert pattern
- Chronological ordering as deterministic tie-breaker (bulk-archive)

### Related Interceptions
- "The operation should be idempotent - running twice should give same result" (sync-specs.ts:139, 278) — direct goal-level interception.
- "Read both delta and main specs before making changes" (sync-specs.ts:135) — structural precondition for idempotency.

### Theory Linkage
- Likely supports an Error Theory positioned toward `psychological` (the LLM's pattern-completion, not memory degradation, drives the non-idempotency).
- Connects to a Compliance Theory blending `persuasion-based` (goal-level "should be idempotent") and `structure-based` (the upsert rule structurally prevents duplicates).
- Tension with a Quality Theory positioned `outcome-correct`: idempotency is process-correctness, not outcome-correctness; OpenSpec's invocation is unusual.
