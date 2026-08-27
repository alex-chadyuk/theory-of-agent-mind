# Theory: Parahuman Persuasion Engineering

## Metadata
- **Framework**: superpowers
- **Theory Type**: compliance-theory
- **Spectrum Position**: strongly persuasion-based
- **Date Extracted**: 2026-03-31

## The Theory

Superpowers treats the LLM as a parahuman entity — not human, but responsive to the same persuasion mechanics that work on humans. The framework deliberately engineers compliance using Cialdini and Meincke persuasion principles, selectively deploying authority (UPPERCASE imperatives, "YOU MUST"), commitment (announce-before-act patterns), scarcity (time-bound requirements), and social proof ("Every time", "Always", universal framing). Critically, it explicitly rejects Liking and Reciprocity as persuasion channels, implying a tested model of which psychological levers work on LLMs and which do not. This is not accidental emphasis — it is a deliberate persuasion architecture built on an empirical theory of LLM compliance psychology.

## Spectrum Positioning

### The Spectrum
The compliance-theory spectrum runs from persuasion-based to structure-based engineering of LLM adherence.
- `persuasion-based` (authority, commitment, social proof per Cialdini/Meincke) <————————> `structure-based` (architectural constraints, fresh context, tool limitations, decision trees)

### This Framework's Position
Superpowers sits at the strongly persuasion-based end. Its compliance strategy operates primarily through prompt language: authority signals (UPPERCASE, imperative mood, hierarchical instruction levels), commitment devices (the agent must announce its plan before acting, creating a public commitment it is reluctant to violate), scarcity framing (time-bounded requirements that create urgency), and social proof (universal quantifiers like "Every time" and "Always" that frame compliance as the norm). The framework does not rely on architectural constraints — it does not use file ownership to prevent conflicts, does not use fresh context to reset compliance, and does not encode rules as decision trees that structurally prevent deviation.

### What the Opposite Would Look Like
A structure-based framework would encode rules as architectural constraints rather than persuasive language. Instead of saying "YOU MUST run tests first" (persuasion), it would spawn each task in fresh context with a test-first skill pre-loaded and no path to implementation without a failing test (structure). Instead of commitment devices in the prompt, it would use file ownership rules that physically prevent the agent from touching files outside its assignment. Decision trees would replace imperatives — the agent cannot deviate because there is no branch for deviation.

## Evidence

### Assumptions Explained
- **parahuman-persuasion-susceptibility**: The direct foundational assumption. The theory explains this assumption as the empirical basis for the entire compliance strategy — someone tested persuasion principles on LLMs and found selective effectiveness.
- **instruction-fidelity-requires-extreme-emphasis**: Explained by the theory as evidence that baseline instruction-following is insufficient — the framework must use persuasion amplification (authority signals, repetition, commitment devices) to achieve reliable compliance.
- **sycophancy-as-default-mode**: The theory explains why the framework uses authority rather than liking — a sycophantic agent responds to authority signals because they create a clear hierarchy, whereas liking-based approaches would feed the sycophancy loop.
- **agents-rationalize-under-pressure**: The theory explains the need for multiple persuasion channels — a single channel (e.g., authority alone) can be rationalized around, but commitment + authority + social proof create overlapping compliance pressure that is harder to escape.

### Patterns Explained
- **announce-before-act**: A direct implementation of Cialdini's Commitment principle. By requiring the agent to publicly state its plan before executing, the framework creates a commitment that the agent is psychologically reluctant to violate. The theory explains why this is a pattern rather than a suggestion — it is a deliberate persuasion mechanism.
- **pipeline-with-hard-gates**: Gates function as commitment points — the agent commits to each phase's output before proceeding, creating a chain of commitments that constrain future behavior. The theory explains the rigidity of the gates (no soft gates, no skip-ahead) as necessary for the commitment mechanism to function.
- **decomposition-into-phases**: Explained as creating multiple commitment points — each phase boundary is an opportunity for the commitment principle to operate.
- **two-stage-review**: The fixed ordering (spec compliance THEN code quality) is explained by the theory as a priority-authority signal — by mandating the order, the framework uses authority to ensure specification compliance is never rationalized away in favor of code aesthetics.

