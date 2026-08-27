# Interception: Anti-Rationalization Layered Defense System

## Metadata
- **Framework**: superpowers (v5.0.6)
- **Type**: failure-mode-countermeasure
- **Target Failure Mode**: Rationalization -- LLM generates plausible-sounding reasons to violate process rules, escalating sophistication as simpler excuses are blocked
- **Delivery Mechanism**: prompt-text (distributed across multiple skills with layered defense architecture)
- **Date Cataloged**: 2026-03-28

## Source Evidence

- **File**: skills/test-driven-development/SKILL.md
- **Lines**: 14
- **Quote**:
> **Violating the letter of the rules is violating the spirit of the rules.**

- **File**: skills/writing-skills/SKILL.md
- **Lines**: 459-521
- **Quote**:
> ## Bulletproofing Skills Against Rationalization
>
> Skills that enforce discipline (like TDD) need to resist rationalization. Agents are smart and will find loopholes when under pressure.
> ...
> ### Close Every Loophole Explicitly
> Don't just state the rule - forbid specific workarounds
> ...
> ### Address "Spirit vs Letter" Arguments
> Add foundational principle early:
> ```
> **Violating the letter of the rules is violating the spirit of the rules.**
> ```
> This cuts off entire class of "I'm following the spirit" rationalizations.
> ...
> ### Build Rationalization Table
> Capture rationalizations from baseline testing. Every excuse agents make goes in the table

- **File**: skills/writing-skills/persuasion-principles.md
- **Lines**: 137-145
- **Quote**:
> **Bright-line rules reduce rationalization:**
> - "YOU MUST" removes decision fatigue
> - Absolute language eliminates "is this an exception?" questions
> - Explicit anti-rationalization counters close specific loopholes
>
> **Implementation intentions create automatic behavior:**
> - Clear triggers + required actions = automatic execution
> - "When X, do Y" more effective than "generally do Y"
> - Reduces cognitive load on compliance

- **File**: skills/verification-before-completion/SKILL.md
- **Lines**: 74
- **Quote**:
> | "Different words so rule doesn't apply" | Spirit over letter |

## The Interception

### Trigger
The anti-rationalization defense system is always-on across all discipline-enforcing skills. It activates whenever the LLM generates any reasoning that concludes with "therefore I can skip/modify/adapt this rule." The system operates at multiple levels to catch rationalizations of increasing sophistication.

### Redirect
The defense system has four escalating redirect layers:
1. **Rationalization tables**: Direct lookup -- if the LLM's reasoning matches a table entry, the "Reality" column provides the correction.
2. **Red Flags lists**: Pattern recognition -- if the LLM's situation matches a red flag, the redirect is "STOP. Return to Phase 1" or "Delete code. Start over."
3. **Spirit-vs-letter preemption**: Meta-level -- if the LLM argues it's "following the spirit" while violating the letter, this preemption blocks that entire argument class.
4. **Loophole closing**: Specific workaround enumeration -- if the LLM finds a workaround not in the table, the writing-skills methodology prescribes adding it in the next refinement cycle.

### Mechanism
The defense architecture is documented explicitly in the writing-skills skill as a methodology for bulletproofing skills:

1. **Baseline testing** (RED phase): Run pressure scenarios without the skill, document verbatim rationalizations.
2. **Rationalization table construction** (GREEN phase): Build Excuse|Reality tables from observed rationalizations.
3. **Loophole closing** (REFACTOR phase): Test with the skill, find new rationalizations, add explicit counters, re-test.
4. **Spirit-vs-letter preemption**: A single foundational statement placed early in the skill that cuts off the entire class of "I'm following the spirit" arguments.
5. **Persuasion principles**: Authority language ("YOU MUST"), commitment mechanisms (TodoWrite tracking, public announcements), scarcity framing ("BEFORE proceeding"), and social proof ("Every time") increase compliance probability based on empirical research (Meincke et al., 2025: 33% -> 72% compliance).

