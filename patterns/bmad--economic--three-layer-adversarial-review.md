# Pattern: Three-Layer Adversarial Review

## Metadata
- **Framework**: BMAD-METHOD
- **Domain**: economic
- **Pattern Type**: cost-quality-tradeoff
- **Rigidity**: strongly-recommended
- **Date Cataloged**: 2026-03-31

## Source Evidence

### Primary Source
- **File**: src/bmm-skills/4-implementation/bmad-code-review/steps/step-02-review.md
- **Lines**: 14-26
- **Quote**:
> - The Blind Hunter subagent receives NO project context — diff only.
> - The Edge Case Hunter subagent receives diff and project read access.
> - The Acceptance Auditor subagent receives diff, spec, and context docs.
>
> ...
>
> - **Blind Hunter** — receives `{diff_output}` only. No spec, no context docs, no project access. Invoke via the `bmad-review-adversarial-general` skill.
> - **Edge Case Hunter** — receives `{diff_output}` and read access to the project. Invoke via the `bmad-review-edge-case-hunter` skill.
> - **Acceptance Auditor** (only if `{review_mode}` = `"full"`) — receives `{diff_output}`, the content of the file at `{spec_file}`, and any loaded context docs.

### Additional Occurrences
- src/bmm-skills/4-implementation/bmad-code-review/steps/step-02-review.md, lines 17-18: "Launch parallel subagents without conversation context. If subagents are not available, generate prompt files in `{implementation_artifacts}` — one per reviewer role below — and HALT."
- src/bmm-skills/4-implementation/bmad-code-review/steps/step-03-triage.md, lines 32-39: Four-category classification: decision_needed, patch, defer, dismiss — with dismiss findings dropped entirely.
- src/bmm-skills/4-implementation/bmad-quick-dev/step-04-review.md, lines 26-29: Quick Dev uses the same 3-layer review with identical roles (Blind hunter, Edge case hunter, Acceptance auditor).
- src/bmm-skills/4-implementation/bmad-quick-dev/step-04-review.md, lines 34-45: Cascading classification with loopback: intent_gap and bad_spec trigger code revert and spec revision. Spec loop capped at 5 iterations.
- src/bmm-skills/4-implementation/bmad-code-review/steps/step-02-review.md, line 27: Subagent failure handling: "If any subagent fails, times out, or returns empty results, append the layer name to `{failed_layers}` and proceed with findings from remaining layers."

## Pattern Description

BMAD invests in three parallel, independently-scoped review subagents for every code review — both in the dedicated code review workflow and in Quick Dev's integrated review step. Each layer sees a deliberately different slice of context: the Blind Hunter sees only the diff (no context anchoring), the Edge Case Hunter sees the diff plus project code (can trace dependencies), and the Acceptance Auditor sees diff, spec, and context docs (can validate against intent). This information asymmetry is intentional — it prevents all reviewers from anchoring on the same context and missing the same blind spots.

The review output then goes through structured triage: deduplication, four-category classification (decision_needed, patch, defer, dismiss), and cascading processing where spec-level issues trigger full code reversion and re-derivation rather than incremental patches.

## Underlying Theory

A single reviewer (human or AI) anchored on the same context as the implementer will reproduce the implementer's blind spots. By deliberately restricting context for some reviewers, the framework forces different failure modes: the Blind Hunter catches pure code issues invisible to someone who "knows what it's supposed to do," while the Acceptance Auditor catches spec deviations invisible to someone reviewing code in isolation. The parallel execution is also an economic choice — running three subagents in parallel costs the same wall-clock time as one.

The cascading triage reflects a belief that spec-level errors cannot be fixed by code patches. If the spec is wrong, re-deriving the code from the corrected spec produces more coherent results than surgically patching around the error.

## Mechanism

### Structure
1. Three parallel subagents, each with different context scope
2. Structured triage: normalize → deduplicate → classify → cascade
3. Classification categories: decision_needed > bad_spec > patch > defer > dismiss
4. Cascading processing: higher-severity categories preempt lower ones
5. Spec loop with 5-iteration cap as safety valve

### Enforcement
- Subagents receive "NO conversation context" — explicit context isolation
- Classification rules are prescriptive: "When uncertain between categories, prefer the more conservative classification"
- Spec loop cap: "If it exceeds 5, HALT and escalate to the human"
- Failed layer tracking: incomplete reviews are flagged, not hidden

### Variations
- **Full review** (`review_mode = "full"`): All three layers active
- **No-spec review** (`review_mode = "no-spec"`): Acceptance Auditor skipped; decision_needed findings reclassified as patch or defer
- **Quick Dev review**: Same three layers but with additional loopback classification (intent_gap triggers re-planning)
- **One-shot review**: Reduced to adversarial-general only (Blind Hunter equivalent), with simplified 3-category triage (patch/defer/reject)
- **Subagent-unavailable fallback**: Generate prompt files and HALT for manual execution, ideally on a different LLM

## Cross-References

### Relies On Assumptions
- Single-LLM review reproduces the implementer's blind spots (motivates context isolation)
- Spec-level errors cannot be fixed by code-level patches (motivates cascading classification)
- Parallel subagent execution is cost-effective (three agents in parallel ≈ one agent in time)

### Protected By Interceptions
- Context isolation (subagents get "NO conversation context")
- Spec loop cap (5 iterations before human escalation)
- Failed layer warning (incomplete reviews are flagged)

### Composes With Patterns
- Quick Flow bypass (even the fast path retains adversarial review)
- Step-file micro-architecture (review is a step in the workflow sequence)
- Checkpoint-gated progression (review findings can halt the workflow)

### Instances Across Frameworks
- **Superpowers**: Uses a two-stage review (pipeline-with-hard-gates) but without the information-asymmetry design. Superpowers' reviewers see the same context — the differentiation is in review stage (pre-commit vs post-commit), not in context scope.
- **Get-Shit-Done**: Uses goal-backward verification and four-level verification depth, but verification is integrated into the executor agent rather than delegated to independent reviewers. GSD's approach is cheaper (no subagent spawning) but lacks the blind-spot diversity that context isolation provides.

### Theory Linkage
The three-layer design is an application of defense-in-depth from security engineering: each layer catches different classes of defects, and the layers are independent so a failure in one does not compromise the others. The information asymmetry adds an adversarial dimension — reviewers are deliberately deprived of context to force orthogonal failure modes.

## Economic Attributes
- **Cost Tier**: high (3 parallel subagents per review, potentially with different LLMs)
- **When to Skip**: One-shot route reduces to single adversarial review. No-spec mode drops the Acceptance Auditor. When subagents are unavailable, the framework falls back to manual execution.
- **Tradeoff**: Three parallel review layers consume 3x the compute of a single review, but catch categorically different classes of defects. The framework considers this cost justified because review is the last line of defense before code ships — the cost of a missed defect exceeds the cost of three review agents. The cascading triage (revert-and-rederive for spec-level issues) adds further cost but prevents the accumulation of incoherent patches.
