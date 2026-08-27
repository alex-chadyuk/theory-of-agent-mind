# Theory: Structural Correction Without Persuasion

## Metadata
- **Framework**: spec-kit
- **Theory Type**: compliance-theory
- **Spectrum Position**: moderately structure-based (structural correction via templates and constraints, not architectural enforcement)
- **Date Extracted**: 2026-03-31

## The Theory

Spec Kit engineers compliance through structural correction mechanisms -- templates, numeric caps, PROHIBITED/REQUIRED lists, and contrastive examples -- rather than through either psychological persuasion or architectural enforcement. The framework does not attempt to convince the agent to comply (no authority signals, no commitment devices, no social proof, no ego/threat framing). Nor does it make non-compliance structurally impossible (no file ownership, no fresh-context resets, no automated detection systems, no decision trees). Instead, it provides structural scaffolding that makes correct output easier to produce than incorrect output: templates channel generation into the right structure, numeric caps prevent runaway behaviors, PROHIBITED lists name exactly what not to generate, and REQUIRED lists name exactly what to generate. The implicit theory is that LLMs are not adversaries that must be persuaded or constrained, but pattern-following systems that produce correct output when given sufficiently clear patterns to follow. The framework's compliance strategy is to make the correct pattern unmistakably clear.

## Spectrum Positioning

### The Spectrum
The compliance-theory spectrum runs from persuasion-based to structure-based engineering of LLM adherence.
- `persuasion-based` (authority, commitment, social proof per Cialdini/Meincke) <---------> `structure-based` (architectural constraints, fresh context, tool limitations, decision trees)

### This Framework's Position
Spec Kit occupies a moderate position that is distinctly structure-based but uses a different KIND of structure than GSD. Where GSD uses architectural structures (fresh context, file ownership, deviation rules that make non-compliance physically prevented or automatically detected), Spec Kit uses cognitive structures (templates that shape generation, lists that name good/bad output, caps that bound behavior):

- **Templates as compliance scaffolds**: Every command loads a template that defines the expected output structure. The agent fills the template rather than generating freely. Compliance with structure is nearly automatic because the template IS the compliance mechanism.
- **PROHIBITED/REQUIRED lists**: checklist.md provides extensive lists of prohibited output patterns ("Verify the button clicks correctly") and required output patterns ("Are visual hierarchy requirements defined for all card types?"). These are not rules to follow but patterns to match -- leveraging the agent's strength at pattern matching.
- **Numeric caps**: Hard limits (3 NEEDS CLARIFICATION markers, 5 clarification questions, 3 validation iterations, 40 checklist items) prevent unbounded behaviors without reasoning about why the limit exists.
- **Contrastive examples**: Good/bad example pairs throughout the command templates show the agent exactly what correct and incorrect output looks like. This is compliance-by-demonstration, not compliance-by-argument.
- **Absence of persuasion markers**: Zero instances of Cialdini-style persuasion. No "YOU MUST", no "as an elite engineer", no "you committed to", no "NEVER" in UPPERCASE. Instructions read like technical documentation.
- **Absence of architectural enforcement**: No file ownership, no fresh-context-per-task, no automated detection patterns, no deviation decision trees. The framework does not prevent non-compliance; it makes compliance the path of least resistance.

### What the Opposite Would Look Like
A persuasion-based framework (Superpowers) would use authority signals, commitment devices, and identity priming to convince the agent to comply. A deep-structure-based framework (GSD) would use architectural constraints that make non-compliance physically impossible. Spec Kit's middle path -- structural scaffolding that makes compliance easy without making non-compliance impossible -- is unique among analyzed frameworks.

## Evidence

### Assumptions Explained
- **template-structure-over-persuasion-psychology** (`assumptions/spec-kit--llm-behavior--template-structure-over-persuasion-psychology.md`): The foundational assumption. The theory explains why Spec Kit bets on templates over persuasion: if LLMs are pattern-following systems rather than parahuman entities, then providing clear patterns (templates) is more reliable than applying psychological pressure.
- **llms-over-ask-for-clarification** (`assumptions/spec-kit--llm-behavior--llms-over-ask-for-clarification.md`): The compliance mechanism for this bias is a numeric cap (3 markers, 5 questions), not a persuasive argument about why over-asking is bad. The cap does not persuade; it constrains.
- **no-model-tiering-needed** (`assumptions/spec-kit--llm-behavior--no-model-tiering-needed.md`): If compliance is achieved through structural scaffolding, all sufficiently capable models should respond similarly. No need for model-specific compliance strategies.
- **users-accept-recommendation-shortcuts** (`assumptions/spec-kit--user-interaction--users-accept-recommendation-shortcuts.md`): The recommendation-first pattern is a compliance mechanism for the human side -- by providing a recommended answer, the framework makes it easy for the human to comply with the default while preserving override capability.

### Patterns Explained
- **template-before-generation** (`patterns/spec-kit--behavioral--template-before-generation.md`): The primary compliance mechanism. By loading a template before every generation act, the framework makes the expected output structure explicit and unambiguous. The agent fills a template rather than deciding what to generate.
- **checklists-as-unit-tests-for-english** (`patterns/spec-kit--cognitive--checklists-as-unit-tests-for-english.md`): A compliance mechanism that leverages reframing. By calling checklists "unit tests for English," the framework activates the agent's testing competency (a strength) to enforce requirements quality (a weakness). This is compliance through cognitive reframing, not through persuasion.
- **recommendation-first-questioning** (`patterns/spec-kit--cognitive--recommendation-first-questioning.md`): Structures the question-asking process so that compliance with informed defaults is the easiest path. The user can override, but the default is compliance.
- **constitution-as-cascade-anchor** (`patterns/spec-kit--organizational--constitution-as-cascade-anchor.md`): The constitution provides a compliance reference point that is loaded into every plan. Constitution compliance is checked structurally (does the plan match the constitution?) rather than persuasively (you committed to these principles).
- **soft-checklist-gates** (`patterns/spec-kit--economic--soft-checklist-gates.md`): Compliance gates that inform and ask rather than block. The agent displays the checklist status and asks "proceed anyway?" -- compliance through transparency rather than enforcement.

