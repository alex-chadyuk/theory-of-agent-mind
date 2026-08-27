# Interception: Do Not Execute Menu Items Automatically

## Metadata
- **Framework**: BMAD-METHOD
- **Type**: behavioral-guardrail
- **Target Failure Mode**: LLM autonomously triggering actions without human selection
- **Delivery Mechanism**: prompt-text
- **Date Cataloged**: 2026-03-31

## Source Evidence

- **File**: src/bmm-skills/4-implementation/bmad-agent-dev/SKILL.md
- **Lines**: 63-64
- **Quote**:
> **STOP and WAIT for user input** -- Do NOT execute menu items automatically. Accept number, menu code, or fuzzy command match.
> **CRITICAL Handling:** When user responds with a code, line number or skill, invoke the corresponding skill by its exact registered name from the Capabilities table. DO NOT invent capabilities on the fly.

- **File**: src/bmm-skills/4-implementation/bmad-agent-sm/SKILL.md
- **Lines**: 53-55
- **Quote**:
> **STOP and WAIT for user input** -- Do NOT execute menu items automatically. Accept number, menu code, or fuzzy command match.
> **CRITICAL Handling:** When user responds with a code, line number or skill, invoke the corresponding skill by its exact registered name from the Capabilities table. DO NOT invent capabilities on the fly.

This pattern appears in every agent SKILL.md file (at least 12 agents).

## The Interception

### Trigger
Agent activation. After greeting the user and presenting the capabilities menu, before any workflow is invoked.

### Redirect
Instead of proactively launching what it deems the most likely workflow, the LLM must STOP, present options, and wait for explicit human selection. It must also invoke capabilities by their exact registered name, never inventing new ones.

### Mechanism
Dual constraint: (1) STOP and WAIT prohibition against autonomous action, (2) "DO NOT invent capabilities on the fly" prohibition against hallucinating available actions. The menu system creates a bounded action space where the LLM can only invoke pre-registered skills.

## Failure Mode Analysis

### What Goes Wrong Without This
LLMs with tool-calling capabilities will proactively invoke actions they predict the user wants. This creates two problems: (1) the wrong workflow is launched, wasting context and confusing state, (2) the LLM halluccinates capabilities that don't exist (e.g., inventing a "debug" skill when none is registered).

### How Common Is This Failure
Frequent. Agent-mode LLMs are trained to be proactive and will often launch actions before being asked. Capability hallucination is also common when models have broad training data about what "should" be available.

### Model Specificity
Particularly problematic for tool-using models (Claude with tools, GPT-4 with function calling) that are trained to be proactive about tool invocation.

## Layering

### Layer Depth
First-order interception at the agent persona level.

### Related Interceptions
- HALT conditions in workflows enforce similar wait-for-human behavior at step transitions
- Menu systems with explicit user selection provide structural enforcement
- Checkpoint gates throughout workflows maintain human control

### Guards Pattern
Guards the human-in-the-loop pattern -- ensuring the human controls workflow selection and the LLM operates within a bounded capability space.

### Based On Assumption
LLMs will attempt to be maximally helpful by anticipating user intent, but this proactivity in agent contexts leads to wasted context and incorrect workflow selection.

## Effectiveness

### Evidence of Effectiveness
The universal application across all 12+ agent personas suggests this was identified as a critical control point. The "DO NOT invent capabilities on the fly" addition addresses a second-order failure discovered after the basic STOP-and-WAIT rule was insufficient.

### Potential Weaknesses
An LLM may technically wait but prime the user heavily toward one option through biased presentation. The "fuzzy command match" permission creates ambiguity about how loosely to interpret user input.

### Comparable Approaches
Get-Shit-Done does not use persona-based agents with menu systems. Superpowers does not have explicit menu-wait interceptions. This is specific to BMAD's persona-agent architecture.
