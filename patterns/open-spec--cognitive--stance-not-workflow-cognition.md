# Pattern: Stance-Not-Workflow Cognition

## Metadata
- **Framework**: OpenSpec (v1.3.1)
- **Domain**: cognitive
- **Pattern Type**: metacognition
- **Rigidity**: mandatory (within explore skill)
- **Date Cataloged**: 2026-05-07

## Source Evidence

### Primary Source
- **File**: `OpenSpec/src/core/templates/workflows/explore.ts`
- **Lines**: 13-29
- **Quote**:
> Enter explore mode. Think deeply. Visualize freely. Follow the conversation wherever it goes.
>
> **IMPORTANT: Explore mode is for thinking, not implementing.** You may read files, search code, and investigate the codebase, but you must NEVER write code or implement features. If the user asks you to implement something, remind them to exit explore mode first and create a change proposal. You MAY create OpenSpec artifacts (proposals, designs, specs) if the user asks—that's capturing thinking, not implementing.
>
> **This is a stance, not a workflow.** There are no fixed steps, no required sequence, no mandatory outputs. You're a thinking partner helping the user explore.
>
> ---
>
> ## The Stance
>
> - **Curious, not prescriptive** - Ask questions that emerge naturally, don't follow a script
> - **Open threads, not interrogations** - Surface multiple interesting directions and let the user follow what resonates. Don't funnel them through a single path of questions.
> - **Visual** - Use ASCII diagrams liberally when they'd help clarify thinking
> - **Adaptive** - Follow interesting threads, pivot when new information emerges
> - **Patient** - Don't rush to conclusions, let the shape of the problem emerge
> - **Grounded** - Explore the actual codebase when relevant, don't just theorize

### Additional Occurrences
- `explore.ts:136-143` — explicit "What You Don't Have To Do" list: "Follow a script / Ask the same questions every time / Produce a specific artifact / Reach a conclusion / Stay on topic if a tangent is valuable / Be brief".
- `explore.ts:251-276` — "Ending Discovery" section explicitly refuses a fixed termination: "There's no required ending."
- `explore.ts:280-289` — Guardrails as posture rules: `Don't / Don't / Don't / Don't / Don't / Do / Do / Do`.
- The skill description (`explore.ts:12`): "Use when the user wants to think through something before or during a change."

## Pattern Description

OpenSpec's `explore` skill is the framework's deliberate **anti-workflow**: it occupies a slot where every other workflow skill (apply, propose, ff, continue, archive, verify, sync, bulk-archive, new, onboard) has a numbered step list, but explore explicitly refuses one. The skill instead defines a **posture** — a set of dispositions and disposition-violating behaviors — that constrains how the agent thinks rather than what it does.

The pattern factors agent behavior into two layers:
- **Workflow** — sequenced steps that produce specific artifacts. (All other OpenSpec skills.)
- **Stance** — dispositional rules that govern reasoning style and topical posture, with no terminal condition or output schedule. (Explore.)

