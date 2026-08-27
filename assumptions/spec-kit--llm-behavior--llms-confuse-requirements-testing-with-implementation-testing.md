# Assumption: LLMs Will Confuse Implementation Testing with Requirements Validation Unless Explicitly Constrained

## Metadata
- **Framework**: spec-kit
- **Category**: llm-behavior
- **Explicitness**: explicit
- **Strength**: hard-requirement
- **Date Extracted**: 2026-03-31

## Source Evidence

### Primary Source
- **File**: templates/commands/checklist.md
- **Lines**: 9-27
- **Quote**:
> **CRITICAL CONCEPT**: Checklists are **UNIT TESTS FOR REQUIREMENTS WRITING** - they validate the quality, clarity, and completeness of requirements in a given domain.
>
> **NOT for verification/testing**:
> - NOT "Verify the button clicks correctly"
> - NOT "Test error handling works"
> - NOT "Confirm the API returns 200"
> - NOT checking if code/implementation matches the spec
>
> **FOR requirements quality validation**:
> - "Are visual hierarchy requirements defined for all card types?" (completeness)
> - "Is 'prominent display' quantified with specific sizing/positioning?" (clarity)

### Supporting Evidence
- **File**: templates/commands/checklist.md, lines 194-209 — Extensive PROHIBITED and REQUIRED pattern lists:
  > "ABSOLUTELY PROHIBITED - These make it an implementation test, not a requirements test:
  > - Any item starting with 'Verify', 'Test', 'Confirm', 'Check' + implementation behavior
  > - References to code execution, user actions, system behavior
  > - 'Displays correctly', 'works properly', 'functions as expected'
  > - 'Click', 'navigate', 'render', 'load', 'execute'"
- **File**: templates/commands/checklist.md, lines 269-289 — Anti-examples section provides explicit wrong/right comparisons: "WRONG: 'Verify landing page displays 3 episode cards' / CORRECT: 'Are the number and layout of featured episodes explicitly specified?'"
- **File**: templates/commands/checklist.md, lines 121-134 — Repeated examples of correct patterns: "Are [requirement type] defined/specified/documented for [scenario]?" vs incorrect patterns.

## The Assumption

Spec Kit assumes that LLMs have a strong default tendency to generate implementation verification checklists ("does the button work?") rather than requirements quality validation checklists ("is the button behavior specified?"). The checklist command devotes approximately 60% of its template text to preventing this confusion, including: (1) a "CRITICAL CONCEPT" section explaining the distinction, (2) extensive NOT/FOR examples, (3) ABSOLUTELY PROHIBITED verb lists, (4) REQUIRED pattern templates, (5) anti-examples with wrong/right comparisons. This level of redundant instruction reveals an expectation that this failure mode is persistent and hard to eliminate.

## Why This Is an Assumption

This is a specific behavioral claim about how LLMs interpret the word "checklist." It may vary by model: some models may correctly distinguish requirements validation from implementation testing with minimal prompting. The extreme level of instruction (6+ distinct sections addressing the same issue) suggests that the framework's creators have observed this confusion repeatedly in practice and found that lighter-touch corrections were insufficient. A framework making a different assumption might use a single instruction and trust the LLM to maintain the distinction.

## Implications

This assumption results in the most heavily constrained command template in the entire framework. The checklist command is approximately 300 lines, with roughly 180 lines devoted to preventing the requirements/implementation confusion. This is a significant context consumption cost — every checklist invocation loads all this anti-confusion instruction. It also means the framework's creators expect this failure mode to resurface with each new model version or agent, requiring the structural constraints to be permanently maintained rather than reduced over time.

## Dependencies and Conflicts

### Depends On
- The extensive PROHIBITED/REQUIRED patterns are actually effective at preventing the confusion
- LLMs can internalize the abstract distinction between "testing requirements quality" and "testing implementation correctness"
- Providing many examples of wrong and right patterns is more effective than a single clear instruction

### Conflicts With
- The implicit assumption that template structure alone is sufficient (this one requires extreme structural emphasis)
- Simpler checklist approaches that trust the LLM to understand the task from brief instructions

### Related Patterns
- PROHIBITED/REQUIRED enumeration pattern (explicit behavioral boundaries)
- Anti-example pattern (show wrong then right to calibrate LLM output)
- Redundant instruction pattern (same concept explained 6+ different ways)
- "Unit tests for English" metaphor as cognitive reframing

### Related Interceptions
- The entire checklist command template is, in effect, a single massive interception against the requirements/implementation confusion
- PROHIBITED verb list acts as a token-level filter instruction

### Theory Linkage
- This connects to the LLM failure-mode analysis in Pillar 4. The confusion between "testing if requirements are well-written" and "testing if the implementation works" may reflect a deeper LLM tendency toward concreteness over abstraction — preferring to describe observable behaviors rather than meta-level quality assessments of text.
