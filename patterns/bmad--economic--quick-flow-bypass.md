# Pattern: Quick Flow Bypass

## Metadata
- **Framework**: BMAD-METHOD
- **Domain**: economic
- **Pattern Type**: cost-quality-tradeoff
- **Rigidity**: emergent
- **Date Cataloged**: 2026-03-31

## Source Evidence

### Primary Source
- **File**: docs/reference/workflow-map.md
- **Lines**: 67-73
- **Quote**:
> ## Quick Flow (Parallel Track)
>
> Skip phases 1-3 for small, well-understood work.
>
> | Workflow           | Purpose                                                                     | Produces               |
> | ------------------ | --------------------------------------------------------------------------- | ---------------------- |
> | `bmad-quick-dev`   | Unified quick flow — clarify intent, plan, implement, review, and present   | `spec-*.md` + code  |

### Additional Occurrences
- src/bmm-skills/4-implementation/bmad-quick-dev/workflow.md, lines 26-29: "A specification should target a single user-facing goal within 900-1600 tokens: ... Below 900 risks ambiguity; above 1600 risks context-rot in implementation agents."
- src/bmm-skills/4-implementation/bmad-quick-dev/step-01-clarify-and-route.md, lines 57-59: One-shot route described as "zero blast radius: no plausible path by which this change causes unintended consequences elsewhere. Clear intent, no architectural decisions."
- src/bmm-skills/4-implementation/bmad-quick-dev/step-01-clarify-and-route.md, lines 47-52: Multi-goal check with split-or-keep decision, deferring secondary goals to a deferred-work file.
- src/bmm-skills/module-help.csv, line 4: Quick Dev described as available "anytime" with required=false, bypassing phase dependencies.

## Pattern Description

BMAD provides two parallel tracks for development: the Full Lifecycle (4 phases: Analysis, Planning, Solutioning, Implementation) and Quick Flow (a single unified workflow that compresses clarify-plan-implement-review-present into one session). Quick Flow further bifurcates into plan-code-review (the standard path) and one-shot (for zero-blast-radius changes). The framework explicitly positions Quick Flow for "small, well-understood work" — work where the cost of full lifecycle phases would exceed the value of the rigor they provide. Token budgets (900-1600) enforce scope constraint, and a multi-goal check prevents scope creep.

## Underlying Theory

Full lifecycle rigor (Analysis, PRD, Architecture, Epics/Stories, Readiness Check) is expensive — consuming multiple sessions, producing multiple documents, requiring multiple human checkpoints. For small changes, this overhead can exceed the cost of the change itself. The framework believes that blast radius is the key discriminant: changes with zero blast radius can be safely fast-tracked, while anything that could have unintended consequences needs the full planning pipeline. The 1600-token ceiling operationalizes the belief that context rot degrades implementation quality, so specs must be concise enough for an agent to hold in working memory.

## Mechanism

### Structure
1. **Intent capture**: User describes what they want
2. **Routing decision**: One-shot (zero blast radius) vs plan-code-review (everything else)
3. **Scope enforcement**: 900-1600 token budget, single-goal check
4. **Compressed pipeline**: Plan → implement → adversarial review → present, all in one session
5. **Deferred work file**: Goals that fail the single-goal check are captured, not lost

### Enforcement
- Token count check with HALT: "If spec exceeds 1600 tokens, show user the token count. HALT and ask human: [S] Split — carve off secondary goals | [K] Keep full spec — accept the risks"
- Multi-goal detection with mandatory split-or-accept decision
- One-shot vs plan-code-review routing based on blast-radius assessment
- Spec loop iteration cap (5 maximum loopbacks before escalation)

### Variations
- **One-shot**: Implement directly, adversarial review, generate spec trace retroactively. Maximum speed, minimum overhead.
- **Plan-code-review**: Investigate codebase, generate spec, checkpoint for approval, implement, 3-layer adversarial review, present. Moderate overhead, significant safety.
- **Full lifecycle**: 4 phases, multiple documents, multiple checkpoints. Maximum rigor, maximum cost.

## Cross-References

### Relies On Assumptions
- Small changes have predictable blast radius (blast-radius assessment is reliable)
- Context rot degrades agent output (motivates token budget)
- Scope creep is a real risk even for "small" work (motivates multi-goal check)

### Protected By Interceptions
- Token count checkpoint (HALT at >1600 tokens)
- Multi-goal checkpoint (HALT when multiple independent goals detected)
- Spec loop cap (HALT after 5 review iterations to prevent infinite loops)

### Composes With Patterns
- Adversarial review layers (even Quick Flow gets 3-layer review)
- Step-file micro-architecture (Quick Flow uses the same JIT step-loading)
- Deferred work management (split goals are not lost, they are tracked)

### Instances Across Frameworks
- **Superpowers**: No fast-path equivalent. Superpowers applies uniform rigor to all tasks — there is no "skip the planning for small work" option. Every task goes through the full pipeline-with-hard-gates pattern. This reflects a belief that rigor should not be optional.
- **Get-Shit-Done**: Uses discovery levels (0-3) to calibrate research depth, which is analogous in spirit. Level 0 ("skip — pure internal work, existing patterns only") is similar to BMAD's one-shot route. However, GSD calibrates research depth within a single pipeline, while BMAD provides entirely separate pipelines. GSD's context budget estimation (900-1600 tokens for specs) is strikingly similar to BMAD's token budget, suggesting convergent design around the same context-rot concern.

### Theory Linkage
The Quick Flow pattern encodes the economic principle that process overhead should be proportional to change risk. This is a direct application of the Pareto principle to software development: most changes (small, well-understood) should take minimal process overhead, while the minority of high-risk changes justify full lifecycle investment.

## Economic Attributes
- **Cost Tier**: low (one-shot) to medium (plan-code-review), vs high (full lifecycle)
- **When to Skip**: When changes have non-trivial blast radius, involve architectural decisions, or require cross-team alignment. Also skip when the user explicitly wants the rigor of full lifecycle planning.
- **Tradeoff**: Quick Flow sacrifices the analytical depth of Phase 1 (brainstorming, research), the structured requirements of Phase 2 (PRD), and the architectural validation of Phase 3 (architecture docs, readiness check) in exchange for dramatically reduced time-to-implementation. The framework mitigates this by retaining adversarial review even in Quick Flow — accepting that planning can be compressed but review cannot.
