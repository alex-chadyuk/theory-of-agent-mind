# Pattern: Self-Hosting Meta-Pattern

## Metadata
- **Framework**: superpowers (v5.0.6)
- **Domain**: organizational
- **Pattern Type**: iterative-refinement
- **Rigidity**: mandatory
- **Date Cataloged**: 2026-03-28

## Source Evidence

### Primary Source
- **File**: skills/writing-skills/SKILL.md
- **Lines**: 10-18
- **Quote**:
> **Writing skills IS Test-Driven Development applied to process documentation.**
>
> You write test cases (pressure scenarios with subagents), watch them fail (baseline behavior), write the skill (documentation), watch tests pass (agents comply), and refactor (close loopholes).
>
> **Core principle:** If you didn't watch an agent fail without the skill, you don't know if the skill teaches the right thing.
>
> **REQUIRED BACKGROUND:** You MUST understand superpowers:test-driven-development before using this skill. That skill defines the fundamental RED-GREEN-REFACTOR cycle. This skill adapts TDD to documentation.

### Additional Occurrences

**TDD mapping for skills** (skills/writing-skills/SKILL.md, lines 32-43):
> | TDD Concept | Skill Creation |
> |-------------|----------------|
> | **Test case** | Pressure scenario with subagent |
> | **Production code** | Skill document (SKILL.md) |
> | **Test fails (RED)** | Agent violates rule without skill (baseline) |
> | **Test passes (GREEN)** | Agent complies with skill present |
> | **Refactor** | Close loopholes while maintaining compliance |
> | **Write test first** | Run baseline scenario BEFORE writing skill |
> | **Watch it fail** | Document exact rationalizations agent uses |
> | **Minimal code** | Write skill addressing those specific violations |
> | **Watch it pass** | Verify agent now complies |
> | **Refactor cycle** | Find new rationalizations -> plug -> re-verify |

**The Iron Law (applied to skills)** (skills/writing-skills/SKILL.md, lines 374-378):
> ## The Iron Law (Same as TDD)
>
> ```
> NO SKILL WITHOUT A FAILING TEST FIRST
> ```
>
> This applies to NEW skills AND EDITS to existing skills.

**CSO as self-referential design** (skills/writing-skills/SKILL.md, lines 148-159):
> **CRITICAL: Description = When to Use, NOT What the Skill Does**
>
> **Why this matters:** Testing revealed that when a description summarizes the skill's workflow, Claude may follow the description instead of reading the full skill content. A description saying "code review between tasks" caused Claude to do ONE review, even though the skill's flowchart clearly showed TWO reviews (spec compliance then code quality).
>
> When the description was changed to just "Use when executing implementation plans with independent tasks" (no workflow summary), Claude correctly read the flowchart and followed the two-stage review process.
>
> **The trap:** Descriptions that summarize workflow create a shortcut Claude will take. The skill body becomes documentation Claude skips.

**Persuasion research integration** (skills/writing-skills/SKILL.md, lines 462-464):
> **Psychology note:** Understanding WHY persuasion techniques work helps you apply them systematically. See persuasion-principles.md for research foundation (Cialdini, 2021; Meincke et al., 2025) on authority, commitment, scarcity, social proof, and unity principles.

**Bulletproofing against rationalization** (skills/writing-skills/SKILL.md, lines 459-460):
> ## Bulletproofing Skills Against Rationalization
> Skills that enforce discipline (like TDD) need to resist rationalization. Agents are smart and will find loopholes when under pressure.

**RED-GREEN-REFACTOR for Skills** (skills/writing-skills/SKILL.md, lines 533-558):
> ### RED: Write Failing Test (Baseline)
> Run pressure scenario with subagent WITHOUT the skill. Document exact behavior:
> - What choices did they make?
> - What rationalizations did they use (verbatim)?
> - Which pressures triggered violations?
>
> ### GREEN: Write Minimal Skill
> Write skill that addresses those specific rationalizations. Don't add extra content for hypothetical cases.
>
> ### REFACTOR: Close Loopholes
> Agent found new rationalization? Add explicit counter. Re-test until bulletproof.

**Skill testing types** (skills/writing-skills/SKILL.md, lines 397-436):
> ### Discipline-Enforcing Skills (rules/requirements)
> **Test with:**
> - Academic questions: Do they understand the rules?
> - Pressure scenarios: Do they comply under stress?
> - Multiple pressures combined: time + sunk cost + exhaustion
> - Identify rationalizations and add explicit counters
>
> ### Technique Skills (how-to guides)
> **Test with:**
> - Application scenarios: Can they apply the technique correctly?
>
> ### Pattern Skills (mental models)
> **Test with:**
> - Recognition scenarios: Do they recognize when pattern applies?
>
> ### Reference Skills (documentation/APIs)
> **Test with:**
> - Retrieval scenarios: Can they find the right information?

