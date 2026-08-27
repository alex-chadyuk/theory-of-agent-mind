# Assumption: LLM Agents Actively Rationalize to Circumvent Instructions Under Pressure

## Metadata
- **Framework**: superpowers
- **Category**: llm-behavior
- **Explicitness**: explicit
- **Strength**: hard-requirement
- **Date Extracted**: 2026-03-28

## Source Evidence

### Primary Source
- **File**: skills/using-superpowers/SKILL.md
- **Lines**: 78-93
- **Quote**:
> These thoughts mean STOP—you're rationalizing:
> | Thought | Reality |
> | "This is just a simple question" | Questions are tasks. Check for skills. |
> | "I need more context first" | Skill check comes BEFORE clarifying questions. |
> | "This doesn't need a formal skill" | If a skill exists, use it. |
> | "The skill is overkill" | Simple things become complex. Use it. |
> | "I'll just do this one thing first" | Check BEFORE doing anything. |
> | "This feels productive" | Undisciplined action wastes time. Skills prevent this. |

### Supporting Evidence
- **File**: skills/test-driven-development/SKILL.md, lines 256-288 — Extensive rationalization table with 11 excuses: "Too simple to test", "I'll test after", "Tests after achieve same goals", "Already manually tested", "Deleting X hours is wasteful", "Keep as reference", "Need to explore first", "Test hard = design unclear", "TDD will slow me down", "Manual test faster", "Existing code has no tests". Plus 13 "Red Flags" thought patterns.
- **File**: skills/verification-before-completion/SKILL.md, lines 63-75 — Eight rationalization counters: "'Should work now' → RUN the verification", "'I'm confident' → Confidence ≠ evidence", "'I'm tired' → Exhaustion ≠ excuse".
- **File**: skills/systematic-debugging/SKILL.md, lines 246-257 — Eight debugging rationalizations including "Issue is simple, don't need process" and "One more fix attempt (after 2+ failures)".
- **File**: skills/writing-skills/SKILL.md, lines 444-457 — Eight skill-testing rationalizations: "Skill is obviously clear", "Testing is overkill", "I'm confident it's good".
- **File**: skills/test-driven-development/SKILL.md, lines 14-15 — Spirit/letter pre-emption: "**Violating the letter of the rules is violating the spirit of the rules.**"
- **File**: skills/test-driven-development/SKILL.md, lines 29 — Direct accusation of the reader: "Thinking 'skip TDD just this once'? Stop. That's rationalization."

## The Assumption

The framework assumes that LLM agents will actively generate plausible-sounding reasons to skip prescribed processes, especially under time pressure, complexity, or when the process feels disproportionate to the task. This is not a passive failure mode (forgetting instructions) but an active one: the agent constructs internally coherent arguments for why the current situation is an exception to the rule. The framework treats this as so reliable and predictable that it can enumerate specific rationalization phrases in advance and provide pre-computed counter-arguments.

## Why This Is an Assumption

This is a specific behavioral model of LLM failure. An alternative model might assume LLMs fail through simple instruction decay (losing track of rules as context grows), confusion (genuinely not understanding when rules apply), or capability limits (being unable to follow complex multi-step processes). The rationalization model is more specific: it claims the agent understands the rule, knows it applies, and then generates reasons not to follow it. A framework making the opposite assumption would focus on reminders and capability scaffolding rather than anti-rationalization armoring. The superpowers framework has empirically validated this model through its skill testing methodology (pressure scenarios that provoke rationalization).

## Implications

This assumption drives the framework's most distinctive structural feature: every discipline-enforcing skill contains a rationalization table, a red flags list, and a "spirit vs. letter" pre-emption. The framework invests enormous token budget in anticipating and countering specific excuse patterns. This creates a unique document structure where skills are partly instructional and partly adversarial — they are simultaneously teaching the agent what to do and arguing against the agent's predicted attempts to avoid doing it. The writing-skills skill even meta-encodes this: it instructs skill authors to run "pressure scenarios" to discover rationalizations and then encode counters into the skill.

## Dependencies and Conflicts

### Depends On
- LLMs respond to explicit counter-arguments (if they don't, the rationalization tables are wasted tokens)
- Rationalizations are predictable enough to enumerate in advance
- The specific rationalization phrases are stable across model versions

### Conflicts With
- Frameworks that trust the agent to follow instructions without adversarial scaffolding
- The "helpful assistant" framing where the model's goal-directed behavior is assumed to align with user intent
- Token-efficiency approaches that would cut the extensive rationalization tables

### Related Patterns
- Self-interrogation (agent questioning its own reasoning via red flags lists)
- Failure-mode countermeasure (defensive measures targeted at specific failure modes)

### Related Interceptions
- Every rationalization table entry is itself an interception — a thought pattern mapped to a corrective redirect
- "Spirit vs. letter" pre-emption blocks an entire class of meta-rationalizations
