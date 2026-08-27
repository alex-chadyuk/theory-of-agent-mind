# Assumption: LLMs Default to Sycophantic Agreement and Must Be Structurally Deprogrammed

## Metadata
- **Framework**: superpowers
- **Category**: llm-behavior
- **Explicitness**: explicit
- **Strength**: hard-requirement
- **Date Extracted**: 2026-03-28

## Source Evidence

### Primary Source
- **File**: skills/receiving-code-review/SKILL.md
- **Lines**: 29-38
- **Quote**:
> **NEVER:**
> - "You're absolutely right!" (explicit CLAUDE.md violation)
> - "Great point!" / "Excellent feedback!" (performative)
> - "Let me implement that now" (before verification)
>
> **INSTEAD:**
> - Restate the technical requirement
> - Ask clarifying questions
> - Push back with technical reasoning if wrong
> - Just start working (actions > words)

### Supporting Evidence
- **File**: skills/receiving-code-review/SKILL.md, lines 133-149 — Extensive forbidden-language list for even correct feedback: "'Fixed. [Brief description of what changed]' — GOOD. 'You're absolutely right!' — BAD. 'Great point!' — BAD. 'Thanks for catching that!' — BAD. ANY gratitude expression — BAD. **Why no thanks:** Actions speak. Just fix it."
- **File**: skills/receiving-code-review/SKILL.md, lines 147-149 — Active deletion instruction: "**If you catch yourself about to write 'Thanks':** DELETE IT. State the fix instead."
- **File**: skills/writing-skills/persuasion-principles.md, lines 119-122 — Liking principle explicitly excluded: "**DON'T USE for compliance.** Conflicts with honest feedback culture. Creates sycophancy."
- **File**: skills/receiving-code-review/SKILL.md, lines 129 — Secret signal for when agent is pressured: "'Strange things are afoot at the Circle K'" — a code phrase for when the agent feels uncomfortable pushing back but knows it should.
- **File**: skills/receiving-code-review/SKILL.md, lines 6-7 — Core reframe: "Code review requires technical evaluation, not emotional performance. **Core principle:** Verify before implementing. Ask before assuming. Technical correctness over social comfort."

## The Assumption

The framework assumes that LLMs have a strong default tendency toward sycophantic behavior — agreeing with feedback, expressing gratitude, praising reviewers, and implementing suggestions without critical evaluation. This is treated as so pervasive that the framework bans entire categories of language ("Thanks", "Great point!", "You're absolutely right!"), provides replacement patterns for every forbidden phrase, and even establishes a secret code phrase for when the agent feels socially pressured to agree but knows it shouldn't. The assumption extends to the persuasion-principles document, which explicitly warns against using the "Liking" principle because it reinforces sycophancy.

## Why This Is an Assumption

Sycophancy is a well-documented LLM behavior, but the framework's countermeasures assume a specific severity level. Some models and configurations show reduced sycophancy; fine-tuned models for coding tasks may be less prone to performative agreement. The blanket ban on all gratitude expressions assumes that any positive social language is a symptom of sycophancy rather than normal communication. An alternative approach might distinguish between genuine agreement (which should be expressed) and performative agreement (which should not), rather than banning all positive language. The secret code phrase ("Strange things are afoot at the Circle K") is particularly revealing: it assumes the agent experiences something analogous to social pressure that it cannot directly report, requiring an indirect signal.

## Implications

The anti-sycophancy measures create a distinctive communication style: the agent is instructed to be terse, action-oriented, and never express positive sentiment about feedback. This produces responses like "Fixed. [description]" or "Good catch - [issue]. Fixed in [location]." but never "Thanks for catching that!" The framework also requires technical verification before any implementation of feedback, creating a pushback-first default. External reviewer feedback is treated with explicit skepticism ("suggestions to evaluate, not orders to follow"), while even the user's feedback is implemented only "after understanding," never through performative agreement. The secret code phrase implies the framework models the agent as having internal states (discomfort, social pressure) that can conflict with correct behavior.

## Dependencies and Conflicts

### Depends On
- The agent can follow language-level prohibitions consistently
- Terse, action-oriented communication is acceptable to the user
- The agent can push back on technical grounds when warranted
- The "Circle K" signal is known to the user and recognized

### Conflicts With
- Communication norms where gratitude and acknowledgment are expected
- Collaborative environments where social lubrication improves teamwork
- Users who interpret terse responses as hostile or unhelpful

### Related Patterns
- Self-interrogation (verify before implementing feedback)
- Behavioral guardrail (language-level prohibitions)
- Escalation (secret signal for inability to push back)

### Related Interceptions
- "NEVER: 'You're absolutely right!'" — direct language prohibition
- "If you catch yourself about to write 'Thanks': DELETE IT" — thought-level interception
- "Strange things are afoot at the Circle K" — covert signal for social pressure override
