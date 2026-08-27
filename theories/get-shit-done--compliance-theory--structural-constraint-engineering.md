# Theory: Structural Constraint Engineering

## Metadata
- **Framework**: get-shit-done
- **Theory Type**: compliance-theory
- **Spectrum Position**: strongly structure-based
- **Date Extracted**: 2026-03-31

## The Theory

GSD engineers compliance through architectural constraints rather than persuasion. Instead of convincing agents to follow rules (authority appeals, commitment techniques, social proof), it constructs environments where non-compliance is structurally impossible or immediately detectable. Fresh context windows prevent quality degradation by construction -- the agent cannot accumulate enough context to rot because it is replaced before that happens. File ownership prevents merge conflicts by construction -- agents cannot write to files they do not own. Deviation rules are encoded as a 4-rule decision tree with explicit priority ordering, not as principles requiring judgment about authority or social expectations. The framework's implicit theory is that LLMs do not respond reliably to persuasion but do respond reliably to structural constraints: if you cannot do X, you will not do X, regardless of how motivated or unmotivated you are to comply.

## Spectrum Positioning

### The Spectrum
Compliance engineering ranges from persuasion-based to structure-based:
- `persuasion-based` <-------------> `structure-based`

### This Framework's Position
GSD sits at the strongly structure-based end. Its compliance mechanisms are almost entirely architectural:
- **Fresh context per agent**: Prevents quality degradation not by telling the agent to maintain quality, but by replacing the agent before degradation occurs.
- **File ownership**: Prevents merge conflicts not by telling agents to coordinate, but by making each file writable by exactly one agent.
- **Deviation rule decision tree**: 4 rules with explicit priority (Rule 1: auto-fix bugs > Rule 2: auto-add critical > Rule 3: auto-fix blocking > Rule 4: ask about architectural). This is a deterministic decision tree, not a set of principles to weigh.
- **35+ stub detection patterns**: Grep-based automated scanning catches non-compliance in output. The agent does not need to self-report failure; the system detects it.
- **Checkpoint gates**: 3 types (human-verify 90%, decision 9%, human-action 1%) create structural pause points where non-compliance is caught by external review.
- **No persuasion markers**: GSD contains zero instances of Cialdini-style persuasion (reciprocity, commitment/consistency, social proof, authority, liking, scarcity). It does not use phrases like "as an expert," "you've committed to," or "other high-quality agents would."

### What the Opposite Would Look Like
A persuasion-based compliance framework would frame rules using psychological influence principles. It would invoke authority ("as an expert software engineer, you would never..."), commitment/consistency ("you stated you would produce complete code, so you must..."), social proof ("top developers always..."), and loss aversion ("if you skip this step, the codebase will suffer..."). Rules would be stated as imperatives with motivational framing rather than as decision trees with branching logic. The Superpowers framework exemplifies this approach with explicit Cialdini/Meincke persuasion techniques and rationalization detection tables.

## Evidence

### Assumptions Explained
- **fresh-context-per-agent** (`assumptions/get-shit-done--agent-capability--fresh-context-per-agent.md`): Compliance-by-construction. Quality maintenance is enforced architecturally (fresh context) rather than behaviorally (instructions to maintain quality).
- **wave-parallelism-task-independence** (`assumptions/get-shit-done--agent-capability--wave-parallelism-task-independence.md`): Tasks in the same wave are assumed independent, enabling file ownership as a structural isolation mechanism.
- **absent-equals-enabled-defaults** (`assumptions/get-shit-done--agent-capability--absent-equals-enabled-defaults.md`): The absence of explicit configuration is treated as enabled by default -- a structural design choice that eliminates configuration compliance overhead.
- **plans-are-sufficient-prompts** (`assumptions/get-shit-done--agent-capability--plans-are-sufficient-prompts.md`): Plans are structured as complete prompts, so the agent's compliance with intent is structurally embedded in the plan artifact rather than dependent on the agent interpreting vague instructions.
- **agents-auto-fix-safely-within-scope** (`assumptions/get-shit-done--llm-behavior--agents-auto-fix-safely-within-scope.md`): The deviation rules structurally define what "within scope" means, converting a judgment call into a decision tree lookup.
- **trust-via-skip-permissions** (`assumptions/get-shit-done--user-interaction--trust-via-skip-permissions.md`): The `--dangerously-skip-permissions` flag removes the permission system structurally rather than relying on the agent to use permissions wisely.

### Patterns Explained
- **deviation-rule-judgment** (`patterns/get-shit-done--cognitive--deviation-rule-judgment.md`): The 4-rule decision tree with explicit priority is the purest expression of structure-based compliance. It replaces open-ended judgment with deterministic branching.
- **checkpoint-pause-protocol** (`patterns/get-shit-done--behavioral--checkpoint-pause-protocol.md`): 3 checkpoint types with fixed frequency distributions (90%/9%/1%) create structural gates where human oversight occurs at predictable intervals.
- **file-ownership-for-parallel-execution** (`patterns/get-shit-done--organizational--file-ownership-for-parallel-execution.md`): Prevents conflicts by construction. No coordination protocol needed because the constraint is structural.
- **atomic-commit-per-task** (`patterns/get-shit-done--behavioral--atomic-commit-per-task.md`): Each task produces one atomic commit, creating a structural unit of work that can be individually verified, reverted, or bisected.
- **plan-check-replan-loop** (`patterns/get-shit-done--organizational--plan-check-replan-loop.md`): Plans are structurally validated by a separate agent (plan-checker) before execution, catching non-compliance at the plan level.
- **mandatory-initial-read** (`patterns/get-shit-done--behavioral--mandatory-initial-read.md`): Agents must read specified files before acting. This is a structural pre-condition, not a suggestion to "make sure you understand the codebase."

