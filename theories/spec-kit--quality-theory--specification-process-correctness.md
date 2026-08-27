# Theory: Specification-Process-Correctness

## Metadata
- **Framework**: spec-kit
- **Theory Type**: quality-theory
- **Spectrum Position**: process-correct with a specification focus (quality = specification quality, not implementation process or outcome verification)
- **Date Extracted**: 2026-03-31

## The Theory

Spec Kit defines quality as the correctness and completeness of specifications, not as the correctness of the implementation process or the verification of implementation outcomes. Its implicit belief is that if the specification is clear, complete, consistent, and testable, then implementation becomes a mechanical translation that is unlikely to fail. Quality investment is therefore front-loaded: 4 of 8 commands (specify, clarify, checklist, analyze) focus exclusively on specification quality, while only 2 (tasks, implement) touch implementation. The framework's most distinctive quality concept -- "unit tests for English" -- frames specification quality as a testing problem, creating a quality assurance methodology specifically for requirements documents. This is neither Superpowers' process-correctness (TDD Iron Law, mandated review ordering) nor GSD's outcome-correctness (goal-backward verification, 4-level artifact depth). It is a third position: specification-process-correctness, where quality means the specification passed its quality checks, and good specifications are assumed to produce good implementations.

## Spectrum Positioning

### The Spectrum
The quality-theory spectrum runs from process-correctness to outcome-correctness as the definition of "good work."
- `process-correct` (followed the right steps -- TDD, reviews, checklists) <---------> `outcome-correct` (produced the right result -- goal-backward verification, functional tests)

### This Framework's Position
Spec Kit sits on the process-correct side but with a distinctive twist: the process it mandates is specification quality assurance, not implementation methodology. Evidence:

- **"Unit tests for English"**: The checklist command generates items that test whether the SPECIFICATION is complete, clear, and consistent -- not whether the IMPLEMENTATION works. Quality dimensions are Completeness, Clarity, Consistency, Measurability, Coverage -- all applied to requirements documents. This is process-correctness applied to specifications.
- **Specification validation loop**: The specify command runs up to 3 iterations of quality validation on the spec itself before proceeding. Quality is verified at the specification stage, not at the implementation stage.
- **Cross-artifact consistency analysis**: The analyze command checks consistency across spec.md, plan.md, and tasks.md. It does not check whether the implementation produces correct outcomes -- it checks whether the specification artifacts are internally consistent.
- **Constitution compliance gates**: The plan command checks the plan against constitutional principles. This is process compliance (does the plan follow the constitution?) not outcome verification (does the implementation work?).
- **Optional TDD**: Testing is not mandated. The implement command supports TDD but does not require it. This is a critical distinction from Superpowers (TDD Iron Law) -- Spec Kit does not believe implementation process compliance is the primary quality mechanism.
- **No outcome verification**: The framework lacks goal-backward verification, stub detection patterns, functional acceptance testing, or any mechanism for verifying that the implementation actually achieves the user's goal. Quality is assessed entirely through specification artifacts.

The framework's bet is that specification quality is a sufficient proxy for implementation quality when the agent is the implementer. A clear, complete, testable specification constrains the agent's implementation to be correct by construction, just as a well-typed program cannot produce type errors.

### What the Opposite Would Look Like
An outcome-correct framework (GSD) would invest in verifying implementation results: goal-backward verification, stub detection, 4-level artifact depth (exists -> substantive -> wired -> data-flows), separate verifier agents. It would treat specification quality as necessary but insufficient -- good specs can still produce bad implementations. A pure process-correct framework (Superpowers) would mandate implementation process steps (TDD, review ordering) as the quality guarantee. Spec Kit does neither: it front-loads quality into the specification and trusts the specification-to-implementation translation.

## Evidence

