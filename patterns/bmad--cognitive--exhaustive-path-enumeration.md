# Pattern: Exhaustive Path Enumeration

## Metadata
- **Framework**: BMAD-METHOD
- **Domain**: cognitive
- **Pattern Type**: decomposition
- **Rigidity**: mandatory
- **Date Cataloged**: 2026-03-31

## Source Evidence

### Primary Source
- **File**: src/core-skills/bmad-review-edge-case-hunter/SKILL.md
- **Lines**: 17-39
- **Quote**:
> **Your method is exhaustive path enumeration -- mechanically walk every branch, not hunt by intuition. Report ONLY paths and conditions that lack handling -- discard handled ones silently. Do NOT editorialize or add filler -- findings only.**
>
> ### Step 2: Exhaustive Path Analysis
>
> **Walk every branching path and boundary condition within scope -- report only unhandled ones.**
>
> - Walk all branching paths: control flow (conditionals, loops, error handlers, early returns) and domain boundaries (where values, states, or conditions transition). Derive the relevant edge classes from the content itself -- don't rely on a fixed checklist.
> [...]
> - For each path: determine whether the content handles it
> - Collect only the unhandled paths as findings -- discard handled ones silently
>
> ### Step 3: Validate Completeness
>
> - Revisit every edge class from Step 2 -- e.g., missing else/default, null/empty inputs, off-by-one loops, arithmetic overflow, implicit type coercion, race conditions, timeout gaps
> - Add any newly found unhandled paths to findings; discard confirmed-handled ones

### Additional Occurrences

**Adversarial review minimum finding requirement** (src/core-skills/bmad-review-adversarial-general/SKILL.md, lines 25-27):
> Review with extreme skepticism -- assume problems exist. Find at least ten issues to fix or improve in the provided content.
>
> ### HALT CONDITIONS
> - HALT if zero findings -- this is suspicious, re-analyze or ask for guidance

**Implementation readiness coverage matrix** (src/bmm-skills/3-solutioning/bmad-check-implementation-readiness/steps/step-03-epic-coverage-validation.md, lines 82-100):
Coverage matrix comparing every PRD FR against epic coverage, with explicit "NOT FOUND" / "MISSING" status tracking.

## Pattern Description

BMAD instructs agents to perform exhaustive, mechanical enumeration of all possible paths through code or content, rather than using intuition or heuristics to find problems. The pattern has two key characteristics:

1. **Mechanical over intuitive**: The agent must walk every branch, not hunt for "likely" problems. This counters the LLM tendency to gravitate toward familiar or expected issues while missing unusual ones.

2. **Completeness validation**: After the initial pass, a second pass revisits every edge class to catch anything missed. This two-pass approach acknowledges that even mechanical enumeration can be incomplete on the first attempt.

The adversarial review complements this with a minimum-finding requirement ("find at least ten issues") and a zero-finding HALT condition, treating clean reviews as suspicious rather than successful.

## Underlying Theory

LLMs performing code review tend to use pattern-matching heuristics: they look for problems they have "seen before" in training data. This produces reviews biased toward common issues while systematically missing unusual edge cases. By mandating mechanical path enumeration ("walk every branch"), BMAD forces the agent into a systematic mode that does not rely on recognition.

The zero-finding HALT condition reflects a deeper insight: for any non-trivial content, finding zero issues is more likely to indicate a failure of the review process than a genuinely clean artifact.

## Mechanism

### Structure
1. Receive content and determine scope (diff, full file, or function)
2. Mechanically walk every branching path and boundary condition
3. For each path, determine if it is handled
4. Collect ONLY unhandled paths
5. Validate completeness by revisiting all edge classes
6. Output findings in structured format (JSON for edge cases, markdown list for adversarial)

### Enforcement
- "mechanically walk every branch, not hunt by intuition" -- explicit method instruction
- "Derive the relevant edge classes from the content itself -- don't rely on a fixed checklist" -- prevents formulaic review
- Step 3 completeness validation creates a mandatory second pass
- HALT on zero findings (adversarial review) treats clean results as errors
- Structured output format (JSON array with specific fields) forces precise findings

### Variations
- **Edge case hunter**: Mechanical path enumeration with JSON output format; orthogonal to adversarial review ("method-driven not attitude-driven")
- **Adversarial review**: Attitude-driven cynicism with minimum finding requirement; uses markdown list output
- **Implementation readiness**: Exhaustive FR-to-epic coverage matrix; every requirement must have a traceable implementation path

## Cross-References

### Relies On Assumptions
- LLMs use pattern-matching heuristics for review, missing unusual cases
- Mechanical enumeration is more thorough than intuitive hunting
- Zero findings on non-trivial content indicates review failure, not clean content
- A second validation pass catches items missed in the first pass

### Protected By Interceptions
- Zero-finding HALT condition prevents false clean reviews
- Structured JSON output prevents vague or editorial findings
- "Do NOT editorialize or add filler" prevents noise generation
- Content-derived edge classes prevent formulaic checking

### Composes With Patterns
- Parallel review layers (edge case hunter is one of three parallel reviewers)
- Anti-bias protocol (different information per reviewer prevents anchoring)
- Verify-before-claim (exhaustive verification before claiming completeness)

### Instances Across Frameworks
- **Superpowers**: scientific-method-as-reasoning prescribes systematic hypothesis testing but does not mandate exhaustive path enumeration
- **Get-Shit-Done**: four-level-verification-depth uses graduated thoroughness but does not require mechanical completeness
- BMAD's edge case hunter is unique in explicitly contrasting mechanical enumeration against intuitive hunting and mandating the former
