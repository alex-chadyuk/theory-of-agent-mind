# Theory: Cognitive Quality Failure as Primary Threat

## Metadata
- **Framework**: spec-kit
- **Theory Type**: error-theory
- **Spectrum Position**: moderate cognitive (between psychological and architectural)
- **Date Extracted**: 2026-03-31

## The Theory

Spec Kit models the coding agent as a competent but cognitively undisciplined worker whose primary failure mode is producing output of the wrong quality -- not because of motivated reasoning (rationalization, sycophancy) or architectural degradation (context rot, resource limits), but because LLMs have systematic cognitive biases in how they generate text. They over-ask clarification questions instead of making reasonable defaults. They confuse what-requirements with how-implementation. They produce vague, untestable specifications using qualitative adjectives. They claim completion before all work is substantive. They drift from structural formats when unconstrained. These are cognitive quality failures: the agent produces output that looks correct in form but fails in substance. The framework's countermeasures -- numeric caps, PROHIBITED/REQUIRED lists, template constraints, contrastive examples of good vs. bad output -- are calibrated to correct cognitive generation biases, not to overcome adversarial reasoning or compensate for degraded architecture.

## Spectrum Positioning

### The Spectrum
The error-theory spectrum runs from psychological causes to architectural causes of agent failure, with cognitive causes as a distinct middle position.
- `psychological` (rationalization, sycophancy, motivated reasoning) <---------> `architectural` (context rot, capability degradation, resource limits)

### This Framework's Position
Spec Kit occupies a moderate cognitive position -- closer to the center of the spectrum but with a slight lean toward the psychological side. Its five primary failure-mode countermeasures target cognitive generation biases:

1. **Anti-over-questioning**: LLMs default to asking too many clarification questions (a sycophantic helpfulness bias, not adversarial rationalization). Countermeasure: hard caps (3 markers, 5 questions) plus reasonable defaults list.
2. **Anti-vague-specification**: LLMs produce qualitative adjectives ("robust", "intuitive") instead of measurable criteria. Countermeasure: "think like a tester" reframe, ambiguity flagging, "unit tests for English" checklists.
3. **Anti-scope-confusion**: LLMs conflate what-requirements with how-implementation. Countermeasure: template sections that enforce separation, explicit "Focus on WHAT, avoid HOW" instructions.
4. **Anti-premature-completion**: LLMs claim completion with stubs or incomplete work. Countermeasure: checklist gates, specification validation loops (max 3 iterations).
5. **Anti-format-drift**: LLMs deviate from structural templates when generating long outputs. Countermeasure: template-before-generation pattern, mandatory template loading.

None of these countermeasures treat the agent as adversarial (no rationalization tables, no accusatory framing, no "YOU MUST" imperatives). None address architectural degradation (no context budget estimation, no fresh-context-per-task, no degradation curves). Instead, they correct predictable cognitive biases in text generation by providing structural scaffolding that channels the agent's output into productive forms.

### What the Opposite Would Look Like
A framework at the psychological end (Superpowers) would treat the agent as an adversary that actively rationalizes shortcuts, requiring rationalization detection tables, threat-based compliance, and punitive enforcement. A framework at the architectural end (GSD) would treat degradation as a physical law of LLMs, investing in context budget estimation, fresh-context-per-agent, and automated stub detection. Spec Kit does neither -- it treats the agent as a generally cooperative worker with systematic cognitive blind spots that can be corrected through structure and examples.

## Evidence

### Assumptions Explained
- **llms-over-ask-for-clarification** (`assumptions/spec-kit--llm-behavior--llms-over-ask-for-clarification.md`): The theory explains this as a cognitive bias -- LLMs trained for helpfulness default to asking rather than deciding. The countermeasure (hard caps + reasonable defaults) corrects the bias structurally without attributing malice or degradation.
- **llms-conflate-what-and-how** (`assumptions/spec-kit--llm-behavior--llms-conflate-what-and-how.md`): Explained as a cognitive generation bias -- LLMs trained on mixed technical content naturally blend requirements with implementation details. Template sections with explicit "Focus on WHAT" instructions correct this at the structural level.
- **llms-confuse-requirements-testing-with-implementation-testing** (`assumptions/spec-kit--llm-behavior--llms-confuse-requirements-testing-with-implementation-testing.md`): A subtle cognitive confusion where the agent generates checklist items that test implementation behavior ("Verify the button clicks") instead of requirements quality ("Are click targets defined with specific size thresholds?"). The PROHIBITED/REQUIRED pattern lists correct this with contrastive examples.
- **template-structure-over-persuasion-psychology** (`assumptions/spec-kit--llm-behavior--template-structure-over-persuasion-psychology.md`): The foundational methodological assumption. If the error model is cognitive (not psychological), then structural correction (templates, caps, lists) should outperform psychological manipulation (ego-priming, threat framing, emotional appeals).
- **no-model-tiering-needed** (`assumptions/spec-kit--llm-behavior--no-model-tiering-needed.md`): The theory predicts this -- if failures are cognitive biases correctable by structure, then all sufficiently capable models should respond similarly to structural correction, eliminating the need for model-specific treatment.

### Patterns Explained
- **template-before-generation** (`patterns/spec-kit--behavioral--template-before-generation.md`): The primary cognitive correction mechanism. Templates provide structural scaffolding that prevents format drift and scope confusion before they occur. This is preventive correction of a cognitive bias, not adversarial defense.
- **checklists-as-unit-tests-for-english** (`patterns/spec-kit--cognitive--checklists-as-unit-tests-for-english.md`): Addresses the vagueness bias by reframing quality checking in terms the agent understands (testing metaphors). This leverages one cognitive strength (understanding of testing) to compensate for a cognitive weakness (producing vague prose).
- **uncertainty-bounding** (`patterns/spec-kit--cognitive--uncertainty-bounding.md`): Hard numeric caps on questions and clarification markers correct the over-asking bias without reasoning about why the agent over-asks.
- **recommendation-first-questioning** (`patterns/spec-kit--cognitive--recommendation-first-questioning.md`): When the agent must ask, it first analyzes and recommends. This redirects the over-asking bias into a more productive channel -- the agent still engages with the uncertainty but does analytical work before deferring to the human.

