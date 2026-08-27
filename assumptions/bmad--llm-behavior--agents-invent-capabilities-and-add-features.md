# Assumption: Agents Will Invent Capabilities and Add Unrequested Features

## Metadata
- **Framework**: BMAD-METHOD
- **Category**: llm-behavior
- **Explicitness**: explicit
- **Strength**: hard-requirement
- **Date Extracted**: 2026-03-31

## Source Evidence

### Primary Source
- **File**: src/bmm-skills/4-implementation/bmad-agent-dev/SKILL.md
- **Lines**: 64
- **Quote**:
> **CRITICAL Handling:** When user responds with a code, line number or skill, invoke the corresponding skill by its exact registered name from the Capabilities table. DO NOT invent capabilities on the fly.

### Supporting Evidence
- **File**: src/bmm-skills/4-implementation/bmad-dev-story/workflow.md, Lines 288
> <critical>NEVER implement anything not mapped to a specific task/subtask in the story file</critical>

- **File**: src/bmm-skills/4-implementation/bmad-dev-story/workflow.md, Lines 314
> <action>Confirm implementation matches EXACTLY what the task/subtask specifies - no extra features</action>

- **File**: src/bmm-skills/4-implementation/bmad-create-story/workflow.md, Lines 8
> COMMON LLM MISTAKES TO PREVENT: reinventing wheels, wrong libraries, wrong file locations, breaking regressions

- **File**: src/bmm-skills/4-implementation/bmad-quick-dev/step-02-plan.md, Lines 18
> If intent gaps exist, do not fantasize, do not leave open questions, HALT and ask the human.

## The Assumption

BMAD assumes that LLMs have a tendency to invent capabilities that do not exist, add features beyond what was specified, use wrong libraries, and "fantasize" about implementation details rather than admitting uncertainty. This manifests in three specific failure modes: (1) inventing menu capabilities that are not in the registered skill table, (2) implementing code features not mapped to story tasks, and (3) filling knowledge gaps with fabricated details rather than asking the user. The "DO NOT invent capabilities on the fly" instruction directly addresses observed agent hallucination of tool capabilities.

## Why This Is an Assumption

This is based on known LLM hallucination tendencies, but the specific manifestation -- inventing menu capabilities, adding unrequested features to code, using wrong libraries -- reflects framework-specific observations. The opposite assumption would be that LLMs can be trusted to stay within defined boundaries without explicit anti-invention instructions, and that their tendency is toward under-delivery rather than over-delivery. Some frameworks assume agents err on the side of doing too little, not too much.

## Implications

The framework builds multiple containment structures: capability tables in agent SKILL.md files serve as explicit boundaries, story file task lists serve as implementation scope boundaries, and "do not fantasize" instructions serve as knowledge boundaries. Each agent is given an explicit capabilities table and told to invoke skills "by its exact registered name" -- not by inferred function. The create-story workflow creates "DEV AGENT GUARDRAILS" specifically to prevent the dev agent from reinventing wheels or using wrong libraries. This creates a defense-in-depth architecture against scope creep by the agent itself.

## Dependencies and Conflicts

### Depends On
- Agents actually respond to anti-invention instructions
- Capability tables effectively constrain agent behavior
- "Do not fantasize" instructions prevent hallucinated details

### Conflicts With
- Frameworks that encourage agent initiative and creative problem-solving
- Autonomous agent architectures that value proactive feature addition

### Related Patterns
- Capability tables as explicit scope boundaries
- Story file tasks as implementation scope boundaries
- "DEV AGENT GUARDRAILS" in create-story output
- "Exact registered name" invocation requirement

### Related Interceptions
- "DO NOT invent capabilities on the fly" as anti-hallucination interception
- "NEVER implement anything not mapped to a specific task/subtask" as scope interception
- "do not fantasize, HALT and ask the human" as anti-fabrication interception

### Theory Linkage
- LLM hallucination as the creative counterpart of semantic clustering
- Scope boundaries as containment for unbounded generation
