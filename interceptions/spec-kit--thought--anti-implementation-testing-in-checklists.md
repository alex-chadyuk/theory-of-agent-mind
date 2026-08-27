# Interception: Anti-Implementation-Testing in Checklists

## Metadata
- **Framework**: Spec Kit
- **Type**: thought
- **Target Failure Mode**: LLMs generating implementation test cases instead of requirements quality checks
- **Delivery Mechanism**: prompt-text
- **Date Cataloged**: 2026-03-31

## Source Evidence

- **File**: templates/commands/checklist.md
- **Lines**: 194-209
- **Quote**:
> **ABSOLUTELY PROHIBITED** - These make it an implementation test, not a requirements test:
> - Any item starting with "Verify", "Test", "Confirm", "Check" + implementation behavior
> - References to code execution, user actions, system behavior
> - "Displays correctly", "works properly", "functions as expected"
> - "Click", "navigate", "render", "load", "execute"
> - Test cases, test plans, QA procedures
> - Implementation details (frameworks, APIs, algorithms)
>
> **REQUIRED PATTERNS** - These test requirements quality:
> - "Are [requirement type] defined/specified/documented for [scenario]?"
> - "Is [vague term] quantified/clarified with specific criteria?"
> - "Are requirements consistent between [section A] and [section B]?"
> - "Can [requirement] be objectively measured/verified?"
> - "Are [edge cases/scenarios] addressed in requirements?"
> - "Does the spec define [missing aspect]?"

## The Interception

### Trigger
Activates when the LLM generates checklist items during the `/speckit.checklist` command. The interception watches for the specific verb patterns that signal implementation-testing thinking: "Verify", "Test", "Confirm", "Check" followed by behavioral descriptions. These are the exact words LLMs naturally reach for when creating quality checks.

### Redirect
Redirects from "does it work?" to "is it specified?" The required patterns force a meta-cognitive shift: instead of imagining the running system and checking its behavior, the agent must examine the written specification and assess its quality as a document. The redirect transforms checklist items from QA test cases into requirements validation items.

### Mechanism
Dual-list prompt text combining a PROHIBITED list (blacklist of verbs and phrases) with a REQUIRED PATTERNS list (whitelist of approved sentence structures). The mechanism works by constraining both the vocabulary and the grammatical structure of generated items. Reinforced with extensive good/bad example pairs (lines 122-167) and anti-examples section (lines 269-299).

## Failure Mode Analysis

### What Goes Wrong Without This
LLMs default to generating traditional QA checklists: "Verify the login form accepts valid credentials," "Test that the API returns 200 OK," "Confirm pagination works correctly." These are useless at the specification stage because there is no implementation to test. More subtly, they create a false sense of completion — the checklist appears thorough but validates nothing about whether the requirements are actually well-written, complete, or unambiguous.

### How Common Is This Failure
Extremely common. The framework devotes approximately 180 lines (over half the checklist command template) to preventing this single failure mode, including: the core concept section (lines 7-27), the prohibited/required lists, six full examples per quality dimension, anti-examples with explicit "Key Differences" explanation, and sample checklist types. This extraordinary emphasis indicates the failure is persistent and resistant to simpler interventions.

### Model Specificity
Applies to all LLMs. The tendency to produce implementation test cases when asked for "checklists" or "quality checks" reflects training data where checklists overwhelmingly appear in QA/testing contexts. No evidence of model-specific tuning.

## Layering

### Layer Depth
First-order interception. However, the sheer volume of reinforcement (concept explanation, prohibited list, required patterns, examples, anti-examples) suggests this interception requires multiple layers of the same defense to be effective — a depth-through-repetition strategy.

### Related Interceptions
- What-not-how enforcement (same principle applied at specification level)
- Anti-scope-confusion countermeasure (broader defense of specification purity)

### Guards Pattern
- `spec-kit--cognitive--checklists-as-unit-tests-for-english`
- `spec-kit--cognitive--what-not-how-separation`

### Based On Assumption
- `spec-kit--llm-behavior--llms-confuse-requirements-testing-with-implementation-testing`
- `spec-kit--development-workflow--specification-quality-prevents-implementation-rework`

## Effectiveness

### Evidence of Effectiveness
The framework provides the most extensive example set of any interception in Spec Kit: six quality dimensions with multiple examples each, four anti-examples with corrections, and three full sample checklist types with sample items. This suggests iterative refinement — earlier versions likely had fewer examples and the list grew as failures were observed. The "Metaphor" framing ("If your spec is code written in English, the checklist is its unit test suite") suggests a deliberate attempt to create a sticky mental model.

### Potential Weaknesses
The prohibited verb list is finite. LLMs could generate items using synonyms not on the list ("Ensure the button responds" or "Validate the endpoint returns"). The required patterns are also limited to six templates — a sufficiently creative LLM might produce items that match the pattern syntactically but still describe implementation behavior semantically (e.g., "Are requirements defined for the React component's render cycle?").

### Comparable Approaches
No other analyzed framework (BMAD, Superpowers, Get-Shit-Done) has an equivalent concept. This is a novel contribution of Spec Kit: treating checklists as meta-level validation of specification quality rather than as implementation verification tools.
