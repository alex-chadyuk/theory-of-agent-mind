# Pattern: Three-Dimension Audit Reasoning (Completeness × Correctness × Coherence)

## Metadata
- **Framework**: OpenSpec (v1.3.1)
- **Domain**: cognitive
- **Pattern Type**: decomposition
- **Rigidity**: mandatory (within verify skill)
- **Date Cataloged**: 2026-05-07

## Source Evidence

### Primary Source
- **File**: `OpenSpec/src/core/templates/workflows/verify-change.ts`
- **Lines**: 45-52
- **Quote**:
> 4. **Initialize verification report structure**
>
>    Create a report structure with three dimensions:
>    - **Completeness**: Track tasks and spec coverage
>    - **Correctness**: Track requirement implementation and scenario coverage
>    - **Coherence**: Track design adherence and pattern consistency
>
>    Each dimension can have CRITICAL, WARNING, or SUGGESTION issues.

### Additional Occurrences
- `verify-change.ts:54-110` — explicit per-dimension procedure: Completeness (tasks + spec coverage), Correctness (requirement implementation mapping + scenario coverage), Coherence (design adherence + code-pattern consistency).
- `verify-change.ts:111-145` — report-emission template requires a per-dimension scorecard plus issues bucketed by severity.
- `verify-change.ts:147-153` — per-dimension heuristics: Completeness (objective checklist items), Correctness (keyword search + reasonable inference), Coherence (glaring inconsistencies, no nitpicks).
- `verify-change.ts:155-160` — graceful degradation: skip dimensions whose inputs are absent (no specs ⇒ skip Correctness; no design ⇒ skip Coherence).

## Pattern Description

When the agent verifies an implementation, it must factor "is this change ready to archive?" into three orthogonal questions and answer each independently:

- **Completeness** — are all promised parts present? (tasks: every `- [ ]` is `- [x]`; specs: every `### Requirement:` has visible implementation evidence in code.)
- **Correctness** — does the present implementation match the promise? (each requirement maps to code that actually realizes it; each scenario is covered by code or tests.)
- **Coherence** — does the implementation cohere with the framing decisions? (design.md decisions are honored; code patterns match project conventions.)

Each issue found in any dimension is also tagged on a second axis — `CRITICAL` / `WARNING` / `SUGGESTION` — yielding a 3×3 product matrix the agent must populate. The output is a scorecard (one row per dimension) plus three buckets of issues sorted by severity.

This is a deliberate decomposition of "is it good?" into three independently auditable questions. The agent must reason in each dimension without conflating them — for example, a fully-checked tasks.md (Completeness ✓) can still have CRITICAL Correctness issues if the code doesn't realize the requirements.

## Underlying Theory

OpenSpec believes single-axis verification is too coarse: agents asked "is the change done?" tend to either over-claim (when tasks.md looks tidy) or over-flag (when any nit appears). The three-dimension factoring intercepts both modes:

1. **Anti-over-claim** — Completeness alone (tasks ticked off) is insufficient because checkboxes are agent-controlled. Correctness asks the harder question: do the checked-off tasks actually realize the spec? Coherence asks the next layer: does the realization match the design rationale?
2. **Anti-over-flag** — by giving the agent three buckets and a calibrated severity scale, it can record every observation without making everything CRITICAL. Pattern nits become SUGGESTION; design divergences become WARNING; missing requirements become CRITICAL.

The pattern also operationalizes the framework's broader "specs are testable" theory: Correctness is the dimension where scenarios become evidence searches. If the team writes specs in mechanism prose, Correctness collapses (nothing to search for); if they write behavior-first specs, Correctness yields specific code-location citations. The dimension structure thus rewards spec discipline at audit time.

## Mechanism

