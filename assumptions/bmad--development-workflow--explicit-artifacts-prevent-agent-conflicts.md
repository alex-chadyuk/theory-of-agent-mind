# Assumption: Explicit Written Artifacts Prevent Agent Conflicts in Multi-Agent Systems

## Metadata
- **Framework**: BMAD-METHOD
- **Category**: development-workflow
- **Explicitness**: explicit
- **Strength**: hard-requirement
- **Date Extracted**: 2026-03-31

## Source Evidence

### Primary Source
- **File**: docs/explanation/why-solutioning-matters.md
- **Lines**: 12-21
- **Quote**:
> ```text
> Agent 1 implements Epic 1 using REST API
> Agent 2 implements Epic 2 using GraphQL
> Result: Inconsistent API design, integration nightmare
> ```
> When multiple agents implement different parts of a system without shared architectural guidance, they make independent technical decisions that may conflict.

### Supporting Evidence
- **File**: docs/explanation/why-solutioning-matters.md, Lines 42-50
> This prevents:
> - API style conflicts (REST vs GraphQL)
> - Database design inconsistencies
> - State management disagreements
> - Naming convention mismatches
> - Security approach variations

- **File**: src/bmm-skills/3-solutioning/bmad-generate-project-context/workflow.md, Lines 3-4
> **Goal:** Create a concise, optimized `project-context.md` file containing critical rules, patterns, and guidelines that AI agents must follow when implementing code. This file focuses on unobvious details that LLMs need to be reminded of.

- **File**: src/bmm-skills/4-implementation/bmad-create-story/workflow.md, Lines 7
> Your purpose is NOT to copy from epics -- it's to create a comprehensive, optimized story file that gives the DEV agent EVERYTHING needed for flawless implementation

## The Assumption

BMAD assumes that multiple agents working on the same codebase will make conflicting technical decisions unless they share explicit written artifacts (architecture documents, project-context.md, PRDs). The solutioning phase exists specifically to prevent this: "Make technical decisions explicit and documented so all agents implement consistently." The project-context.md is described as containing "critical rules, patterns, and guidelines that AI agents must follow" -- with the specific emphasis on "unobvious details that LLMs need to be reminded of." This is an inter-agent coordination mechanism based on shared written documentation.

## Why This Is an Assumption

This assumes that (1) agents cannot infer project conventions from code alone, (2) written artifacts are sufficient to prevent coordination failures, and (3) agents will actually follow architectural decisions documented in separate files. The opposite assumption would be that agents can discover and follow existing patterns by analyzing the codebase directly, making explicit artifacts unnecessary. Another opposite would be that no amount of documentation can prevent agent conflicts, and that coordination requires runtime mechanisms (shared memory, inter-agent communication) rather than static documents.

## Implications

The framework produces a substantial documentation set before any code is written: PRDs, architecture documents, epics, stories, project-context.md. Each document serves a coordination function: the architecture prevents technology conflicts, the PRD prevents requirement conflicts, the project-context.md prevents convention conflicts. The create-story workflow synthesizes all these artifacts into a single "comprehensive story file" that gives the dev agent "EVERYTHING needed for flawless implementation." This artifact-heavy approach trades documentation effort for implementation consistency.

## Dependencies and Conflicts

### Depends On
- Agents read and follow written architectural decisions
- Written artifacts are detailed enough to prevent conflicts
- Artifacts stay current as the project evolves
- Creating artifacts is worth the effort relative to the conflicts they prevent

### Conflicts With
- Convention-over-configuration approaches where agents infer patterns from code
- Runtime inter-agent coordination mechanisms
- Lean documentation philosophies

### Related Patterns
- Architecture document as technology decision arbiter
- project-context.md as convention enforcement document
- Story files as comprehensive implementation guides
- Artifact dependency chain across phases

### Related Interceptions
- Solutioning phase as mandatory pre-implementation gate for complex projects
- Implementation readiness check validating artifact completeness

### Theory Linkage
- Shared artifacts as coordination mechanism for stateless agents
- Documentation as the agent equivalent of team knowledge
