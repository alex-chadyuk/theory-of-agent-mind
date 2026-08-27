# Pattern: Two-Stage Review

## Metadata
- **Framework**: superpowers (v5.0.6)
- **Domain**: organizational
- **Pattern Type**: review-gate
- **Rigidity**: mandatory
- **Date Cataloged**: 2026-03-28

## Source Evidence

### Primary Source
- **File**: skills/subagent-driven-development/SKILL.md
- **Lines**: 7-8
- **Quote**:
> Execute plan by dispatching fresh subagent per task, with two-stage review after each: spec compliance review first, then code quality review.

### Additional Occurrences

**Ordering enforcement** (skills/subagent-driven-development/SKILL.md, line 247):
> - **Start code quality review before spec compliance is pass** (wrong order)

**Process graph review sequence** (skills/subagent-driven-development/SKILL.md, lines 56-79):
> "Dispatch spec reviewer subagent (./spec-reviewer-prompt.md)" [shape=box];
> "Spec reviewer subagent confirms code matches spec?" [shape=diamond];
> ...
> "Spec reviewer subagent confirms code matches spec?" -> "Dispatch code quality reviewer subagent" [label="yes"];

The graph explicitly shows spec compliance must pass before code quality review is dispatched.

**Spec reviewer purpose** (skills/subagent-driven-development/spec-reviewer-prompt.md, lines 3-4):
> **Purpose:** Verify implementer built what was requested (nothing more, nothing less)

**Code quality reviewer purpose** (skills/subagent-driven-development/code-quality-reviewer-prompt.md, lines 3-4):
> **Purpose:** Verify implementation is well-built (clean, tested, maintainable)
>
> **Only dispatch after spec compliance review passes.**

**Review loop enforcement** (skills/subagent-driven-development/SKILL.md, lines 253-259):
> **If reviewer finds issues:**
> - Implementer (same subagent) fixes them
> - Reviewer reviews again
> - Repeat until approved
> - Don't skip the re-review

**Self-review before external review** (skills/subagent-driven-development/implementer-prompt.md, lines 74-98):
> ## Before Reporting Back: Self-Review
>
> Review your work with fresh eyes. Ask yourself:
>
> **Completeness:** Did I fully implement everything in the spec?
> **Quality:** Is this my best work?
> **Discipline:** Did I avoid overbuilding (YAGNI)?
> **Testing:** Do tests actually verify behavior?

**Never skip self-review** (skills/subagent-driven-development/SKILL.md, line 246):
> - Let implementer self-review replace actual review (both are needed)

**Spec reviewer distrust** (skills/subagent-driven-development/spec-reviewer-prompt.md, lines 22-24):
> ## CRITICAL: Do Not Trust the Report
> The implementer finished suspiciously quickly. Their report may be incomplete, inaccurate, or optimistic.

**Final whole-implementation review** (skills/subagent-driven-development/SKILL.md, lines 82-83):
> "More tasks remain?" -> "Dispatch final code reviewer subagent for entire implementation" [label="no"];

**Brainstorming spec self-review** (skills/brainstorming/SKILL.md, lines 117-124):
> **Spec Self-Review:**
> After writing the spec document, look at it with fresh eyes:
> 1. **Placeholder scan**
> 2. **Internal consistency**
> 3. **Scope check**
> 4. **Ambiguity check**

**Writing-plans self-review** (skills/writing-plans/SKILL.md, lines 122-133):
> ## Self-Review
> After writing the complete plan, look at the spec with fresh eyes and check the plan against it.
> **1. Spec coverage**
> **2. Placeholder scan**
> **3. Type consistency**

## Pattern Description

The framework implements a three-layer review architecture with mandatory ordering:

1. **Self-review** (implementer reviews own work before reporting)
2. **Spec compliance review** (independent agent verifies implementation matches specification)
3. **Code quality review** (independent agent verifies implementation is well-built)

The ordering is strictly enforced: spec compliance MUST pass before code quality review begins. The rationale is implicit but clear: there is no point reviewing the quality of code that doesn't match the specification. Fixing spec gaps might require rewriting code, invalidating any quality feedback.

