# Interception: Just-In-Time Step File Loading as Attention Direction

## Metadata
- **Framework**: BMAD-METHOD
- **Type**: attention-director
- **Target Failure Mode**: Context window exhaustion and instruction dilution from loading all workflow steps simultaneously
- **Delivery Mechanism**: structural-constraint
- **Date Cataloged**: 2026-03-31

## Source Evidence

- **File**: src/bmm-skills/3-solutioning/bmad-check-implementation-readiness/workflow.md
- **Lines**: 11-12
- **Quote**:
> - **Micro-file Design**: Each step of the overall goal is a self contained instruction file that you will adhere too 1 file as directed at a time
> - **Just-In-Time Loading**: Only 1 current step file will be loaded and followed to completion - never load future step files until told to do so

- **File**: src/bmm-skills/4-implementation/bmad-quick-dev/workflow.md
- **Lines**: 37-39
- **Quote**:
> - **Micro-file Design**: Each step is self-contained and followed exactly
> - **Just-In-Time Loading**: Only load the current step file
> - **Sequential Enforcement**: Complete steps in order, no skipping

## The Interception

### Trigger
At every step transition in all BMAD workflows. Instead of having all instructions available simultaneously, the LLM loads one step file at a time.

### Redirect
The LLM's attention is focused entirely on the current step's instructions. Previous steps' instructions fade from attention (replaced in the context window), and future steps' instructions are invisible.

### Mechanism
Architectural constraint: workflows are decomposed into separate files (step-01.md, step-02.md, etc.) that must be loaded sequentially. Each step file is "self-contained" -- it includes all necessary instructions without requiring knowledge of other steps. The "Read fully and follow" directive at the end of each step points to exactly one next step.

## Failure Mode Analysis

### What Goes Wrong Without This
Loading all workflow instructions at once causes: (1) context window exhaustion -- a 10-step workflow with detailed instructions per step may exceed context limits, (2) instruction dilution -- the LLM's attention is spread across all steps rather than concentrated on the current one, (3) cross-step interference -- instructions from one step influence behavior in another step where they don't apply, (4) optimization shortcuts -- the LLM identifies shortcuts across steps and bypasses designed safeguards.

### How Common Is This Failure
Context exhaustion and instruction dilution are universal LLM problems. All multi-step workflows suffer from these issues when instructions are loaded monolithically.

### Model Specificity
All LLMs. Context window management is a universal constraint, though models with larger context windows are somewhat less affected.

## Layering

### Layer Depth
Architectural-level interception. This is not a prompt instruction but a structural design decision that shapes the entire execution environment.

### Related Interceptions
- "NEVER load multiple step files simultaneously" is the behavioral enforcement of this architectural constraint
- "NEVER create mental todo lists from future steps" closes the cognitive loophole
- Append-only document building maintains state across steps without requiring step re-loading
- Frontmatter state tracking persists progress across step transitions

### Guards Pattern
Guards the context management pattern -- the most fundamental architectural concern in agentic LLM systems.

### Based On Assumption
LLM attention degrades with instruction volume. Focused, minimal instructions produce better compliance than comprehensive, voluminous ones. The framework treats context window space as a scarce resource that must be allocated strategically.

## Effectiveness

### Evidence of Effectiveness
BMAD's entire architecture is built around this principle (22 workflows, 107+ step files). The extensive infrastructure (frontmatter state tracking, append-only building, sequential enforcement) represents significant design investment in supporting JIT loading, suggesting strong conviction in its effectiveness.

### Potential Weaknesses
JIT loading can create context discontinuity -- the LLM may lose important context from earlier steps that would inform current decisions. State tracking through frontmatter and append-only documents partially mitigates this but cannot fully replace continuous context.

### Comparable Approaches
Get-Shit-Done uses checkpoint gates that function similarly but without file-level separation. Superpowers does not use step-file architecture. BMAD's JIT step-file loading is architecturally unique among the analyzed frameworks.
