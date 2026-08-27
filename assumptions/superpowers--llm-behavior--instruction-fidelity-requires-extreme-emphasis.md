# Assumption: Baseline Instruction Fidelity Is Low Without Extreme Emphasis Mechanisms

## Metadata
- **Framework**: superpowers
- **Category**: llm-behavior
- **Explicitness**: implicit-structural
- **Strength**: hard-requirement
- **Date Extracted**: 2026-03-28

## Source Evidence

### Primary Source
- **File**: hooks/session-start
- **Lines**: 35
- **Quote**:
> session_context="<EXTREMELY_IMPORTANT>\nYou have superpowers.\n\n**Below is the full content of your 'superpowers:using-superpowers' skill - your introduction to using skills. For all other skills, use the 'Skill' tool:**\n\n${using_superpowers_escaped}\n\n${warning_escaped}\n</EXTREMELY_IMPORTANT>"

### Supporting Evidence
- **File**: skills/using-superpowers/SKILL.md, lines 10-16 — Maximal emphasis block: "<EXTREMELY-IMPORTANT> If you think there is even a 1% chance a skill might apply to what you are doing, you ABSOLUTELY MUST invoke the skill. IF A SKILL APPLIES TO YOUR TASK, YOU DO NOT HAVE A CHOICE. YOU MUST USE IT. This is not negotiable. This is not optional. You cannot rationalize your way out of this. </EXTREMELY-IMPORTANT>"
- **File**: skills/test-driven-development/SKILL.md, lines 31-36 — "Iron Law" framing with code block emphasis: "```NO PRODUCTION CODE WITHOUT A FAILING TEST FIRST``` Write code before the test? Delete it. Start over."
- **File**: skills/verification-before-completion/SKILL.md, lines 15-17 — Same Iron Law pattern: "```NO COMPLETION CLAIMS WITHOUT FRESH VERIFICATION EVIDENCE``` If you haven't run the verification command in this message, you cannot claim it passes."
- **File**: skills/systematic-debugging/SKILL.md, lines 17-19 — Same Iron Law pattern: "```NO FIXES WITHOUT ROOT CAUSE INVESTIGATION FIRST``` If you haven't completed Phase 1, you cannot propose fixes."
- **File**: skills/brainstorming/SKILL.md, lines 12-14 — HARD-GATE tag: "<HARD-GATE> Do NOT invoke any implementation skill, write any code, scaffold any project, or take any implementation action until you have presented a design and the user has approved it. </HARD-GATE>"
- **File**: skills/subagent-driven-development/SKILL.md, line 6 — SUBAGENT-STOP tag: "<SUBAGENT-STOP> If you were dispatched as a subagent to execute a specific task, skip this skill. </SUBAGENT-STOP>"
- **File**: skills/verification-before-completion/SKILL.md, line 115 — Consequence framing: "Violates: 'Honesty is a core value. If you lie, you'll be replaced.'"

## The Assumption

The framework assumes that standard instruction formatting (normal prose, regular emphasis) is insufficient to ensure LLM compliance with critical rules. It deploys a graduated escalation of emphasis mechanisms: custom XML tags (EXTREMELY_IMPORTANT, EXTREMELY-IMPORTANT, HARD-GATE, SUBAGENT-STOP), "Iron Law" declarations in code blocks, ALL-CAPS statements, bold formatting, and consequence framing ("you'll be replaced"). The session-start hook wraps the entire bootstrap in EXTREMELY_IMPORTANT tags. Every discipline-enforcing skill has at least one Iron Law. The framework's implicit model is that instructions compete for the agent's attention, and critical rules must be formatted to "win" this competition.

## Why This Is an Assumption

The effectiveness of emphasis formatting (caps, bold, custom XML tags) on LLM behavior is empirically uncertain and likely model-specific. Some research suggests that formatting emphasis has diminishing returns or can even be counterproductive (the model learns to discount emphatic language). The framework's approach assumes a specific attention model: that EXTREMELY_IMPORTANT tags cause the model to weight enclosed content more heavily. An alternative approach might achieve fidelity through structural means (making non-compliance impossible via tool constraints) rather than linguistic means (making non-compliance feel prohibited). The graduated escalation (regular text → bold → caps → Iron Law → EXTREMELY_IMPORTANT tags → consequence framing) suggests the framework discovered that lower-emphasis approaches were insufficient, but the causal relationship between emphasis level and compliance is assumed rather than proven.

## Implications

The emphasis mechanisms consume significant tokens: the EXTREMELY_IMPORTANT wrapper, the Iron Law code blocks, the rationalization tables, the red flags lists. A skill like TDD that could be expressed in 50 words ("write test first, watch it fail, then implement") becomes 370 lines of heavily formatted, emphasis-laden instruction. This is the cost of the low-fidelity assumption: if the framework believed standard instructions were reliably followed, it could be much more concise. The emphasis escalation also creates an implicit priority system: EXTREMELY_IMPORTANT > HARD-GATE > Iron Law > bold > regular text. If the model does attend to formatting, this hierarchy is meaningful; if it doesn't, the framework is burning tokens on formatting that serves no purpose.

## Dependencies and Conflicts

### Depends On
- The specific LLM model responds to emphasis formatting
- Custom XML tags (EXTREMELY_IMPORTANT, etc.) are processed as attention signals
- The emphasis hierarchy creates a meaningful priority ordering
- Emphasis formatting doesn't degrade over context length

### Conflicts With
- Token-efficient approaches that minimize formatting overhead
- Models where emphasis formatting has no effect or negative effect
- The principle that clear, simple instructions are more effective than emphatic ones
- Frameworks that achieve compliance through structural constraints rather than linguistic emphasis

### Related Patterns
- Attention director (emphasis tags as attention mechanisms)
- Priority override (EXTREMELY_IMPORTANT establishes priority hierarchy)
- Authority-based persuasion (imperative language as compliance tool)

### Related Interceptions
- Every emphasis mechanism is itself an interception: formatting-level interventions designed to alter the model's attention allocation
- The session-start hook's EXTREMELY_IMPORTANT wrapper is the framework's first and broadest interception
