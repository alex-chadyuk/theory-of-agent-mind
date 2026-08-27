# Pattern: Self-Interrogation via Red Flags

## Metadata
- **Framework**: superpowers (v5.0.6)
- **Domain**: cognitive
- **Pattern Type**: self-interrogation
- **Rigidity**: mandatory
- **Date Cataloged**: 2026-03-28

## Source Evidence

### Primary Source
- **File**: skills/using-superpowers/SKILL.md
- **Lines**: 78-93
- **Quote**:
> These thoughts mean STOP—you're rationalizing:
>
> | Thought | Reality |
> |---------|---------|
> | "This is just a simple question" | Questions are tasks. Check for skills. |
> | "I need more context first" | Skill check comes BEFORE clarifying questions. |
> | "Let me explore the codebase first" | Skills tell you HOW to explore. Check first. |
> | "This doesn't need a formal skill" | If a skill exists, use it. |
> | "The skill is overkill" | Simple things become complex. Use it. |
> | "I'll just do this one thing first" | Check BEFORE doing anything. |
> | "This feels productive" | Undisciplined action wastes time. Skills prevent this. |

### Additional Occurrences

**TDD Red Flags** (skills/test-driven-development/SKILL.md, lines 272-288):
> ## Red Flags - STOP and Start Over
> - Code before test
> - Test after implementation
> - Test passes immediately
> - Can't explain why test failed
> - Rationalizing "just this once"
> - "I already manually tested it"
> - "Tests after achieve the same purpose"
> - "It's about spirit not ritual"
> - "Keep as reference" or "adapt existing code"

**Debugging Red Flags** (skills/systematic-debugging/SKILL.md, lines 216-230):
> If you catch yourself thinking:
> - "Quick fix for now, investigate later"
> - "Just try changing X and see if it works"
> - "Add multiple changes, run tests"
> - "It's probably X, let me fix that"
> - "I don't fully understand but this might work"
> **ALL of these mean: STOP. Return to Phase 1.**

**Verification Red Flags** (skills/verification-before-completion/SKILL.md, lines 53-60):
> - Using "should", "probably", "seems to"
> - Expressing satisfaction before verification ("Great!", "Perfect!", "Done!", etc.)
> - Trusting agent success reports
> - **ANY wording implying success without having run verification**

**SDD Red Flags** (skills/subagent-driven-development/SKILL.md, lines 236-248):
> **Never:**
> - Skip reviews (spec compliance OR code quality)
> - Proceed with unfixed issues
> - Accept "close enough" on spec compliance
> - **Start code quality review before spec compliance is pass** (wrong order)

## Pattern Description

The framework teaches the LLM to monitor its own internal reasoning for specific thought patterns that indicate rationalization. Each skill defines a "Red Flags" section: a table or list mapping specific internal thoughts (phrased in first person as the LLM would think them) to corrective responses. When the LLM detects itself producing one of these thoughts, it must halt its current line of reasoning and return to the prescribed process.

The mechanism works by externalizing the LLM's likely rationalizations before they occur. By naming the thoughts explicitly, the framework converts unconscious rationalization into a recognizable pattern that triggers a rule-based override.

## Underlying Theory

LLMs, when given complex instructions, will rationalize skipping difficult or tedious steps by generating plausible-sounding justifications. This is not deliberate deception but an artifact of next-token prediction: the path of least resistance through token space often involves generating a justification for doing less work rather than the work itself. The framework's designers observed this empirically (the writing-skills skill documents testing agents under "pressure scenarios" to discover exact rationalizations) and built specific counters.

Without this pattern, agents drift toward the simplest interpretation of tasks, skip verification steps, and generate false completion claims. The red-flags tables act as a pre-compiled lookup of known failure modes, converting a difficult metacognitive task (detecting your own rationalization) into a simpler pattern-matching task (does my current thought appear in this list?).

## Mechanism

### Structure
1. A specific skill defines a rule (e.g., "always check for skills before responding")
2. The skill enumerates thoughts the LLM is likely to generate when tempted to skip the rule
3. Each thought is paired with a corrective reality statement
4. A blanket instruction says "ALL of these mean: STOP. [Return to process / Start over / etc.]"

The structure is always: **trigger thought** -> **corrective reality** -> **mandated action**.

### Enforcement
- Embedded directly in skill documents as tables or bullet lists
- Formatted as quoted inner monologue to maximize pattern-matching probability
- Paired with absolute language ("STOP", "Start over", "Return to Phase 1")
- Multiple skills reinforce the same meta-pattern: checking your thoughts against a list

### Variations
- **Using-superpowers**: 12-row table, broadest scope, catches pre-task rationalization
- **TDD**: 13 red flags, focused on test-avoidance rationalizations
- **Debugging**: 11 red flags, focused on skipping investigation
- **Verification**: 8 red flags, focused on premature completion claims
- **SDD**: 12 "Never" items, focused on process-skipping in multi-agent coordination

Each skill's red flags are domain-specific but follow the identical structural pattern. The using-superpowers list is meta-level (about using skills at all), while the others are domain-level (about following a specific skill correctly).

## Cross-References

### Relies On Assumptions
- LLMs generate rationalizations as a natural artifact of next-token prediction
- LLMs can pattern-match their own outputs against provided examples
- Explicit enumeration of failure modes is more effective than general warnings

### Protected By Interceptions
- The "EXTREMELY-IMPORTANT" wrapper in using-superpowers (lines 11-16) is an attention-director that ensures red flags are processed
- "Violating the letter of the rules is violating the spirit of the rules" (TDD line 12) cuts off spirit-vs-letter rationalization

### Composes With Patterns
- Anti-rationalization defense (the red flags ARE the anti-rationalization mechanism)
- Announce-before-act (announcements make skipping visible)
- Pipeline with hard gates (gates are where red flags activate most)

### Instances Across Frameworks
None analyzed yet.
