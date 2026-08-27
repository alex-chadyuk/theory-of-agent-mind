# Assumption: Agents Can Perform "Intelligent Merging" of Partial Spec Deltas

## Metadata
- **Framework**: OpenSpec
- **Category**: agent-capability
- **Explicitness**: explicit
- **Strength**: hard-requirement
- **Date Extracted**: 2026-05-07

## Source Evidence

### Primary Source
- **File**: src/core/templates/workflows/sync-specs.ts
- **Lines**: 13-15, 109-115
- **Quote**:
> This is an **agent-driven** operation - you will read delta specs and directly edit main specs to apply the changes. This allows intelligent merging (e.g., adding a scenario without copying the entire requirement).
>
> ...
>
> **Key Principle: Intelligent Merging**
>
> Unlike programmatic merging, you can apply **partial updates**:
> - To add a scenario, just include that scenario under MODIFIED - don't copy existing scenarios
> - The delta represents *intent*, not a wholesale replacement
> - Use your judgment to merge changes sensibly

### Supporting Evidence
- **File**: src/core/templates/workflows/sync-specs.ts, lines 49-72 — the agent is asked to interpret ADDED / MODIFIED / REMOVED / RENAMED sections and to "Preserve scenarios/content not mentioned in the delta", "Find the requirement in main spec", "Apply the changes - this can be: Adding new scenarios (don't need to copy existing ones) / Modifying existing scenarios / Changing the requirement description".
- **File**: src/core/templates/workflows/archive-change.ts, lines 67 and 182 — when a sync is requested at archive time, the framework explicitly delegates to a subagent: "Use Task tool (subagent_type: 'general-purpose', prompt: 'Use Skill tool to invoke openspec-sync-specs ...')". The subagent is expected to reason its way through the merge.
- **File**: openspec-parallel-merge-plan.md, lines 4-6 — explicitly contrasts the agentic sync with the deterministic archive path: "The archive workflow ... rebuilds main specs by replacing entire requirement blocks with the content contained in the change delta. The delta format ... has no notion of base versions or scenario-level operations." The "intelligent" merge is what the framework wants to lean on, but the deterministic merge is what archive actually does — and is what loses data.
- **File**: src/core/templates/workflows/bulk-archive-change.ts, lines 124-125 — bulk archive's sync step also leans on "openspec-sync-specs approach (agent-driven intelligent merge)".

## The Assumption

OpenSpec assumes the LLM can outperform a deterministic merge tool when reconciling partial markdown deltas (ADDED/MODIFIED/REMOVED/RENAMED) into a main spec — including preserving unmentioned content, adding scenarios without copying surrounding ones, and "using judgment" on what should be added vs. updated. This is not a fallback path; sync-specs and bulk-archive's conflict resolution are explicitly described as `agent-driven`, in contrast to the simpler programmatic archive path.

## Why This Is an Assumption

A framework that disbelieved this capability would either: (a) require the change author to write the *full* future-state spec (the Spec Kit / "complete future state" approach the legacy `openspec-conventions/spec.md` actually documents at lines 60 and 309 — "Clean markdown (no diff syntax)"), or (b) build a structured AST-based merge (the long-term Phase 3 plan in `openspec-parallel-merge-plan.md`). OpenSpec instead bets that an LLM can reliably interpret intent ("add a scenario, don't replace the requirement") in markdown that has no machine-readable diff syntax. The assumption is empirically uncertain — there is no test fixture in `test/` that exercises an agent-driven sync, and the parallel-merge plan documents that even the simpler programmatic merge has a silent-data-loss bug.

## Implications

This shapes OpenSpec's core authoring ergonomics: change authors can write tiny deltas (one new scenario under `## MODIFIED Requirements`) without spelling out the entire requirement block, and the LLM is expected to fill in the rest. It also localizes risk: the brownfield-merge story explicitly hinges on agent quality. When the agent under-performs (forgets to preserve a sibling scenario, mis-identifies a requirement to modify), the silent data loss has no immediate detection — which is exactly the failure documented in `openspec-parallel-merge-plan.md`. The assumption also forces an **idempotency requirement** on the agent (sync-specs.ts:139: "The operation should be idempotent - running twice should give same result"), since agent-driven merges are not naturally idempotent.

## Dependencies and Conflicts

### Depends On
- LLMs can reliably distinguish "add a scenario" from "replace the requirement" given only markdown context.
- The host model has enough context window to read both the delta and the main spec at once.
- Recommended-tier models (Opus 4.5 / GPT 5.2 per README) have the reasoning depth to handle multi-section markdown merges.
- The user will manually verify merges if they distrust the result (sync is one of the warn-not-block paths).

### Conflicts With
- spec-kit's "agent rewrites the full future-state spec" model — Spec Kit avoids partial-merge risk by demanding the agent author the post-merge result.
- OpenSpec's *own* legacy convention in `openspec/specs/openspec-conventions/spec.md` (lines 60, 309): "Clean markdown (no diff syntax)" describing changes/[name]/specs/ as "Complete future state". The current sync-specs flow is partial-delta, contradicting that historical convention.
- bmad's structural prohibition on agent-driven merging into approved artifacts.

### Related Patterns
- Conflict-detection-then-agentic-resolution (bulk-archive-change.ts)
- Per-section delta application (ADDED/MODIFIED/REMOVED/RENAMED)
- Subagent handoff via host's `Task` tool

### Related Interceptions
- "Read both delta and main specs before making changes" (sync-specs.ts:135) — read-before-write protection.
- "Preserve existing content not mentioned in delta" (sync-specs.ts:136) — preservation rule.
- "The operation should be idempotent" (sync-specs.ts:139) — non-determinism countermeasure.

### Theory Linkage
- Likely supports a Quality Theory positioned toward `outcome-correct` rather than `process-correct`: the framework cares whether the merged spec is right, not whether the merge followed a deterministic algorithm.
- Connects to a Compliance Theory tilting `structure-based` for the format (delta sections) but `persuasion-based` for execution ("Use your judgment to merge changes sensibly").