### Assumptions Explained
- **specification-quality-prevents-implementation-rework** (`assumptions/spec-kit--development-workflow--specification-quality-prevents-implementation-rework.md`): The foundational assumption. The theory explains why the framework invests 60% of its pipeline in pre-implementation quality: it believes the cost of rework is dominated by specification defects, not implementation defects.
- **testing-is-optional** (`assumptions/spec-kit--development-workflow--testing-is-optional.md`): The theory explains why TDD is not mandated: if specification quality is the primary quality mechanism, implementation testing is a secondary defense rather than a primary requirement. The framework delegates the testing decision to the user.
- **llms-confuse-requirements-testing-with-implementation-testing** (`assumptions/spec-kit--llm-behavior--llms-confuse-requirements-testing-with-implementation-testing.md`): The theory explains why this confusion is treated as a critical failure mode: if quality is defined by specification quality, then confusing specification testing with implementation testing undermines the entire quality model.
- **linear-pipeline-is-optimal-process** (`assumptions/spec-kit--development-workflow--linear-pipeline-is-optimal-process.md`): The linear pipeline front-loads specification work because quality is measured at the specification stage. Iterative loops would undermine the "get the spec right, then implement" model.

### Patterns Explained
- **checklists-as-unit-tests-for-english** (`patterns/spec-kit--cognitive--checklists-as-unit-tests-for-english.md`): The most distinctive expression of the theory. By framing specification quality as a testing problem ("unit tests for English"), the framework creates a systematic quality assurance methodology for requirements -- complete with quality dimensions, pass/fail criteria, and traceability references.
- **artifact-cascade** (`patterns/spec-kit--organizational--artifact-cascade.md`): The cascade (constitution -> spec -> plan -> tasks -> implementation) is the quality propagation mechanism. Quality is injected at the constitution and specification levels, then cascades through each downstream artifact. If the upstream artifacts are correct, the downstream artifacts should be correct by derivation.
- **constitution-as-cascade-anchor** (`patterns/spec-kit--organizational--constitution-as-cascade-anchor.md`): The constitution anchors quality by providing immutable reference principles. Constitution compliance is a process check (does the plan match the constitution?) that operates entirely at the specification level.
- **optional-quality-layers** (`patterns/spec-kit--economic--optional-quality-layers.md`): The quality investment dial (clarify, checklist, analyze) is entirely specification-focused. All optional quality layers operate on specifications, not on implementation. This confirms that quality investment is concentrated in the specification phase.
- **what-not-how-separation** (`patterns/spec-kit--cognitive--what-not-how-separation.md`): Enforcing the what/how boundary ensures that specifications remain pure requirements without implementation contamination. This is a quality mechanism for the specification itself.
- **specification-heavy-implementation-light** (`patterns/spec-kit--economic--specification-heavy-implementation-light.md`): The economic expression of the quality theory: invest heavily in specification quality (4 commands, multiple validation layers) and lightly in implementation (2 commands, optional testing).

