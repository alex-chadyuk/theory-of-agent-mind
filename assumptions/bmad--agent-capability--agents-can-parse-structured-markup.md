# Assumption: Agents Can Reliably Parse and Execute Structured XML-Like Markup

## Metadata
- **Framework**: BMAD-METHOD
- **Category**: agent-capability
- **Explicitness**: implicit-structural
- **Strength**: hard-requirement
- **Date Extracted**: 2026-03-31

## Source Evidence

### Primary Source
- **File**: src/bmm-skills/4-implementation/bmad-dev-story/workflow.md
- **Lines**: 41-51
- **Quote**:
> <workflow>
>   <critical>Execute ALL steps in exact order; do NOT skip steps</critical>
>   <step n="1" goal="Find next ready story and load it" tag="sprint-status">
>     <check if="{{story_path}} is provided">
>       <action>Use {{story_path}} directly</action>
>       <action>Read COMPLETE story file</action>

### Supporting Evidence
- **File**: src/bmm-skills/4-implementation/bmad-dev-story/workflow.md, Lines 54-58
> <check if="{{story_path}} is provided">
>   <action>Use {{story_path}} directly</action>
>   <goto anchor="task_check" />
> </check>

- **File**: src/bmm-skills/4-implementation/bmad-sprint-planning/workflow.md, Lines 63-84
> <workflow>
> <step n="1" goal="Parse epic files and extract all work items">
> <action>Load {project_context} for project-wide patterns</action>

- **File**: src/bmm-skills/4-implementation/bmad-correct-course/workflow.md, Lines 75-94
> <step n="1" goal="Initialize Change Navigation">
>   <action>Confirm change trigger and gather user description</action>
>   <action if="change trigger is unclear">HALT: "Cannot navigate change..."</action>

## The Assumption

BMAD assumes that LLMs can reliably parse and follow custom XML-like markup with semantic elements (`<workflow>`, `<step>`, `<check>`, `<action>`, `<goto>`, `<critical>`, `<anchor>`, `<template-output>`), including conditional logic (`<check if="...">`, `<action if="...">`), goto control flow (`<goto step="5">`, `<goto anchor="task_check" />`), and variable interpolation (`{{story_path}}`, `{implementation_artifacts}`). This is a custom DSL embedded in markdown that agents must interpret as procedural instructions.

## Why This Is an Assumption

There is no standard that guarantees LLMs can execute custom XML DSLs as procedural programs. The opposite assumption would be that agents should receive instructions in natural language prose or in a well-known programming language, rather than a custom markup that has no formal parser. Frameworks making the opposite assumption use plain numbered steps in markdown, or actual executable code (Python, JavaScript) for workflow logic. BMAD's XML-like DSL relies on the LLM's ability to infer execution semantics from tag names and attribute conventions that are never formally defined.

## Implications

The framework uses this custom markup extensively across its most critical workflows (dev-story, sprint-planning, correct-course, create-story). The markup includes control flow features (goto, conditional checks, anchors) that would be complex even in a real programming language. If an LLM misinterprets a `<goto>` or a `<check if>` condition, it could skip steps, execute the wrong branch, or loop incorrectly. The framework mitigates this risk with redundant natural language instructions alongside the markup, but the structural reliance on XML-like control flow is deeply embedded.

## Dependencies and Conflicts

### Depends On
- LLMs can infer execution semantics from XML-like tag names
- The model treats `<step>`, `<check>`, `<action>` as procedural instructions
- Variable interpolation (`{{var}}`) is understood as runtime substitution
- Conditional attributes (`if="condition"`) are evaluated as boolean gates

### Conflicts With
- Frameworks that use only natural language instructions
- Approaches that use executable code for workflow logic
- Environments where LLM XML parsing is unreliable

### Related Patterns
- Workflow XML DSL with step/check/action/goto elements
- Variable interpolation via double-brace and single-brace syntax
- Conditional action execution via if-attributes

### Related Interceptions
- Redundant natural language rules alongside XML markup as safety net
- `<critical>` tags for high-priority instructions that must not be missed

### Theory Linkage
- Structured markup may aid instruction following by providing clear semantic boundaries