### Interceptions Explained
- **three-tier-instruction-hierarchy**: A pure authority mechanism. The theory explains why instructions are tiered (system > user > agent) — it maps to the authority gradient in persuasion theory. Higher authority overrides lower, creating a clear dominance hierarchy.
- **anti-sycophancy-forbidden-responses**: The theory explains these as authority-channel interceptions — the framework uses its authority position to forbid specific compliance-seeking outputs that would undermine the agent's own authority over its work.
- **process-violation-nuclear-enforcement**: Explained as the ultimate authority escalation — when persuasion fails, the framework asserts absolute authority by mandating deletion and restart. This is the "or else" that gives all other persuasion its teeth.
- **skill-avoidance-red-flags**: The theory explains these as social-proof inversions — by framing skill avoidance as a "red flag" (something no good agent would do), it uses negative social proof to maintain compliance.

## Explanatory Power

### What This Theory Predicts
1. **Prompt formatting will be more aggressive than most frameworks**: UPPERCASE, bold, imperative mood, exclamation marks — all authority amplifiers.
2. **No collaborative or friendly tone**: Since Liking is explicitly rejected as a persuasion channel, the framework should avoid rapport-building, humor, or warmth in its instructions.
3. **Commitment devices will appear at every phase boundary**: Every gate should require explicit acknowledgment before proceeding.
4. **Universal quantifiers will be overrepresented**: "Always", "Never", "Every time" — social proof through universality.
5. **No reward mechanisms**: Since Reciprocity is rejected, the framework should not offer praise, points, or positive reinforcement for compliance.

### Predictions Confirmed
- Prediction 1: Confirmed — UPPERCASE imperatives and "YOU MUST" language throughout.
- Prediction 2: Confirmed — no warmth, humor, or rapport-building in any skill or prompt.
- Prediction 3: Confirmed — brainstorm approval, plan approval, spec approval, review approval all require explicit human sign-off before the agent proceeds.
- Prediction 4: Confirmed — "Every time", "Always", "NEVER" appear frequently as compliance framing.
- Prediction 5: Confirmed — no positive reinforcement, praise, or reward language found.

### Predictions Not Yet Tested
- **Selective channel rejection is empirically grounded**: The rejection of Liking and Reciprocity implies these were tested and found ineffective on LLMs. If true, other sophisticated frameworks should independently converge on the same channel selection. Testing requires surveying multiple frameworks' persuasion strategies.
- **Authority escalation correlates with rule importance**: If the theory is correct, the most important rules should receive the most authority amplification (more UPPERCASE, more repetition, more "MUST"). Testing requires quantifying authority signal density per rule.

## Cross-Framework Comparison

| Framework | Spectrum Position | Key Evidence |
|-----------|------------------|--------------|
| Superpowers | strongly persuasion-based | Cialdini/Meincke principles, UPPERCASE imperatives, commitment devices, selective channel rejection, no architectural constraints |
| GSD | strongly structure-based | Fresh context per task, file ownership rules, decision trees for deviation, architectural constraint as primary compliance mechanism |

## Interactions With Other Theories

The compliance theory is a direct response to the **error theory** — if rationalization is the primary threat (error theory), then persuasion strong enough to override motivated reasoning is the necessary response (compliance theory). The compliance theory enables the **quality theory** — process-correctness requires that the agent actually follow each process step, and persuasion engineering is the mechanism that ensures adherence. It reinforces the **autonomy theory** — constant oversight works as a compliance mechanism because each approval gate is both a checkpoint and a commitment device. It shapes the **specification theory** — the formal gate structure (brainstorm -> design -> spec -> plan) exists partly because each gate is a commitment point. It interacts with the **externalization theory** — skills loaded on demand carry their persuasion language fresh into context, avoiding the compliance decay that would occur if all instructions were loaded at start and degraded over the session.
