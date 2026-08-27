# Interception: Mandatory Files-to-Read Directive

## Metadata
- **Framework**: get-shit-done
- **Type**: attention-director
- **Target Failure Mode**: Agent acts without necessary project context
- **Delivery Mechanism**: prompt-text
- **Date Cataloged**: 2026-03-29

## Source Evidence

- **File**: agents/gsd-executor.md
- **Lines**: 22-24
- **Quote**:
> CRITICAL: Mandatory Initial Read
> If the prompt contains a `<files_to_read>` block, you MUST use the `Read` tool to load every file listed there before performing any other actions. This is your primary context.

## The Interception

### Trigger
Always-on. Every agent prompt that contains a `<files_to_read>` block triggers this directive. The block is constructed by the orchestrator workflow via `gsd-tools init`, ensuring the correct context files are specified for each agent's role.

### Redirect
Agent must read ALL specified files before taking any other action. This forces context loading as the first step of every agent's execution, ensuring it has project state, plan details, user decisions, and project conventions before acting.

### Mechanism
Prompt-text attention director using CRITICAL keyword and MUST language. The `<files_to_read>` block is structurally injected by the init system — the agent receives a pre-computed list of exactly which files it needs. This is more prescriptive than "read the relevant files" — it specifies exact paths.

## Failure Mode Analysis

### What Goes Wrong Without This
A fresh-context agent begins executing immediately based only on the plan description in its prompt. It misses: project conventions (CLAUDE.md), user decisions (CONTEXT.md), prior state (STATE.md), existing code structure, and dependencies. The result is code that works in isolation but contradicts established patterns, ignores user preferences, or duplicates existing work.

### How Common Is This Failure
Very common in fresh-context architectures. LLMs naturally want to start producing output immediately. Without explicit "read first" directives, agents skip context loading — especially when the plan prompt seems self-contained.

### Model Specificity
Applies to all LLMs. The eagerness to begin generating output is a fundamental LLM behavior, not model-specific.

## Layering

### Layer Depth
First-order attention director. Works in conjunction with the analysis paralysis guard (which prevents reading TOO many files) — together they bound the reading behavior from both sides.

### Related Interceptions
- Analysis paralysis guard (prevents over-reading during task execution)
- CLAUDE.md precedence (CLAUDE.md is included in the files-to-read list)

### Guards Pattern
- Mandatory initial read (this interception enforces the pattern)
- Thin orchestrator delegation (the init system computes what to read)

### Based On Assumption
- Fresh-context agents need explicitly specified context
- The init system can reliably compute which files are needed
- CRITICAL/MUST language is sufficient to override the agent's default behavior

## Effectiveness

### Evidence of Effectiveness
The combination of CRITICAL keyword, MUST language, and structurally pre-computed file lists represents multiple reinforcement mechanisms. The consistency across all 16 agents suggests this is a well-established pattern.

### Potential Weaknesses
1. Self-enforced — no external verification that the agent actually read the files
2. File list may be incomplete (missing files the agent would have discovered through exploration)
3. Context cost — reading many files before acting consumes a significant portion of the context budget

### Comparable Approaches
- Superpowers uses session-start hook injection to force context loading. GSD's approach is per-agent rather than per-session, providing more targeted context.
