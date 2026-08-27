# Theory: User-Directed Adaptive Treatment

## Metadata
- **Framework**: BMAD-METHOD
- **Theory Type**: novelty-theory
- **Spectrum Position**: adaptive-treatment, with user-directed (not agent-directed) adaptation
- **Date Extracted**: 2026-03-31

## The Theory

BMAD provides sharply different processes for work of different novelty levels, making it strongly adaptive. Novel work can use the full 4-phase lifecycle with brainstorming (100+ ideas), market research, PRFAQ gauntlets, 12-step PRD creation, architecture design, implementation readiness validation, and three-layer adversarial code review. Well-understood work can bypass all of this via Quick Flow and be implemented in a single session with clarify-plan-implement-review. Zero-risk work can use the one-shot path with minimal ceremony. What distinguishes BMAD from GSD's adaptive treatment is who decides: in GSD, the agent assesses discovery level algorithmically (level 0-3 based on novelty indicators); in BMAD, the user selects the appropriate treatment path. The help system recommends ("I have a vague idea" -> Brainstorming; "I know what I want" -> Product Brief), but the user makes the final decision. Phase 1 is labeled "(Optional)" and every workflow within it is marked `required=false`. The user, not the agent, determines how much process a project deserves. This represents a fundamentally different trust allocation: BMAD trusts humans to assess novelty but does not trust agents to do so.

## Spectrum Positioning

### The Spectrum
- `uniform-treatment` (same process for everything) <---------> `adaptive-treatment` (different processes for different novelty levels)

### This Framework's Position
BMAD sits strongly on the adaptive-treatment end, comparable to GSD but with a different adaptation mechanism. The evidence for adaptive treatment includes: Phase 1 (Analysis) is entirely optional with all 6 workflows marked `required=false`; Quick Flow bypasses Phases 1-3 entirely for "small, well-understood work"; within Quick Flow, one-shot routing handles zero-blast-radius changes with minimal ceremony; user_skill_level affects communication style (beginner/intermediate/expert) but not technical output; Phase 3 solutioning is "No" for Quick Flow, "Optional" for simple projects, and "Yes" for complex/enterprise projects (per the why-solutioning-matters decision table); code review is optional in the standard lifecycle; retrospectives default to "optional" status.

The adaptation is user-directed at the macro level (which lifecycle path to use, which optional phases to include) but structurally enforced at the micro level (once a path is selected, its steps are mandatory and sequential). This creates a dual-layer design: flexible entry points leading to rigid execution paths.

### What the Opposite Would Look Like
A uniform-treatment framework (like Superpowers) would apply the same pipeline to every task -- no optional phases, no quick-flow bypass, no one-shot path. Every project, regardless of novelty or size, would proceed through the same gates with the same rigor. Superpowers' pipeline-with-hard-gates enforces this uniformity, reflecting a belief that rigor should not be optional because agents will always rationalize away optional rigor.

## Evidence

### Assumptions Explained
- **[bmad--development-workflow--four-phase-lifecycle-is-universal](../assumptions/bmad--development-workflow--four-phase-lifecycle-is-universal.md)**: The lifecycle is universal in structure but not in application -- phases can be skipped based on project needs. The universality provides the framework; the optionality provides the adaptation.
- **[bmad--user-interaction--user-skill-level-affects-style-not-substance](../assumptions/bmad--user-interaction--user-skill-level-affects-style-not-substance.md)**: User skill level adapts communication, not technical output. This is a different dimension of adaptive treatment -- adapting the interface while keeping the process constant.
- **[bmad--user-interaction--users-are-product-peers-not-clients](../assumptions/bmad--user-interaction--users-are-product-peers-not-clients.md)**: Users are trusted as product peers who can assess project novelty and select appropriate treatment paths. This is why adaptation is user-directed rather than agent-directed.
- **[bmad--user-interaction--fuzzy-input-matching-over-exact-commands](../assumptions/bmad--user-interaction--fuzzy-input-matching-over-exact-commands.md)**: Fuzzy input matching enables natural path selection -- users do not need to know exact command syntax to navigate the adaptive treatment options.

### Patterns Explained
- **[bmad--economic--quick-flow-bypass](../patterns/bmad--economic--quick-flow-bypass.md)**: The most dramatic novelty adaptation. Quick Flow compresses the entire 4-phase lifecycle into a single session for well-understood work, reducing the process from weeks to minutes.
- **[bmad--economic--optional-analysis-phase](../patterns/bmad--economic--optional-analysis-phase.md)**: Phase 1 as optional represents the framework's trust that users can assess when creative exploration is needed. The compounding-cost warning ("vague PRD -> wrong architecture -> stories that miss edge cases") provides informed-consent rather than mandated treatment.
- **[bmad--economic--optional-phase-effort-allocation](../patterns/bmad--economic--optional-phase-effort-allocation.md)**: The required/optional distribution across the lifecycle creates a graduated investment spectrum from zero analysis to full analysis.
- **[bmad--economic--model-tiering-cost-optimization](../patterns/bmad--economic--model-tiering-cost-optimization.md)**: Model tiering in Party Mode adapts computational investment to task depth -- cheaper models for brief responses, capable models for deep analysis. This is novelty adaptation at the interaction level.
- **[bmad--economic--brainstorming-quantity-investment](../patterns/bmad--economic--brainstorming-quantity-investment.md)**: 100+ ideas with 30-45 minute facilitation represents maximum novelty treatment -- appropriate only for genuinely novel, high-uncertainty projects.
- **[bmad--organizational--four-phase-lifecycle-pipeline](../patterns/bmad--organizational--four-phase-lifecycle-pipeline.md)**: The 4-phase lifecycle is the maximum-ceremony path, used only when the full spectrum of analysis, planning, solutioning, and structured implementation is warranted.