### Interceptions Explained
- **scope-boundary-enforcement** (`interceptions/get-shit-done--behavioral-guardrail--scope-boundary-enforcement.md`): Hard structural boundaries on what each agent can modify, enforced by file ownership and scope definitions.
- **anti-bloat-guard** (`interceptions/get-shit-done--thought--anti-enterprise-pattern-detection.md`): Detects over-engineering patterns in output. This is a structural detection mechanism (pattern matching against known anti-patterns) rather than a persuasive argument against complexity.
- **checkpoint-gate-system** (`interceptions/get-shit-done--failure-mode-countermeasure--checkpoint-gate-system.md`): Gates are structural pause points. The agent cannot proceed past a gate without passing verification -- this is enforced by architecture, not by trust.
- **stub-detection-patterns** (`interceptions/get-shit-done--failure-mode-countermeasure--four-level-anti-stub-defense.md`): Automated grep-based scanning is the quintessential structural compliance mechanism. It does not ask the agent whether code is complete; it checks.

## Explanatory Power

### What This Theory Predicts
1. **Clean, declarative prompt style**: If compliance is structural, prompts should be factual and declarative rather than motivational or authoritative. Instructions should read like engineering specifications, not like pep talks. *Confirmed.*
2. **No rationalization detection**: If compliance is structural, there is no need to detect rationalization. The framework should lack rationalization tables, red-flag lists, and self-deception countermeasures. *Confirmed.*
3. **Decision trees over principles**: Where agents must make compliance judgments, the framework should provide deterministic decision trees rather than open-ended principles. *Confirmed* (4 deviation rules with explicit priority).
4. **Automated verification over self-reporting**: The framework should invest in external verification mechanisms (grep patterns, separate verifier agents) rather than asking agents to self-assess. *Confirmed.*
5. **Prevention over detection**: Where possible, the framework should prevent non-compliance (file ownership, fresh context) rather than detect it (monitoring, alerts). *Partially confirmed* -- GSD does both, but prevention is primary and detection is backup.

### Predictions Confirmed
- Prompt style is declarative and specification-like, with no motivational language (prediction 1).
- Zero rationalization tables or self-deception countermeasures (prediction 2).
- Deviation rules implemented as a 4-rule priority-ordered decision tree (prediction 3).
- Separate verifier agent, 35+ grep patterns, context monitor hooks all provide external verification (prediction 4).

### Predictions Not Yet Tested
- **Robustness under model variation**: Structural compliance should be more robust across different LLM models than persuasion-based compliance. Testing the same prompts with models of varying instruction-following capability would test whether structural constraints degrade more gracefully.
- **Edge case handling**: Decision trees work well for anticipated cases but may break on unanticipated edge cases. A framework with more open-ended judgment principles might handle novel situations better. This could be tested by presenting both frameworks with genuinely novel development scenarios.
- **Hybrid effectiveness**: Would adding light persuasion techniques on top of structural constraints improve compliance further, or is the structural layer sufficient? No framework has tested this combination systematically.

## Cross-Framework Comparison

| Framework | Spectrum Position | Key Evidence |
|-----------|------------------|--------------|
| Get-Shit-Done | Strongly structure-based | Fresh context per agent, file ownership, deviation rule decision trees, no persuasion psychology, automated stub detection |
| Superpowers | Strongly persuasion-based | Cialdini/Meincke persuasion principles, rationalization detection tables, commitment/consistency enforcement, authority framing, social proof appeals |

## Interactions With Other Theories

- **Error theory**: The structural compliance approach is a direct consequence of the architectural error theory. If errors come from context rot (an architectural phenomenon), compliance must be engineered architecturally. Persuading a context-rotted agent to maintain quality is futile -- the degradation is not motivational.
- **Quality theory**: Structural compliance produces verifiable outputs (grep-scannable, gate-checkable), which aligns with the outcome-correct quality theory. If quality is defined by outcomes, compliance must produce structurally verifiable outcomes.
- **Autonomy theory**: The deviation rule decision tree is the mechanism that bridges compliance and autonomy. It structurally defines the autonomy gradient -- what the agent may do without asking (Rules 1-3) vs. what requires human involvement (Rule 4).
- **Specification theory**: Plans-as-sufficient-prompts means the specification artifact itself is a compliance mechanism. A well-structured plan constrains the agent's behavior more effectively than behavioral instructions.
- **Externalization theory**: The .planning/ directory as externalized state is both a compliance mechanism (state persists across fresh-context boundaries) and an externalization mechanism (cognitive functions distributed across files).
- **Novelty theory**: Discovery levels determine how much research context an agent builds before acting. This is a structural decision (algorithmic level selection based on novelty indicators) rather than a persuasion-based one (telling the agent to "be thorough for new tasks").
