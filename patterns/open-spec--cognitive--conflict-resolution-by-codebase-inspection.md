# Pattern: Conflict Resolution by Codebase Inspection

## Metadata
- **Framework**: OpenSpec (v1.3.1)
- **Domain**: cognitive
- **Pattern Type**: analogical-reasoning
- **Rigidity**: mandatory (within bulk-archive)
- **Date Cataloged**: 2026-05-07

## Source Evidence

### Primary Source
- **File**: `OpenSpec/src/core/templates/workflows/bulk-archive-change.ts`
- **Lines**: 63-82
- **Quote**:
> 5. **Resolve conflicts agentically**
>
>    **For each conflict**, investigate the codebase:
>
>    a. **Read the delta specs** from each conflicting change to understand what each claims to add/modify
>
>    b. **Search the codebase** for implementation evidence:
>       - Look for code implementing requirements from each delta spec
>       - Check for related files, functions, or tests
>
>    c. **Determine resolution**:
>       - If only one change is actually implemented -> sync that one's specs
>       - If both implemented -> apply in chronological order (older first, newer overwrites)
>       - If neither implemented -> skip spec sync, warn user

### Additional Occurrences
- `bulk-archive-change.ts:166-197` — worked examples illustrating the reasoning: "Checking add-oauth: Delta adds 'OAuth Provider Integration' requirement / Searching codebase... found src/auth/oauth.ts implementing OAuth flow" (Example 1: only one implemented; Example 2: both implemented).
- `bulk-archive-change.ts:236-247` (guardrails): "Detect spec conflicts early and resolve by checking codebase / When both changes are implemented, apply specs in chronological order / Skip spec sync only when implementation is missing (warn user)".

## Pattern Description

When two or more changes touch the same capability spec (a delta-merge conflict), OpenSpec does not ask the user to resolve manually and does not have a programmatic merge tool that handles the case. Instead, the agent is asked to **resolve the conflict by inspecting external evidence** — namely, the codebase — to determine which of the conflicting deltas actually shipped.

The reasoning structure is:

1. Read both delta specs to extract requirement names and intent.
2. Search the codebase for implementation evidence per requirement (file references, function names, tests).
3. Classify the situation into one of three cases:
   - Only A implemented → apply A's deltas, skip B.
   - Both implemented → apply in chronological creation order (older first, newer overwrites).
   - Neither implemented → skip sync, warn user.
4. Record the chosen resolution with rationale ("found `src/auth/oauth.ts` implementing OAuth flow").

This is reasoning-by-external-evidence: the spec metadata alone is insufficient to resolve the conflict, so the agent grounds its decision in codebase facts. The pattern treats the **codebase as the tiebreaker oracle** when spec metadata is ambiguous.

## Underlying Theory

OpenSpec believes that delta conflicts cannot be resolved purely from textual or metadata-level information because the *real* state of the world is what's deployed in the code, not what's in the spec folders. Two failure modes follow without this pattern:

- **Premature merge** — applying both deltas mechanically when only one was actually built leaks unsourced requirements into main specs.
- **Pessimistic deferral** — refusing to merge any conflict and forcing manual resolution stalls bulk operations even when the resolution is obvious from the code.

The "inspect the codebase" move is OpenSpec's bet that LLMs are competent enough at evidence search to recover the ground truth that the metadata layer can't provide. It also encodes a specific theory of provenance: a spec change is "real" only when there's code to back it; an unimplemented delta is **conditional** until evidence appears.

The chronological-order rule for the both-implemented case is a separate provenance theory: when two implementations coexist, the newer one is presumed to be the latest intent. This is a calibrated guess, not a guarantee.

The pattern also contains an implicit confidence model: when uncertainty exceeds threshold (neither implementation found), the agent **escalates by warning** rather than guessing. Compare with verify's "prefer SUGGESTION over WARNING when uncertain" — both apply calibrated severity to ambiguous evidence.

## Mechanism

### Structure
1. **Build conflict map** — `capability -> [changes]`. Conflicts are capabilities with ≥2 changes.
2. **Per-conflict investigation**:
   - Read both delta spec files.
   - Extract requirement names from `### Requirement:` headers.
   - Issue codebase searches per requirement (keyword/symbol/path level).
   - Cross-reference matches.
