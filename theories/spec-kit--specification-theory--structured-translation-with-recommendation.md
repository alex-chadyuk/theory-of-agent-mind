# Theory: Structured Translation With Recommendation

## Metadata
- **Framework**: spec-kit
- **Theory Type**: specification-theory
- **Spectrum Position**: moderate formal-translation with collaborative elements (recommendation-first questioning, reasonable defaults, but no open-ended dream extraction)
- **Date Extracted**: 2026-03-31

## The Theory

Spec Kit treats the transformation of human intent into executable work as a structured translation problem where the agent does most of the analytical work and the human validates. Unlike Superpowers' pure formal translation (user states requirements, agent translates them mechanically through gates) or GSD's collaborative discovery (user provides a dream, framework extracts and co-constructs the specification through Socratic dialogue), Spec Kit occupies a middle position: the user provides a natural-language feature description ("what" and "why"), and the agent translates it into a structured specification using templates, reasonable defaults, and informed guesses. Where genuine ambiguity exists, the agent pre-analyzes options and presents a recommendation that the user can accept with a single "yes." The human's role is primarily validation and override, not generation or exploration. The pipeline (specify -> clarify -> plan -> tasks -> implement) is a structured translation cascade where each stage produces a more concrete artifact, with the agent doing the translation work and the user confirming at boundaries.

## Spectrum Positioning

### The Spectrum
The specification-theory spectrum runs from collaborative discovery to formal translation of human intent into agent work.
- `collaborative-discovery` (dream extraction, Socratic dialogue, co-construction) <---------> `formal-translation` (requirements gathering, structured specs, design-first)

### This Framework's Position
Spec Kit sits moderately on the formal-translation side, approximately midway between Superpowers and GSD:

**Formal-translation elements:**
- **Structured pipeline**: User description -> specification -> clarification -> plan -> tasks -> implementation. Each stage is a structured transformation, not an exploration.
- **Template-driven**: Every stage's output is shaped by a template with predefined sections, enforcing consistent translation structure.
- **What/how separation**: Users provide "what" (natural language description) and the agent translates it to structured specification. Technical "how" is deferred to the plan stage.
- **Linear progression**: The pipeline moves forward (with optional backward loops via manual re-invocation). There is no exploratory phase, no "what are you really trying to do?" probing, and no dream extraction.

**Collaborative/recommendation elements (distinguishing from pure formal translation):**
- **Recommendation-first questioning**: When clarification is needed, the agent pre-analyzes all options, evaluates them against best practices, and presents its recommendation prominently. The user can accept with "yes." This is more collaborative than Superpowers' approve/reject gates, where the agent presents without recommending.
- **Informed guessing with reasonable defaults**: The specify command instructs the agent to "make informed guesses based on context and industry standards" for a list of common decisions (data retention, performance targets, error handling). This is the agent making specification decisions that in a pure formal-translation framework would require user input.
- **Bounded questioning with prioritization**: The clarify command uses a taxonomy-based coverage scan with Impact * Uncertainty prioritization. This is structured but involves analytical reasoning about which questions matter most -- more sophisticated than a requirements checklist.
- **Hard limits preserve interaction efficiency**: Max 3 NEEDS CLARIFICATION markers, max 5 clarification questions. The framework aggressively minimizes the human's burden in the specification process, which is a form of collaboration (sharing the analytical load).

The net effect is that the agent does significantly more of the specification work than in pure formal translation (where the user provides detailed requirements) but less than in collaborative discovery (where the framework uses Socratic dialogue to co-construct the vision).

### What the Opposite Would Look Like
A collaborative-discovery framework (GSD) would open with "What does success look like?" and use Socratic questioning to surface the user's unstated vision before constraining it. The user would be a co-creator, not just a validator. A pure formal-translation framework (Superpowers at the extreme) would require the user to provide structured requirements that the agent translates faithfully through gates, with the agent's role limited to translation and the human's role limited to approval. Spec Kit's recommendation-first approach is neither: the agent actively contributes to the specification content (recommending answers, filling defaults) while the human primarily validates.

## Evidence

