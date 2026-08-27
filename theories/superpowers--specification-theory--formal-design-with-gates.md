# Theory: Formal Design Translation With Gates

## Metadata
- **Framework**: superpowers
- **Theory Type**: specification-theory
- **Spectrum Position**: strongly formal-translation
- **Date Extracted**: 2026-03-31

## The Theory

Superpowers treats the transformation of human intent into executable work as a formal translation problem with mandatory human checkpoints. The user provides "what" (the goal), and the framework mechanically translates it through a rigid sequence — brainstorm, design approval, specification, plan, execution — where each stage produces a more precise artifact that must be explicitly approved before the next stage begins. The framework does not engage in collaborative discovery, Socratic dialogue, or co-construction of requirements. It does not attempt to extract tacit knowledge or unstated desires. Instead, it treats the user's stated intent as the authoritative input and its job as translating that input into successively more concrete forms, with the user serving as a correctness oracle at each gate. The "junior engineer" standard for plans reveals the endpoint: specifications must be so explicit that they require zero judgment to execute.

## Spectrum Positioning

### The Spectrum
The specification-theory spectrum runs from collaborative discovery to formal translation of human intent into agent work.
- `collaborative-discovery` (dream extraction, Socratic dialogue, co-construction) <————————> `formal-translation` (requirements gathering, structured specs, design-first)

### This Framework's Position
Superpowers sits at the strongly formal-translation end. The brainstorm-to-execution pipeline is a classic waterfall specification process: requirements are gathered, a design is produced, a specification is written, a plan is derived, and execution follows the plan. Each stage translates the previous stage's output into a more concrete form. There is no dream extraction, no "what are you really trying to do?" probing, no exploration of unstated needs, and no iterative co-construction. The user is asked to approve, not to discover.

### What the Opposite Would Look Like
A collaborative-discovery framework would open with exploratory questions: "What problem are you solving? What does success look like? What have you tried?" It would use Socratic dialogue to surface unstated requirements, would iterate on requirements collaboratively before committing to a plan, and would treat the specification as a living document that evolves through dialogue rather than a fixed artifact that gates execution. It might use "dream extraction" techniques to uncover the user's ideal outcome before constraining it to what is feasible.

## Evidence

### Assumptions Explained
- **user-provides-what-not-how**: The foundational assumption of the specification theory. The clear separation between user intent (what) and agent process (how) is a hallmark of formal translation — the user's role is to state requirements, not to participate in design.
- **user-as-approving-authority**: The theory explains the user's role as an approval gate rather than a co-creator. In formal translation, the user validates that the translation is faithful to their intent; they do not actively shape the design.
- **waterfall-with-gates**: The theory explains why the framework uses a waterfall structure — formal translation is inherently sequential (you cannot translate what has not been specified), and gates ensure each translation is approved before the next begins.

### Patterns Explained
- **decomposition-into-phases**: Formal translation naturally decomposes into phases — each phase translates from one level of abstraction to the next (goal -> brainstorm -> design -> spec -> plan -> code). The theory explains why these phases are fixed and sequential.
- **pipeline-with-hard-gates**: The hard gates are translation-fidelity checkpoints — each gate verifies that the translation at this level faithfully represents the input from the previous level. The theory explains why gates are hard (no skipping) — skipping a translation stage means the next stage operates on untranslated input.
- **announce-before-act**: In the specification context, this pattern means the agent must present its translation (the plan) before executing it, giving the user a chance to verify translation fidelity.
- **two-stage-review**: The first review stage (spec compliance) checks that the implementation faithfully translates the specification. This is a translation-fidelity check. The theory explains why it comes first — if the translation is unfaithful, code quality is irrelevant.

### Interceptions Explained
- **skill-avoidance-red-flags**: The theory explains why skill avoidance is flagged — skills contain the translation procedures (how to turn a brainstorm into a spec, how to turn a spec into a plan). Avoiding a skill means performing the translation without the prescribed procedure, risking unfaithful translation.
- **one-percent-skill-threshold**: The extremely low threshold for skill loading reflects the specification theory's conservatism — when in doubt about which translation procedure applies, load it rather than risk an incorrect or incomplete translation.
- **session-start-skill-priming**: The theory explains why skills are primed at session start — the translation pipeline must be available from the first interaction so that no user input bypasses the formal translation process.

## Explanatory Power

### What This Theory Predicts
1. **Plans must be executable without interpretation**: If specification is formal translation, the end product (the plan) should require no judgment to execute — it should be a deterministic procedure.
2. **No exploration or discovery phase**: The framework should lack "what are you trying to do?" probing, requirement co-creation, or iterative requirement refinement.
3. **Specification artifacts should be structured and rigid**: Specs should have defined formats, required sections, and no room for ambiguity.
4. **The user's role is to approve, not to contribute**: User interactions should be "approve/reject" gates rather than "let's discuss and refine" dialogues.
5. **Ambiguity should be treated as a defect, not an opportunity**: The framework should flag ambiguity for resolution rather than treating it as creative latitude.

### Predictions Confirmed
- Prediction 1: Confirmed — plans must be clear enough for "an enthusiastic junior engineer with poor taste, no judgment, no project context, and an aversion to testing." This is an explicit statement that plans require zero judgment.
- Prediction 2: Confirmed — no discovery phase, no Socratic questioning, no "what are you really trying to do?" patterns found.
- Prediction 4: Confirmed — user gates are approve/reject decisions at brainstorm, design, spec, plan, and review stages.
- Prediction 5: Confirmed — the framework resolves ambiguity by asking the user for clarification at approval gates rather than interpreting ambiguity creatively.

### Predictions Not Yet Tested
- Prediction 3: Requires deeper examination of the actual spec templates used within Superpowers skills to verify rigid formatting requirements.
- **Formal-translation frameworks will struggle with vague or exploratory user requests**: When the user does not have a clear "what," the formal translation pipeline should either stall (waiting for clear input) or produce a poorly-grounded specification. Testing requires observing framework behavior with ambiguous inputs.
- **Users will feel the framework is "rigid" or "bureaucratic"**: The lack of collaborative discovery should make the framework feel like a form to fill out rather than a creative partner. Testing requires user feedback analysis.

## Cross-Framework Comparison

| Framework | Spectrum Position | Key Evidence |
|-----------|------------------|--------------|
| Superpowers | strongly formal-translation | Brainstorm->design->spec->plan->execute pipeline, user-as-approving-authority, "junior engineer" plan standard, no discovery phase |
| GSD | collaborative-discovery | Dream extraction, intent cascade, Socratic dialogue, co-construction of requirements, user as co-creator |

## Interactions With Other Theories

The specification theory is shaped by the **error theory** — because the agent rationalizes, specifications must be so explicit that there is no room for the agent to reinterpret them favorably. The "junior engineer" standard is essentially "specifications must be rationalization-proof." It reinforces the **quality theory** — formal specifications are the reference point against which process compliance is measured (two-stage review checks spec compliance first). It constrains the **autonomy theory** — formal translation requires approval at each translation gate, mandating constant oversight. It interacts with the **compliance theory** — the commitment principle operates at each specification gate (the agent commits to its translation before proceeding). It shapes the **novelty theory** — formal translation is a single process; there is no lighter-weight translation for simple tasks.