### Interceptions Explained
- **anti-implementation-testing-in-checklists** (`interceptions/spec-kit--thought--anti-implementation-testing-in-checklists.md`): Uses PROHIBITED/REQUIRED pattern lists to redirect the agent's checklist generation. The prohibited list names exact wrong patterns; the required list names exact right patterns. This is compliance by providing the correct pattern to match, not by persuading the agent that testing requirements is more important than testing implementation.
- **what-not-how-enforcement** (`interceptions/spec-kit--thought--what-not-how-enforcement.md`): Template sections with explicit "Focus on WHAT, avoid HOW" instructions correct the conflation bias. The instruction is structural (placed in the template at the generation point) rather than persuasive (not argued for, not emotionally charged).
- **needs-clarification-limit** (`interceptions/spec-kit--behavioral-guardrail--needs-clarification-limit.md`): A pure numeric constraint. The cap does not explain WHY the limit exists or persuade the agent to respect it. It simply states the limit.
- **constitution-supremacy** (`interceptions/spec-kit--priority-override--constitution-supremacy.md`): Constitutional conflicts are "automatically CRITICAL" -- a structural severity classification, not a persuasive argument for constitutional authority.
- **read-only-analysis** (`interceptions/spec-kit--behavioral-guardrail--read-only-analysis.md`): The analyze command is structurally prevented from modifying artifacts. This is compliance through capability restriction, the one genuinely architectural constraint in the framework.

## Explanatory Power

### What This Theory Predicts
1. **Neutral, technical tone throughout**: Since compliance is structural, not persuasive, all command templates should read like technical documentation. Confirmed -- no emotional language, no authority signaling, no identity priming.
2. **No rationalization detection**: Since the agent is not modeled as adversarial, there should be no mechanisms for detecting motivated reasoning. Confirmed -- zero rationalization tables or red-flag lists.
3. **No architectural enforcement**: Since compliance is achieved through cognitive scaffolding, not architectural constraint, there should be no file ownership, no context management, no automated detection. Confirmed -- none found.
4. **Extensive examples over extensive rules**: The framework should invest more in showing correct/incorrect output (pattern matching) than in stating rules (instruction following). Confirmed -- PROHIBITED/REQUIRED lists with examples, good/bad contrastive pairs in checklist.md and specify.md.
5. **Compliance will be softer than both alternatives**: Since compliance is neither persuaded nor enforced, non-compliance should be easier than in persuasion or architectural frameworks. All gates should be overridable. Confirmed -- all gates are soft gates; even constitutional violations can be justified.

### Predictions Confirmed
- Neutral technical tone in all commands (prediction 1).
- Zero rationalization tables (prediction 2).
- No file ownership, context management, or automated detection systems (prediction 3).
- Extensive contrastive examples in checklist.md (PROHIBITED: 8 patterns, REQUIRED: 5 patterns) and specify.md (reasonable defaults list) (prediction 4).
- All gates are soft -- even constitutional violations are overridable with justification (prediction 5).

### Predictions Not Yet Tested
- **Structural correction will be most effective with high-capability models**: If compliance depends on the agent's ability to match patterns and fill templates, more capable models should comply more reliably. Less capable models may fail to match the structural patterns correctly. Testing with models of varying capability levels would reveal this threshold.
- **Persuasion-free compliance will produce less consistent adherence under adversarial user pressure**: When users push back on framework recommendations ("just skip the spec and write code"), a persuasion-based framework should resist better because it has authority arguments. Spec Kit's structural compliance has no counter-arguments -- the template is the only defense. Testing with adversarial user prompts would reveal this vulnerability.
- **Structural correction will require less maintenance than persuasion**: Persuasion techniques may become less effective as models evolve (especially if RLHF changes). Structural templates should be more stable across model versions because they constrain output format rather than reasoning. Longitudinal testing across model versions would test this.

## Cross-Framework Comparison

| Framework | Spectrum Position | Key Evidence |
|-----------|------------------|--------------|
| Superpowers | Strongly persuasion-based | Cialdini/Meincke persuasion principles, UPPERCASE authority signals, commitment devices, ego/threat framing, no structural scaffolding |
| Get-Shit-Done | Strongly structure-based (architectural) | Fresh context per agent, file ownership, deviation rule decision trees, 35+ automated detection patterns, no persuasion |
| Spec Kit | Moderately structure-based (cognitive scaffolding) | Templates as compliance scaffolds, PROHIBITED/REQUIRED lists, numeric caps, contrastive examples, no persuasion, no architectural enforcement |

## Interactions With Other Theories

The compliance theory follows directly from the **error theory** -- if errors are cognitive biases (not psychological rationalization or architectural degradation), then cognitive structural correction (templates, lists, caps) is the appropriate compliance mechanism. It supports the **quality theory** -- specification-process-correctness is enforced through template compliance rather than persuasion or architectural constraint. It enables the **autonomy theory** -- because compliance is achieved through soft structural correction rather than hard gates or persuasive coercion, the user retains override authority at every checkpoint, creating the stage-boundary oversight pattern. It shapes the **specification theory** -- the recommendation-first questioning pattern is a compliance mechanism for the specification process, making it easy for users to accept informed defaults. It interacts with the **externalization theory** -- templates loaded into context are both externalized cognitive artifacts and compliance scaffolds, serving double duty in the framework's architecture.
