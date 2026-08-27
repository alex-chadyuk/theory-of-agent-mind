# Interception: Must-Haves Forced Derivation

## Metadata
- **Framework**: get-shit-done
- **Type**: attention-director
- **Target Failure Mode**: Plans lack verifiable success criteria, preventing meaningful post-execution verification
- **Delivery Mechanism**: template-design
- **Date Cataloged**: 2026-03-29

## Source Evidence

- **File**: agents/gsd-planner.md
- **Lines**: 576-676
- **Quote**:
> Goal-backward methodology: 1. State Goal, 2. Derive Truths, 3. Derive Artifacts, 4. Derive Wiring, 5. Identify Key Links

### Supporting Evidence
- **File**: agents/gsd-plan-checker.md, lines 59-79 — Checker validates must-haves quality as evaluation dimension.
- **File**: get-shit-done/templates/phase-prompt.md — PLAN.md template requires `must_haves` frontmatter field with `truths`, `artifacts`, and `key_links` sections.

## The Interception

### Trigger
Always-on during plan creation. The PLAN.md template structurally requires a `must_haves` section in frontmatter containing truths (what must be TRUE), artifacts (what must EXIST), and key_links (critical connections).

### Redirect
Instead of simply listing tasks, the planner must first derive verification targets from the phase goal using goal-backward analysis. These must-haves become the verification criteria that the post-execution verifier checks against. The plan-checker validates that must-haves are well-derived before allowing execution.

### Mechanism
Template-design attention director. The PLAN.md template structurally requires the must-haves section — omitting it would produce a malformed plan that the plan-checker rejects. This is enforced at the template level (structural) and validated by the plan-checker agent (verification gate).

## Failure Mode Analysis

### What Goes Wrong Without This
Plans become task lists with no verifiable outcomes. The planner lists "Create auth component, Create login page, Add session management" but doesn't specify what must be TRUE for auth to actually work. Post-execution verification then has no criteria to check against — it can only verify that files exist, not that the feature works. This is the "task done ≠ goal achieved" gap.

### How Common Is This Failure
Universal without this forcing function. LLMs naturally think in terms of tasks (what to DO) rather than outcomes (what must be TRUE). The task-oriented framing is easier to generate and feels complete, but produces unverifiable plans.

### Model Specificity
Applies to all LLMs. Task-oriented thinking is a default LLM behavior regardless of capability level.

## Layering

### Layer Depth
First-order attention director with second-order validation (plan-checker verifies must-haves quality).

### Related Interceptions
- Plan-checker gate (validates must-haves derivation as a quality dimension)
- Stub detection patterns (uses must-haves as verification targets)
- Verifier distrust directive (verifier checks must-haves against actual code)

### Guards Pattern
- Goal-backward verification (the cognitive pattern that must-haves enable)
- Plan-check-replan loop (iterates until must-haves are well-derived)

### Based On Assumption
- Task completion is insufficient evidence of goal achievement
- Must-haves can be derived from goals through goal-backward analysis
- Verifiable criteria improve post-execution verification quality

## Effectiveness

### Evidence of Effectiveness
The dual enforcement (template structure + plan-checker validation) makes this one of the most robustly enforced interceptions in the framework. The plan-checker specifically evaluates must-haves quality as one of its dimensions, creating a feedback loop.

### Potential Weaknesses
1. Must-haves quality depends on the planner's ability to perform goal-backward analysis
2. The plan-checker may approve superficial must-haves that are easy to verify but miss real requirements
3. Must-haves are derived from the phase goal in ROADMAP.md — if the goal is poorly stated, must-haves inherit the vagueness

### Comparable Approaches
- Superpowers uses spec-driven development with spec review — similar concept of verifiable specifications, but without the goal-backward derivation methodology.