### Interceptions Explained
- **anti-vague-specification** (`interceptions/spec-kit--failure-mode-countermeasure--anti-vague-specification.md`): The most elaborate quality defense. Three pipeline stages (specify, clarify, checklist) coordinate to detect and eliminate vague requirements. This is quality assurance for specifications, not for implementation.
- **anti-implementation-testing-in-checklists** (`interceptions/spec-kit--thought--anti-implementation-testing-in-checklists.md`): Actively prevents the agent from confusing specification quality (the framework's quality domain) with implementation testing (a separate concern). The PROHIBITED/REQUIRED lists enforce this boundary.
- **success-criteria-technology-filter** (`interceptions/spec-kit--thought--success-criteria-technology-filter.md`): Ensures success criteria remain technology-agnostic -- a specification quality constraint that keeps the quality model focused on requirements rather than implementation details.
- **ambiguity-quantification-directive** (`interceptions/spec-kit--thought--ambiguity-quantification-directive.md`): Flags ambiguous adjectives ("robust", "intuitive") during specification. This is a direct specification quality check -- does the spec use measurable language?

## Explanatory Power

### What This Theory Predicts
1. **No implementation verification**: If quality = specification quality, the framework should lack mechanisms for verifying implementation outcomes. Confirmed -- no stub detection, no goal-backward verification, no functional acceptance tests, no separate verifier agent.
2. **Optional TDD**: Since quality is not defined by implementation process compliance, TDD should be optional. Confirmed -- the implement command supports but does not mandate TDD.
3. **Heavy investment in specification quality tools**: The framework should have more commands and more validation layers for specifications than for implementation. Confirmed -- 4 specification commands (specify, clarify, checklist, analyze) vs. 2 implementation commands (tasks, implement).
4. **Quality checks should reference specifications, not code**: Quality validation items should ask about requirements ("Are requirements defined?") not about code ("Does the function work?"). Confirmed -- the PROHIBITED/REQUIRED lists explicitly enforce this.
5. **Cross-artifact consistency as primary quality check**: Since quality cascades through artifacts, consistency between artifacts should be the primary post-specification quality check. Confirmed -- the analyze command's sole purpose is cross-artifact consistency.

### Predictions Confirmed
- No implementation verification mechanisms found (prediction 1).
- TDD is optional; the implement command checks for checklists but not for test coverage (prediction 2).
- 4 specification commands vs. 2 implementation commands (prediction 3).
- PROHIBITED patterns ban implementation-focused items; REQUIRED patterns mandate specification-focused items (prediction 4).
- The analyze command checks cross-artifact consistency across spec, plan, and tasks (prediction 5).

### Predictions Not Yet Tested
- **Specification quality will correlate with implementation quality when the same agent implements**: If the theory is correct, high-quality specs should produce high-quality implementations when the spec author and implementer are the same LLM. But this may break when a different agent (or human) implements -- they may interpret even a clear spec differently. Testing with cross-agent implementation would reveal this.
- **Frameworks with outcome verification will catch failures that specification-quality frameworks miss**: Spec Kit's approach may produce implementations that are perfectly consistent with the spec but do not actually work (the spec itself may be wrong about what is needed). Testing with user satisfaction metrics would reveal whether specification quality is a reliable proxy for user outcome satisfaction.
- **The "unit tests for English" concept will be adopted by other frameworks**: If specification-process-correctness is a viable quality theory, other frameworks should independently develop similar specification quality assurance methodologies. Surveying new frameworks would test this.

## Cross-Framework Comparison

| Framework | Spectrum Position | Key Evidence |
|-----------|------------------|--------------|
| Superpowers | Strongly process-correct (implementation process) | TDD Iron Law, two-stage review with mandated ordering, process-violation-nuclear-enforcement, no outcome metrics |
| Get-Shit-Done | Strongly outcome-correct | Goal-backward verification, 4-level artifact depth, selective TDD, 35+ stub detection patterns, separate verifier agent |
| Spec Kit | Process-correct (specification quality) | "Unit tests for English," 4 spec-quality commands, optional TDD, no outcome verification, cross-artifact consistency as primary quality check |

## Interactions With Other Theories

The quality theory is the central organizing principle of Spec Kit's design. It directly explains the **specification theory** -- the structured translation pipeline exists to produce high-quality specifications, which the quality theory defines as the primary product. It shapes the **compliance theory** -- structural correction via templates serves double duty: compliance mechanism AND quality mechanism, since template compliance produces structured, complete specifications. It constrains the **autonomy theory** -- human checkpoints between stages exist primarily to review specification quality (the quality bottleneck), not to oversee implementation (which is treated as mechanical). It interacts with the **error theory** -- cognitive biases in specification generation (vagueness, incompleteness, scope confusion) are the failures that the quality theory is designed to prevent. It enables the **novelty theory** -- the optional quality layers (clarify, checklist, analyze) allow quality investment to scale with specification complexity without changing the fundamental model. It is enabled by the **externalization theory** -- the artifact cascade externalizes specification quality into files that can be cross-checked, enabling the analyze command's consistency analysis.