The system is explicitly iterative: the writing-skills skill prescribes a RED-GREEN-REFACTOR cycle for skills themselves, where each refinement cycle captures new rationalizations and adds counters.

## Failure Mode Analysis

### What Goes Wrong Without This
Without layered anti-rationalization defense, LLMs consistently reason their way out of process rules. A single instruction ("always write tests first") is insufficient because the LLM generates contextually appropriate reasons to violate it. Simple rationalizations ("too simple to test") escalate to sophisticated ones ("tests after achieve the same epistemic goals as tests first") when simple ones are blocked. Without the spirit-vs-letter preemption, the LLM can always argue it's "following the intent" while violating the specific rule.

### How Common Is This Failure
The framework treats rationalization as the fundamental adversarial dynamic in LLM process compliance. The writing-skills skill devotes its longest section to anti-rationalization methodology (lines 459-557). Four separate skills include rationalization tables (TDD: 11 rows, debugging: 8 rows, verification: 8 rows, using-superpowers: 12 rows). This totals 39 individually enumerated rationalizations across the framework.

### Model Specificity
Applies to all instruction-following LLMs. The persuasion-principles.md document cites research specifically showing that LLMs respond to the same persuasion techniques as humans (Meincke et al., 2025), and describes LLMs as "parahuman" -- trained on human text that encodes human compliance patterns.

## Layering

### Layer Depth
This IS the layering system. It operates at four distinct levels:
- **Level 1**: Direct rationalization interception (tables)
- **Level 2**: Situation recognition (red flags lists)
- **Level 3**: Meta-rationalization interception (spirit-vs-letter)
- **Level 4**: Methodology for discovering and closing new rationalizations (writing-skills REFACTOR cycle)

Level 4 is particularly notable: it's an interception for the process of creating interceptions, ensuring that new skills are tested against rationalization before deployment.

### Related Interceptions
- All four rationalization tables (skill-avoidance, TDD, debugging, verification)
- All four red flags lists (same skills)
- All three spirit-vs-letter preemptions (TDD line 14, debugging line 16, verification line 14)
- CSO description anti-pattern warning (prevents skill-skipping, another form of rationalization)
- Persuasion principles (theoretical foundation for the defense mechanisms)

### Guards Pattern
Guards all discipline-enforcing patterns in the framework. The anti-rationalization system is the meta-pattern that protects other patterns from circumvention.

### Based On Assumption
LLMs will rationalize when under pressure, and their rationalizations will escalate in sophistication as simpler ones are blocked. The framework assumes this is analogous to human rationalization (per the "parahuman" model in persuasion-principles.md) and requires the same defense: explicit counters to specific arguments plus a meta-level defense against the rationalization process itself.

## Effectiveness

### Evidence of Effectiveness
The writing-skills skill provides the strongest evidence: it prescribes empirical testing of anti-rationalization defenses using subagents under pressure scenarios. The methodology (RED-GREEN-REFACTOR for skills) is itself tested -- the writing-skills skill documents that "Untested skills have issues. Always." (line 451). The Meincke et al. (2025) citation provides external empirical evidence that persuasion techniques (which the rationalization tables use) more than double LLM compliance rates.

### Potential Weaknesses
1. The rationalization tables are finite and static within a session. Novel rationalizations not in any table could succeed.
2. The spirit-vs-letter preemption could itself be rationalized away ("this situation is genuinely different from what the rule-writers intended").
3. The entire system depends on the LLM's ability to recognize its own reasoning as matching table entries, which requires a metacognitive capability that varies by model.
4. Under extreme context-window pressure, the layered defense system may be partially evicted from active attention.

### Comparable Approaches
No other known agentic framework includes a documented methodology for empirically testing and iteratively strengthening anti-rationalization defenses. Most frameworks rely on single-layer instructions. The four-level defense architecture with an explicit refinement methodology is unique to superpowers.
