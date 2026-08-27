# Interception: CSV Catalog as Workflow Navigation Attention Mechanism

## Metadata
- **Framework**: BMAD-METHOD
- **Type**: attention-director
- **Target Failure Mode**: LLM unable to navigate complex multi-phase workflow with 43+ skills
- **Delivery Mechanism**: structural-constraint
- **Date Cataloged**: 2026-03-31

## Source Evidence

- **File**: src/core-skills/bmad-help/SKILL.md
- **Lines**: 25-26
- **Quote**:
> - **Catalog**: `{project-root}/_bmad/_config/bmad-help.csv` -- assembled manifest of all installed module skills

- **File**: src/core-skills/bmad-help/SKILL.md
- **Lines**: 33-49
- **Quote**:
> The catalog uses this format:
> ```
> module,skill,display-name,menu-code,description,action,args,phase,after,before,required,output-location,outputs
> ```
> **Phases** determine the high-level flow:
> - `anytime` -- available regardless of workflow state
> - Numbered phases (`1-analysis`, `2-planning`, etc.) flow in order; naming varies by module
> **Dependencies** determine ordering within and across phases:
> - `after` -- skills that should ideally complete before this one
> - `before` -- skills that should run after this one
> **Completion detection**:
> - Search resolved output paths for `outputs` patterns
> - Fuzzy-match found files to catalog rows

## The Interception

### Trigger
When the user asks for help, asks what to do next, or when the bmad-help skill is invoked. Also used implicitly during party-mode (agent-manifest.csv) for agent selection.

### Redirect
Instead of the LLM guessing what workflows are available or what should happen next, it reads a structured CSV manifest that encodes the complete workflow graph: phases, dependencies, required gates, and completion detection patterns.

### Mechanism
A CSV file serves as a machine-readable workflow catalog that the LLM reads to understand: (1) what skills exist, (2) what phase each belongs to, (3) what dependencies exist between skills, (4) which are required vs optional, (5) what output files indicate completion. The LLM uses artifact scanning (checking for output files) to detect completion state, then recommends the next appropriate skill based on the dependency graph.

## Failure Mode Analysis

### What Goes Wrong Without This
With 43+ skills across 4 lifecycle phases, an LLM would need to hallucinate the workflow graph from its training data. This produces: incorrect skill recommendations, missed required steps, suggested skills that don't exist, and no awareness of completion state.

### How Common Is This Failure
Would be universal without this mechanism. No LLM can reliably navigate a 43-skill workflow from training data alone.

### Model Specificity
All LLMs. This is a knowledge gap, not a reasoning failure.

## Layering

### Layer Depth
First-order attention director that enables the entire workflow navigation system.

### Related Interceptions
- Agent capabilities tables in SKILL.md files provide local navigation within a persona
- Artifact scanning for completion detection provides state awareness
- Phase ordering provides high-level workflow structure

### Guards Pattern
Guards the workflow navigation pattern -- ensuring the LLM can guide users through the correct sequence of a complex multi-phase development lifecycle.

### Based On Assumption
No LLM can reliably remember or infer the complete dependency graph of a 43-skill framework. External structured data (CSV) is required to provide this knowledge at runtime.

## Effectiveness

### Evidence of Effectiveness
The CSV format is an excellent choice for LLM consumption -- it is structured, compact, and well-represented in training data. The completion detection via artifact scanning provides empirical state awareness rather than relying on the LLM's memory of what has been done.

### Potential Weaknesses
CSV parsing may be unreliable for edge cases (escaped commas, multiline fields). The "fuzzy-match" for completion detection introduces ambiguity. If the CSV catalog is out of date relative to installed skills, the help system will provide incorrect guidance.

### Comparable Approaches
Get-Shit-Done does not use a centralized skill catalog. Superpowers uses TodoWrite for tracking. BMAD's CSV catalog approach is architecturally unique -- it treats workflow navigation as a structured data problem rather than a natural language reasoning problem.
