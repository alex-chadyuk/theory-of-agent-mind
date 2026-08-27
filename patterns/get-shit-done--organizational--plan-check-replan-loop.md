# Pattern: Plan-Check-Replan Loop

## Metadata
- **Framework**: get-shit-done
- **Domain**: organizational
- **Pattern Type**: iterative-refinement
- **Rigidity**: strongly-recommended
- **Date Cataloged**: 2026-03-29

## Source Evidence

### Primary Source
- **File**: agents/gsd-plan-checker.md
- **Lines**: 59-79
- **Quote**:
> Core principle: Plan completeness =/= Goal achievement. Plans that check every box can still miss the point. The checker validates that plan execution WILL achieve the phase goal using goal-backward analysis.

### Additional Occurrences
- **commands/gsd/plan-phase.md** — Orchestrates research → plan → check → replan cycle.
- **agents/gsd-plan-checker.md** — Evaluates plans across dimensions: goal alignment, must-haves quality, scope sanity, task structure, wiring coverage.
- **get-shit-done/references/planning-config.md** — `workflow.plan_check: true|false` toggle (default: enabled).

## Pattern Description

After the planner creates a PLAN.md, the plan-checker agent evaluates whether the plan will actually achieve the phase goal — not just whether the plan is internally consistent. If the checker finds gaps, the planner is re-dispatched with the checker's feedback to revise the plan. This loop can iterate up to 3 times. The checker uses goal-backward analysis: starting from the phase goal, it derives what must be true, then verifies the plan addresses each truth. This catches plans that complete all listed tasks but still fail to achieve the goal.

## Underlying Theory

Plans can be detailed, well-structured, and still miss the point. A planner might decompose a "build user auth" goal into tasks that create auth components but forget to wire them to the actual app routes. The plan-checker acts as a "pre-flight checklist" — catching design-level failures before expensive execution begins. This is cheaper than discovering the gap post-execution and running a gap closure cycle.

## Mechanism

### Structure
1. Phase researcher produces RESEARCH.md (if research enabled)
2. Planner creates PLAN.md with tasks, must-haves, verification criteria
3. Plan-checker evaluates against phase goal using goal-backward analysis
4. If gaps found: checker provides specific feedback
5. Planner revises PLAN.md incorporating feedback
6. Re-check (max 3 iterations)
7. If plan passes: proceed to execution

### Enforcement
- **Configurable**: `workflow.plan_check: true|false` in config.json
- **Structural**: Plan-phase workflow orchestrates the loop
- **Agent separation**: Checker is a different agent from planner (independent perspective)

### Variations
- **Standard**: Full loop with research → plan → check → replan
- **Quick mode**: May skip research but still runs plan-checker
- **Disabled**: Users can set `workflow.plan_check: false` to skip

## Cross-References

### Relies On Assumptions
- Plans can be meaningfully evaluated before execution
- Goal-backward analysis reliably detects plan gaps
- 3 iterations is sufficient to converge on a good plan

### Protected By Interceptions
- Plan checker gate (prevents executing plans that fail goal-backward analysis)
- Must-haves quality check (dimension 6 of plan checking)

### Composes With Patterns
- Goal-backward verification (the methodology used by the checker)
- Gap closure cycle (the post-execution analog of this pre-execution loop)
- Fan-out/fan-in research (research feeds the planner)

### Instances Across Frameworks
- Superpowers uses spec review before implementation but doesn't have a formalized planner-checker loop with iteration limits.
