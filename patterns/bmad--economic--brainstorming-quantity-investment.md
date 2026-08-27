# Pattern: Brainstorming Quantity Investment

## Metadata
- **Framework**: BMAD-METHOD
- **Domain**: economic
- **Pattern Type**: effort-allocation
- **Rigidity**: strongly-recommended
- **Date Cataloged**: 2026-03-31

## Source Evidence

### Primary Source
- **File**: src/core-skills/bmad-brainstorming/steps/step-03-technique-execution.md
- **Lines**: 12
- **Quote**:
> AIM FOR 100+ IDEAS before suggesting organization - quantity unlocks quality (quality must grow as we progress)

### Additional Occurrences
- src/core-skills/bmad-brainstorming/steps/step-03-technique-execution.md, lines 15-16: "SIMULATED TEMPERATURE: Act as if your creativity is set to 0.85 — take wilder leaps and suggest 'provocative' concepts."
- src/core-skills/bmad-brainstorming/steps/step-03-technique-execution.md, lines 17: "Spend minimum 30-45 minutes in active ideation before offering to conclude."
- src/core-skills/bmad-brainstorming/steps/step-03-technique-execution.md, lines 175-180: "Default to continuing exploration. Only suggest organization if: User has explicitly asked to wrap up, OR You've been exploring for 45+ minutes AND generated 100+ ideas, OR User's energy is clearly depleted."
- src/core-skills/bmad-brainstorming/steps/step-03-technique-execution.md, lines 295: "Default recommendation: Unless you feel we've generated at least 100+ ideas, I suggest we keep exploring! The best insights often come after the obvious ideas are exhausted."
- src/core-skills/bmad-brainstorming/steps/step-03-technique-execution.md, lines 13-14: "THOUGHT BEFORE INK (CoT): Before generating each idea, you must internally reason: 'What domain haven't we explored yet?' ... ANTI-BIAS DOMAIN PIVOT: Every 10 ideas, review existing themes and consciously pivot to an orthogonal domain."
- src/core-skills/bmad-brainstorming/steps/step-03-technique-execution.md, lines 376-388: Failure modes include "Offering organization after only one technique or <20 ideas" and "AI initiating conclusion without user explicitly requesting it."

## Pattern Description

BMAD's brainstorming workflow invests heavily in idea quantity before allowing quality filtering. The system targets 100+ ideas with a 30-45 minute minimum session time, and the AI facilitator is explicitly instructed to default to continuing exploration rather than suggesting organization. The framework enforces diversity through two mechanisms: an anti-bias domain pivot every 10 ideas (forcing orthogonal domain exploration) and a simulated high temperature (0.85) for creative leaps. The facilitator must use chain-of-thought reasoning before each idea to identify unexplored domains.

This represents a significant effort investment — 30-45 minutes of interactive AI facilitation generating 100+ structured ideas — for a phase that is itself entirely optional.

## Underlying Theory

The framework encodes the creative-research finding that the best ideas come after the obvious ones are exhausted. By setting a high quantity threshold (100+) and discouraging early organization, it forces the session past the point of comfortable, predictable ideation into territory where genuinely novel connections emerge. The anti-bias pivot and simulated temperature are countermeasures against the LLM's tendency toward mode collapse — generating variations on the same theme rather than exploring orthogonal domains.

The investment makes economic sense only if brainstorming is used for novel, high-uncertainty projects where the value of a single breakthrough insight exceeds the cost of the session. For incremental work, this investment is pure overhead — which is why the framework makes it optional.

## Mechanism

### Structure
1. Target: 100+ ideas minimum before organization is offered
2. Time floor: 30-45 minutes of active ideation
3. Anti-bias pivot: Every 10 ideas, consciously shift to orthogonal domain
4. Simulated temperature: 0.85 creativity setting
5. Chain-of-thought: Internal reasoning before each idea ("What domain haven't we explored?")
6. User-driven conclusion: AI never initiates wrap-up; only offers organization when user requests or 100+ ideas AND 45+ minutes

### Enforcement
- Success metrics define 100+ ideas as a threshold: "Minimum 100 ideas generated before organization is offered"
- Failure modes explicitly penalize premature convergence: "Offering organization after only one technique or <20 ideas"
- The AI's default behavior is exploration: "DEFAULT IS TO KEEP EXPLORING — only move to organization when user explicitly requests it"
- Multiple checkpoints keep the user in generative mode: energy checks every 4-5 exchanges

### Variations
- **Full investment**: 100+ ideas, 45+ minutes, multiple techniques, progressive deepening
- **Partial**: User says "move on" mid-technique — ideas captured, next technique started
- **Advanced elicitation**: User can "Go deeper on a specific idea" using advanced elicitation skill
- **Minimal**: User wraps up early — ideas documented but session may not hit quality threshold

## Cross-References

### Relies On Assumptions
- Quantity unlocks quality (divergent thinking produces breakthrough insights)
- LLMs exhibit mode collapse without explicit anti-bias mechanisms
- The best ideas come after obvious ones are exhausted
- Interactive human-AI facilitation produces better ideas than either alone

### Protected By Interceptions
- Anti-bias domain pivot every 10 ideas (prevents thematic collapse)
- Energy checkpoints every 4-5 exchanges (prevents user disengagement)
- Chain-of-thought before each idea (forces deliberate exploration)

### Composes With Patterns
- Optional analysis phase (brainstorming is part of the optional Phase 1)
- Quick Flow bypass (skips brainstorming entirely for small work)
- Asymmetric validation rigor (brainstorming is high-investment but optional; readiness check is mandatory)

### Instances Across Frameworks
- **Superpowers**: No equivalent. Superpowers does not include creative ideation in its workflow — it assumes the user arrives with a clear objective. There is no mechanism for exploring the problem space before committing to a solution.
- **Get-Shit-Done**: GSD's dream extraction questioning (eliciting the user's vision) is the closest analog but is far lighter — it is a mandatory step within planning, not a dedicated 30-45 minute facilitated session. GSD invests in understanding user intent; BMAD invests in expanding the user's sense of what is possible.

### Theory Linkage
This pattern applies the divergent-before-convergent principle from design thinking. The 100+ idea target and anti-convergence mechanisms encode a specific theory of creativity: that premature convergence (settling on the first good idea) is the primary failure mode of ideation, and that mechanical diversity-forcing (domain pivots, temperature simulation) can counteract it even in AI-facilitated sessions.

## Economic Attributes
- **Cost Tier**: high (30-45 minutes of interactive AI facilitation, 100+ structured ideas)
- **When to Skip**: When the concept is already clear, the domain is well-understood, or the project is an incremental feature addition. The framework supports this by making the entire phase optional.
- **Tradeoff**: 30-45 minutes of structured ideation is a substantial time investment for work that may not change the outcome at all (if the user's initial concept was already the best approach). The framework bets that for novel, high-uncertainty projects, a single breakthrough insight from brainstorming can redirect the entire project toward higher value — and that this expected value exceeds the session cost. For well-understood projects, this investment is pure waste, which is why the framework makes it skippable.
