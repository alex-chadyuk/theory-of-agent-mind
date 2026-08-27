# Assumption: LLMs Are "Parahuman" — They Respond to Human Persuasion Techniques

## Metadata
- **Framework**: superpowers
- **Category**: llm-behavior
- **Explicitness**: explicit
- **Strength**: background-assumption
- **Date Extracted**: 2026-03-28

## Source Evidence

### Primary Source
- **File**: skills/writing-skills/persuasion-principles.md
- **Lines**: 1-8
- **Quote**:
> LLMs respond to the same persuasion principles as humans. Understanding this psychology helps you design more effective skills - not to manipulate, but to ensure critical practices are followed even under pressure.
>
> **Research foundation:** Meincke et al. (2025) tested 7 persuasion principles with N=28,000 AI conversations. Persuasion techniques more than doubled compliance rates (33% → 72%, p < .001).

### Supporting Evidence
- **File**: skills/writing-skills/persuasion-principles.md, lines 147-151 — Explicit parahuman model: "**LLMs are parahuman:** Trained on human text containing these patterns. Authority language precedes compliance in training data. Commitment sequences (statement → action) frequently modeled. Social proof patterns (everyone does X) establish norms."
- **File**: skills/writing-skills/persuasion-principles.md, lines 13-18 — Authority principle in practice: "Imperative language: 'YOU MUST', 'Never', 'Always'. Non-negotiable framing: 'No exceptions'. Eliminates decision fatigue and rationalization."
- **File**: skills/writing-skills/persuasion-principles.md, lines 126-134 — Principle combinations by skill type: discipline-enforcing skills use "Authority + Commitment + Social Proof" while avoiding "Liking, Reciprocity".
- **File**: hooks/session-start, line 35 — EXTREMELY_IMPORTANT tag wrapping the entire session injection: `session_context="<EXTREMELY_IMPORTANT>\nYou have superpowers.\n\n...`
- **File**: skills/using-superpowers/SKILL.md, lines 10-16 — Maximal authority language: "IF A SKILL APPLIES TO YOUR TASK, YOU DO NOT HAVE A CHOICE. YOU MUST USE IT. This is not negotiable. This is not optional. You cannot rationalize your way out of this."
- **File**: skills/writing-skills/persuasion-principles.md, lines 168-178 — Cites Cialdini (2021) and Meincke et al. (2025) as empirical foundation.

## The Assumption

The framework assumes that LLMs, by virtue of being trained on human-generated text, internalize and respond to the same persuasion techniques that influence human behavior. Specifically, it assumes authority language (MUST/NEVER/ALWAYS), commitment mechanisms (announcing skill usage, TodoWrite tracking), scarcity framing (time-bounded requirements), and social proof (universal norms) increase LLM compliance with instructions. This is not treated as a metaphor but as a design principle: the framework explicitly cites persuasion research and uses it to justify specific formatting choices, from the EXTREMELY_IMPORTANT XML tags in the session hook to the imperative tone throughout every skill.

## Why This Is an Assumption

The "parahuman" model is a hypothesis about why certain prompt engineering techniques work, not a proven mechanistic account. Alternative explanations exist: LLMs might respond to authority language not because they are "persuaded" but because authority language in training data is statistically associated with important content that models learn to attend to more carefully. The Meincke et al. (2025) study demonstrates correlation (persuasion techniques increase compliance) but the causal mechanism could be attention-weighting rather than anything analogous to human psychological susceptibility. A framework making the opposite assumption might treat prompt formatting as a purely information-theoretic problem — optimizing for clarity and completeness rather than psychological influence.

## Implications

This assumption transforms skill authoring from a documentation task into a persuasion engineering task. The writing-skills skill explicitly instructs authors to select persuasion principle combinations based on skill type, use pressure testing to discover failures, and armor skills against rationalization using psychological techniques. It means the framework's formatting choices (EXTREMELY_IMPORTANT tags, imperative tone, rationalization tables, "Iron Law" declarations) are not stylistic preferences but deliberate applications of a persuasion model. The framework even warns against certain techniques: "Liking" is avoided because it "creates sycophancy," showing that the persuasion model informs both what to use and what to avoid.

## Dependencies and Conflicts

### Depends On
- Authority language actually increases LLM compliance (vs. being noise)
- The specific persuasion principles transfer from human psychology to LLM behavior
- The effect persists across model versions and training updates

### Conflicts With
- Frameworks that treat prompt formatting as information delivery rather than persuasion
- Minimalist prompt design approaches that prioritize brevity over psychological armoring
- The view that LLM behavior is fundamentally different from human behavior and should be engineered differently

### Related Patterns
- Authority-based behavioral guardrails (MUST/NEVER/ALWAYS language throughout)
- Commitment mechanisms (announce skill usage, TodoWrite tracking)
- Anti-rationalization tables (social proof: "Every time" framing)

### Related Interceptions
- EXTREMELY_IMPORTANT tags as attention directors
- "Iron Law" declarations as authority-based compliance mechanisms
- "Spirit vs. letter" pre-emption as a commitment-consistency device
