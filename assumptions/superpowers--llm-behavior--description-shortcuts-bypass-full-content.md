# Assumption: LLMs Take Cognitive Shortcuts — Summaries Substitute for Full Content

## Metadata
- **Framework**: superpowers
- **Category**: llm-behavior
- **Explicitness**: explicit
- **Strength**: strong-default
- **Date Extracted**: 2026-03-28

## Source Evidence

### Primary Source
- **File**: skills/writing-skills/SKILL.md
- **Lines**: 148-158
- **Quote**:
> **CRITICAL: Description = When to Use, NOT What the Skill Does**
>
> The description should ONLY describe triggering conditions. Do NOT summarize the skill's process or workflow in the description.
>
> **Why this matters:** Testing revealed that when a description summarizes the skill's workflow, Claude may follow the description instead of reading the full skill content. A description saying "code review between tasks" caused Claude to do ONE review, even though the skill's flowchart clearly showed TWO reviews (spec compliance then code quality).
>
> When the description was changed to just "Use when executing implementation plans with independent tasks" (no workflow summary), Claude correctly read the flowchart and followed the two-stage review process.
>
> **The trap:** Descriptions that summarize workflow create a shortcut Claude will take. The skill body becomes documentation Claude skips.

### Supporting Evidence
- **File**: skills/using-superpowers/SKILL.md, lines 93 — "I know what that means" listed as a rationalization: "'I know what that means' → Knowing the concept ≠ using the skill. Invoke it." — The agent treats prior knowledge as sufficient and skips loading the actual skill.
- **File**: skills/using-superpowers/SKILL.md, lines 87 — "'I remember this skill' → Skills evolve. Read current version." — The agent uses a cached/summarized version rather than loading the current content.
- **File**: skills/writing-skills/SKILL.md, lines 160-172 — Explicit bad/good examples: "BAD: 'Use when executing plans - dispatches subagent per task with code review between tasks' (Summarizes workflow - Claude may follow this instead of reading skill). GOOD: 'Use when executing implementation plans with independent tasks in the current session' (Just triggering conditions, no workflow summary)."

## The Assumption

The framework assumes that LLMs exhibit a specific cognitive shortcut behavior: when a summary or description of a process is available, the model will follow the summary rather than reading and following the full detailed content. This was empirically discovered through testing — a skill description that mentioned "code review between tasks" caused the agent to perform one review instead of the two specified in the full skill (spec compliance + code quality). The framework treats this as a general principle: any summary in an accessible location (skill description, memory, prior knowledge) will be substituted for the detailed instructions, resulting in lossy execution.

## Why This Is an Assumption

This describes a specific attention/retrieval behavior in LLMs that may be model-specific, context-dependent, or version-sensitive. The observed behavior (following description instead of body) could be: a recency effect (description was seen more recently than body), a length bias (shorter instructions are easier to follow), or a genuine "satisficing" behavior where the model stops processing once it has enough information to act. Alternative explanations exist: the model might have processed both description and body but resolved the ambiguity ("code review between tasks" vs. "two-stage review") in favor of the simpler interpretation. A framework making the opposite assumption might use rich descriptions as helpful previews that improve comprehension of the full content.

## Implications

This assumption produces a counter-intuitive design rule: skill descriptions must be deliberately uninformative about process. They should describe only when to use the skill, never how the skill works. This means the description cannot help the agent prepare for what the skill will ask — it can only trigger loading. The finding also implies that any accessible summary is a potential hazard, which may extend beyond descriptions to: comments in code (might be followed instead of the actual code), plan headers (might substitute for detailed steps), and even the agent's own prior reasoning (might be re-used instead of re-derived). The framework addresses the last case with "I remember this skill → Skills evolve. Read current version."

## Dependencies and Conflicts

### Depends On
- The shortcut behavior is consistent across model versions
- The distinction between "triggering conditions" and "workflow summary" is clear enough for skill authors
- The agent reliably reads the full skill body once loaded (the shortcut only applies to descriptions, not to within-skill content)

### Conflicts With
- Documentation practices that use descriptions as useful previews
- Approaches that rely on progressive summarization (summary → detail as needed)
- RAG systems that surface content summaries and expect the model to request more detail

### Related Patterns
- Attention director (descriptions designed to trigger loading, not to inform)
- Context injection (full skill content loaded to prevent summary reliance)
- Self-interrogation ("I remember this skill" flagged as a rationalization)

### Related Interceptions
- CSO description rules — structural prevention of summary shortcuts
- "I remember this skill" / "I know what that means" — thought-level interceptions for cached knowledge shortcuts
- "Skills evolve. Read current version." — forces re-loading over memory
