# Interception: Ambiguity Quantification Directive

## Metadata
- **Framework**: Spec Kit
- **Type**: thought
- **Target Failure Mode**: LLMs accepting and propagating vague qualitative language in specifications
- **Delivery Mechanism**: prompt-text
- **Date Cataloged**: 2026-03-31

## Source Evidence

- **File**: templates/commands/analyze.md
- **Lines**: 89-91
- **Quote**:
> Flag vague adjectives (fast, scalable, secure, intuitive, robust) lacking measurable criteria
> Flag unresolved placeholders (TODO, TKTK, ???, `<placeholder>`, etc.)

- **File**: templates/commands/clarify.md
- **Lines**: 84-85
- **Quote**:
> Misc / Placeholders:
> - TODO markers / unresolved decisions
> - Ambiguous adjectives ("robust", "intuitive") lacking quantification

## The Interception

### Trigger
Activates during analysis and clarification phases when the agent encounters vague adjectives in specification text. The specific trigger words are enumerated: "fast", "scalable", "secure", "intuitive", "robust". More broadly, the trigger is any qualitative descriptor that lacks an accompanying measurable criterion.

### Redirect
Vague adjectives must be flagged for quantification. "Fast" must become a specific time threshold; "scalable" must specify a load target; "secure" must identify specific protections. The redirect transforms qualitative assertions into testable, measurable specifications. In the clarify command, this feeds the prioritized question queue; in the analyze command, it generates findings in the analysis report.

### Mechanism
Prompt text in two commands (analyze and clarify) that instructs the agent to scan for specific vague words. The analyze command treats these as ambiguity findings with severity assignment; the clarify command includes them in the coverage taxonomy's "Misc / Placeholders" category. The dual deployment ensures vague language is caught regardless of which command the user runs.

## Failure Mode Analysis

### What Goes Wrong Without This
Specifications contain unfalsifiable statements like "the system must be fast and scalable." These propagate through the pipeline: the plan accommodates vague performance goals with over-engineered architecture, tasks become unbounded optimization work, and implementation has no clear completion criteria. The vague adjective becomes a permanent source of scope uncertainty.

### How Common Is This Failure
Very common. LLMs readily produce fluent-sounding but vague specifications because qualitative language is grammatically correct and semantically plausible. The framework flags five specific adjectives by name, suggesting these are the most frequently observed offenders in LLM-generated specifications.

### Model Specificity
Applies to all LLMs. The tendency to produce vague qualitative language is a function of natural language generation patterns, not model-specific behavior. No evidence of model-specific tuning.

## Layering

### Layer Depth
First-order interception that catches vague language directly. Serves as input to the clarification and analysis processes rather than as a standalone fix.

### Related Interceptions
- Success criteria technology filter (complementary: ensures specificity at a different dimension)
- Anti-vague-specification countermeasure (parent defense)
- NEEDS CLARIFICATION limit (constrains how many vague items can be escalated)

### Guards Pattern
- `spec-kit--cognitive--uncertainty-bounding`
- `spec-kit--cognitive--checklists-as-unit-tests-for-english`

### Based On Assumption
- `spec-kit--development-workflow--specification-quality-prevents-implementation-rework`

## Effectiveness

### Evidence of Effectiveness
Deployed in two separate commands (analyze and clarify) with consistent enumeration of the same target words, suggesting the interception was validated and then replicated. The analyze command pairs this with severity assignment (HIGH for "ambiguous security/performance attribute"), adding consequence to detection.

### Potential Weaknesses
The enumerated word list is finite (five adjectives). LLMs can produce equally vague language using non-listed words ("responsive", "resilient", "user-friendly", "powerful", "efficient"). The framework partially mitigates this with the broader instruction to flag language "lacking measurable criteria," but the specific examples may anchor the agent to only the listed words.

### Comparable Approaches
Get-Shit-Done uses "specificity self-tests" that check whether requirements are concrete enough to implement. Superpowers uses red-flag detection for vague language. BMAD uses goal-backward acceptance criteria that inherently require specificity.
