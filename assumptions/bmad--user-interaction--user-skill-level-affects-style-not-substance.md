# Assumption: User Skill Level Affects Communication Style But Not Technical Output

## Metadata
- **Framework**: BMAD-METHOD
- **Category**: user-interaction
- **Explicitness**: explicit
- **Strength**: hard-requirement
- **Date Extracted**: 2026-03-31

## Source Evidence

### Primary Source
- **File**: src/bmm-skills/4-implementation/bmad-dev-story/workflow.md
- **Lines**: 12-13
- **Quote**:
> - User skill level ({user_skill_level}) affects conversation style ONLY, not code updates.

### Supporting Evidence
- **File**: src/bmm-skills/module.yaml, Lines 18-28
> user_skill_level:
>   prompt:
>     - "What is your development experience level?"
>     - "This affects how agents explain concepts in chat."
>   default: "intermediate"
>   single-select:
>     - value: "beginner"
>       label: "Beginner - Explain things clearly"
>     - value: "intermediate"
>       label: "Intermediate - Balance detail with speed"
>     - value: "expert"
>       label: "Expert - Be direct and technical"

- **File**: src/bmm-skills/4-implementation/bmad-dev-story/workflow.md, Lines 420-427
> <action>Based on {user_skill_level}, ask if user needs any explanations about:
>   - What was implemented and how it works
>   - Why certain technical decisions were made
>   - How to test or verify the changes

- **File**: src/bmm-skills/4-implementation/bmad-correct-course/workflow.md, Lines 25
> User skill level (`{user_skill_level}`) affects conversation style ONLY, not document updates.

## The Assumption

BMAD assumes that user technical sophistication varies along a beginner-intermediate-expert spectrum, and that this variation should affect HOW agents communicate (explanation depth, technical jargon, pacing) but NEVER WHAT they produce (code quality, architecture decisions, document rigor). A beginner gets the same code as an expert; only the conversation around the code changes. This is stated as a hard requirement repeated across multiple workflow files.

## Why This Is an Assumption

This assumes (1) that a three-level skill spectrum is sufficient to model user variation, (2) that communication style and technical output can be cleanly separated, and (3) that beginners should receive the same complexity of code and architecture as experts. The opposite assumption would be that user skill level should influence output complexity -- for instance, a beginner might need simpler code patterns, less abstraction, and more comments, while an expert might prefer terse, highly-abstracted code. Some frameworks adapt their technical output based on the user's perceived expertise level.

## Implications

The framework maintains consistent technical quality regardless of audience, which means beginners may receive code they cannot understand or maintain. The compensating mechanism is explanation depth: the dev-story completion step offers explanations "based on {user_skill_level}." However, the code itself is not simplified. This creates an interesting tension: the framework values code quality over user comprehension, using communication adaptation as the only concession to varying skill levels.

## Dependencies and Conflicts

### Depends On
- A three-level skill spectrum captures meaningful user variation
- Communication style and technical output can be cleanly separated
- Beginners benefit from expert-level code with better explanations

### Conflicts With
- Frameworks that adapt code complexity to user skill level
- The idea that maintainability requires matching code to maintainer skill

### Related Patterns
- {user_skill_level} configuration variable across all agents
- Skill-adaptive explanations in completion steps
- Identical code output regardless of skill level

### Related Interceptions
- "affects conversation style ONLY, not code updates" as anti-dumbing-down interception

### Theory Linkage
- Quality is objective; communication is adaptive