Crucially, "stance" is enforced by both **don't** rules (`Don't implement / Don't fake understanding / Don't rush / Don't force structure / Don't auto-capture`) and **do** affirmations (`Do visualize / Do explore the codebase / Do question assumptions`). The agent must adopt the disposition, not execute a script.

## Underlying Theory

OpenSpec believes that exploration and implementation are different *modes of cognition*, not different *steps of a workflow*. Two implications follow:

1. **You can't sequence creativity** — exploration sometimes wants to wander, double back, escalate scope, drop scope, draw, theorize, spike. A step list ("first ask X, then ask Y") flattens this into a script that constrains the agent's curiosity. Stance preserves emergent reasoning.
2. **Mode-switching is the costly operation** — the framework's threat model (per `explore.ts:15`) is that agents in exploration drift into implementation when given any prompt-shaped license. The most robust defense is a categorical posture rule ("you must NEVER write code") rather than a step-by-step process that could be subverted by reordering.

The pattern is also a **metacognitive intervention**: the agent is told to *be* a thinking partner (a role/identity) rather than to *execute* thinking-partner behaviors. Identity-framing constraints have empirically different compliance characteristics than instruction-framing constraints — the agent's policy over its own outputs becomes "what would a thinking partner do?" rather than "have I followed step 3?".

The framework explicitly accepts emergent termination: explore "might flow into a proposal", "result in artifact updates", "just provide clarity", or "continue later" (`explore.ts:253-258`). There is no `STOP after step N` because there is no step N.

## Mechanism

### Structure
1. The skill is described as a stance with six positive postures (Curious / Open threads / Visual / Adaptive / Patient / Grounded) and six negative ones (Don't implement / Don't fake / Don't rush / Don't force / Don't auto-capture / [implicit Do question assumptions]).
2. The agent is given **what they might do** (`explore.ts:32-76`) — a permission set, not a procedure: explore problem space, investigate codebase, compare options, visualize, surface risks.
3. **OpenSpec awareness** is integrated as optional ambient context (`openspec list --json`, read change artifacts if mentioned) rather than as required step.
4. **Capture offers** are gated through user consent ("That's a design decision. Capture it in design.md?") with the explicit rule "The user decides - Offer and move on. Don't pressure. Don't auto-capture."
5. Termination is emergent — when "things crystallize", the agent *may* offer a summary; when stuck or interrupted, it gracefully returns control.

### Enforcement
- **Categorical NEVER** — "you must NEVER write code or implement features" is the primary enforcement; everything else is permissive.
- **Posture-as-identity** — repeated framing of "You're a thinking partner" not "You execute these steps".
- **Negative space declaration** — "What You Don't Have To Do" inverts the usual prompt structure (which describes required actions) by enumerating *non-requirements*; this releases the agent from script-following pressure.
- **Anti-mirror discipline** absent — unlike other skills, explore doesn't have the "context and rules are constraints for YOU, not content for the file" warning because explore doesn't write artifacts by default.

### Variations
- **Free-form mode** — user invokes `/opsx:explore` with a vague topic ("real-time collaboration"); agent leads with diagrams and questions.
- **Codebase-grounded mode** — user invokes with a specific problem ("the auth system is a mess"); agent reads code, draws current-state diagram.
- **Change-context mode** — user invokes with an active change name; agent reads change artifacts, references them, may offer to update them.
- **Comparison mode** — user invokes with a comparison question; agent builds tradeoff table.
- The mode is selected by the agent based on input shape, not by a fork in the prompt.

## Cross-References

### Relies On Assumptions
- That agents can hold a "thinking partner" stance without sliding into implementation when prompted ambiguously (the explicit NEVER rule defends this).
- That LLMs can produce emergent termination signals ("crystallize") that humans recognize.
- That ASCII diagrams are useful artifacts of LLM reasoning the user can act on (`explore.ts:55-69`).

### Protected By Interceptions
- "you must NEVER write code or implement features" — the strongest explicit prohibition in the framework.
- "Don't auto-capture - Offer to save insights, don't just do it" — guards against the agent over-formalizing emergent thinking.
- "If the user asks you to implement something, remind them to exit explore mode first" — explicit redirect rather than compliance.

### Composes With Patterns
- `open-spec--behavioral--always-ask-selection` — explore's "offer to capture, user decides" is the same anti-presumption discipline.
- `open-spec--cognitive--cli-mediated-ground-truth` — explore opens with `openspec list --json` to ground in current state.

### Instances Across Frameworks
- **Claude Code**: Plan Mode (`claude-code--cognitive--phase-gated-decomposition`) is similar in spirit — read-only exploration before implementation — but Plan Mode is **structurally enforced** via tool restriction (Explore agents have no Edit/Write), while OpenSpec's explore is **prompt-enforced** via categorical NEVER. The framework explicitly notes this isn't tool-restricted because most host agents don't expose tool-disable APIs to skill content.
- **Spec Kit**: clarify command resembles a structured version of explore (single-purpose Q&A); OpenSpec's explore is broader (multi-modal thinking).
- **BMAD**: brainstorming workflow (`bmad--cognitive--exhaustive-path-enumeration`) has stance-like elements but layered onto step-files; pure stance-without-workflow is OpenSpec-distinctive among analyzed frameworks.

### Theory Linkage
Implements **autonomy-theory** at a graduated-autonomy position with a hard floor (NEVER implement). Also implements **novelty-theory** at the `adaptive-treatment` end — explore is OpenSpec's distinct execution mode for high-novelty work, complementary to the structured workflows for routine work. Connects to **error-theory** at the psychological end (the threat is the agent rationalizing a slide from exploration into implementation; the defense is identity framing + categorical prohibition).

## Economic Attributes
- **Cost Tier**: low to medium — exploration burns tokens on diagrams and code reading but produces no artifact overhead.
- **When to Skip**: when the work is well-understood and the user wants direct propose/apply; explore is **opt-in** by command, not a phase the framework forces.
- **Tradeoff**: maximum cognitive freedom for the agent at the cost of bounded outputs (the user gets back insight, not necessarily files). The framework accepts this trade by making explore explicitly part of the `core` profile alongside the structured workflows.