3. **Classify** into one of three branches.
4. **Record resolution** as `{capabilityName, applyOrder: [changeIds], rationale: <evidence summary>}`.
5. **Display** in consolidated status table with `Conflicts` column and a footnote: `* Conflict resolution: auth spec: Will apply add-oauth then add-jwt (both implemented, chronological order)`.

### Enforcement
- **Prompt** — `bulk-archive-change.ts:63-82` lays out the procedure step-by-step.
- **Worked examples** — two ~15-line examples (`bulk-archive-change.ts:166-197`) provide calibration for what "implementation evidence" looks like ("found src/auth/oauth.ts implementing OAuth flow") and what "no evidence" looks like ("no JWT implementation found").
- **Guardrail** — "Detect spec conflicts early and resolve by checking codebase" (`bulk-archive-change.ts:239`).
- **Fallback** — when neither is implemented, the agent must `skip spec sync` and emit a warning, not silently proceed.

### Variations
- **Single-change archive** — `archive-change.ts` doesn't have this pattern (no parallel conflicts to resolve); the archive in singleton mode just runs sync if requested.
- **No-conflict bulk** — when `capability -> [changes]` has no entries with len ≥ 2, the conflict resolution stage is skipped entirely.
- **Manual override fallback** — the framework explicitly documents (in `openspec-parallel-merge-plan.md`) that this agentic resolution is a stopgap until structured fingerprints, scenario-level deltas, and conflict markers are implemented. The pattern is acknowledged as a **second-best until tooling catches up**.

## Cross-References

### Relies On Assumptions
- That agents can do reliable cross-file evidence search (the same assumption underpinning verify's Correctness dimension).
- That code presence is a sufficient proxy for "this requirement shipped" (vs. dead code or stubs).
- That chronological creation order is a reasonable default for both-implemented cases (encoded in the `.openspec.yaml` creation date metadata).

### Protected By Interceptions
- `bulk-archive-change.ts:236-238` — "Allow any number of changes / Always prompt for selection, never auto-select" — keeps the user in the approval loop even when the agent reasons autonomously.
- The "neither implemented → warn user" branch is itself an interception against guess-and-merge.

### Composes With Patterns
- `open-spec--cognitive--three-dimension-audit-reasoning` — uses similar "search codebase for evidence" reasoning.
- `open-spec--organizational--bulk-archive-conflict-resolution-pipeline` — the workflow structure that wraps this reasoning.
- `open-spec--cognitive--calibrated-severity-selection` — the "neither implemented → warn" branch is a severity calibration.

### Instances Across Frameworks
- **Spec Kit**: `analyze` produces an inconsistency report but does not auto-resolve; the user is the resolver.
- **BMAD**: spec-revision-loop-with-revert (`bmad--behavioral--spec-revision-loop-with-revert`) is the closest analog — also uses code state to inform spec decisions — but operates on a single change, not parallel deltas.
- **Claude Code**: subagent-based root-cause investigation (`claude-code--behavioral--obstacle-root-cause-recovery`) has the same "use external evidence to resolve uncertainty" instinct.
- This codebase-inspection-as-tiebreaker pattern is OpenSpec-distinctive among the analyzed frameworks; closest precedent is GSD's planner doing similar "verify by examining code" reasoning, but for design decisions rather than merge conflicts.

### Theory Linkage
Implements **quality-theory** strongly toward `outcome-correct` — a delta is "real" only if outcome (code) confirms it. Also implements **error-theory** at the architectural end: the framework documents the underlying parallel-merge bug honestly (`openspec-parallel-merge-plan.md`) and ships agentic resolution as a known stopgap rather than a permanent solution.

## Economic Attributes
- **Cost Tier**: high — codebase search per requirement across multiple changes is the most reasoning-intensive operation in the framework.
- **When to Skip**: when no conflicts exist (the common case); the pattern only fires when ≥2 changes touch the same capability.
- **Tradeoff**: high search cost in exchange for unblocking parallel work without manual merge. The framework openly acknowledges the alternative (programmatic merge with fingerprints) as the eventual better answer.
