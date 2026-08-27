# Assumption: Just-In-Time Context Loading Prevents Context Pollution

## Metadata
- **Framework**: BMAD-METHOD
- **Category**: agent-capability
- **Explicitness**: explicit
- **Strength**: hard-requirement
- **Date Extracted**: 2026-03-31

## Source Evidence

### Primary Source
- **File**: src/bmm-skills/4-implementation/bmad-quick-dev/workflow.md
- **Lines**: 36-49
- **Quote**:
> This uses **step-file architecture** for disciplined execution:
> - **Micro-file Design**: Each step is self-contained and followed exactly
> - **Just-In-Time Loading**: Only load the current step file
> - **Sequential Enforcement**: Complete steps in order, no skipping

### Supporting Evidence
- **File**: src/bmm-skills/4-implementation/bmad-code-review/workflow.md, Lines 29-35
> - **NEVER** load multiple step files simultaneously
> - **ALWAYS** read entire step file before execution
> - **NEVER** skip steps or optimize the sequence

- **File**: src/bmm-skills/3-solutioning/bmad-check-implementation-readiness/workflow.md, Lines 9-12
> - **Micro-file Design**: Each step of the overall goal is a self contained instruction file that you will adhere too 1 file as directed at a time
> - **Just-In-Time Loading**: Only 1 current step file will be loaded and followed to completion - never load future step files until told to do so

- **File**: src/bmm-skills/3-solutioning/bmad-create-epics-and-stories/workflow.md, Lines 30-37
> - **NEVER** load multiple step files simultaneously
> - **NEVER** skip steps or optimize the sequence
> - **NEVER** create mental todo lists from future steps

## The Assumption

BMAD assumes that loading multiple step files simultaneously degrades LLM output quality through context pollution, and that restricting context to a single step file at a time (JIT loading) preserves instruction fidelity and execution quality. The framework treats this as a hard architectural principle enforced by emphatic NEVER rules across every workflow that uses step-file architecture.

## Why This Is an Assumption

This is a belief about LLM behavior under context load, not a proven engineering fact. The opposite assumption would be that LLMs can effectively process and follow multi-step instructions loaded simultaneously, and that having the full workflow visible allows the model to make better local decisions by understanding the global plan. Some frameworks (like simple system prompts with full instructions) operate successfully with all steps loaded at once. BMAD's position implies that LLMs lose instruction fidelity as context grows, which may be true for some models and context sizes but is not universally established.

## Implications

The entire BMAD architecture is built around step-file micro-architecture: workflows are decomposed into separate markdown files (step-01, step-02, etc.), each loaded only when the previous step completes. This creates a distinctive file-heavy project structure (107 step files across workflows). It also means the framework cannot take advantage of cross-step optimization -- the agent literally cannot see what comes next when executing a current step. The rule "NEVER create mental todo lists from future steps" explicitly prevents forward planning.

## Dependencies and Conflicts

### Depends On
- The LLM can reliably read, follow, and complete instructions from a single step file
- File I/O is fast enough that loading step files on-demand does not create meaningful latency
- State can be effectively transferred between steps via frontmatter and file-based variables

### Conflicts With
- Approaches that give agents full workflow visibility for better planning
- Prompt engineering techniques that benefit from full-context instruction sets

### Related Patterns
- Step-file micro-architecture (107 step files)
- Frontmatter-based state tracking between steps
- Sequential enforcement with no-skip rules

### Related Interceptions
- "NEVER load multiple step files simultaneously" -- structural interception against context pollution
- "NEVER create mental todo lists from future steps" -- cognitive interception against forward-looking behavior

### Theory Linkage
- Context window as scarce resource theory
- Instruction fidelity degrades with context volume