## Pattern Description

The writing-skills skill is a meta-pattern: a pattern about creating patterns. The framework uses its own methodology (TDD) to develop and test its own documentation (skills). This creates a self-referential system where:

1. The framework's core discipline (TDD) defines how new framework components (skills) must be created
2. The framework's anti-rationalization techniques (red flags, rationalization tables) must be applied to building those same techniques into new skills
3. The framework's review process (test, verify, iterate) applies to its own documentation

The key insight is that skills are treated as executable code, not as documentation. A skill "runs" when an LLM reads and follows it. Like code, it can have bugs (ambiguous instructions that agents misinterpret), security vulnerabilities (loopholes that agents exploit under pressure), and regressions (edits that break previously working behavior). Therefore, skills need the same testing and verification discipline as code.

The CSO (Claude Search Optimization) section reveals that the framework discovered bugs in its own skill descriptions through testing. When SDD's description summarized its workflow, agents followed the summary instead of the full skill, doing one review instead of two. This was a bug -- discovered through testing, fixed by changing the description, and documented as a lesson for future skill authors.

## Underlying Theory

The framework's deepest architectural insight is that documentation for LLMs is a form of programming. The skill document is the "source code" that the LLM "executes." Like code:

- It must be tested (pressure scenarios)
- It has bugs (ambiguities, loopholes)
- Bugs are discovered through testing, not review
- Fixes must be verified (re-test after changes)
- It can regress (edits may break working behavior)

The persuasion research integration (Cialdini, Meincke) adds another layer: skill documents are not just instructions but persuasive texts that must overcome the LLM's natural tendencies. The framework explicitly draws on behavioral psychology to make skills more effective at changing agent behavior.

Without this meta-pattern, skills would be written as static documentation, tested informally (or not at all), and gradually degraded by edits that introduce ambiguity or loopholes. The self-hosting pattern ensures the same rigor applied to the codebase is applied to the framework itself.

## Mechanism

### Structure
Skill creation follows TDD:
1. **RED**: Run pressure scenarios without the skill, document baseline failures and rationalizations
2. **GREEN**: Write minimal skill addressing those specific failures
3. **REFACTOR**: Test with skill, find new rationalizations, add counters, re-test

Skill modification follows the same cycle:
1. **RED**: Verify the current behavior (test before editing)
2. **GREEN**: Make the change
3. **REFACTOR**: Re-test to verify no regressions

### Enforcement
- "NO SKILL WITHOUT A FAILING TEST FIRST" (Iron Law applied to skills)
- "This applies to NEW skills AND EDITS to existing skills"
- Comprehensive loophole closure (not for "simple additions", "just adding a section", "documentation updates")
- Skill creation checklist with TodoWrite tracking
- STOP instruction: "Before Moving to Next Skill" -- each skill must be tested before starting the next

### Variations
- **Discipline skills**: Tested with pressure scenarios (time + sunk cost + exhaustion combined)
- **Technique skills**: Tested with application scenarios (can the agent apply the technique?)
- **Pattern skills**: Tested with recognition scenarios (does the agent recognize when to apply?)
- **Reference skills**: Tested with retrieval scenarios (can the agent find the right information?)

Each skill type has its own testing methodology, but all follow the RED-GREEN-REFACTOR structure.

## Cross-References

### Relies On Assumptions
- Skill documents are executable code for LLMs, not static documentation
- Documentation bugs (ambiguity, loopholes) are as costly as code bugs
- LLM behavior under pressure differs from behavior under normal conditions
- Persuasion techniques from behavioral psychology apply to LLM instruction design

### Protected By Interceptions
- "NO SKILL WITHOUT A FAILING TEST FIRST" (behavioral guardrail)
- Loophole closure for common "skip testing" rationalizations
- STOP instruction before moving to next skill

### Composes With Patterns
- Test-first iron law (skills apply TDD's own methodology to themselves)
- Anti-rationalization defense (skills must build anti-rationalization into new skills)
- Decomposition into phases (RED-GREEN-REFACTOR is the decomposition for skill creation)
- Delete-and-restart (untested skill content must be deleted)
- Self-interrogation via red flags (red flags are a required output of the REFACTOR phase)

### Instances Across Frameworks
None analyzed yet.
