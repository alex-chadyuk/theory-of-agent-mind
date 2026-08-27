# Assumption: Skills Must Be Progressively Loaded on Demand, Not Pre-Loaded

## Metadata
- **Framework**: superpowers
- **Category**: agent-capability
- **Explicitness**: implicit-structural
- **Strength**: strong-default
- **Date Extracted**: 2026-03-28

## Source Evidence

### Primary Source
- **File**: hooks/session-start
- **Lines**: 35
- **Quote**:
> session_context="<EXTREMELY_IMPORTANT>\nYou have superpowers.\n\n**Below is the full content of your 'superpowers:using-superpowers' skill - your introduction to using skills. For all other skills, use the 'Skill' tool:**\n\n${using_superpowers_escaped}\n\n${warning_escaped}\n</EXTREMELY_IMPORTANT>"

### Supporting Evidence
- **File**: skills/using-superpowers/SKILL.md, lines 30-31 — Only the Skill tool is used for loading: "**In Claude Code:** Use the `Skill` tool. When you invoke a skill, its content is loaded and presented to you—follow it directly. Never use the Read tool on skill files."
- **File**: skills/writing-skills/SKILL.md, lines 286-288 — @ links explicitly avoided: "**Why no @ links:** `@` syntax force-loads files immediately, consuming 200k+ context before you need them."
- **File**: skills/writing-skills/SKILL.md, lines 213-220 — Strict token budgets: "**Target word counts:** getting-started workflows: <150 words each. Frequently-loaded skills: <200 words total. Other skills: <500 words (still be concise)."
- **File**: skills/writing-skills/SKILL.md, lines 148-158 — CSO description must not summarize workflow: "Testing revealed that when a description summarizes the skill's workflow, Claude may follow the description instead of reading the full skill content. A description saying 'code review between tasks' caused Claude to do ONE review, even though the skill's flowchart clearly showed TWO reviews."
- **File**: skills/writing-skills/SKILL.md, lines 280-288 — Cross-referencing uses names, not file loads: "'REQUIRED SUB-SKILL: Use superpowers:test-driven-development' — not 'See skills/testing/test-driven-development' (unclear if required) — not '@skills/testing/test-driven-development/SKILL.md' (force-loads, burns context)."

## The Assumption

The framework assumes that the agent's context window is a scarce resource that must be managed through progressive loading. Only one skill (using-superpowers) is pre-loaded at session start; all others must be loaded on demand via the Skill tool. This implies the framework has more content than can fit in context simultaneously and that the agent must operate with partial information, loading skills just-in-time as they become relevant. The architecture is a two-tier system: a small bootstrap layer (using-superpowers) that teaches the agent how to find and load skills, plus the full skill library accessible on demand.

## Why This Is an Assumption

This is a design choice driven by context window constraints, but it introduces a discovery problem: the agent must correctly identify which skill to load before it has read the skill's content. The framework addresses this through skill descriptions (CSO), but descriptions are necessarily lossy summaries. An alternative approach might pre-load all skills (if context windows are large enough), use retrieval-augmented generation to surface relevant skills automatically, or embed skill logic directly in the system prompt. The progressive loading approach assumes: (1) context is scarce enough that pre-loading all skills is wasteful, (2) the agent can reliably identify relevant skills from descriptions alone, and (3) the Skill tool invocation overhead is acceptable.

## Implications

Progressive loading creates a bootstrapping problem that the framework solves with three mechanisms: the session-start hook (loads the meta-skill), CSO guidelines (descriptions optimized for agent discovery), and the "even 1% chance" rule (bias toward loading). The CSO discovery concern is real enough that the framework dedicates significant attention to description design, including the surprising finding that descriptive descriptions backfire (the agent follows the description instead of loading the skill). Token budgets for skills (150-500 words) reflect the assumption that every loaded skill competes for context space. The entire writing-skills skill is partly a guide to context-efficient authoring — a meta-concern that only exists because progressive loading is the chosen architecture.

## Dependencies and Conflicts

### Depends On
- Skill tool is available and reliable
- Skill descriptions are informative enough for the agent to make correct loading decisions
- Context window is small enough that pre-loading all skills is impractical
- The agent reliably follows the "even 1% chance" rule for skill loading

### Conflicts With
- Large-context-window approaches where all instructions can be pre-loaded
- RAG-based systems where relevant content is automatically surfaced
- Simpler architectures where all behavior is encoded in a single system prompt

### Related Patterns
- Context injection (session-start hook as bootstrap loader)
- Attention director ("even 1% chance" rule biases toward loading)
- Token efficiency (word count budgets as context conservation)

### Related Interceptions
- "Never use the Read tool on skill files" — prevents bypassing the Skill tool loading mechanism
- "No @ links" — prevents accidental bulk loading
- CSO description rules — prevent description from substituting for skill content
