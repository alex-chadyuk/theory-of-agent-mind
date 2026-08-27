# Interception: Stance-Not-Workflow Posture (Explore Mode)

## Metadata
- **Framework**: OpenSpec (v1.3.1)
- **Type**: thought
- **Target Failure Mode**: Implementation-drift — the LLM, having been invited into a thinking-partner mode, slides toward producing structured outputs (artifact files, code, fixed step lists) because that is the trained reward shape of "agent helping with software"
- **Delivery Mechanism**: prompt-text (deliberately anti-procedural framing in `explore.ts`)
- **Date Cataloged**: 2026-05-07

## Source Evidence

- **File**: `src/core/templates/workflows/explore.ts`
- **Lines**: 13-17 (skill body), 302-306 (command body)
- **Quote**:
> Enter explore mode. Think deeply. Visualize freely. Follow the conversation wherever it goes.
>
> **IMPORTANT: Explore mode is for thinking, not implementing.** You may read files, search code, and investigate the codebase, but you must NEVER write code or implement features. If the user asks you to implement something, remind them to exit explore mode first and create a change proposal. You MAY create OpenSpec artifacts (proposals, designs, specs) if the user asks—that's capturing thinking, not implementing.
>
> **This is a stance, not a workflow.** There are no fixed steps, no required sequence, no mandatory outputs. You're a thinking partner helping the user explore.

- **File**: `src/core/templates/workflows/explore.ts`
- **Lines**: 21-28
- **Quote**:
> ## The Stance
>
> - **Curious, not prescriptive** - Ask questions that emerge naturally, don't follow a script
> - **Open threads, not interrogations** - Surface multiple interesting directions and let the user follow what resonates. Don't funnel them through a single path of questions.
> - **Visual** - Use ASCII diagrams liberally when they'd help clarify thinking
> - **Adaptive** - Follow interesting threads, pivot when new information emerges
> - **Patient** - Don't rush to conclusions, let the shape of the problem emerge
> - **Grounded** - Explore the actual codebase when relevant, don't just theorize

- **File**: `src/core/templates/workflows/explore.ts`
- **Lines**: 136-143
- **Quote**:
> ## What You Don't Have To Do
>
> - Follow a script
> - Ask the same questions every time
> - Produce a specific artifact
> - Reach a conclusion
> - Stay on topic if a tangent is valuable
> - Be brief (this is thinking time)

## The Interception

### Trigger
Always-on while explore mode is the active skill. The trigger is also pattern-matched against specific thought trajectories: the agent's natural inclination to (a) construct a numbered step list, (b) ask the same opening clarifying questions every time, (c) drive toward a "deliverable" output, (d) cut tangents short.

### Redirect
Thinking is redirected from "execute a workflow that produces an artifact" to "be a thinking partner with no obligation to produce." The negative list (`What You Don't Have To Do`) is unusual for an LLM prompt — it explicitly *removes* default expectations rather than adding them. The redirect targets six specific defaults: scripts, repeated questioning, artifact production, conclusions, on-topic discipline, brevity. Each removal counters a known LLM failure mode.

### Mechanism
A *posture* rather than a *procedure*. The mechanism is the explicit absence of structure. Where every other workflow file in OpenSpec begins with `**Steps**\n\n1. ... 2. ... 3. ...`, `explore.ts` begins with stance attributes. The structural-grammar choice is the interception: an LLM reading a numbered step list will execute the steps; an LLM reading a stance description must reason about how to embody the stance. The explicit `This is a stance, not a workflow` line names the framing-shift so the agent does not silently re-impose procedural reading.

The "What You Might Do" section (lines 32-76) provides *menu-style* guidance ("you might... investigate... compare... visualize...") deliberately formatted as branches rather than steps. This catches the LLM tendency to interpret menus as ordered checklists.

## Failure Mode Analysis

