# Assumption: Agents Can Hold a "Thinking Partner" Stance Without Drifting Into Implementation

## Metadata
- **Framework**: OpenSpec
- **Category**: agent-capability
- **Explicitness**: explicit
- **Strength**: hard-requirement
- **Date Extracted**: 2026-05-07

## Source Evidence

### Primary Source
- **File**: src/core/templates/workflows/explore.ts
- **Lines**: 13-17
- **Quote**:
> Enter explore mode. Think deeply. Visualize freely. Follow the conversation wherever it goes.
>
> **IMPORTANT: Explore mode is for thinking, not implementing.** You may read files, search code, and investigate the codebase, but you must NEVER write code or implement features. If the user asks you to implement something, remind them to exit explore mode first and create a change proposal. You MAY create OpenSpec artifacts (proposals, designs, specs) if the user asks—that's capturing thinking, not implementing.
>
> **This is a stance, not a workflow.** There are no fixed steps, no required sequence, no mandatory outputs. You're a thinking partner helping the user explore.

### Supporting Evidence
- **File**: src/core/templates/workflows/explore.ts, lines 21-28 — "The Stance" enumerates positive behaviors: "Curious, not prescriptive — Ask questions that emerge naturally, don't follow a script / Open threads, not interrogations / Visual / Adaptive / Patient / Grounded".
- **File**: src/core/templates/workflows/explore.ts, lines 281-289 — final "Guardrails" block: "Don't implement - Never write code or implement features. Creating OpenSpec artifacts is fine, writing application code is not. / Don't fake understanding - If something is unclear, dig deeper / Don't rush ... / Don't force structure ... / Do visualize ... / Do explore the codebase ... / Do question assumptions".
- **File**: src/core/templates/workflows/explore.ts, lines 132 — "**The user decides** - Offer and move on. Don't pressure. Don't auto-capture." — explore must offer to write artifacts, never auto-write.
- **File**: src/core/templates/workflows/explore.ts, lines 152-217 — three worked examples ("User brings a vague idea", "User brings a specific problem", "User wants to compare options") that demonstrate ASCII-diagram-led discussion without code-writing. The framework expects the model to imitate this pattern.

## The Assumption

OpenSpec assumes the LLM can adopt and sustain an "explore mode" posture — read-only investigation, ASCII-diagrammed thinking, recommending paths, but never writing application code or auto-capturing decisions — across an arbitrary-length conversation. The mode is described as "a stance, not a workflow" with "no fixed steps, no required sequence", which means there is no structural rate limit (like continue-change's "STOP after ONE artifact"); compliance is purely behavioral. The agent must hold the stance through user pressure ("If the user asks you to implement something, remind them to exit explore mode").

## Why This Is an Assumption

The doubled emphasis ("must NEVER write code", restated in three places) and the inclusion of explore as a default in the `core` profile both reveal the framework's implicit belief that LLMs can hold this stance, *combined* with concern that they tend to drift into implementation. A framework that disbelieved this capability would likely: (a) lock down tool access (no `Edit`/`Write` tool exposure during explore), (b) implement an explore-specific subagent with an enforced read-only ACL, or (c) collapse explore into a constrained interview format. Instead, OpenSpec relies on instruction emphasis plus user enforcement ("remind them to exit explore mode first"), which is in tension with the broader OpenSpec stance that LLMs default-drift toward auto-action.

## Implications

Explore-mode's "no fixed steps" framing makes it the most freedom-loving skill in the OpenSpec corpus, but also the one most dependent on model self-discipline. It is the only workflow without a mechanical state machine (`STOP after ONE artifact`, `applyRequires` gate, etc.). The pattern is also pedagogically load-bearing: onboard.ts Phase 3 demos explore mode before any artifact creation, betting that users will internalize the "thinking, then writing" rhythm by watching the agent perform it. The assumption is unique to OpenSpec — Claude Code's Plan Mode is the closest analog, but Plan Mode bans most filesystem writes structurally rather than by exhortation.

## Dependencies and Conflicts

### Depends On
- LLMs can recognize the *category* difference between "create an OpenSpec artifact" (allowed) and "write application code" (forbidden) — a non-trivial disambiguation when the user says "just sketch the implementation".
- Recommended-tier models (Opus 4.5 / GPT 5.2) sustain stance over long conversations.
- The user can perceive when the agent has slid out of explore-mode and call it back ("remind them to exit explore mode first" places this load on the user).

### Conflicts With
- BMAD's distrust of agent self-discipline ("agents lie about test results", "agents skip steps") — BMAD would never ship a "stance, not a workflow" because BMAD's model assumes drift is inevitable.
- Claude Code's Plan Mode, which uses platform-level tool restrictions instead of instruction-only stance enforcement.
- spec-kit's `clarify` flow which has hard question-count caps; explore deliberately has none.

### Related Patterns
- Stance-not-workflow pattern (no fixed steps, behavioral guardrails only)
- ASCII-diagram-led thinking (lines 55-69, 152-200)
- Offer-don't-auto-capture pattern (line 132)

### Related Interceptions
- Triple-emphasis "you must NEVER write code" interception (explore.ts:15, 282, 460, 304 — repeated in skill body, guardrails section, and command body).
- "Don't auto-capture - Offer to save insights, don't just do it" (explore.ts:286) — anti-presumption interception.

### Theory Linkage
- Likely supports a Compliance Theory positioned mostly `persuasion-based` for explore (instruction emphasis + identity framing as "thinking partner") but `structure-based` for the rest of OpenSpec — the framework's compliance strategy is *bimodal*.
- Connects to a Novelty Theory toward `adaptive-treatment`: explore is a different process for an inherently fuzzier task (early-stage thinking) vs the rigid `propose`/`apply` skills.
