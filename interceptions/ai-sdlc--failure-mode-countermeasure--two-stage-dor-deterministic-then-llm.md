# Interception: Two-Stage DoR — Deterministic Stage A Then LLM Stage B

## Metadata
- **Framework**: AI-SDLC (plugin v0.8.1)
- **Type**: failure-mode-countermeasure
- **Target Failure Mode**: Costly LLM dispatch under uncertainty — VISION.md's "cost-asymmetry argument": "AI decisions made under uncertainty mid-execution are expensive and often wrong." Without frontloaded clarification, the developer subagent guesses intent mid-task.
- **Delivery Mechanism**: RFC-0011 two-stage DoR gate — Stage A (deterministic regex / link / structure checks <100ms, free) decides easy cases; Stage B (LLM `refinement-reviewer` agent) handles semantic gates only when Stage A can't
- **Date Cataloged**: 2026-05-11

## Source Evidence

- **File**: knowledge-base/frameworks/ai-sdlc.md "Quality Assurance Model"
- **Lines**: 370
- **Quote**:
> 5. **Definition-of-Ready gate** (RFC-0011): two-stage admission filter — Stage A is deterministic (regex / link / structure, <100ms, free); Stage B is the only LLM call (`refinement-reviewer` agent). `evaluationMode: enforce` refuses dispatch on `needs-clarification` verdicts.

- **File**: ai-sdlc-plugin/agents/refinement-reviewer.md (referenced)
- **Quote**: per framework report — "RFC-0011 Stage B DoR evaluator; scores semantic gates (4 = scope bounded, 6 = done-state describable) Stage A could not decide."

## The Interception

### Trigger
A task is dispatched (autonomous orchestrator picks it up, or `/ai-sdlc execute` invocation). Before dispatch, DoR runs:
- **Stage A**: deterministic checks on task structure (acceptance criteria present, links resolve, frontmatter shape valid).
- **Stage B**: if Stage A can't decide on semantic gates (scope bounded? done-state describable?), invoke the `refinement-reviewer` agent.

### Redirect
- Stage A `pass` → proceed to dispatch.
- Stage A `fail` → task moved to `needs-clarification` status with deterministic gate names listed.
- Stage A `defer-to-stage-b` → invoke Stage B (the only LLM call in DoR pipeline).
- Stage B `pass` → proceed.
- Stage B `needs-clarification` → task moved to `needs-clarification` status; operator-facing comment thread opened via `<!-- ai-sdlc:dor-comment -->` marker.

### Mechanism
- `pipeline-cli/src/dor/stage-a.ts` — deterministic predicates.
- `pipeline-cli/src/dor/stage-b.ts` — invokes `refinement-reviewer` agent.
- `pipeline-cli/src/dor/composite.ts` — orchestrates both.
- `pipeline-cli/src/dor/auto-pass.ts` — short-circuit for already-passed tasks.
- `pipeline-cli/src/dor/comment-loop.ts` — operator dialogue surface.
- `.ai-sdlc/dor-config.yaml` — `evaluationMode: enforce` (flipped from warn-only on 2026-05-03).

## Failure Mode Analysis

### What Goes Wrong Without This
Developer subagent dispatched with vague task: "improve error handling." It guesses what "improve" means, implements something, reviewers may or may not flag, operator triages. Cost of clarification post-hoc >> cost of clarification upfront.

The VISION.md cost-asymmetry argument quantifies: mid-execution decisions are expensive (compute spent, reviewer cycles consumed, operator triage time). DoR frontloads.

### How Common Is This Failure
The framework treats this as the *headline* operational improvement. RFC-0011 is dedicated.

### Model Specificity
General.

## Layering

### Layer Depth
First-order architectural countermeasure with two-stage cost-optimisation. Stage A is the deterministic-first filter; Stage B is the LLM-as-judge fallback. The architecture explicitly mirrors the framework's broader "mechanical → hook, never LLM" principle but with LLM as fallback for genuinely semantic judgment.

### Related Interceptions
- `ai-sdlc--attention-director--dor-gate-needs-clarification-refusal` — the dispatch refusal
- `ai-sdlc--priority-override--admission-filter-chain-order` — the chain ordering
- `ai-sdlc--failure-mode-countermeasure--cost-asymmetry-frontloading` — the broader pattern

### Guards Pattern
Guards the contract-execution pattern. Reinforces the framework's specification-theory in the formal-translation direction.

### Based On Assumption
Most tasks pass Stage A; Stage B is the exception. The 80/20 split optimises both speed and cost. The Stage B LLM is the framework's only LLM-as-judge call in the DoR pipeline.

## Effectiveness

### Evidence of Effectiveness
- Provenance: RFC-0011 + AISDLC-115.5 (Phase 4).
- `evaluationMode: enforce` flipped from warn-only 2026-05-03, indicating accumulated confidence.
- Calibration via `dor-corpus` aggregator.
- Stage A's <100ms latency is documented.

### Potential Weaknesses
- Stage B is LLM-driven; can produce false-positive `needs-clarification` (over-asking).
- Stage A's regex checks can false-pass tasks that look structured but are semantically vague.
- The comment-loop UX requires operator engagement.

### Comparable Approaches
Spec Kit has analogous constitution-as-cascade-anchor but at a different layer. AI-SDLC's distinction is the two-stage A-then-B with explicit cost optimization.

## Theory Linkage

Anchors **specification-theory** in the formal-translation direction. Anchors **economic-theory** at the cost-asymmetry-frontloading level.
