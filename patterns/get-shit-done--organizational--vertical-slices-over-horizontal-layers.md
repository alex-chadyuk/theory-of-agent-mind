# Pattern: Vertical Slices over Horizontal Layers

## Metadata
- **Framework**: get-shit-done
- **Domain**: organizational
- **Pattern Type**: decomposition
- **Rigidity**: strongly-recommended
- **Date Cataloged**: 2026-03-30

## Source Evidence

### Primary Source
- **File**: agents/gsd-planner.md
- **Lines**: 312-332
- **Quote**:
> Vertical slices (PREFER):
> Plan 01: User feature (model + API + UI)
> Plan 02: Product feature (model + API + UI)
> Plan 03: Order feature (model + API + UI)
> Result: All three run parallel (Wave 1)
>
> Horizontal layers (AVOID):
> Plan 01: Create User model, Product model, Order model
> Plan 02: Create User API, Product API, Order API
> Plan 03: Create User UI, Product UI, Order UI
> Result: Fully sequential (02 needs 01, 03 needs 02)

### Additional Occurrences
- agents/gsd-planner.md, lines 330-332: "When vertical slices work: Features are independent, self-contained, no cross-feature dependencies. When horizontal layers necessary: Shared foundation required (auth before protected features), genuine type dependencies, infrastructure setup."

## Pattern Description

Plans should be decomposed as vertical slices (each plan contains all layers — model, API, UI — for one feature) rather than horizontal layers (all models in one plan, all APIs in another). Vertical slices maximize parallelism by making each plan self-contained, while horizontal layers create sequential dependencies (API plan depends on model plan, UI plan depends on API plan).

## Underlying Theory

The framework's central thesis is that context rot degrades quality. Vertical slices minimize total execution time by enabling parallel dispatch across fresh agent contexts. Horizontal layers force sequential execution, meaning later layers execute in progressively fuller orchestrator contexts and the overall wall-clock time is multiplied. The parallelism gain compounds with the fresh-context-per-agent architecture.

## Mechanism

### Structure
1. Identify features/capabilities the phase must deliver
2. For each feature, create a plan containing all necessary layers (data model, API, UI, tests)
3. Compute file ownership — vertical slices should have no file overlap
4. Assign all independent slices to the same wave

### Enforcement
Prompt text in the planner agent. The PREFER/AVOID framing is a strong recommendation, not an unconditional rule. The planner is told when horizontal layers are necessary (shared foundation, genuine type dependencies, infrastructure setup).

### Variations
- Pure vertical: Each slice is fully independent (ideal case, Wave 1 parallelism)
- Foundation + vertical: Wave 0 for shared infrastructure, Wave 1+ for vertical feature slices
- Hybrid: Some shared layers in early waves, feature-specific work in later waves

## Cross-References

### Relies On Assumptions
- Wave parallelism assumes task independence
- Fresh context per agent (each vertical slice executes in its own context)
- Plans are sufficient prompts (each slice must be self-contained enough to execute independently)

### Protected By Interceptions
- File ownership for parallel execution (prevents conflicts between parallel slices)
- Reflexive context chaining anti-pattern (prevents unnecessary dependencies between slices)

### Composes With Patterns
- Wave-based parallel execution (vertical slices are what enable Wave 1 parallelism)
- File ownership for parallel execution (the mechanism that validates parallelism)
- Interface-first task ordering (within each vertical slice, interfaces come first)

### Instances Across Frameworks
- Superpowers uses controller-worker with context isolation (similar fresh-context benefit) but doesn't prescribe vertical vs horizontal decomposition.