### Assumptions Explained
- **users-provide-what-not-how** (`assumptions/spec-kit--user-interaction--users-provide-what-not-how.md`): The foundational input assumption. Users provide natural-language feature descriptions ("Build an app that organizes photos"). The agent translates this into structured specifications. This is formal-translation territory, but the input is less structured than what Superpowers expects.
- **user-as-pipeline-orchestrator** (`assumptions/spec-kit--user-interaction--user-as-pipeline-orchestrator.md`): The user manually invokes each pipeline stage. This positions the user as an orchestrator-validator, not as a co-creator (GSD) or a passive approver (Superpowers). The user decides when to proceed but does not contribute specification content between stages.
- **users-accept-recommendation-shortcuts** (`assumptions/spec-kit--user-interaction--users-accept-recommendation-shortcuts.md`): The theory predicts this assumption. If the framework does most of the analytical work, users should prefer quick validation ("yes") over detailed engagement with every question.
- **llms-over-ask-for-clarification** (`assumptions/spec-kit--llm-behavior--llms-over-ask-for-clarification.md`): The theory explains why questioning is bounded: if the agent's role is to translate (with informed guessing) rather than to discover (through dialogue), then extensive questioning is a failure mode, not a feature.
- **specification-quality-prevents-implementation-rework** (`assumptions/spec-kit--development-workflow--specification-quality-prevents-implementation-rework.md`): The theory explains the heavy investment in structured specification: if implementation is a mechanical derivative of the specification, then getting the specification right is the critical translation step.

### Patterns Explained
- **recommendation-first-questioning** (`patterns/spec-kit--cognitive--recommendation-first-questioning.md`): The most distinctive specification pattern. The agent analyzes all options, selects the best one, and presents it with reasoning. This inverts the typical Q&A dynamic: the agent does the analysis, the human validates. This is the collaborative element that distinguishes Spec Kit from pure formal translation.
- **artifact-cascade** (`patterns/spec-kit--organizational--artifact-cascade.md`): The translation cascade: constitution -> spec -> plan -> tasks -> implementation. Each artifact constrains the next, creating a traceable chain of structured translations. This is formal-translation infrastructure.
- **what-not-how-separation** (`patterns/spec-kit--cognitive--what-not-how-separation.md`): The separation between specification content (what) and implementation content (how) is a translation boundary -- the user provides input on one side, the agent translates it to the other.
- **taxonomy-coverage-scanning** (`patterns/spec-kit--cognitive--taxonomy-coverage-scanning.md`): The clarify command uses a structured taxonomy to systematically scan for coverage gaps. This is more analytical than a requirements checklist (it uses a taxonomy with priority scoring) but less exploratory than Socratic dialogue (it does not probe for unstated needs).
- **impact-uncertainty-prioritization** (`patterns/spec-kit--cognitive--impact-uncertainty-prioritization.md`): The "Impact * Uncertainty" heuristic for question prioritization reflects the structured-translation approach: questions are ranked by analytical criteria, not by conversational flow or user exploration.
- **goal-backward-user-stories** (`patterns/spec-kit--cognitive--goal-backward-user-stories.md`): User stories are derived from the feature description using a goal-backward approach. The agent generates stories that the user validates -- another instance of agent-translated, user-validated specification.

### Interceptions Explained
- **anti-over-questioning** (`interceptions/spec-kit--failure-mode-countermeasure--anti-over-questioning.md`): Hard caps on questioning protect the structured-translation model. In collaborative discovery, more questions produce richer understanding. In structured translation, questions beyond the critical few are overhead.
- **reasonable-defaults-override** (`interceptions/spec-kit--thought--reasonable-defaults-override.md`): The reasonable defaults list (data retention, performance targets, error handling, auth method, integration patterns) is a translation shortcut -- the agent substitutes industry-standard answers rather than asking. This is the most explicit expression of agent-driven specification.
- **what-not-how-enforcement** (`interceptions/spec-kit--thought--what-not-how-enforcement.md`): Prevents the specification from containing implementation details, maintaining the translation boundary between what the user provides and what the agent translates.
- **question-limit** (`interceptions/spec-kit--behavioral-guardrail--question-limit.md`): The 5-question limit in the clarify command bounds the collaborative portion of the specification process, ensuring it remains an efficient validation loop rather than an open-ended exploration.

