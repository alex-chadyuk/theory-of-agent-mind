# Pattern: Checklists as Unit Tests for English

## Metadata
- **Framework**: Spec Kit
- **Domain**: cognitive
- **Pattern Type**: metacognition
- **Rigidity**: strongly-recommended
- **Date Cataloged**: 2026-03-31

## Source Evidence

### Primary Source
- **File**: templates/commands/checklist.md
- **Lines**: 8-27
- **Quote**:
> **CRITICAL CONCEPT**: Checklists are **UNIT TESTS FOR REQUIREMENTS WRITING** - they validate the quality, clarity, and completeness of requirements in a given domain.
>
> **NOT for verification/testing**:
> - NOT "Verify the button clicks correctly"
> - NOT "Test error handling works"
>
> **FOR requirements quality validation**:
> - "Are visual hierarchy requirements defined for all card types?" (completeness)
> - "Is 'prominent display' quantified with specific sizing/positioning?" (clarity)

### Additional Occurrences
- **templates/commands/checklist.md, lines 122-134**: Explicit good/bad item examples with quality dimensions in brackets: `[Completeness]`, `[Clarity]`, `[Consistency]`, `[Coverage]`, `[Edge Cases]`
- **templates/commands/checklist.md, lines 194-209**: Prohibited patterns ("Verify", "Test", "Confirm" + implementation behavior) vs. required patterns ("Are [requirement type] defined/specified/documented for [scenario]?")
- **templates/commands/specify.md, lines 126-163**: The specification quality checklist embedded in the specify command validates spec content against quality criteria

## Pattern Description

Spec Kit introduces a distinctive metacognitive frame: checklists are not verification of implementation behavior but validation of requirements quality. The checklist command generates items that ask whether the *specification itself* is well-written -- complete, clear, consistent, measurable, and covering all scenarios. Each checklist item is framed as a question about the requirements document, not about the system being built.

This is metacognition because the agent must reason about the quality of its own prior output (the specification) rather than about the problem domain. The framework explicitly prohibits implementation-focused checklist items and provides extensive good/bad examples to train this distinction. Items must include quality dimension markers (`[Completeness]`, `[Clarity]`, etc.) and traceability references (`[Spec section X.Y]`, `[Gap]`).

## Underlying Theory

LLMs are prone to "completeness illusion" -- they generate specifications that feel complete but contain vague terms, missing edge cases, and unstated assumptions. By reframing quality checks as "unit tests for English," the framework activates the agent's ability to evaluate text critically. The key insight is that requirements documents are artifacts with testable properties, just like code. If "fast" appears in a requirement, the unit test asks: "Is 'fast' quantified with specific timing thresholds?"

Without this pattern, quality checks devolve into implementation verification ("does the button work?") which is premature and untestable during the specification phase.

## Mechanism

### Structure
1. User requests a checklist for a specific domain (UX, security, API, etc.)
2. Agent asks up to 3 clarifying questions about scope, depth, and audience
3. Agent loads spec.md, plan.md, tasks.md as context
4. Agent generates checklist items grouped by quality dimensions:
   - Requirement Completeness, Requirement Clarity, Requirement Consistency
   - Acceptance Criteria Quality, Scenario Coverage, Edge Case Coverage
   - Non-Functional Requirements, Dependencies & Assumptions, Ambiguities & Conflicts
5. Each item follows the pattern: question about requirement quality + dimension marker + traceability reference
6. Items that test implementation behavior are explicitly prohibited

### Enforcement
- Prohibited pattern list in checklist.md (lines 194-209) explicitly bans implementation-focused verbs
- Required pattern list mandates question-format items about specification quality
- Extensive good/bad examples train the agent on the distinction
- Content consolidation: soft cap of 40 items, with merging of near-duplicates

### Variations
- **checklist.md**: Full custom checklist generation with interactive scope clarification
- **specify.md**: Built-in requirements quality checklist auto-generated during specification (lines 126-163)
- The specify version is automatic; the checklist command is user-initiated for deeper domain-specific validation

## Cross-References

### Relies On Assumptions
- That LLMs can distinguish between testing requirements quality vs. testing implementation behavior
- That specification quality is measurable through structured questions

### Protected By Interceptions
- The prohibited/required pattern lists act as output filters
- The quality dimension markers force categorization that prevents drift into implementation testing

### Composes With Patterns
- spec-kit--behavioral--checklist-before-implementation (checklists gate implementation)
- spec-kit--cognitive--what-not-how-separation (checklists validate the WHAT, not the HOW)
- spec-kit--cognitive--taxonomy-coverage-scanning (checklists use a similar dimensional taxonomy)

### Instances Across Frameworks
- Superpowers uses self-interrogation-via-red-flags but focused on implementation correctness
- Get-Shit-Done uses four-level-verification-depth but for code review, not specification quality
- This "unit tests for English" framing appears unique to Spec Kit

### Theory Linkage
Implements reflexive quality assurance -- the agent examines its own output using a structured quality framework. This is a form of metacognitive monitoring where the agent evaluates whether its cognitive products (specifications) meet quality standards before proceeding.
