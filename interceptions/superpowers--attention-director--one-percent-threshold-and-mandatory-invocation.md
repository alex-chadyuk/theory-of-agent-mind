# Interception: 1% Threshold and Mandatory Skill Invocation

## Metadata
- **Framework**: superpowers (v5.0.6)
- **Type**: attention-director
- **Target Failure Mode**: Skill underuse -- LLM applies a reasonable-sounding relevance threshold that excludes applicable skills
- **Delivery Mechanism**: prompt-text (injected via session-start hook in EXTREMELY_IMPORTANT wrapper, reinforced in skill body)
- **Date Cataloged**: 2026-03-28

## Source Evidence

- **File**: skills/using-superpowers/SKILL.md
- **Lines**: 10-16
- **Quote**:
> <EXTREMELY-IMPORTANT>
> If you think there is even a 1% chance a skill might apply to what you are doing, you ABSOLUTELY MUST invoke the skill.
>
> IF A SKILL APPLIES TO YOUR TASK, YOU DO NOT HAVE A CHOICE. YOU MUST USE IT.
>
> This is not negotiable. This is not optional. You cannot rationalize your way out of this.
> </EXTREMELY-IMPORTANT>

- **File**: skills/using-superpowers/SKILL.md
- **Lines**: 43-44
- **Quote**:
> **Invoke relevant or requested skills BEFORE any response or action.** Even a 1% chance a skill might apply means that you should invoke the skill to check. If an invoked skill turns out to be wrong for the situation, you don't need to use it.

- **File**: skills/using-superpowers/SKILL.md
- **Lines**: 107-111
- **Quote**:
> **Rigid** (TDD, debugging): Follow exactly. Don't adapt away discipline.
>
> **Flexible** (patterns): Adapt principles to context.
>
> The skill itself tells you which.

## The Interception

### Trigger
Any moment when the LLM is deciding whether a skill is relevant to the current task. The 1% threshold means virtually any task that even tangentially relates to a skill triggers invocation. The escape clause ("If an invoked skill turns out to be wrong for the situation, you don't need to use it") makes the cost of false positives low while making the cost of false negatives (missing an applicable skill) high.

### Redirect
Redirects to: invoke the Skill tool and read the skill content. The redirect is to an investigation action (read the skill to determine relevance) rather than a commitment to follow the skill. This two-stage process -- invoke to check, then decide whether to follow -- reduces the perceived cost of invocation and eliminates the "skill is overkill" rationalization.

### Mechanism
Triple reinforcement:
1. **EXTREMELY-IMPORTANT wrapper** (lines 10-16): Contains the 1% threshold in all-caps authoritative language within attention-directing tags.
2. **Rule section** (lines 43-44): Restates the same principle in calmer prose with the escape clause.
3. **Red Flags table** (lines 76-93): Catches 12 specific rationalizations that prevent invocation.

The mechanism deliberately sets the threshold impossibly low (1%) to make skill invocation the default rather than the exception. The three lines "This is not negotiable. This is not optional. You cannot rationalize your way out of this" (lines 15-16) use escalating authority language drawn from persuasion principles (see persuasion-principles.md).

## Failure Mode Analysis

### What Goes Wrong Without This
With a reasonable relevance threshold (e.g., "invoke skills when clearly relevant"), the LLM applies its pretrained judgment to determine relevance, consistently overestimating its own ability and underestimating skill applicability. Skills that seem "overkill" for simple tasks are skipped, but simple tasks are where unstructured approaches most often produce errors. The result is that skills are invoked only for complex tasks that the LLM already handles differently, while simple tasks proceed without skill guidance.

### How Common Is This Failure
The framework treats this as the foundational failure mode -- the one that makes all other interceptions irrelevant. If skills are not invoked, no skill-level interception can fire. The 12-row Red Flags table, the triple reinforcement, and the EXTREMELY_IMPORTANT wrapper all indicate this failure was persistent enough to require maximum-intensity intervention.

### Model Specificity
All LLMs apply some internal relevance-assessment when deciding whether to follow tool-use instructions. Claude models are particularly prone to "helpfully" deciding that a tool isn't needed and responding directly instead. The 1% threshold and "you cannot rationalize your way out of this" language specifically counter this tendency.

## Layering

### Layer Depth
Meta-interception that enables all other interceptions. Without skill invocation, no skill-level defense (TDD, debugging, verification, anti-sycophancy) can activate. This is the interception that guards the interception system itself.

### Related Interceptions
- Session-start EXTREMELY_IMPORTANT injection (delivers this interception to every session)
- Skill-avoidance Red Flags table (catches specific rationalizations for not invoking)
- CSO description anti-pattern warning (prevents a subtler form of skill-skipping)
- Rigid/Flexible skill types (addresses post-invocation compliance)

### Guards Pattern
Guards the entire skill system's activation threshold. By making the threshold effectively zero (1%), the framework ensures that the skill system is opt-out rather than opt-in.

### Based On Assumption
LLMs will set their own relevance thresholds higher than optimal, consistently underusing available tools and skills. The framework assumes that false positives (invoking an irrelevant skill, then not using it) are far cheaper than false negatives (skipping a relevant skill and producing unstructured work).

## Effectiveness

### Evidence of Effectiveness
The two-stage design (invoke to check, then decide) reduces the cost of the low threshold. The escape clause ("you don't need to use it") makes the intervention feel less heavy-handed. The triple reinforcement (EXTREMELY-IMPORTANT, rule section, Red Flags table) creates redundancy that survives context-window degradation.

### Potential Weaknesses
1. The 1% threshold, taken literally, would require invoking skills for virtually every action, creating excessive overhead. In practice, the LLM likely applies a higher implicit threshold.
2. Repeated false-positive invocations could train the LLM (within a session) to discount the threshold.
3. The threshold is qualitative ("even a 1% chance") -- the LLM has no calibrated probability estimates for skill relevance.

### Comparable Approaches
Most frameworks use positive instructions ("use tools when helpful") rather than impossibly-low thresholds. The 1% threshold combined with an escape clause is a distinctive approach that optimizes for recall over precision in skill activation.
