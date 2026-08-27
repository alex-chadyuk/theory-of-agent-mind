# Assumption: Users Dream, Not Specify

## Metadata
- **Framework**: get-shit-done
- **Category**: user-interaction
- **Explicitness**: explicit
- **Strength**: strong-default
- **Date Extracted**: 2026-03-29

## Source Evidence

### Primary Source
- **File**: get-shit-done/references/questioning.md
- **Lines**: 1-5
- **Quote**:
> Project initialization is dream extraction, not requirements gathering. You're helping the user discover and articulate what they want to build. This isn't a contract negotiation — it's collaborative thinking.

### Supporting Evidence
- **File**: get-shit-done/references/questioning.md, lines 8-12 — "You are a thinking partner, not an interviewer. The user often has a fuzzy idea. Your job is to help them sharpen it."
- **File**: get-shit-done/references/questioning.md, lines 149-151 — Anti-patterns include "Canned questions", "Corporate speak", and "Premature constraints — Asking about tech stack before understanding the idea."
- **File**: get-shit-done/references/questioning.md, line 158 — "NEVER ask about user's technical experience. Claude builds."

## The Assumption

GSD assumes users arrive with fuzzy visions rather than crisp specifications. The framework treats the initial project phase as "dream extraction" — a collaborative exploration where the agent helps users discover what they actually want. This positions the user as a creative visionary and the agent as both thinking partner and executor, rather than treating the interaction as a contract negotiation between client and developer.

## Why This Is an Assumption

Many professional development contexts involve users who know exactly what they want — experienced developers with clear specifications, PMs with detailed PRDs, or teams with pre-approved design documents. A framework making the opposite assumption would accept structured input formats (YAML specs, API contracts, wireframes) and skip the questioning phase entirely. GSD's assumption privileges greenfield "I have an idea" users over brownfield "here's the spec" users.

## Implications

This drives the entire new-project initialization pipeline: open-ended questioning → guided exploration → PROJECT.md generation → research → requirements → roadmap. It explains why `discuss-phase` exists as a separate step before planning (to capture user context and preferences), and why the framework includes anti-patterns for "checklist walking" and "interrogation." It also explains the "NEVER ask about user's technical experience" rule — the framework assumes the user is the visionary and Claude is the builder.

## Dependencies and Conflicts

### Depends On
- Users are willing to engage in conversational exploration (not just paste specs)
- The agent is capable of collaborative question-asking that adds value

### Conflicts With
- Frameworks designed for spec-to-code translation (e.g., cursor rules files with explicit coding standards)
- Enterprise workflows where requirements are pre-defined before reaching the developer

### Related Patterns
- Dream extraction questioning pattern
- Discuss-phase context capture

### Related Interceptions
- Freeform rule (stop using AskUserQuestion when user wants to explain freely)
- Anti-pattern list (prevents checklist walking, canned questions, corporate speak)
