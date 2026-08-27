# Assumption: Specs Are What Make AI Coding Predictable; Chat-Only Workflows Don't Scale

## Metadata
- **Framework**: OpenSpec
- **Category**: development-workflow
- **Explicitness**: explicit
- **Strength**: hard-requirement
- **Date Extracted**: 2026-05-07

## Source Evidence

### Primary Source
- **File**: README.md
- **Lines**: 125-132
- **Quote**:
> ## Why OpenSpec?
>
> AI coding assistants are powerful but unpredictable when requirements live only in chat history. OpenSpec adds a lightweight spec layer so you agree on what to build before any code is written.
>
> - **Agree before you build** — human and AI align on specs before code gets written
> - **Stay organized** — each change gets its own folder with proposal, specs, design, and tasks
> - **Work fluidly** — update any artifact anytime, no rigid phase gates
> - **Use your tools** — works with 20+ AI assistants via slash commands

### Supporting Evidence
- **File**: README.md, line 140 — "**vs. nothing** — AI coding without specs means vague prompts and unpredictable results. OpenSpec brings predictability without the ceremony." Spec Kit and Kiro are direct competitors; "nothing" (chat-only AI coding) is the third comparison and explicitly named as the failure mode.
- **File**: docs/concepts.md, lines 5-24 — the four-principle philosophy is grounded in the same claim.
- **File**: WORKSPACE_REIMPLEMENTATION_START_HERE.md, line 67 — "Capture durable findings in the relevant OpenSpec artifact so future sessions do not depend on chat history." The framework's anti-chat-reliance stance shows up across docs.
- **File**: openspec/changes/workspace-reimplementation-roadmap/README.md, line 71 — "Keep decisions that affect later slices in this README or in the relevant proposal so future sessions do not depend on chat history."
- **File**: src/core/templates/workflows/explore.ts, lines 116-130 — explore mode actively offers to capture decisions in artifacts ("Offer to capture when decisions are made: That's a design decision. Capture it in design.md? / This is a new requirement. Add it to specs?").

## The Assumption

OpenSpec's foundational claim is that AI-driven coding is *unpredictable* when requirements live only in chat history, and that lightweight written specifications (proposal, specs, design, tasks) restore predictability. This is not a hypothesis the framework tests — it is the premise on which the entire artifact graph, schema system, and CLI rest. The spec layer is positioned as the antidote to vibe coding, with the explicit promise of "predictability without the ceremony" of heavier alternatives.

## Why This Is an Assumption

It is a falsifiable empirical claim that the framework presents as obvious. Two alternatives are possible: (a) AI coding is predictable enough *with current models* that specs are over-investment for solo work — a position implicitly held by skill-only frameworks (Cursor rules, Claude Code skills) where workflow lives in chat. (b) Chat-only is fine *if* the model is recommended-tier and context is hygienic — a position OpenSpec partially adopts (`open-spec--llm-behavior--user-must-defend-against-context-rot.md`), but does not extend to "specs aren't needed". OpenSpec instead bundles specs and context-hygiene as complementary requirements, treating chat-only AI coding as an inferior baseline.

## Implications

(1) **Specs are the durable memory.** "Captures findings in artifacts so future sessions do not depend on chat history" is the persistence model, not a nice-to-have. (2) **Each change is a folder, not a thread.** This deliberately fragments work into reviewable units, which is incompatible with chat-thread-as-unit models. (3) **The artifact graph (proposal → specs → design → tasks → apply) operationalizes "agree before you build".** Even though dependencies are "enablers, not gates", the *order* matters: proposal first sets WHY, specs sets WHAT, design sets HOW, tasks make implementation auditable. (4) **The framework competes against "nothing"** — the README explicitly names chat-only AI coding as the third comparison, signaling that part of OpenSpec's mission is converting users *out of* chat-only flows. (5) **The Verify skill's three-dimension audit** (Completeness/Correctness/Coherence) is meaningful only because there are durable specs to verify against; this assumption is the precondition that makes the verify skill exist.

## Dependencies and Conflicts

### Depends On
- Lightweight specs (1-2 page proposals, scenario-based requirements) are sufficient to constrain agent behavior — the framework doesn't enforce heavyweight specs.
- Users are willing to author specs (or have the agent draft them); chat-only adopters who refuse to write any markdown are not the target.
- The host model can read specs into context efficiently when implementing.

### Conflicts With
- Skills-only frameworks (some Claude Code skill bundles, Cursor rules) that operate entirely in chat without persistent artifact files.
- "Conversation as ground truth" agentic models where the chat *is* the spec.
- BMAD's heavier story-and-task-as-frozen-document model — same direction (artifacts > chat) but with much higher per-document weight.

### Related Patterns
- Each-change-is-a-folder pattern (concepts.md, openspec-conventions/spec.md)
- Artifact-graph-as-contract (proposal → specs → design → tasks)
- Anti-chat-history pattern (capture findings in artifacts)

### Related Interceptions
- "Capture durable findings in the relevant OpenSpec artifact so future sessions do not depend on chat history" (WORKSPACE_REIMPLEMENTATION_START_HERE.md:67) — anti-chat-reliance interception.
- Explore's "Offer to capture when decisions are made" (explore.ts:116-130) — anti-chat-evaporation interception.

### Theory Linkage
- Strongly supports a Specification Theory positioned toward `formal-translation` (intent must be written down) but adopting collaborative authoring patterns to soften the formalism.
- Reinforces an Externalization Theory toward `prosthetic-cognition`: cognition lives in artifact files because in-context cognition has known failure modes.
- Connects to a Quality Theory toward `outcome-correct`: specs are useful because they let outcome-checking be objective ("does the code match the spec?").