Each review stage uses a different agent to ensure independence:
- Self-review: the implementer agent
- Spec review: a dedicated spec-reviewer subagent
- Code quality review: a dedicated code-quality-reviewer subagent

Additionally, each review stage has a loop: if the reviewer finds issues, the implementer fixes them and the reviewer reviews again. "Don't skip the re-review" -- the fix itself might introduce new issues.

After all individual tasks are complete, a final whole-implementation review examines the integrated result. This catches inter-task issues that per-task reviews cannot.

## Underlying Theory

The framework embeds several insights about review:

1. **Self-review is necessary but insufficient**: The implementer catches obvious issues before handoff (reducing review cycles), but self-review cannot replace independent review because the implementer is biased by their own understanding.

2. **Spec compliance and code quality are orthogonal concerns**: Code can perfectly match a spec while being poorly written. Code can be beautifully written while missing half the requirements. Separating these concerns into different review passes with different reviewers ensures both dimensions are checked.

3. **Ordering matters**: Quality review before spec compliance wastes effort because spec-compliance fixes may require rewriting the code under review. The framework explicitly forbids the wrong ordering.

4. **Reviews of fixes need reviewing**: A fix might introduce new issues. The loop (fix -> re-review -> fix -> re-review) continues until the reviewer approves. "Don't skip the re-review" addresses the rationalization that small fixes don't need re-checking.

5. **Reviewers should distrust producers**: The spec reviewer is told "The implementer finished suspiciously quickly. Their report may be incomplete, inaccurate, or optimistic." This institutionalizes healthy skepticism.

Without this pattern, reviews would be ad-hoc (sometimes happening, sometimes not), unstructured (mixing spec and quality concerns), and biased (self-review without independent verification).

## Mechanism

### Structure
For each task:
```
Implementer completes work
  |-- Self-review (implementer reviews own work)
  |-- Report to controller
  v
Spec Compliance Review (independent agent)
  |-- Compare code to spec line by line
  |-- Report: pass or issues found
  |-- [If issues: implementer fixes -> spec reviewer re-reviews]
  v
Code Quality Review (independent agent, ONLY after spec passes)
  |-- Review code quality, testing, architecture
  |-- Report: approve or issues found
  |-- [If issues: implementer fixes -> quality reviewer re-reviews]
  v
Task complete

After all tasks:
Final whole-implementation review (independent agent)
```

### Enforcement
- "Start code quality review before spec compliance is pass" in Never list
- "Let implementer self-review replace actual review (both are needed)" in Never list
- "Don't skip the re-review" explicit rule
- "Only dispatch after spec compliance review passes" in code-quality-reviewer-prompt.md
- Process flow graph shows the ordering as a directed graph with no shortcut edges
- Separate prompt templates for each reviewer role ensure role clarity

### Variations
- **Per-task review**: Full three-layer review (self + spec + quality) for each implementation task
- **Final review**: Whole-implementation review after all tasks, examining integration
- **Spec self-review**: Brainstorming includes a self-review pass for the spec document itself
- **Plan self-review**: Writing-plans includes a self-review pass for the plan

The spec and plan self-reviews are simpler versions (single-pass checklist, no independent reviewer) because they are followed by user approval gates rather than automated review gates.

## Cross-References

### Relies On Assumptions
- Self-review is biased but still valuable as a first pass
- Spec compliance and code quality are orthogonal dimensions
- Review ordering affects efficiency (spec before quality)
- Fixes can introduce new issues, requiring re-review
- Independent reviewers catch issues self-review misses

### Protected By Interceptions
- "Start code quality review before spec compliance" in Never list (ordering guardrail)
- "Let implementer self-review replace actual review" in Never list (sufficiency guardrail)
- "Do Not Trust the Report" (spec reviewer distrust)
- "Don't skip the re-review" (fix-review loop guardrail)

### Composes With Patterns
- Controller-worker with context isolation (reviews are dispatched as isolated subagents)
- Verify-before-claim (reviews ARE the verification layer)
- Pipeline with hard gates (review pass/fail gates per-task progress)
- Anti-rationalization defense (spec reviewer explicitly distrusts implementer reports)

### Instances Across Frameworks
None analyzed yet.