## Explanatory Power

### What This Theory Predicts
1. **Agent should do more analytical work than the user**: The recommendation-first pattern, reasonable defaults, and informed guessing should mean the agent contributes more specification content than the user. Confirmed -- the agent fills the template, generates user stories, recommends answers, and applies defaults.
2. **No Socratic dialogue or dream extraction**: The framework should not use open-ended exploratory questioning. Confirmed -- the clarify command uses structured taxonomy scanning with hard caps, not Socratic exploration.
3. **Human role should be validation, not generation**: User inputs should be approve/reject/override actions, not detailed content generation. Confirmed -- the recommendation shortcut ("yes" to accept) and handoff-based pipeline orchestration position the user as validator.
4. **Pipeline should be strictly ordered**: Structured translation is inherently sequential (you cannot translate what has not been specified). The pipeline should enforce ordering. Confirmed -- prerequisite scripts verify required upstream artifacts.
5. **Specification should be more structured than user input**: The output specification should have more structure (templates, sections, user stories, success criteria) than the input (natural-language description). Confirmed -- input is one sentence; output is a multi-section template with user stories, success criteria, assumptions, and scope.

### Predictions Confirmed
- Agent generates user stories, success criteria, assumptions, and scope from a one-line user description (prediction 1).
- No Socratic dialogue, dream extraction, or open-ended exploratory questioning (prediction 2).
- Human primarily validates at boundaries via handoffs and recommendation shortcuts (prediction 3).
- Prerequisite scripts enforce pipeline ordering (prediction 4).
- Rich template output from minimal natural-language input (prediction 5).

### Predictions Not Yet Tested
- **Recommendation acceptance rate will be high**: If the framework correctly positions the agent as the analytical partner, users should accept recommendations most of the time. Measuring actual acceptance rates would validate the recommendation-first design.
- **Specification fidelity to user intent will depend on input quality**: The structured-translation model assumes the user's natural-language description captures their intent. Vague or incomplete descriptions will produce structurally correct but semantically wrong specifications. Testing with varying input quality levels would reveal this threshold.
- **Users with strong technical opinions will resist the framework**: The recommendation-first approach and reasonable defaults assume users prefer validation over generation. Technically opinionated users who want to specify exact solutions may find the framework's defaults and agent-driven specification frustrating. User surveys by technical expertise level would test this.

## Cross-Framework Comparison

| Framework | Spectrum Position | Key Evidence |
|-----------|------------------|--------------|
| Superpowers | Strongly formal-translation | Brainstorm->design->spec->plan pipeline, user-as-approving-authority, "junior engineer" plan standard, no recommendation system, no agent-driven defaults |
| Get-Shit-Done | Strongly collaborative-discovery | "Users dream, not specify," dream extraction questioning, Socratic dialogue, co-construction, must-haves derived not elicited |
| Spec Kit | Moderate formal-translation with recommendation | Natural-language input -> template-structured output, recommendation-first questioning, reasonable defaults, informed guessing, hard question caps, user as validator |

## Interactions With Other Theories

The specification theory is the operational heart of Spec Kit. It is shaped by the **error theory** -- because the agent has cognitive biases in specification generation (vagueness, scope confusion), the structured translation process includes correction mechanisms (templates, what/how separation) at the specification stage. It directly enables the **quality theory** -- specification-process-correctness requires that the specification be produced through a structured, quality-checked process, which the translation pipeline provides. It interacts with the **compliance theory** -- templates and numeric caps serve both as specification structure and as compliance scaffolding. It determines the **autonomy theory** -- the user's role as pipeline orchestrator and validator (not co-creator or passive approver) defines the specific autonomy pattern. It shapes the **novelty theory** -- the optional quality layers (clarify, checklist, analyze) adapt the specification depth without changing the translation model. It feeds the **externalization theory** -- the artifact cascade is the externalized translation chain, with each artifact representing a more concrete translation of user intent.