### Structure
1. **Initialize** the report with three dimensions and an empty bucket for each severity within each dimension.
2. **Completeness** — Walk `contextFiles.tasks` parsing `- [ ]` vs `- [x]`. For each delta-spec requirement, search the codebase for keyword evidence; flag missing implementations as CRITICAL.
3. **Correctness** — For each requirement, search code for evidence; if found, assess match-to-intent. For each scenario (#### Scenario:), check coverage in code/tests. Divergences are WARNING.
4. **Coherence** — Read design.md for `Decision:` / `Approach:` / `Architecture:` headings; verify implementation honors them. Check code-pattern consistency; deviations are SUGGESTION.
5. **Emit** scorecard table + three-severity buckets with file:line citations and actionable recommendations.

### Enforcement
- **Prompt** — verify-change.ts hard-codes the three-dimension structure; the agent cannot select two dimensions.
- **Output format** — the report template (`verify-change.ts:115-145`) bakes the three dimensions into the scorecard.
- **Heuristics** — explicit per-dimension guidance prevents an agent from running the same logic across dimensions ("Completeness: focus on objective checklist items"; "Correctness: keyword search, reasonable inference"; "Coherence: glaring inconsistencies, don't nitpick style").
- **Graceful degradation** — when an input is missing, the corresponding dimension is *skipped and noted*, not silently dropped, preserving auditability.

### Variations
- **Tasks-only mode** — if only tasks.md exists, only Completeness runs; the report explicitly notes which dimensions were skipped.
- **Tasks + specs** — Completeness + Correctness run, Coherence skipped.
- **Full** — all three dimensions run.
- **Self-host instance** — `openspec/specs/opsx-verify-skill/spec.md` defines the same axes as a behavioral contract for the skill itself, illustrating the convention.

## Cross-References

### Relies On Assumptions
- That LLMs can do multi-file evidence search reliably enough to support Correctness (the framework explicitly accepts "reasonable inference - don't require perfect certainty").
- That design.md decisions are stated as identifiable headings the agent can extract.
- That dimension orthogonality is preserved by the prose — i.e., a "design decision not followed" finding belongs in Coherence, not Correctness.

### Protected By Interceptions
- `verify-change.ts:152` — "When uncertain, prefer SUGGESTION over WARNING, WARNING over CRITICAL" (`open-spec--cognitive--calibrated-severity-selection`).
- `verify-change.ts:153` — "Every issue must have a specific recommendation with file/line references" prevents vague reports.
- The 3×3 product structure itself intercepts the "everything is critical" failure mode by forcing severity selection per finding.

### Composes With Patterns
- `open-spec--cognitive--calibrated-severity-selection` — the severity axis of the 3×3 matrix.
- `open-spec--cognitive--behavior-first-specification` — Correctness is computable only because specs name behaviors.
- `open-spec--organizational--three-dimension-verify-audit-layer` (organizational counterpart) — the structural counterpart.

### Instances Across Frameworks
- **Spec Kit**: `analyze` produces a severity-tagged report similar in spirit; OpenSpec's three-dimension factoring is more disciplined.
- **BMAD**: parallel review layers (`bmad--organizational--parallel-review-layers`) decomposes review across personas; OpenSpec decomposes across audit dimensions in a single pass.
- **Claude Code**: Verification Specialist's scan-first phase (referenced in `claude-code--cognitive--phase-gated-decomposition`) has a "scan for claims, scan for shortcuts" structure, but uses time-ordering rather than orthogonal dimensions.

### Theory Linkage
Implements **quality-theory** at a hybrid position: Completeness is `process-correct` (process artifacts ticked), Correctness is `outcome-correct` (code realizes promise), Coherence is `process-correct` again (design honored). The three-dimension form lets OpenSpec hold both ends of the spectrum simultaneously rather than picking one. Also implements **autonomy-theory** via non-blocking verify (verify never blocks archive); the human is responsible for acting on the report.

## Economic Attributes
- **Cost Tier**: high — Correctness and Coherence each require multi-file search and reasoning per requirement.
- **When to Skip**: graceful degradation explicitly skips dimensions whose inputs are missing; for tasks-only changes, only Completeness runs.
- **Tradeoff**: high reasoning cost for high-fidelity audit; the framework offsets cost by making verify optional and non-blocking.
