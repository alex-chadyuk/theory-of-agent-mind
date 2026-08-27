# Pattern: Goal-Backward Verification

## Metadata
- **Framework**: get-shit-done
- **Domain**: cognitive
- **Pattern Type**: goal-backward-reasoning
- **Rigidity**: mandatory
- **Date Cataloged**: 2026-03-29

## Source Evidence

### Primary Source
- **File**: agents/gsd-verifier.md
- **Lines**: 40-52
- **Quote**:
> Goal-backward verification starts from the outcome and works backwards:
> 1. What must be TRUE for the goal to be achieved?
> 2. What must EXIST for those truths to hold?
> 3. What must be WIRED for those artifacts to function?
> Then verify each level against the actual codebase.

### Additional Occurrences
- **agents/gsd-planner.md** (lines 576-676): Goal-backward methodology section mirrors the same 5-step process (State Goal, Derive Truths, Derive Artifacts, Derive Wiring, Identify Key Links) applied at planning time.
- **agents/gsd-plan-checker.md** (lines 59-79): Core principle "Plan completeness =/= Goal achievement" applies goal-backward analysis to plans before execution.
- **agents/gsd-verifier.md** (lines 40-42): "Task completion =/= Goal achievement" -- the foundational assertion.

## Pattern Description

Goal-backward verification inverts the natural forward direction of planning and execution. Instead of asking "what did we do?" (task-forward), it asks "what must be TRUE for the goal to be achieved?" (goal-backward). The framework applies this reasoning pattern at three distinct lifecycle points: planning (planner derives must-haves), plan checking (checker validates plans will achieve goals), and post-execution verification (verifier confirms code actually delivers goals). At each point, the same structure applies: derive observable truths from the goal, map truths to required artifacts, map artifacts to required wiring, then verify each layer.

## Underlying Theory

LLMs are optimized to complete tasks, not to verify outcomes. An LLM told "create a chat component" will create a file, mark the task done, and move on -- even if the component is a placeholder that renders nothing. The theory is that task-oriented thinking creates a completion bias: the agent reports success based on having performed actions, not on having achieved results. Goal-backward reasoning forces the agent to reason from outcomes, which catches stubs, orphaned code, and missing wiring that task-forward checking would miss.

## Mechanism

### Structure
1. Extract the **phase goal** from ROADMAP.md (outcome-shaped, not task-shaped)
2. Derive 3-7 **observable truths** -- what must be TRUE from the user's perspective
3. For each truth, derive **required artifacts** -- specific files that must exist
4. For each artifact, derive **required wiring** -- connections that must function
5. Identify **key links** -- critical connections where breakage causes cascading failures
6. Verify each layer against actual codebase state (4 levels: Existence, Substantive, Wired, Data Flowing)

### Enforcement
- **Structural**: The `must_haves` frontmatter field in PLAN.md is required and must contain `truths`, `artifacts`, and `key_links` sections
- **Agent separation**: The verifier agent is distinct from the executor agent with an explicit distrust directive: "Do NOT trust SUMMARY.md claims. Verify what ACTUALLY exists in the code."
- **Tool constraints**: The plan-checker validates must-haves derivation quality (Dimension 6) before plans can proceed to execution
- **Loop structure**: plan-phase uses a plan-check-replan loop (max 3 iterations) that can reject plans where must-haves are missing or poorly derived

### Variations
- **Planning time** (gsd-planner): Derives must-haves prospectively to create verifiable plans
- **Plan checking time** (gsd-plan-checker): Validates that derived must-haves are user-observable and complete
- **Verification time** (gsd-verifier): Tests must-haves against actual codebase with grep-based checks
- **Re-verification mode**: When gaps are found, re-verification focuses on previously-failed items with full checks while running quick regression on passed items

## Cross-References

### Relies On Assumptions
- LLMs suffer from completion bias (task done != goal achieved)
- SUMMARY.md claims cannot be trusted as ground truth
- Outcome-shaped goals are more verifiable than task-shaped goals

### Protected By Interceptions
- Agent separation (executor cannot self-verify)
- Distrust directive ("Do NOT trust SUMMARY claims")
- Stub detection patterns (verification-patterns.md)

### Composes With Patterns
- 4-level verification depth (the verification levels applied at each layer)
- Plan-check-replan loop (ensures must-haves are well-derived before execution)
- Gap closure cycle (verify -> diagnose -> re-plan -> re-execute)

### Instances Across Frameworks
- Superpowers framework uses "verify-before-claim" behavioral pattern, which is the execution-time analog of this verification philosophy but without the structured must-haves/truths/artifacts/wiring decomposition.
