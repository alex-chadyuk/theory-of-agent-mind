# Theory: Dream-to-Spec Pipeline

## Metadata
- **Framework**: get-shit-done
- **Theory Type**: specification-theory
- **Spectrum Position**: strongly collaborative-discovery
- **Date Extracted**: 2026-03-31

## The Theory

GSD holds that users carry visions, not specifications. The specification process is one of collaborative discovery: the framework helps users surface and articulate what they want through structured questioning rather than requiring them to arrive with formal requirements. The phrase "users dream, not specify" captures this: the user's input is a dream -- vivid but imprecise, emotionally compelling but technically incomplete. The framework's job is to extract the dream through Socratic dialogue, then refine it through an artifact cascade (ROADMAP -> RESEARCH -> CONTEXT -> PLAN) where each layer constrains and concretizes the next. By the time intent reaches the execution agent, it has been transformed from an aspirational vision into a precise, verifiable plan with must-haves, task lists, and success criteria. The framework does not ask the user to do this translation; it performs the translation collaboratively and iteratively.

## Spectrum Positioning

### The Spectrum
Specification theories range from collaborative discovery to formal translation:
- `collaborative-discovery` <-------------> `formal-translation`

### This Framework's Position
GSD sits at the strongly collaborative-discovery end:
- **Dream extraction questioning**: The framework uses open-ended, exploratory questions to surface user intent: "What does success look like?" "Walk me through what a user would do." "What is the most important thing this needs to get right?" These are discovery questions, not requirements-gathering forms.
- **Artifact cascade (ROADMAP -> RESEARCH -> CONTEXT -> PLAN)**: Intent is refined through successive artifacts, each layer adding precision and constraint. The user does not need to provide the detail at any level below ROADMAP -- the framework derives it.
- **Must-haves derived, not elicited**: The PLAN's must-haves (observable truths, required artifacts, key links) are derived by the planner from the ROADMAP vision, not elicited from the user. The user validates the vision; the agent translates it to specification.
- **Iterative refinement**: The plan-check-replan loop allows specifications to be refined through critique rather than requiring them to be correct on first attempt. Discovery is incremental.
- **Vision persistence**: The ROADMAP.md persists the user's vision across agent boundaries, ensuring it survives the fresh-context-per-agent architecture without dilution.

### What the Opposite Would Look Like
A formal-translation specification theory would expect the user to provide structured, precise input that the agent translates directly into implementation. It would feature requirements templates, acceptance criteria formats, design documents, and formal review gates where the user confirms technical specifications before implementation begins. The agent's role would be translator (human spec -> code), not collaborator (human dream -> shared understanding -> spec -> code). The Superpowers framework leans toward this end with its "user provides what, not how" formulation and formal design gates, treating the user's input as a specification to be faithfully translated rather than a dream to be co-discovered.

## Evidence

### Assumptions Explained
- **users-dream-not-specify** (`assumptions/get-shit-done--user-interaction--users-dream-not-specify.md`): The foundational assumption. Users provide visions, not requirements documents. The framework must extract and formalize intent.
- **plans-are-sufficient-prompts** (`assumptions/get-shit-done--agent-capability--plans-are-sufficient-prompts.md`): The end product of the specification pipeline is a plan that serves as a complete prompt for the execution agent. The entire dream-to-spec pipeline exists to produce this artifact.
- **spec-driven-over-ad-hoc** (`assumptions/get-shit-done--development-workflow--spec-driven-over-ad-hoc.md`): Development should be specification-driven, but the specification is collaboratively discovered rather than user-provided. The framework rejects both ad-hoc development (no spec) and formal-translation (user-provided spec).
- **solo-developer-model** (`assumptions/get-shit-done--user-interaction--solo-developer-model.md`): The solo developer model means there is one human vision-holder. The specification pipeline is optimized for extracting and faithfully representing a single person's dream, not for reconciling multiple stakeholders' requirements.
- **developer-style-affects-interaction** (`assumptions/get-shit-done--user-interaction--developer-style-affects-interaction.md`): The framework adapts its questioning style to the developer's personality and communication preferences, making the collaborative discovery process more natural and effective.

### Patterns Explained
- **dream-extraction-questioning** (`patterns/get-shit-done--cognitive--dream-extraction-questioning.md`): The core elicitation mechanism. Open-ended, exploratory questions designed to surface the user's vision. This is Socratic dialogue, not a requirements checklist.
- **discovery-level-protocol** (`patterns/get-shit-done--behavioral--discovery-level-protocol.md`): 4 discovery levels (Skip/Quick/Standard/Deep) determine how much research goes into understanding the problem space before specification begins. For novel tasks (Deep), the framework conducts extensive research to inform the specification; for familiar tasks (Skip/Quick), it proceeds with minimal discovery.
- **interface-first-task-ordering** (`patterns/get-shit-done--behavioral--interface-first-task-ordering.md`): Specifications prioritize interfaces first, establishing the contract between components before implementation details. This reflects the dream-to-spec philosophy: define what the user sees and interacts with before defining how it works internally.
- **fan-out-fan-in-research** (`patterns/get-shit-done--organizational--fan-out-fan-in-research.md`): Research is fanned out to multiple agents who explore different aspects of the problem, then fanned in to inform the specification. This broadens the discovery process beyond what a single agent could achieve.
- **two-step-context-assembly** (`patterns/get-shit-done--cognitive--two-step-context-assembly.md`): Context is assembled in two steps (digest first, selective deep read) to build the agent's understanding of the problem space before specification. This is the agent's own discovery process -- understanding the codebase before translating the dream into a plan.
- **vertical-slices-over-horizontal-layers** (`patterns/get-shit-done--organizational--vertical-slices-over-horizontal-layers.md`): Specifications are organized as vertical slices (complete user-visible features) rather than horizontal layers (database, backend, frontend). This keeps the specification anchored to the user's dream -- each slice delivers something the user can see and validate.

