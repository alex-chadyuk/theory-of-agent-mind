# Interception: STOP After Step 5 (New Change Wait-for-Direction)

## Metadata
- **Framework**: OpenSpec (v1.3.1)
- **Type**: behavioral-guardrail
- **Target Failure Mode**: Premature artifact creation — when the LLM, having just scaffolded a new change directory and seen the first artifact's template, immediately starts filling in that template before the user has had a chance to direct the framing
- **Delivery Mechanism**: prompt-text (numbered step with bare "STOP" + companion negative imperatives in Guardrails)
- **Date Cataloged**: 2026-05-07

## Source Evidence

- **File**: `src/core/templates/workflows/new-change.ts`
- **Lines**: 59, 70-75
- **Quote**:
> 6. **STOP and wait for user direction**
>
> ...
>
> **Guardrails**
> - Do NOT create any artifacts yet - just show the instructions
> - Do NOT advance beyond showing the first artifact template
> - If the name is invalid (not kebab-case), ask for a valid name
> - If a change with that name already exists, suggest continuing that change instead
> - Pass --schema if using a non-default workflow

- **File**: `src/core/templates/workflows/new-change.ts`
- **Lines**: 133, 144-149 (command body — same content)

## The Interception

### Trigger
Always-on within `new-change` skill invocations. The trigger is the moment the agent has completed steps 1-5 (gathered intent, determined schema, created the directory, shown status, fetched first-artifact instructions) and the natural next action would be to *start filling in* the proposal template the CLI just emitted.

### Redirect
Forward momentum is redirected to a complete halt. The agent:
1. Shows the change name and location.
2. Shows the schema and its artifact sequence.
3. Shows the first artifact's template (read-only, not filled in).
4. Prompts the user with "Ready to create the first artifact? Just describe what this change is about and I'll draft it."
5. Stops.

The redirect leaves the user in control of *content authorship* even after they've authorized *change creation*.

### Mechanism
Three-layer prompt mechanism:
1. *Bare STOP step* (line 59): step 6 in the procedural list is just `STOP and wait for user direction` — explicitly numbered as a step, not a footnote.
2. *Double negative imperative* (lines 71-72): `Do NOT create any artifacts yet - just show the instructions` and `Do NOT advance beyond showing the first artifact template` — two phrasings of the same rule, catching slightly different evasion paths.
3. *Existence-check carve-out* (line 74): `If a change with that name already exists, suggest continuing that change instead` — names a specific case where the agent should NOT proceed at all and redirects to `continue-change` instead.

The double-negative phrasing is the most specific element: `Do NOT create any artifacts yet - just show the instructions` and `Do NOT advance beyond showing the first artifact template` overlap semantically but each catches a slightly different evasion. The first catches "create artifact = bad," the second catches "advance beyond showing = bad." Together they close the gap where an agent might think "I'm not 'creating' an artifact, I'm just 'showing what it would look like' with content."

## Failure Mode Analysis

### What Goes Wrong Without This
The agent runs `openspec new change "<name>"`, sees the proposal template, and — wanting to "be helpful" — fills in the template based on the user's original description. The user gets a draft proposal they didn't ask for, possibly with framing they would have steered differently. The user's authorial role is reduced to "review and edit" rather than "direct and author."

This is a more subtle failure than `stop-after-one-artifact` because the agent technically *only created one artifact* (the proposal). The distinction is: `new-change` is supposed to *not even start* the first artifact. Its job is scaffolding, not authoring.

### How Common Is This Failure
Common enough that the framework ships `new-change` as a separate skill from `propose` (which does fill in the proposal). The bifurcation is the strongest evidence: if agents reliably stopped at step 5 in propose without explicit step 6, there'd be no need for a separate skill.

The `propose` skill, by contrast, says (line 35): `**IMPORTANT**: Do NOT proceed without understanding what the user wants to build` — i.e., propose is *required* to understand intent before drafting. `new-change` is required to stop *even if it understands intent*.

### Model Specificity
Universal in instruction-tuned models. The "complete the implied next step" reward is universal; the question is only how strongly it fires. OpenSpec's choice to add an explicit numbered STOP step (rather than a guardrail-only rule) suggests guardrail-only was insufficient.

## Layering

### Layer Depth
First-order interception against premature drafting. Layered with the existence-check carve-out (a meta-rule about *when* the skill should not even reach step 5).

### Related Interceptions
- `open-spec--behavioral-guardrail--stop-after-one-artifact` — sibling rule in `continue-change.ts` enforcing per-artifact pacing
- `open-spec--priority-override--user-selection-authority` — same authority pattern (user directs)

### Guards Pattern
Guards the *scaffold-then-handoff* pattern. `new-change` is meant to be a deliberately incomplete scaffolding step that hands authorship back to the user.

### Based On Assumption
- Users invoking `new-change` (vs. `propose`) have explicitly chosen the slow path and want author control
- Schema/template inspection is valuable in itself; not every CLI call needs to produce content
- LLMs over-attribute intent to brief user descriptions, leading to misframed proposals when they auto-draft

## Effectiveness

### Evidence of Effectiveness
- Skill bifurcation between `new-change` (STOP at 5) and `propose` (loop until done) is itself the strongest design signal.
- Two separate negative imperatives in the Guardrails section, attacking the same rule from slightly different angles.
- The numbered "STOP and wait for user direction" step *is* a procedural step, not a footnote — elevating it to first-class status in the workflow.

### Potential Weaknesses
- The output prompt suggests "Just describe what this change is about and I'll draft it" — which sets up the *next* turn to be a draft. Some users will skip the new-change/continue-change distinction and use new-change as a launch pad to immediate drafting, partially undermining the slow-path value.
- Agents could partially comply by *thinking* through the proposal content during the stopped turn, then dumping the prepared draft on the next user-message arrival — the rule shapes the turn boundary, not the agent's reasoning.
- No structural enforcement: the rule is prompt-text only.

### Comparable Approaches
- **BMAD**: `bmad--behavioral-guardrail--never-execute-menu-items-automatically.md` — same anti-anticipation instinct in a different domain (menu navigation).
- **Spec Kit**: `/specify` is a one-shot drafting command with no STOP-equivalent — Spec Kit prefers fast forward motion. The contrast highlights OpenSpec's slower-pacing default.
- **Claude Code**: ExitPlanMode is the structural equivalent (mandatory stop at end of plan mode); OpenSpec achieves the same pacing via prompt only.
