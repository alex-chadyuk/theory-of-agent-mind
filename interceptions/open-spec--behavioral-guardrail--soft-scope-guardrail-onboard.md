# Interception: Soft Scope Guardrail (Onboarding Task Sizing)

## Metadata
- **Framework**: OpenSpec (v1.3.1)
- **Type**: behavioral-guardrail
- **Target Failure Mode**: Onboarding-time-blowout — when the user picks an over-scoped task for their first OpenSpec run-through, the tutorial degrades from a 15-20 minute orientation into a multi-hour implementation effort, breaking the teaching frame and causing user abandonment
- **Delivery Mechanism**: prompt-text (a deliberately *soft* guardrail with explicit override clause)
- **Date Cataloged**: 2026-05-07

## Source Evidence

- **File**: `src/core/templates/workflows/onboard.ts`
- **Lines**: 122-138
- **Quote**:
> ### Scope Guardrail
>
> If the user picks or describes something too large (major feature, multi-day work):
>
> ```
> That's a valuable task, but it's probably larger than ideal for your first OpenSpec run-through.
>
> For learning the workflow, smaller is better—it lets you see the full cycle without getting stuck in implementation details.
>
> **Options:**
> 1. **Slice it smaller** - What's the smallest useful piece of [their task]? Maybe just [specific slice]?
> 2. **Pick something else** - One of the other suggestions, or a different small task?
> 3. **Do it anyway** - If you really want to tackle this, we can. Just know it'll take longer.
>
> What would you prefer?
> ```
>
> Let the user override if they insist—this is a soft guardrail.

- **File**: `src/core/templates/workflows/onboard.ts`
- **Lines**: 563
- **Quote**:
> - **Adjust scope gently**—guide toward smaller tasks but respect user choice

## The Interception

### Trigger
Pattern-matched in onboard's Phase 2 (Task Selection). Activates when the user describes a task the agent classifies as "major feature" or "multi-day work." The classification is judgment-based — the framework provides no explicit rubric — so the trigger relies on agent-side scope estimation.

### Redirect
The over-scoped task selection is redirected through a *negotiation channel* with three named options:
1. **Slice it smaller** — keep the user's domain interest but reduce surface area.
2. **Pick something else** — pivot entirely.
3. **Do it anyway** — proceed at full scope with explicit acknowledgment of cost.

Option 3 is the distinctive design choice: the rule explicitly preserves the user's authority to override. This is not a *block* but a *re-prompt*.

### Mechanism
The mechanism is structurally distinct from other OpenSpec guardrails: it is *deliberately soft*. The prompt explicitly classifies it as "a soft guardrail" (line 138) and instructs `Let the user override if they insist`.

Multi-layer delivery:
1. *Trigger condition* (line 124): `If the user picks or describes something too large (major feature, multi-day work)` — names the scope-class that triggers the redirect.
2. *Scripted reframe* (lines 126-136): provides the agent ready phrasing that explains the *teaching cost* of large scope without judging the task's value.
3. *Three-option menu* (lines 130-134): structures the user's response space.
4. *Override clause* (line 138): names the rule's softness explicitly.
5. *Companion guardrail* (line 563 in Guardrails section): `**Adjust scope gently**—guide toward smaller tasks but respect user choice` — restates the soft posture.

The "soft" classification matters as a meta-instruction: the agent must understand this rule is *suggestive* rather than *binding*, and must not escalate into refusal if the user picks Option 3. Most LLM rules default toward enforcement; this one explicitly carves out user override as a respected response.

## Failure Mode Analysis

### What Goes Wrong Without This
Two failure paths:

1. *No guardrail at all* — the user says "I'd like to add OAuth integration to this Express app." The agent runs through the OpenSpec tutorial flow, hits real OAuth complexity by Phase 9 (Implementation), and the tutorial extends to 90+ minutes. The user abandons before reaching Phase 11 (Recap). They walk away without having seen the workflow's archive step.

2. *Hard guardrail (refuse over-scoped tasks)* — the user, having identified a real piece of work they want help with, finds the agent declining to proceed. The agent's "respect for the tutorial frame" reads as paternalism. The user disengages from OpenSpec entirely as too prescriptive.

The soft guardrail navigates between these by *informing without blocking*. The user is told the trade-off and given choice.

### How Common Is This Failure
The 11-phase tutorial structure with named time budget (`Time: ~15-20 minutes`, line 60) suggests the framework cares about completion-rate metrics. Over-scoped task selection is the dominant abandonment cause in workflow tutorials.

### Model Specificity
Stronger in models with strong "respect user autonomy" RLHF — these models would be uncomfortable with hard refusal of an over-scoped task. The soft-guardrail design fits these models' calibration better than a hard rule.

## Layering

### Layer Depth
First-order interception with an unusual meta-property: the rule includes its own override clause, making it self-aware about its softness. This is meta-interception by design — the rule constrains itself.

### Related Interceptions
- `open-spec--thought--narrate-without-lecturing` — companion onboarding posture rule
- `open-spec--priority-override--user-selection-authority` — broader user-as-authority pattern

### Guards Pattern
Guards the *teaching-by-doing* pattern's time budget. Without it, the tutorial's promise (15-20 minutes) breaks.

### Based On Assumption
- The user's scope-judgment may be off, but the user's autonomy is paramount
- Soft constraints with explicit override produce better outcomes than hard rules in tutorial contexts
- The teaching cost of large scope can be communicated; the user can then make an informed choice

## Effectiveness

### Evidence of Effectiveness
- The explicit *self-classification* as a soft guardrail is unusual — most frameworks don't differentiate between binding and suggestive rules. This suggests deliberate calibration against the failure mode of over-rigid agents.
- The three-option menu provides a constrained but non-coercive response space.
- The companion line in the Guardrails section ("Adjust scope gently—guide toward smaller tasks but respect user choice") reinforces the soft posture in the action-rules summary.

### Potential Weaknesses
- Scope classification is judgment-based; the agent may misjudge "small task that looks big" or "big task that looks small."
- A user who consistently picks Option 3 (`Do it anyway`) trains the agent (via in-conversation context) to skip the warning, partially evading the rule.
- The rule does not have a fallback for the case where the user picks a too-small task that doesn't exercise the workflow meaningfully.
- "Soft" guardrail design depends on the LLM correctly weighting the override clause against the rule itself; some models default to over-applying rules even when given override permission.

### Comparable Approaches
- **BMAD**: HALT-driven micro-step files use *hard* guardrails — the contrast highlights OpenSpec's softer, more iterative posture.
- **Spec Kit**: `spec-kit--behavioral-guardrail--question-limit.md` is hard (cap on questions); OpenSpec's scope rule is soft (suggestion + override). The contrast positions OpenSpec further toward `graduated-autonomy` on the autonomy spectrum.
- **Claude Code**: hard floors and configurable ceilings — OpenSpec's soft guardrail is essentially "configurable ceiling without an enforced hard floor" applied to scope rather than autonomy.
- **GSD**: deviation-rule pattern is conceptually adjacent — both frameworks recognize that some constraints should bend under user judgment.
