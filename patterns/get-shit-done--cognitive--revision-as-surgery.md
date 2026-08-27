# Pattern: Revision as Surgery

## Metadata
- **Framework**: get-shit-done
- **Domain**: cognitive
- **Pattern Type**: self-interrogation
- **Rigidity**: mandatory
- **Date Cataloged**: 2026-03-30

## Source Evidence

### Primary Source
- **File**: agents/gsd-planner.md
- **Lines**: 878-885
- **Quote**:
> Planning from Checker Feedback
> Triggered when orchestrator provides `<revision_context>` with checker issues. NOT starting fresh — making targeted updates to existing plans.
> Mindset: Surgeon, not architect. Minimal changes for specific issues.

### Additional Occurrences
- agents/gsd-planner.md, lines 909-919: Dimension-specific revision strategies — requirement_coverage → add task, task_completeness → add missing elements, dependency_correctness → fix depends_on and recompute waves, key_links_planned → add wiring task, scope_sanity → split into multiple plans, must_haves_derivation → derive and add must_haves.
- agents/gsd-planner.md, lines 922-924: Explicit DO/DON'T — "DO: Edit specific flagged sections, preserve working parts. DO NOT: Rewrite entire plans for minor issues, add unnecessary tasks, break existing working plans."

## Pattern Description

When the plan-checker identifies issues, the planner enters revision mode with a "surgeon, not architect" mindset. Rather than replanning from scratch, the planner loads existing plans, parses structured checker issues (grouped by plan, dimension, severity), applies dimension-specific minimal fixes, validates that changes don't introduce new issues, and returns a revision summary. The key cognitive shift is from creative planning to targeted repair.

## Underlying Theory

LLMs default to generating fresh output rather than surgically editing existing work. When given feedback, an LLM tends to rewrite everything — losing working parts, introducing new issues, and consuming excessive context. The "surgeon" metaphor actively counters this tendency by framing revision as targeted intervention on specific issues, preserving everything that works. This also preserves the human's prior approval of unchanged plan elements.

## Mechanism

### Structure
1. Load existing plans (read current plan files)
2. Parse checker issues (structured YAML with plan, dimension, severity, fix_hint)
3. Group by plan and dimension
4. Apply dimension-specific strategy (see variations)
5. Validate: all issues addressed, no new issues, waves still valid, dependencies correct
6. Commit changes to plan files
7. Return structured revision summary (issues addressed, changes made, unaddressed issues)

### Enforcement
Prompt text with explicit DO/DON'T guidance. The structured issue format (YAML with dimensions and fix_hints) constrains the scope of revision. The revision summary requires accounting for every issue.

### Variations
Six dimension-specific strategies:
- **requirement_coverage**: Add task(s) for missing requirements
- **task_completeness**: Add missing elements to existing tasks
- **dependency_correctness**: Fix depends_on, recompute waves
- **key_links_planned**: Add wiring task or update action
- **scope_sanity**: Split into multiple plans
- **must_haves_derivation**: Derive and add must_haves to frontmatter

## Cross-References

### Relies On Assumptions
- Agent summaries cannot be trusted (checker findings are the ground truth, not the planner's initial confidence)
- Plans are sufficient prompts (revised plans must still be executable)

### Protected By Interceptions
- Scope boundary enforcement (revision must address specific issues, not expand scope)
- Fix attempt limit (plan-check-replan loop caps at 3 iterations)

### Composes With Patterns
- Plan-check-replan loop (revision is the replan step in the loop)
- Four-level verification depth (checker dimensions map to verification levels)
- Goal-backward verification (must_haves derivation uses goal-backward methodology)

### Instances Across Frameworks
- No direct equivalent in Superpowers. Superpowers uses two-stage review but doesn't formalize a revision mode with dimension-specific strategies.
