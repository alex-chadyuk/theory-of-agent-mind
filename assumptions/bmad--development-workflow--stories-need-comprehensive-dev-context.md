# Assumption: Stories Must Contain Comprehensive Developer Context to Prevent LLM Mistakes

## Metadata
- **Framework**: BMAD-METHOD
- **Category**: development-workflow
- **Explicitness**: explicit
- **Strength**: hard-requirement
- **Date Extracted**: 2026-03-31

## Source Evidence

### Primary Source
- **File**: src/bmm-skills/4-implementation/bmad-create-story/workflow.md
- **Lines**: 6-10
- **Quote**:
> - Your purpose is NOT to copy from epics - it's to create a comprehensive, optimized story file that gives the DEV agent EVERYTHING needed for flawless implementation
> - COMMON LLM MISTAKES TO PREVENT: reinventing wheels, wrong libraries, wrong file locations, breaking regressions, ignoring UX, vague implementations, lying about completion, not learning from past work
> - EXHAUSTIVE ANALYSIS REQUIRED: You must thoroughly analyze ALL artifacts to extract critical context - do NOT be lazy or skim!

### Supporting Evidence
- **File**: src/bmm-skills/4-implementation/bmad-create-story/workflow.md, Lines 229-244
> **PREVIOUS STORY INTELLIGENCE:** - Dev notes and learnings from previous story - Review feedback and corrections needed - Files that were created/modified and their patterns - Testing approaches that worked/didn't work - Problems encountered and solutions found - Code patterns established

- **File**: src/bmm-skills/4-implementation/bmad-create-story/workflow.md, Lines 271-278
> <action>For each critical technology, research latest stable version and key changes:
>   - Latest API documentation and breaking changes
>   - Security vulnerabilities or updates
>   - Performance improvements or deprecations
>   - Best practices for current version

- **File**: src/bmm-skills/4-implementation/bmad-create-story/workflow.md, Lines 251-267
> **CRITICAL ARCHITECTURE EXTRACTION:** ... Technical Stack ... Code Structure ... API Patterns ... Database Schemas ... Security Requirements ... Performance Requirements ... Testing Standards

## The Assumption

BMAD assumes that a user story cannot simply be an epic's acceptance criteria copied into a task list. Instead, stories must be comprehensive implementation guides that include: architecture extraction, previous story learnings, git intelligence, web research on latest library versions, file structure requirements, testing requirements, and dev agent guardrails. The create-story workflow is the most labor-intensive skill in the framework, performing "EXHAUSTIVE ANALYSIS" across all project artifacts. This assumes the dev agent cannot be trusted to discover context independently and needs everything pre-loaded.

## Why This Is an Assumption

This assumes the dev agent will make specific LLM mistakes (wrong libraries, wrong file locations, reinventing wheels) unless proactively prevented by embedding context in the story file. The opposite assumption would be that dev agents can explore the codebase, discover conventions, and make appropriate decisions independently. A framework making that assumption would use minimal stories (acceptance criteria only) and trust the agent to gather its own implementation context. BMAD's "EXHAUSTIVE ANALYSIS" approach treats the story as a pre-chewed context bundle specifically designed to prevent LLM failure modes.

## Implications

Story creation is the framework's most expensive pre-implementation operation. It loads PRDs, architecture, UX designs, previous stories, git history, and even performs web research for latest library versions. Each story becomes a standalone document with embedded guardrails, making it self-contained but also large. The phrase "this is the most important function in the entire development process" positions story creation as more critical than implementation itself -- the implementation is treated as deterministic execution of a well-specified story, while story creation is the intelligence-gathering phase where mistakes are prevented.

## Dependencies and Conflicts

### Depends On
- Comprehensive context genuinely prevents LLM implementation mistakes
- Story creation agents can effectively synthesize multiple artifacts
- Previous story learnings are available and relevant
- Web research for library versions is accurate and timely

### Conflicts With
- Minimal story approaches (acceptance criteria only)
- Trust in agent's independent codebase exploration
- Lean documentation philosophies

### Related Patterns
- EXHAUSTIVE ANALYSIS across all project artifacts
- Previous Story Intelligence extraction
- Git Intelligence integration
- Web research for latest technical specifics
- DEV AGENT GUARDRAILS section

### Related Interceptions
- Story file as pre-loaded context bundle
- Guardrails section as anti-mistake interception
- "Do NOT be lazy or skim" as thoroughness interception

### Theory Linkage
- Prevention at story creation is cheaper than correction during implementation
- LLM dev agents cannot reliably discover context from codebase alone