### Interceptions Explained
- **analysis-paralysis-guard** (`interceptions/get-shit-done--thought--analysis-paralysis-guard.md`): Prevents the specification process from becoming over-analytical. If the agent reads 5+ files without taking action, the guard fires. This keeps collaborative discovery productive rather than endlessly exploratory.
- **anti-enterprise-pattern-detection** (`interceptions/get-shit-done--thought--anti-enterprise-pattern-detection.md`): Prevents the specification from over-engineering. Detects patterns like "AbstractFactoryProvider" that indicate the agent has translated a simple dream into an enterprise-grade specification. This keeps specifications proportional to the dream.
- **plan-quality-dimensions** (`interceptions/get-shit-done--attention-director--must-haves-forced-derivation.md`): The plan-checker evaluates specification quality across multiple dimensions, including must-haves derivation. This catches specifications that have lost fidelity to the original dream during translation.
- **scope-boundary-enforcement** (`interceptions/get-shit-done--behavioral-guardrail--scope-boundary-enforcement.md`): Prevents specification scope from expanding beyond the original dream. The dream defines the boundary; the specification must stay within it.

## Explanatory Power

### What This Theory Predicts
1. **Questioning before planning**: The framework should front-load exploratory questioning before producing plans. *Confirmed* (dream extraction questioning occurs before ROADMAP creation).
2. **Artifact cascade with increasing precision**: Specification artifacts should form a chain from vague to precise, each layer constraining the next. *Confirmed* (ROADMAP -> RESEARCH -> CONTEXT -> PLAN, each more specific than the last).
3. **Must-haves derived, not elicited**: The plan's success criteria should be agent-derived from the user's vision, not user-provided in formal terms. *Confirmed* (planner derives must-haves from ROADMAP goals).
4. **Tolerance for vague initial input**: The framework should work well with minimal, aspirational user input and should not require structured requirements. *Confirmed* (dream extraction questioning handles "I want a chat app" level input).
5. **Vision persistence mechanism**: Because agents have fresh context, the user's vision must be persisted in an artifact that survives context resets. *Confirmed* (ROADMAP.md persists the dream; CONTEXT.md carries distilled understanding).

### Predictions Confirmed
- Dream extraction questioning precedes all planning activity (prediction 1).
- 4-artifact cascade (ROADMAP -> RESEARCH -> CONTEXT -> PLAN) with progressively increasing specificity (prediction 2).
- Must-haves in PLAN.md are derived by the planner agent, not provided by the user (prediction 3).
- Framework operates effectively from minimal user input like "build me a widget dashboard" (prediction 4).
- ROADMAP.md and CONTEXT.md persist vision and understanding across agent boundaries (prediction 5).

### Predictions Not Yet Tested
- **Dream fidelity loss**: As intent cascades through 4 artifact layers, each translation introduces potential fidelity loss. A comparison of ROADMAP vision vs. final PLAN execution instructions would reveal how much of the original dream survives the pipeline.
- **Ambiguity resolution accuracy**: When the dream is genuinely ambiguous (user wants something but does not know exactly what), does the collaborative discovery process resolve ambiguity in alignment with the user's unstated preferences? This would require user satisfaction studies.
- **Multi-stakeholder scaling**: The solo developer model means the pipeline is optimized for one dreamer. If applied to a team with conflicting visions, the pipeline would need a reconciliation mechanism that does not currently exist. Testing with multiple stakeholders would reveal this limitation.

## Cross-Framework Comparison

| Framework | Spectrum Position | Key Evidence |
|-----------|------------------|--------------|
| Get-Shit-Done | Strongly collaborative-discovery | "Users dream, not specify," dream extraction questioning, artifact cascade, must-haves derived not elicited |
| Superpowers | Formal-translation | "User provides what, not how," design gates, structured specification review, user confirms technical specs before implementation |

## Interactions With Other Theories

- **Error theory**: The artifact cascade (ROADMAP -> PLAN) externalizes intent into files that survive context rot. If context rot is the primary threat, then the user's dream must be captured in rot-resistant artifacts before the agent's context degrades.
- **Compliance theory**: The specification pipeline produces plans-as-sufficient-prompts, which structurally constrain agent behavior. Well-specified plans are a compliance mechanism -- the agent's scope of action is defined by the plan, not by the agent's judgment.
- **Quality theory**: Dream extraction produces outcome-shaped specifications (must-haves, observable truths) that enable goal-backward verification. The specification theory feeds the quality theory by defining what "correct" means for each task.
- **Autonomy theory**: The specification pipeline front-loads human involvement (dream extraction, ROADMAP validation) so that execution can be more autonomous. Better specs enable more autonomy because the agent's scope is well-defined.
- **Externalization theory**: The artifact cascade IS the externalization architecture for specification. ROADMAP.md, RESEARCH.md, CONTEXT.md, PLAN.md are the prosthetic cognitive artifacts that carry intent across agent boundaries.
- **Novelty theory**: Discovery levels (Skip/Quick/Standard/Deep) determine how much collaborative exploration occurs before specification begins. Novel tasks get deeper discovery because the dream-to-spec translation is harder when the problem space is unfamiliar.
