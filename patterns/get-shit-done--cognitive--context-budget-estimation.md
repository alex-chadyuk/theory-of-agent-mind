# Pattern: Context Budget Estimation

## Metadata
- **Framework**: get-shit-done
- **Domain**: cognitive
- **Pattern Type**: uncertainty-handling
- **Rigidity**: mandatory
- **Date Cataloged**: 2026-03-30

## Source Evidence

### Primary Source
- **File**: agents/gsd-planner.md
- **Lines**: 101-110
- **Quote**:
> Quality Degradation Curve
> | Context Usage | Quality | Claude's State |
> |---------------|---------|----------------|
> | 0-30% | PEAK | Thorough, comprehensive |
> | 30-50% | GOOD | Confident, solid work |
> | 50-70% | DEGRADING | Efficiency mode begins |
> | 70%+ | POOR | Rushed, minimal |
>
> Rule: Plans should complete within ~50% context. More plans, smaller scope, consistent quality. Each plan: 2-3 tasks max.

### Additional Occurrences
- agents/gsd-planner.md, lines 350-399: Detailed context budget rules with per-task estimates by file count (0-3 files ~10-15%, 4-6 files ~20-30%, 7+ files ~40%) and complexity (Simple CRUD ~15%, Business logic ~25%, Complex algorithms ~40%, Domain modeling ~35%).
- agents/gsd-planner.md, lines 356-363: Plan-level budgets by task complexity (Simple 3 tasks ~30-45%, Complex 2 tasks ~40-50%, Very complex 1-2 tasks ~30-50%).

## Pattern Description

The planner maintains an explicit mental model of context consumption, estimating how much of each executor agent's 200k context window each task will consume. Plans are sized to complete within ~50% context — not 80% — to maintain quality throughout execution. The framework provides concrete estimation tables mapping file counts and task complexity to context percentages.

## Underlying Theory

Context rot is the central failure mode GSD defends against. The quality degradation curve is presented as empirical fact: output quality degrades predictably as context fills. By treating context as a finite budget and estimating consumption at planning time, the planner can prevent executor agents from entering the degradation zone. The 50% target (not 80%) provides margin for unexpected complexity.

## Mechanism

### Structure
1. Estimate context per task using file count and complexity heuristics
2. Sum estimates across tasks in a plan
3. If total exceeds ~50%, split the plan
4. Maximum 2-3 tasks per plan (structural cap)

### Enforcement
Prompt text with quantitative guidelines. Split signals provide hard rules: "ALWAYS split if: More than 3 tasks, multiple subsystems, any task with >5 file modifications." The context depletion warning hook provides runtime validation.

### Variations
- Coarse granularity: 1-3 plans/phase, 2-3 tasks/plan — for simple phases
- Standard granularity: 3-5 plans/phase, 2-3 tasks/plan — typical
- Fine granularity: 5-10 plans/phase, 2-3 tasks/plan — complex phases

## Cross-References

### Relies On Assumptions
- Context rot degrades output quality (the motivating assumption)
- Fresh context per agent (each plan gets its own 200k context)
- Model tiers match task complexity (affects context consumption)

### Protected By Interceptions
- Context depletion warning (runtime validation of budget estimates)
- Analysis paralysis guard (prevents excessive reading that wastes context budget)

### Composes With Patterns
- Quality degradation awareness (the cognitive model underlying budget estimation)
- Thin orchestrator delegation (orchestrators at 10-15% enable more context for workers)
- Wave-based parallel execution (more smaller plans = more parallelism)

### Instances Across Frameworks
- Superpowers uses model tiering for context management but doesn't quantify context budgets at planning time.
- No other analyzed framework provides concrete context consumption estimates.
