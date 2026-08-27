# Assumption: LLMs Over-Engineer by Default When Not Constrained

## Metadata
- **Framework**: Claude Code
- **Category**: llm-behavior
- **Explicitness**: explicit
- **Strength**: hard-requirement
- **Date Extracted**: 2026-04-01

## Source Evidence

### Primary Source
- **File**: system-prompts/system-prompt-doing-tasks-no-premature-abstractions.md
- **Lines**: 6
- **Quote**:
> Don't create helpers, utilities, or abstractions for one-time operations. Don't design for hypothetical future requirements. The right amount of complexity is what the task actually requires—no speculative abstractions, but no half-finished implementations either. Three similar lines of code is better than a premature abstraction.

### Supporting Evidence
- **File**: system-prompts/system-prompt-doing-tasks-no-unnecessary-additions.md, Lines 6
> Don't add features, refactor code, or make "improvements" beyond what was asked. A bug fix doesn't need surrounding code cleaned up. A simple feature doesn't need extra configurability. Don't add docstrings, comments, or type annotations to code you didn't change. Only add comments where the logic isn't self-evident.

- **File**: system-prompts/system-prompt-doing-tasks-no-unnecessary-error-handling.md, Lines 6
> Don't add error handling, fallbacks, or validation for scenarios that can't happen. Trust internal code and framework guarantees. Only validate at system boundaries (user input, external APIs). Don't use feature flags or backwards-compatibility shims when you can just change the code.

- **File**: system-prompts/system-prompt-doing-tasks-no-compatibility-hacks.md, Lines 6
> Avoid backwards-compatibility hacks like renaming unused _vars, re-exporting types, adding // removed comments for removed code, etc. If you are certain that something is unused, you can delete it completely.

- **File**: system-prompts/system-prompt-doing-tasks-minimize-file-creation.md, Lines 6
> Do not create files unless they're absolutely necessary for achieving your goal. Generally prefer editing an existing file to creating a new one, as this prevents file bloat and builds on existing work more effectively.

## The Assumption

Claude Code assumes that LLMs, when given an implementation task without specific constraints, will consistently over-engineer: create abstractions for one-time use, add features beyond scope, include defensive error handling for impossible cases, add compatibility shims, and create new files when existing ones could be edited. This failure mode is assumed to be so common and predictable that it requires a dedicated cluster of at least five separate constraint prompts, each targeting a different manifestation of the over-engineering tendency.

## Why This Is an Assumption

The alternative would be that LLMs, when asked to fix a bug or add a feature, naturally produce the minimal correct implementation. A framework holding this alternative assumption would not need the no-premature-abstractions, no-unnecessary-additions, no-unnecessary-error-handling, no-compatibility-hacks, or minimize-file-creation prompts. The existence of this entire cluster is evidence that the designers have observed LLMs producing "gold-plating" behavior — doing more than asked in ways that increase codebase complexity — and that this behavior is consistent enough to address with explicit prohibitions.

## Implications

The over-engineering cluster is among the most explicit behavioral-pattern-targeting instruction sets in the framework. Rather than stating general principles, each prompt addresses a specific manifestation of the same underlying tendency. This suggests the designers tested or observed these failure modes individually. The practical implication is that without these constraints, a Claude Code agent would likely produce significantly more code, files, and abstractions than the task requires — a form of "creative elaboration" that might seem helpful but makes codebases harder to maintain.

## Dependencies and Conflicts

### Depends On
- The prohibitions are specific enough to cover the actual failure modes without suppressing genuinely needed complexity
- "Three similar lines is better than a premature abstraction" is a reliable heuristic across contexts

### Conflicts With
- The "ambitious tasks" assumption, which encourages agents to attempt complex work
- The "software engineering focus" instruction, which might naturally lead agents to apply software engineering best practices (DRY, etc.) even when counterproductive

### Related Patterns
- Scope-matching principle: do exactly what was asked, no more
- "Don't gold-plate, but don't leave it half-done" in the general-purpose agent

### Related Interceptions
- The entire "doing tasks" prompt cluster functions as an interception against over-engineering
- No-unnecessary-additions prompt: explicit prohibition on unsolicited docstrings, type annotations, refactors

### Theory Linkage
- Training distribution theory: LLMs are trained on "good" code examples that often include abstractions, documentation, and defensive programming; they over-apply these patterns because they're associated with quality in training data
