# Assumption: Accumulated Context Degrades Agent Performance and Must Be Actively Managed

## Metadata
- **Framework**: superpowers
- **Category**: llm-behavior
- **Explicitness**: implicit-structural
- **Strength**: hard-requirement
- **Date Extracted**: 2026-03-28

## Source Evidence

### Primary Source
- **File**: skills/subagent-driven-development/SKILL.md
- **Lines**: 9-11
- **Quote**:
> You delegate tasks to specialized agents with isolated context. By precisely crafting their instructions and context, you ensure they stay focused and succeed at their task. They should never inherit your session's context or history — you construct exactly what they need. This also preserves your own context for coordination work.

### Supporting Evidence
- **File**: skills/dispatching-parallel-agents/SKILL.md, lines 10-12 — Same rationale repeated: "You delegate tasks to specialized agents with isolated context. By precisely crafting their instructions and context, you ensure they stay focused and succeed at their task. They should never inherit your session's context or history — you construct exactly what they need."
- **File**: skills/subagent-driven-development/SKILL.md, lines 241 — "Don't try to fix manually (context pollution)" listed as a red flag.
- **File**: skills/subagent-driven-development/SKILL.md, lines 215-216 — "Fresh context per task (no confusion)" listed as an advantage over manual execution.
- **File**: skills/writing-skills/SKILL.md, lines 286-288 — Cross-referencing advice: "**Why no @ links:** `@` syntax force-loads files immediately, consuming 200k+ context before you need them."
- **File**: skills/writing-skills/SKILL.md, lines 213-267 — Extensive token efficiency section with word count targets: "getting-started workflows: <150 words each", "Frequently-loaded skills: <200 words total", "Other skills: <500 words (still be concise)".
- **File**: skills/writing-skills/SKILL.md, lines 152-158 — CSO description warning against workflow summaries: "Testing revealed that when a description summarizes the skill's workflow, Claude may follow the description instead of reading the full skill content."
- **File**: skills/subagent-driven-development/SKILL.md, lines 240 — "Make subagent read plan file (provide full text instead)" listed as a red flag — controller curates context rather than letting subagent accumulate it.

## The Assumption

The framework assumes that context accumulation is an active threat to agent performance. As a session progresses and the context window fills with prior conversation, code, errors, and reasoning, the agent becomes less focused, more prone to confusion, and less capable. This is treated not as a theoretical concern but as an operational reality severe enough to justify the entire subagent architecture: fresh subagents per task exist primarily to escape context pollution. The framework further assumes that context must be curated — the controller provides "exactly what they need" rather than letting subagents gather their own context — because even the act of reading files to build context pollutes the agent's attention.

## Why This Is an Assumption

Context degradation is an observed phenomenon but its severity and the optimal mitigation strategy are debatable. Some evidence suggests that larger context windows with relevant prior information improve performance (the model can reference earlier decisions). The "fresh context per task" approach trades accumulated understanding for focus, which may not always be the right tradeoff — especially for tightly coupled tasks where understanding prior implementation decisions matters. A framework making the opposite assumption might prefer long-lived sessions that accumulate project understanding, treating context as an asset rather than a liability. The framework's extreme position (context is so toxic that even letting subagents read files is discouraged) goes beyond what performance research has established.

## Implications

This assumption drives the framework toward maximum context isolation. Every task gets a fresh subagent. The controller pre-curates context rather than letting agents discover it. Skills are kept short with strict word count budgets. Cross-references use skill names rather than @ links (which would force-load content). Skill descriptions are kept to triggering conditions only because workflow summaries create shortcuts that bypass the full skill content. The entire architecture resembles a microservices pattern applied to cognition: small, stateless, focused units of work that communicate through well-defined interfaces (the prompt template), never sharing state.

## Dependencies and Conflicts

### Depends On
- Subagent spawning is available and reliable
- Controller can effectively curate context (knows what subagent needs)
- The performance cost of context pollution exceeds the cost of lost continuity

### Conflicts With
- Approaches that treat context accumulation as beneficial (learning from prior mistakes in session)
- Single-session workflows where context continuity is essential
- Cost-sensitive deployments where subagent overhead is prohibitive

### Related Patterns
- Fan-out-fan-in (isolated subagents with aggregation)
- Context injection (session-start hook pre-loads curated content)
- Token efficiency (aggressive word count budgets for skills)

### Related Interceptions
- "Don't try to fix manually (context pollution)" — explicitly names the threat
- "Make subagent read plan file (provide full text instead)" — prevents uncontrolled context gathering
- Skill description CSO guidance — prevents description from creating a context shortcut
