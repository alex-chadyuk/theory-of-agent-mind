# Interception: Anti-Vague-Specification Defense

## Metadata
- **Framework**: Spec Kit
- **Type**: failure-mode-countermeasure
- **Target Failure Mode**: LLMs producing specifications with untestable, ambiguous, or unmeasurable requirements
- **Delivery Mechanism**: prompt-text
- **Date Cataloged**: 2026-03-31

## Source Evidence

- **File**: templates/commands/checklist.md
- **Lines**: 7-9
- **Quote**:
> **CRITICAL CONCEPT**: Checklists are **UNIT TESTS FOR REQUIREMENTS WRITING** - they validate the quality, clarity, and completeness of requirements in a given domain.

- **File**: templates/commands/clarify.md
- **Lines**: 84-85
- **Quote**:
> - Ambiguous adjectives ("robust", "intuitive") lacking quantification

- **File**: templates/commands/specify.md
- **Lines**: 274
- **Quote**:
> 5. **Think like a tester**: Every vague requirement should fail the "testable and unambiguous" checklist item

## The Interception

### Trigger
This is a composite countermeasure that activates across three commands. In specify, the trigger is the agent producing any requirement that is not "testable and unambiguous." In clarify, the trigger is the detection of ambiguous adjectives during the taxonomy-based coverage scan. In checklist, the trigger is the generation of quality validation items that must assess clarity, completeness, and measurability.

### Redirect
The countermeasure redirects through three complementary mechanisms:
1. **Specify**: "Think like a tester" — reframes the agent's mindset from author to quality assessor during generation
2. **Clarify**: Ambiguous adjectives are flagged with specific examples ("robust", "intuitive") and channeled into the clarification question queue
3. **Checklist**: The "unit tests for English" metaphor transforms quality checking from a subjective review into a systematic validation with specific quality dimensions (Completeness, Clarity, Consistency, Measurability, Coverage)

### Mechanism
Multi-command prompt text defense that operates at three pipeline stages. The specify command attempts to prevent vagueness at generation time ("think like a tester"). The clarify command detects and flags surviving vagueness. The checklist command creates structured validation tools that surface vagueness in any remaining requirements. This creates a defense-in-depth pattern across the pipeline.

## Failure Mode Analysis

### What Goes Wrong Without This
Specifications contain requirements like "the system must be fast," "provide a robust API," or "create an intuitive interface" — all of which sound professional but are untestable. These vague requirements propagate through planning (no concrete performance targets to design for), tasks (no measurable criteria to implement against), and implementation (no objective completion criteria). The entire pipeline operates on ambiguous foundations.

### How Common Is This Failure
Very common. LLMs are trained on natural language that abundantly uses qualitative adjectives. Producing vague, grammatically correct specifications is the path of least resistance. The framework's multi-stage defense (generate -> detect -> validate) acknowledges that preventing vagueness at generation time is insufficient — residual vagueness must be caught by subsequent stages.

### Model Specificity
Applies to all LLMs. Qualitative language generation is a fundamental characteristic of language models. No evidence of model-specific tuning.

## Layering

### Layer Depth
Composite countermeasure with three first-order layers operating at different pipeline stages. The checklist layer is particularly notable because it creates reusable validation artifacts that can be applied repeatedly, not just once.

### Related Interceptions
- Ambiguity quantification directive (specific detection mechanism)
- Success criteria technology filter (complementary specificity enforcement)
- Anti-implementation-testing in checklists (ensures checklists test requirements quality, not implementation)
- Taxonomy-based coverage scan (systematic detection framework)

### Guards Pattern
- `spec-kit--cognitive--checklists-as-unit-tests-for-english`
- `spec-kit--cognitive--uncertainty-bounding`
- `spec-kit--cognitive--what-not-how-separation`

### Based On Assumption
- `spec-kit--development-workflow--specification-quality-prevents-implementation-rework`
- `spec-kit--llm-behavior--llms-confuse-requirements-testing-with-implementation-testing`

## Effectiveness

### Evidence of Effectiveness
The "unit tests for English" metaphor is Spec Kit's most distinctive conceptual contribution. By reframing specification quality as a testing problem, it leverages the agent's familiarity with testing concepts (assertions, coverage, pass/fail criteria) and applies them to the unfamiliar domain of requirements quality. The five quality dimensions (Completeness, Clarity, Consistency, Measurability, Coverage) provide a structured evaluation framework that the agent can apply systematically.

### Potential Weaknesses
The "think like a tester" instruction in the specify command relies on the agent's ability to simultaneously generate and critically evaluate — a dual role that may produce conflict. Agents may resolve this by self-approving mediocre requirements. The checklist stage compensates for this but is a separate, optional command that the user must explicitly invoke.

### Comparable Approaches
Get-Shit-Done uses specificity self-tests and four-level verification depth. Superpowers uses verification-before-claim with explicit checklists. BMAD uses goal-backward acceptance criteria. Spec Kit's "unit tests for English" is the most metaphorically rich and systematically structured approach, but it requires user initiative to invoke the checklist command.
