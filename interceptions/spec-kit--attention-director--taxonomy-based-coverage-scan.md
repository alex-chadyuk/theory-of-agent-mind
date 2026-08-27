# Interception: Taxonomy-Based Coverage Scan

## Metadata
- **Framework**: Spec Kit
- **Type**: attention-director
- **Target Failure Mode**: LLMs generating ad-hoc, incomplete clarification questions that miss critical specification gaps
- **Delivery Mechanism**: prompt-text
- **Date Cataloged**: 2026-03-31

## Source Evidence

- **File**: templates/commands/clarify.md
- **Lines**: 36-86
- **Quote**:
> Perform a structured ambiguity & coverage scan using this taxonomy. For each category, mark status: Clear / Partial / Missing. Produce an internal coverage map used for prioritization (do not output raw map unless no questions will be asked).
>
> Functional Scope & Behavior:
> - Core user goals & success criteria
> - Explicit out-of-scope declarations
> - User roles / personas differentiation
>
> Domain & Data Model:
> - Entities, attributes, relationships
> [...]
>
> Non-Functional Quality Attributes:
> - Performance (latency, throughput targets)
> - Scalability (horizontal/vertical, limits)
> [...]
>
> Misc / Placeholders:
> - TODO markers / unresolved decisions
> - Ambiguous adjectives ("robust", "intuitive") lacking quantification

## The Interception

### Trigger
Activates at step 2 of the clarify command, after the prerequisite script has loaded the spec. The trigger is the start of the ambiguity analysis phase. The taxonomy forces the agent to evaluate the specification against 10 predefined categories before generating any questions.

### Redirect
Instead of generating questions from the agent's ad-hoc assessment of what seems unclear, the taxonomy forces systematic evaluation across all 10 categories. Each category must be marked Clear / Partial / Missing. This transforms question generation from an intuitive, pattern-matching process into a structured audit with explicit coverage tracking.

### Mechanism
Prompt text providing a 10-category taxonomy with specific subcriteria under each category. The taxonomy covers: Functional Scope, Domain & Data Model, Interaction & UX Flow, Non-Functional Quality Attributes, Integration & External Dependencies, Edge Cases & Failure Handling, Constraints & Tradeoffs, Terminology & Consistency, Completion Signals, and Misc/Placeholders. The internal coverage map feeds the Impact * Uncertainty prioritization heuristic (line 100).

## Failure Mode Analysis

### What Goes Wrong Without This
The agent generates questions about whatever seems most salient — typically functional requirements and UX flows, because these are the most concrete and easy to assess. Non-functional attributes (performance, security, observability), edge cases, and terminology consistency are systematically under-questioned because they are harder to assess and less prominent in the spec text. The result is a specification that is functionally detailed but operationally incomplete.

### How Common Is This Failure
Very common. LLMs exhibit availability bias, focusing on what is explicitly stated in the spec and missing what is absent. The 10-category taxonomy is specifically designed to counteract this bias by forcing attention to categories the agent would naturally skip. The taxonomy structure (with specific subcriteria) prevents the agent from performing superficial category-level checks.

### Model Specificity
Applies to all LLMs. Availability bias (focusing on what is present rather than what is absent) is a universal tendency in language models. More capable models may produce more thorough coverage assessments, but all benefit from the structured taxonomy. No evidence of model-specific tuning.

## Layering

### Layer Depth
First-order attention director. Feeds into the question limit (max 5) through the prioritization heuristic, creating a pipeline: taxonomy scan -> coverage map -> prioritization -> constrained questioning.

### Related Interceptions
- Question limit (constrains the output of the taxonomy scan to 5 questions)
- Ambiguity quantification directive (the taxonomy's Misc/Placeholders category includes vague adjective scanning)
- Anti-vague-specification countermeasure (the taxonomy ensures vagueness is detected across all categories)

### Guards Pattern
- `spec-kit--cognitive--taxonomy-coverage-scanning`
- `spec-kit--cognitive--impact-uncertainty-prioritization`

### Based On Assumption
- `spec-kit--development-workflow--specification-quality-prevents-implementation-rework`
- `spec-kit--llm-behavior--llms-over-ask-for-clarification` (the taxonomy channels questioning rather than reducing it)

## Effectiveness

### Evidence of Effectiveness
The 10 categories are comprehensive and well-structured, covering the full spectrum from functional requirements to terminology consistency. The subcriteria (3-6 per category) provide sufficient specificity to guide evaluation. The coverage map with Clear/Partial/Missing status creates a structured output that feeds directly into the Impact * Uncertainty prioritization heuristic.

### Potential Weaknesses
The taxonomy is static — all 10 categories are evaluated regardless of project type. A CLI tool does not need UX Flow analysis; a static website does not need Domain & Data Model evaluation. Evaluating irrelevant categories wastes context window budget and may produce false-positive "Missing" statuses that inflate the question queue. The framework partially addresses this with the materiality filter (line 87-89: "unless clarification would not materially change implementation").

### Comparable Approaches
BMAD uses goal-backward acceptance criteria that implicitly cover multiple dimensions. Get-Shit-Done uses a gap-closure cycle that iteratively discovers missing specifications. Superpowers does not use structured taxonomy for clarification. Spec Kit's explicit 10-category taxonomy is the most structured approach to specification gap analysis among analyzed frameworks.