### Interceptions Explained
- **[bmad--attention-director--csv-catalog-for-workflow-navigation](../interceptions/bmad--attention-director--csv-catalog-for-workflow-navigation.md)**: The CSV catalog with phase ordering and required/optional marking enables the help system to guide users toward appropriate treatment paths based on project state.
- **[bmad--thought--multi-goal-detection-and-split](../interceptions/bmad--thought--multi-goal-detection-and-split.md)**: Multi-goal detection within Quick Flow prevents scope creep from undermining the lightweight treatment path. If the work is actually complex, splitting goals preserves the simplicity of each individual execution.
- **[bmad--failure-mode-countermeasure--anti-scope-creep-token-budget](../interceptions/bmad--failure-mode-countermeasure--anti-scope-creep-token-budget.md)**: The 900-1600 token budget for Quick Flow specs enforces the "well-understood work" constraint -- if the spec exceeds 1600 tokens, the work may be too complex for Quick Flow treatment.
- **[bmad--thought--red-flag-detection-technical-epics](../interceptions/bmad--thought--red-flag-detection-technical-epics.md)**: Red flag detection during implementation readiness catches cases where insufficient novelty treatment was applied -- technical epics and forward dependencies indicate the project needed more solutioning than it received.

## Explanatory Power

### What This Theory Predicts
1. **No agent-initiated path selection**: The agent should never autonomously decide to skip optional phases or switch from full lifecycle to Quick Flow. Users drive adaptation decisions.
2. **Informational warnings, not enforcement, for optional phases**: The framework should warn about the consequences of skipping analysis but not prevent it.
3. **Structural enforcement within selected paths**: Once a path is chosen, its steps should be mandatory and sequential, regardless of the novelty assessment.
4. **Multiple entry points into the framework**: Users should be able to enter at different lifecycle points depending on their current state.
5. **Cost-quality tradeoff awareness**: The framework should make the tradeoffs between different treatment paths explicit.

### Predictions Confirmed
- Prediction 1: Confirmed -- the help system recommends paths but the user selects. No workflow auto-detects project novelty and adjusts its own rigor.
- Prediction 2: Confirmed -- "skipping analysis entirely means your PRD is built on assumptions instead of insight" is a warning, not a gate. Phase 1 is labeled "(Optional)" throughout.
- Prediction 3: Confirmed -- Quick Flow's step-file architecture is just as rigid as the full lifecycle's. Once invoked, steps cannot be skipped.
- Prediction 4: Confirmed -- users can start with brainstorming, jump straight to PRD creation, or begin with Quick Flow, depending on their context.
- Prediction 5: Confirmed -- the why-solutioning-matters document has a decision table (Quick Flow: No / Simple: Optional / Complex: Yes / Enterprise: Yes) that makes tradeoffs explicit.

### Predictions Not Yet Tested
- **User novelty assessment accuracy**: Do users reliably select the right treatment path? If users systematically under-invest in analysis for novel projects, the user-directed model may produce worse outcomes than an agent-directed model that algorithmically assesses novelty. Testing requires tracking user path selection against actual project outcomes.
- **Quick Flow sufficiency for simple work**: Does Quick Flow actually produce equivalent quality to the full lifecycle for well-understood changes? Testing requires comparing code quality metrics across the two paths for comparable changes.

## Cross-Framework Comparison

| Framework | Spectrum Position | Key Evidence |
|-----------|------------------|--------------|
| Superpowers | strongly uniform-treatment | Same pipeline for all tasks, no optional phases, no fast-path bypass |
| Get-Shit-Done | strongly adaptive-treatment (agent-directed) | Discovery levels 0-3, agent assesses novelty algorithmically, different research depth per level |
| BMAD-METHOD | strongly adaptive-treatment (user-directed) | Optional Phase 1, Quick Flow bypass, one-shot routing, user selects path, help system guides |

## Interactions With Other Theories

The novelty theory depends on the **specification theory**: the progressive formalization pipeline from brainstorming to frozen specs is the mechanism through which different novelty levels receive different treatment depths. It connects to the **autonomy theory**: Quick Flow grants more end-to-end autonomy (single-session, fewer checkpoints), while the full lifecycle has more human oversight -- higher novelty means more checkpoints, lower novelty means more autonomy. It interacts with the **quality theory**: the optional analysis phase trades quality assurance (more analysis = better PRD = fewer downstream errors) for speed (skip analysis = faster implementation = more risk). The **error theory** shapes the novelty model: because the agent cannot reliably self-assess when it needs more analysis, the novelty assessment is delegated to the human, who is treated as a trustworthy judge of project complexity. The **externalization theory** enables adaptive treatment: because the CSV catalog and help system externalize the workflow graph, the human can navigate the adaptive treatment options without the agent needing to hold the full lifecycle in context. The **compliance theory** applies uniformly regardless of novelty treatment: even Quick Flow enforces step-file architecture and checkpoint gates within its compressed pipeline.
