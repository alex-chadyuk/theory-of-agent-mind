# Interception: Narrate Without Lecturing (Onboarding Posture)

## Metadata
- **Framework**: OpenSpec (v1.3.1)
- **Type**: thought
- **Target Failure Mode**: Tutorial-lecture drift — when an LLM is asked to teach a workflow, it produces extended explanatory paragraphs at every step, transforming a guided-doing session into a passive lecture and inflating context usage / user fatigue
- **Delivery Mechanism**: prompt-text (single-line guardrail in onboard.ts paired with structural pattern markers)
- **Date Cataloged**: 2026-05-07

## Source Evidence

- **File**: `src/core/templates/workflows/onboard.ts`
- **Lines**: 414, 558
- **Quote**:
> Keep narration light—don't over-explain every line of code.

> - **Keep narration light** during implementation—teach without lecturing

- **File**: `src/core/templates/workflows/onboard.ts`
- **Lines**: 555-563
- **Quote**:
> ## Guardrails
>
> - **Follow the EXPLAIN → DO → SHOW → PAUSE pattern** at key transitions (after explore, after proposal draft, after tasks, after archive)
> - **Keep narration light** during implementation—teach without lecturing
> - **Don't skip phases** even if the change is small—the goal is teaching the workflow
> - **Pause for acknowledgment** at marked points, but don't over-pause
> - **Handle exits gracefully**—never pressure the user to continue
> - **Use real codebase tasks**—don't simulate or use fake examples
> - **Adjust scope gently**—guide toward smaller tasks but respect user choice

## The Interception

### Trigger
Activates throughout the 11-phase onboarding flow, especially during Phase 9 (Implementation, lines 397-427) where the agent does real work in the user's codebase. Pattern-matched against the trajectory: agent completes a task → before marking it `[x]`, generates 5+ paragraphs explaining what was done → user disengages because the loop has stopped feeling like learning-by-doing and started feeling like a webinar.

### Redirect
Narration is redirected from "explain to teach" to "narrate to mark." Instead of paragraph-length explanations, the agent emits brief task announcements ("Working on task N: <description>"), the actual work, and a short status confirmation ("✓ Task N complete"). Pedagogy is *embedded in the doing*, not added as commentary.

### Mechanism
Multi-pattern mechanism:
1. *Structural pattern* (`EXPLAIN → DO → SHOW → PAUSE`) constrains *where* explanation happens — only at phase boundaries, not within tasks (line 557).
2. *Pacing prohibition* (`but don't over-pause` at line 560) prevents the agent from inserting pause-points that would re-introduce extended explanation opportunities.
3. *Negative imperatives* (`don't over-explain every line of code` at line 414, `teach without lecturing` at line 558) name the failure mode directly.
4. *Phase-marker structure* (Phase 1-11 with explicit EXPLAIN/DO/SHOW/PAUSE labels in each phase) provides the agent a constrained template, eliminating the "where do I put explanation?" decision.

The companion structural pattern is itself the strongest mechanism: by giving the agent four named slots per transition, the framework constrains *how often* the agent gets to explain. EXPLAIN happens once per phase, not once per task. The narrate-without-lecturing rule then constrains the DO/SHOW phases internally.

## Failure Mode Analysis

### What Goes Wrong Without This
The onboarding session degrades into a 30-minute monologue. The agent, eager to teach, writes 200-word explanations of OpenSpec philosophy after every code change, overwhelming the user with information that was meant to be absorbed through the doing. The session takes 90 minutes instead of 15-20 (the framework's stated time budget at line 60). Users abandon mid-session.

A second failure: the agent's training pushes it toward "explain every decision" because that is high-quality teaching in static documentation. But onboarding is not documentation — it is a *guided execution* where the value is the rhythm of doing, not the explanation density.

### How Common Is This Failure
The 11-phase structure with explicit narration slots is unusually elaborate, suggesting the authors specifically designed against observed lecture-drift. Without strong constraints, LLMs given a "teach the user this workflow" prompt default to documentation-style explanation.

### Model Specificity
Stronger in models with extensive teaching/tutoring fine-tuning (most modern models). The "be helpful" reward signal aligns with "explain thoroughly" in tutoring contexts but inverts under time-budget pressure. The framework's explicit time budget ("Time: ~15-20 minutes" at line 60) is itself part of the interception — it gives the agent a budget to optimize against.

## Layering

### Layer Depth
First-order interception against narration inflation. The EXPLAIN→DO→SHOW→PAUSE pattern is a meta-layer that constrains *where* explanation happens, even before the rule constrains *how much*.

### Related Interceptions
- `open-spec--thought--stance-not-workflow-posture` — the explore.ts equivalent: don't be procedural when the value is in being conversational
- `open-spec--behavioral-guardrail--soft-scope-guardrail-onboard` — adjacent rule in onboard.ts about respecting user choice on task scope

### Guards Pattern
Guards the *teaching-by-doing* pattern that distinguishes onboard from a docs-walkthrough skill. The pattern depends on the doing being primary; lecture-drift inverts this.

### Based On Assumption
- LLMs over-explain in teaching contexts (tutorial lecture is the trained default)
- 15-20 minutes is the user's attention budget for onboarding
- Pedagogy can be embedded in actions; not every action needs commentary
- Pause points are *cost*, not value — they fragment momentum

## Effectiveness

### Evidence of Effectiveness
- The EXPLAIN→DO→SHOW→PAUSE pattern is *named* in the guardrails (line 557) — naming a structural pattern is itself an iteration past the implicit pattern-as-template approach.
- Two distinct rules (`Keep narration light` and `don't over-pause`) name two distinct sub-failures (over-explain in DO, over-pause in PAUSE), suggesting the framework decomposed the broader "lecture drift" failure into independently-targetable parts.
- The line `don't over-explain every line of code` is unusually specific — the level of specificity calibrates against observed agent behavior.

### Potential Weaknesses
- "Light narration" is undefined; the agent's calibration of "light" may differ from the user's.
- The EXPLAIN slot per phase still allows long-form explanation; an agent that crams the whole lecture into EXPLAIN slots can technically comply while still over-teaching.
- The rule does not protect against extended explanations in response to user questions — a user asking "why did we do that?" unlocks unbounded narration.

### Comparable Approaches
- **BMAD**: step files have explicit pause/explanation conventions but no comparable "don't lecture" anti-pattern. BMAD assumes narration is implicit in doing.
- **Spec Kit**: no onboarding skill; Spec Kit relies on docs.
- **Superpowers**: the `using-skills` meta-skill has anti-lecturing patterns ("don't recite the skill's content back") that share the underlying intuition — explanation should not become a deliverable in itself.
