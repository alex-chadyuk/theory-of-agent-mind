# Pattern: Parallel Review Layers

## Metadata
- **Framework**: BMAD-METHOD
- **Domain**: organizational
- **Pattern Type**: fan-out
- **Rigidity**: mandatory
- **Date Cataloged**: 2026-03-31

## Source Evidence

### Primary Source
- **File**: src/bmm-skills/4-implementation/bmad-code-review/steps/step-02-review.md
- **Lines**: 8-27
- **Quote**:
> 2. Launch parallel subagents without conversation context. If subagents are not available, generate prompt files in `{implementation_artifacts}` -- one per reviewer role below -- and HALT. Ask the user to run each in a separate session (ideally a different LLM) and paste back the findings.
>
>    - **Blind Hunter** -- receives `{diff_output}` only. No spec, no context docs, no project access. Invoke via the `bmad-review-adversarial-general` skill.
>
>    - **Edge Case Hunter** -- receives `{diff_output}` and read access to the project. Invoke via the `bmad-review-edge-case-hunter` skill.
>
>    - **Acceptance Auditor** (only if `{review_mode}` = `"full"`) -- receives `{diff_output}`, the content of the file at `{spec_file}`, and any loaded context docs.

### Additional Occurrences

**Quick-dev review** (src/bmm-skills/4-implementation/bmad-quick-dev/step-04-review.md, lines 24-29):
> Launch three subagents without conversation context.
> - **Blind hunter** -- receives `{diff_output}` only. No spec, no context docs, no project access.
> - **Edge case hunter** -- receives `{diff_output}` and read access to the project.
> - **Acceptance auditor** -- receives `{diff_output}`, `{spec_file}`, and read access to the project.

**One-shot review** (src/bmm-skills/4-implementation/bmad-quick-dev/step-oneshot.md, lines 21-22):
> Invoke the `bmad-review-adversarial-general` skill in a subagent with the changed files. The subagent gets NO conversation context -- to avoid anchoring bias.

**Subagent failure handling** (src/bmm-skills/4-implementation/bmad-code-review/steps/step-02-review.md, lines 27-28):
> 3. **Subagent failure handling**: If any subagent fails, times out, or returns empty results, append the layer name to `{failed_layers}` (comma-separated) and proceed with findings from the remaining layers.

**Different LLM recommendation** (src/bmm-skills/4-implementation/bmad-dev-story/workflow.md, line 443):
> **Tip:** For best results, run `code-review` using a **different** LLM than the one that implemented this story.

## Pattern Description

BMAD implements code review as three parallel review layers, each with deliberately different information access and analytical methods:

1. **Blind Hunter** (adversarial-general): Receives ONLY the diff. No spec, no context, no project access. Reviews with "extreme skepticism" and must find at least 10 issues. This is the "what looks wrong in isolation?" perspective.

2. **Edge Case Hunter** (edge-case-hunter): Receives the diff plus project read access. Uses "exhaustive path enumeration" to mechanically walk every branch. This is the "what paths are unhandled?" perspective.

3. **Acceptance Auditor**: Receives the diff, spec, and context docs. Checks for spec violations, AC deviations, and contradictions. This is the "does this match what was specified?" perspective.

Each reviewer is spawned as an independent subagent with NO conversation context from the implementing agent. This prevents anchoring bias -- the reviewer cannot be influenced by the implementer's reasoning or justifications.

## Underlying Theory

A single reviewer with full context tends to anchor on the implementer's approach and rationalize decisions. By structuring review as three independent perspectives with asymmetric information:
- The blind hunter catches problems that context would make invisible (the "fresh eyes" effect)
- The edge case hunter catches systematic completeness gaps
- The acceptance auditor catches spec deviations that both others would miss

The recommendation to use a different LLM for review addresses model-level anchoring: an LLM reviewing its own output tends to confirm its own reasoning patterns.

## Mechanism

### Structure
1. Orchestrator gathers diff, spec, and context
2. Three subagents spawned in parallel with deliberately different inputs
3. Each subagent uses a specialized review skill
4. Findings collected from all layers
5. Failed layers tracked but do not block review
6. Findings passed to triage step for classification

### Enforcement
- "NO conversation context" for all review subagents
- Information isolation: blind hunter gets diff only; edge case hunter gets diff + project; acceptance auditor gets diff + spec + context
- Graceful degradation: failed layers tracked but review proceeds
- Fallback for no subagent support: generate prompt files for separate sessions
- "Ideally a different LLM" recommendation for maximum independence

### Variations
- **Full code review**: All three layers with triage and classification
- **Quick-dev review**: Same three layers with cascading classification
- **One-shot review**: Single blind hunter (reduced ceremony for zero-blast-radius changes)
- **No-spec mode**: Two layers only (acceptance auditor skipped when no spec available)

## Cross-References

### Relies On Assumptions
- Single reviewers with full context anchor on the implementer's approach
- Information asymmetry produces more diverse findings than identical context
- Model-level anchoring makes self-review less effective (use different LLM)
- Three independent perspectives catch more issues than one thorough review

### Protected By Interceptions
- "NO conversation context" prevents anchoring on implementation reasoning
- Graduated information access forces different analytical approaches
- Failed layer tracking prevents incomplete reviews from appearing complete
- Prompt file fallback ensures review happens even without subagent support

### Composes With Patterns
- Anti-bias protocol (information asymmetry prevents convergence)
- Exhaustive path enumeration (edge case hunter's method)
- Spec revision loop (review findings feed into cascading classification)
- Triage and classification (findings processed in next step)

### Instances Across Frameworks
- **Superpowers**: two-stage-review uses separate review passes but within a single process and with the same information; BMAD's information isolation is more aggressive
- **Get-Shit-Done**: fan-out-fan-in-research spawns parallel subagents for research but not for adversarial review
- BMAD's three-layer parallel review with deliberate information asymmetry is unique across all analyzed frameworks
