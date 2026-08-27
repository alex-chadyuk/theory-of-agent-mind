# Pattern: Fan-Out / Fan-In via Bulk-Archive Multi-Select

## Metadata
- **Framework**: OpenSpec
- **Domain**: organizational
- **Pattern Type**: fan-out/fan-in
- **Rigidity**: strongly-recommended (for multi-change archival path; skill ships in expanded profile)
- **Date Cataloged**: 2026-05-07

## Source Evidence

### Primary Source
- **File**: src/core/templates/workflows/bulk-archive-change.ts
- **Lines**: 27–32
- **Quote**:
> 2. **Prompt for change selection**
> …
>    Use **AskUserQuestion tool** with multi-select to let user choose changes:
> …
>    - Allow any number of selections (1+ works, 2+ is the typical use case)

### Additional Occurrences
- **File**: src/core/templates/workflows/bulk-archive-change.ts, lines 237–238 — guardrail block repeating multi-select + never auto-select
- **File**: knowledge-base/frameworks/open-spec.md — describes agentic conflict resolution after selection

## Pattern Description

**Fan-out**: multiple active change folders may exist in parallel under `openspec/changes/`. **Fan-in**: `openspec-bulk-archive-change` gathers **one batch of user-selected changes** and then walks a structured resolution flow (conflict detection, ordering, per-requirement evidence) before mutating main specs. Unlike automatic parallel CI merge, the fan-in is **human-gated** by multi-select and **agent-executed** for reconciliation heuristics.

## Underlying Theory

Serial `archive` one change at a time is safe for isolated capabilities but **fails brownfield teams** shipping overlapping deltas. Bulk-archive acknowledges **multi-change reality** while trying to prevent the worst replace-ordering surprises through explicit batch reasoning — at the cost of **heavy token spend** on the reconciliation pass.

## Mechanism

### Structure
1. Enumerate active changes (via CLI/status patterns in skill body)
2. User multi-selects 2+ typical case
3. Agent detects overlaps, sequences chronologically when both implemented, etc.

### Enforcement
- Prompt text mandates AskUserQuestion multi-select and forbids auto-select
- Downstream archive/merge behavior still depends on core replace semantics (see merge-plan gap pattern)

### Variations
- Single-change `archive-change` is the simple serial path without fan-in orchestration layer

## Cross-References

### Relies On Assumptions
- `open-spec--user-interaction--user-as-final-selector.md`
- `open-spec--agent-capability--agents-can-resolve-conflicts-by-codebase-inspection.md`

### Protected By Interceptions
- Auto-select avoidance (thought / behavioral cluster)

### Composes With Patterns
- `open-spec--organizational--parallel-safety-and-merge-plan-gap.md`
- `open-spec--economic--bulk-archive-agentic-resolution-spend.md`

### Instances Across Frameworks
- GSD wave-based parallel execution; BMAD parallel review layers (different mechanism)

### Theory Linkage
- **Autonomy Theory** (human-batch gate), **Novelty Theory** (adaptive treatment for messy multi-change reality)

## Economic Attributes
- **Cost Tier**: high — multi-change + codebase search
- **When to Skip**: when only one change exists — use `archive-change` instead
- **Tradeoff**: Reduced surprise from overlapping work vs. complexity and model load
