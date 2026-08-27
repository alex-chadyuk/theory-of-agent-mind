# Interception: Artifact Pipeline Precedence

## Metadata
- **Framework**: get-shit-done
- **Type**: priority-override
- **Target Failure Mode**: Agent ignores user decisions or requirements when executing plans
- **Delivery Mechanism**: structural-constraint
- **Date Cataloged**: 2026-03-29

## Source Evidence

- **File**: agents/gsd-executor.md
- **Lines**: 68-69
- **Quote**:
> If plan references CONTEXT.md: Honor user's vision throughout execution.

### Supporting Evidence
- **File**: get-shit-done/references/questioning.md, lines 15-26 — "A vague PROJECT.md forces every downstream phase to guess. The cost compounds." — Shows information flows one-directionally through the pipeline.
- **File**: agents/gsd-planner.md — Plans must reference and honor CONTEXT.md locked decisions.
- REQUIREMENTS.md → ROADMAP.md → CONTEXT.md → PLAN.md → execution chain shows each artifact constraining the next.

## The Interception

### Trigger
The agent is executing a plan and encounters a situation where the plan's instructions could be interpreted in ways that conflict with upstream artifacts (REQUIREMENTS.md, ROADMAP.md, CONTEXT.md).

### Redirect
Upstream artifacts take precedence. CONTEXT.md contains "locked decisions" that the planner and executor must respect. REQUIREMENTS.md defines what was promised. ROADMAP.md defines what each phase must achieve. If a plan contradicts these, the upstream artifact governs.

### Mechanism
Structural constraint — the artifact pipeline is designed so each stage constrains the next. The init system (`gsd-tools init`) loads the appropriate upstream artifacts into each agent's file list. CONTEXT.md explicitly separates "locked decisions" (user-specified, must follow) from "Claude's discretion" (agent can decide). This structural separation is the enforcement mechanism.

## Failure Mode Analysis

### What Goes Wrong Without This
Without explicit precedence, a planner could redefine requirements, an executor could ignore user preferences, or a verifier could verify against plan criteria rather than actual goals. Each step in the pipeline would operate in isolation, potentially drifting from the original intent. The "cost compounds" — each layer of drift amplifies downstream.

### How Common Is This Failure
Moderate. LLMs operating within a single context tend to prioritize the most recent/prominent instructions. Without explicit precedence, the plan (most recent artifact) would override requirements (written earlier), even though requirements represent the user's actual needs.

### Model Specificity
Applies to all LLMs. The recency bias in attention mechanisms makes later instructions dominate earlier ones unless explicitly countermanded.

## Layering

### Layer Depth
First-order structural constraint that establishes the information hierarchy across the pipeline.

### Related Interceptions
- CLAUDE.md precedence (adds project conventions to the priority hierarchy)
- Mandatory initial read (ensures upstream artifacts are loaded)
- Locked decisions in CONTEXT.md (specific mechanism for preserving user choices)

### Guards Pattern
- Pipeline with gates (the organizational structure this precedence protects)
- Dream extraction questioning (the entry point that creates the precedence chain)

### Based On Assumption
- User intent flows through the artifact pipeline and should not be overridden by downstream agents
- Locked decisions represent settled questions that should not be re-litigated

## Effectiveness

### Evidence of Effectiveness
The CONTEXT.md locked/discretion split is a sophisticated mechanism — it acknowledges that some decisions should be agent-discretionary while enforcing that others are non-negotiable. This is more nuanced than a blanket "follow all prior decisions."

### Potential Weaknesses
1. The precedence is implicit in the pipeline structure, not declared as an explicit hierarchy
2. Agents must correctly identify when plan instructions conflict with upstream artifacts
3. No enforcement beyond the agent reading and following the files

### Comparable Approaches
- Superpowers declares an explicit three-tier hierarchy (User > Skills > System). GSD's approach is more structural (the pipeline enforces precedence) than declarative.