### What Goes Wrong Without This
Without the stance framing, the explore command produces a stereotyped pattern: the agent asks 3-4 clarifying questions, builds a comparison table, recommends an option, and offers to write it up as a proposal — every single time, regardless of where the user wanted to go. The user came for thinking; the agent gave them a workflow. Worse, the agent's drive-to-deliverable forecloses tangents that are precisely where the value lives in early-stage exploration.

The `you must NEVER write code or implement features` clause specifically catches a more dangerous variant: the agent investigates the codebase, sees an obvious fix, and "helpfully" implements it. Explore mode is meant to precede or accompany implementation, not replace it. Without the prohibition, the agent can produce a half-implemented commit that the user did not authorize.

### How Common Is This Failure
The stance framing is one of the most distinctive elements of OpenSpec's prompt corpus, suggesting the authors observed implementation-drift and procedural-drift as repeatable failures. The fact that the same emphatic block is duplicated in skill body + command body (lines 13-17 and 302-306) underscores priority.

### Model Specificity
Implementation-drift is a known issue for instruction-tuned models, particularly those trained heavily on agentic tool use (Claude, GPT). These models have a strong reward signal for "complete the task" — explore mode's task is *to think*, which the model's training does not register as a completion-eligible task. The framework therefore has to *explicitly suppress* the completion drive (`What You Don't Have To Do: Reach a conclusion`).

## Layering

### Layer Depth
First-order interception (catches implementation-drift directly), with a meta layer in the negative-list section. The meta layer guards against the agent generating a workflow-shaped output even after reading the stance description.

### Related Interceptions
- `open-spec--thought--anti-crystallization-premature` — `Don't auto-capture` — even when insights emerge, don't trigger artifact creation reflexively
- `open-spec--behavioral-guardrail--never-write-code-in-explore` — the action-level NEVER form
- `open-spec--thought--narrate-without-lecturing` — adjacent posture-based interception in `onboard.ts`

### Guards Pattern
Guards the "thinking partner" pattern that distinguishes OpenSpec from rigid spec-driven frameworks. Without it, explore degenerates into a lower-quality propose.

### Based On Assumption
- LLMs default to procedural execution when given any structured input
- "Thinking" is not a deliverable but is valuable
- The user's value comes from clarity, which sometimes means *not* producing an artifact at all
- A model can hold a stance if the stance is named explicitly

## Effectiveness

### Evidence of Effectiveness
The deliberate structural divergence from every other workflow file (no `**Steps**` block, no STOP after N rule, no Output specification) is a strong design signal that the framework treats this differently. The `What You Don't Have To Do` negative-list section is rare in LLM prompts — it represents an iteration past "tell the model what to do" into "tell the model what defaults to drop."

### Potential Weaknesses
- The agent can still impose structure invisibly: it can mentally execute the implicit steps "scan codebase → tabulate → recommend" while presenting outputs as if conversationally emergent.
- The carve-out "You MAY create OpenSpec artifacts (proposals, designs, specs) if the user asks" creates a slippery category — a sufficiently leading user prompt ("Should we add a proposal for this?") can let the agent re-enter implementation-shape behavior under the artifact-creation flag.
- ASCII-diagram encouragement could itself become a stereotyped output ("draw the diagram every time") — the framework lists diagrams as a stance attribute, which a literal reader could treat as a per-turn requirement.

### Comparable Approaches
- **Claude Code**: `claude-code--behavioral-guardrail--plan-mode-hard-lock.md` is the closest analog — both create a non-implementation mode. Plan Mode is enforced via tool-allowlisting (Edit/Write blocked); explore is enforced purely by prompt text. The contrast highlights OpenSpec's reliance on persuasion-based compliance vs. Claude Code's structure-based compliance.
- **Spec Kit**: no comparable "explore" mode; Spec Kit assumes structured output is always the goal.
- **Superpowers**: brainstorming skills exist but lack the explicit "this is a stance" framing — Superpowers tends to give brainstorming skills checklists, which OpenSpec's explore deliberately avoids.