### Interceptions Explained
- **anti-over-questioning** (`interceptions/spec-kit--failure-mode-countermeasure--anti-over-questioning.md`): The most elaborate countermeasure in the framework -- five coordinated mechanisms targeting one cognitive bias. The multi-layered design reflects iterative development where simpler corrections proved insufficient for this particularly strong bias.
- **anti-vague-specification** (`interceptions/spec-kit--failure-mode-countermeasure--anti-vague-specification.md`): Three-stage defense (prevent during generation, detect during clarification, validate via checklist) against the vagueness bias. The defense-in-depth acknowledges that cognitive biases are persistent and single-point correction is insufficient.
- **anti-scope-confusion** (`interceptions/spec-kit--failure-mode-countermeasure--anti-scope-confusion.md`): Template-based enforcement of what/how separation corrects the conflation bias at the structural level.
- **anti-premature-completion** (`interceptions/spec-kit--failure-mode-countermeasure--anti-premature-completion.md`): Checklist gates and validation loops catch the completion bias. Unlike Superpowers' verify-before-claim (which assumes adversarial premature claims), this treats incomplete output as a cognitive default that structural checks can catch.
- **anti-format-drift** (`interceptions/spec-kit--failure-mode-countermeasure--anti-format-drift.md`): Template loading prevents format drift -- a purely cognitive phenomenon where unconstrained generation diverges from intended structure over long outputs.

## Explanatory Power

### What This Theory Predicts
1. **No rationalization tables**: If errors are cognitive, not psychological, the framework should lack catalogs of agent excuses. Confirmed -- zero rationalization tables found.
2. **No adversarial tone**: If the agent is cognitively biased but cooperative, instructions should be neutral and structural, not accusatory or threatening. Confirmed -- no "YOU MUST", no ego-priming, no threat framing.
3. **No context management**: If errors are cognitive, not architectural, the framework should lack context budget estimation, degradation curves, or fresh-context mechanisms. Confirmed -- no context management found.
4. **Contrastive examples over persuasion**: The framework should provide good/bad example pairs rather than emotional appeals. Confirmed -- PROHIBITED/REQUIRED lists with extensive examples in checklist.md.
5. **Numeric thresholds will be simple caps, not degradation curves**: Caps should be fixed numbers (3, 5, 40) rather than percentages of resource utilization. Confirmed -- all thresholds are simple fixed numbers.

### Predictions Confirmed
- Zero rationalization tables, zero adversarial framing, zero context management (predictions 1-3).
- Extensive contrastive examples: PROHIBITED patterns ("Verify", "Test", "Confirm") vs. REQUIRED patterns ("Are [X] defined/specified/documented for [Y]?") (prediction 4).
- All numeric thresholds are simple caps: 3 NEEDS CLARIFICATION markers, 5 clarification questions, 3 validation iterations, 40 checklist items (prediction 5).

### Predictions Not Yet Tested
- **Cognitive correction effectiveness across models**: If the error model is cognitive, the same structural corrections should work similarly across different LLM families. Testing Spec Kit's templates with GPT-4, Gemini, and Claude would reveal whether cognitive biases are model-universal or model-specific.
- **Cognitive corrections will degrade gracefully under context pressure**: Unlike psychological frameworks (where rationalization worsens under pressure) or architectural frameworks (where context rot produces cliff-edge failures), cognitive corrections should degrade gradually because they are structural scaffolds rather than behavioral arguments. Testing with increasing context utilization would reveal the degradation curve.
- **Frameworks combining cognitive correction with psychological persuasion will not outperform cognitive correction alone**: If the error model is correct, adding persuasion to structural correction adds noise without signal. A/B testing Spec Kit templates with and without persuasion language would test this.

## Cross-Framework Comparison

| Framework | Spectrum Position | Key Evidence |
|-----------|------------------|--------------|
| Superpowers | Strongly psychological | 4+ rationalization tables, anti-sycophancy defenses, adversarial tone, punitive enforcement, no structural correction |
| Get-Shit-Done | Strongly architectural | Context rot degradation curve, fresh context per agent, 35+ stub detection patterns, automated monitoring, no cognitive correction |
| Spec Kit | Moderate cognitive | 5 cognitive bias countermeasures, PROHIBITED/REQUIRED lists, template constraints, numeric caps, no rationalization tables, no context management |

## Interactions With Other Theories

The error theory is the foundation that explains Spec Kit's distinctive character. It directly drives the **compliance theory** -- if errors are cognitive biases correctable by structure, then structure-based compliance (templates, caps, lists) is the appropriate response, explaining why the framework avoids both persuasion psychology and architectural constraints. It shapes the **quality theory** -- specification-process-correctness is favored because cognitive biases manifest in specification quality (vagueness, incompleteness), and correcting them at the specification stage prevents downstream propagation. It enables the **autonomy theory** -- because the agent is modeled as cooperative (not adversarial), it can be granted significant within-stage autonomy once structural guardrails are in place. It constrains the **novelty theory** -- because the same cognitive biases apply to all tasks, one pipeline with optional quality layers is sufficient. It interacts with the **externalization theory** -- templates loaded into context serve as cognitive correction tools (prostheses for generation quality), explaining the hybrid approach to externalization.
