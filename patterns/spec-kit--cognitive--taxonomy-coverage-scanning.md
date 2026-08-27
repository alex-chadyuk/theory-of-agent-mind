# Pattern: Taxonomy-Based Coverage Scanning

## Metadata
- **Framework**: Spec Kit
- **Domain**: cognitive
- **Pattern Type**: decomposition
- **Rigidity**: mandatory
- **Date Cataloged**: 2026-03-31

## Source Evidence

### Primary Source
- **File**: templates/commands/clarify.md
- **Lines**: 36-86
- **Quote**:
> Load the current spec file. Perform a structured ambiguity & coverage scan using this taxonomy. For each category, mark status: Clear / Partial / Missing. Produce an internal coverage map used for prioritization (do not output raw map unless no questions will be asked).
>
>    Functional Scope & Behavior:
>    - Core user goals & success criteria
>    - Explicit out-of-scope declarations
>    - User roles / personas differentiation
>
>    Domain & Data Model:
>    - Entities, attributes, relationships
>    ...
>    Misc / Placeholders:
>    - TODO markers / unresolved decisions
>    - Ambiguous adjectives ("robust", "intuitive") lacking quantification

### Additional Occurrences
- **templates/commands/analyze.md, lines 79-121**: The analyze command performs a parallel multi-pass detection across six categories: Duplication, Ambiguity, Underspecification, Constitution Alignment, Coverage Gaps, and Inconsistency
- **templates/commands/checklist.md, lines 109-119**: Checklist generation uses requirement quality dimensions: Completeness, Clarity, Consistency, Measurability, Coverage, Edge Cases, Non-Functional, Dependencies, Ambiguities

## Pattern Description

Rather than asking the agent to "find problems" in an open-ended way, Spec Kit provides an explicit taxonomy of categories the agent must systematically scan through. In clarify.md, this is a 10-category taxonomy (Functional Scope, Domain & Data Model, Interaction & UX, Non-Functional Quality Attributes, Integration & External Dependencies, Edge Cases & Failure Handling, Constraints & Tradeoffs, Terminology & Consistency, Completion Signals, Misc/Placeholders). Each category has 2-4 sub-items. The agent must mark each as Clear / Partial / Missing before generating any questions.

This transforms ambiguity detection from an open-ended creative task into a structured checklist-driven scan, ensuring no major category is overlooked regardless of the agent's training biases.

## Underlying Theory

LLMs have uneven coverage when asked to "find all problems." They tend to focus on what is most salient in their training data (functional requirements, common edge cases) while systematically under-weighting less obvious categories (terminology consistency, observability, compliance). The taxonomy compensates for this bias by forcing exhaustive category coverage. It encodes a domain expert's knowledge of "what matters in a specification" into a reusable cognitive scaffold.

Without this pattern, clarification would be ad hoc -- the agent might ask 5 questions all about functional scope while completely missing security, compliance, or terminology ambiguities.

## Mechanism

### Structure
1. Load specification document
2. For each of 10 taxonomy categories, evaluate sub-items against spec content
3. Mark each category: Clear (fully specified) / Partial (some gaps) / Missing (not addressed)
4. Produce an internal coverage map (not shown to user unless no questions needed)
5. Use coverage map to generate prioritized question candidates
6. Apply Impact * Uncertainty heuristic to rank across categories
7. Ensure "category coverage balance" -- avoid two low-impact questions when a high-impact area is unresolved

### Enforcement
- The taxonomy is hard-coded in the clarify.md prompt template
- The instruction "Ensure category coverage balance" prevents clustering questions in one category
- The coverage summary table in the completion report (line 170) makes the scan results visible

### Variations
- **clarify.md**: 10-category specification quality taxonomy
- **analyze.md**: 6-category cross-artifact consistency taxonomy (Duplication, Ambiguity, Underspecification, Constitution Alignment, Coverage Gaps, Inconsistency)
- **checklist.md**: 9-dimension requirements quality taxonomy (Completeness, Clarity, Consistency, Measurability, Coverage, Edge Cases, Non-Functional, Dependencies, Ambiguities)

## Cross-References

### Relies On Assumptions
- That the taxonomy categories are comprehensive enough to cover most specification defects
- That LLMs can reliably evaluate "Clear / Partial / Missing" status for each category

### Protected By Interceptions
- The coverage summary table at completion forces the agent to report what was not addressed
- Categories marked "Outstanding" or "Deferred" are explicitly flagged with recommendations

### Composes With Patterns
- spec-kit--cognitive--uncertainty-bounding (questions generated from the taxonomy are capped)
- spec-kit--cognitive--impact-uncertainty-prioritization (ranking across taxonomy categories)

### Instances Across Frameworks
- Superpowers uses self-interrogation-via-red-flags but with a shorter, less structured checklist
- Get-Shit-Done uses four-level-verification-depth, which is depth-focused rather than breadth-focused

### Theory Linkage
Implements systematic coverage analysis -- ensuring the agent's attention is distributed across all relevant dimensions rather than concentrating on the most salient ones. Related to the concept of "cognitive forcing strategies" in medicine (checklists that force consideration of less common diagnoses).
