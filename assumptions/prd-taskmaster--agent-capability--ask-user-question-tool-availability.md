# Assumption: A Structured AskUserQuestion Tool Is Available

## Metadata
- **Framework**: PRD-Taskmaster
- **Category**: agent-capability
- **Explicitness**: explicit
- **Strength**: hard-requirement
- **Date Extracted**: 2026-05-07

## Source Evidence

### Primary Source
- **File**: prd-taskmaster/SKILL.md
- **Lines**: 9-16, 66-71, 91, 159-162, 231-247
- **Quote**:
> allowed-tools:
>   - Read
>   - Write
>   - Edit
>   - Grep
>   - Glob
>   - Bash
>   - AskUserQuestion
> ...
> **If existing PRD found**, use AskUserQuestion:
> - **Execute tasks** from existing PRD (skip to Step 11)
> - **Update/refine** existing PRD (edit and re-parse)
> - **Create new PRD** (replace - backup first via `script.py backup-prd --input <path>`)
> - **Review** existing PRD (display summary, then exit)

### Supporting Evidence
- **File**: prd-taskmaster/SKILL.md, Lines 89-91 — Discovery questions are explicitly delegated to AskUserQuestion: "Use AskUserQuestion for structured input."
- **File**: prd-taskmaster/SKILL.md, Lines 231-247 — Step 11's whole branching choice (Handoff vs Sequential vs Parallel vs Full Autonomous vs Manual) is gated on AskUserQuestion-driven multi-option selection.
- **File**: prd-taskmaster/SKILL.md.pre-codify, Lines 717-731, 783-800 — pre-codify versions show the same question-with-multiple-labeled-options pattern; the v3 codification preserved AskUserQuestion as a load-bearing primitive.
- **File**: prd-taskmaster/SKILL.md.pre-codify, Lines 81-83 — "Enable plan mode: This ensures AskUserQuestion tool works properly" (a bare reference to a Claude Code session mode).

## The Assumption

PRD-Taskmaster assumes the host platform exposes an `AskUserQuestion` tool that supports multi-option, labeled-button-style structured prompts (header, options with labels and descriptions, single- or multi-select), and that this is a different and better mechanism than just emitting a question into the chat. The framework is willing to halt and route the entire workflow on the answer to such a question.

## Why This Is an Assumption

`AskUserQuestion` is a Claude Code-specific primitive. Plain chat agents have no equivalent — they would either be told the choices in prose and have to parse the user's free-text reply, or they would use a CLI menu. Codex (which the README explicitly lists as "Untested" in this skill) does not have AskUserQuestion. A framework without this assumption would either (a) accept free-text answers and use the LLM to map them to choices, or (b) emit a numbered list and parse "1/2/3/4" replies. PRD-Taskmaster bypasses both, depending on the platform-native widget.

## Implications

- Codex / non-Claude-Code support is degraded by design (the skill drops back to prose questions, but the SKILL.md was authored for the structured tool).
- Every branching gate (existing-PRD options, mode selection, codex-or-not) leans on the same tool; there is no graceful degradation if it is unavailable.
- The discovery phase (12+ questions) is intended to use the structured-input affordance to reduce free-text-parsing risk.
- This binds the framework to platforms that ship AskUserQuestion-equivalents.

## Dependencies and Conflicts

### Depends On
- Host platform exposes a structured-question tool (Claude Code's AskUserQuestion).
- The user is in an interactive session capable of clicking/selecting answers.
- Plan mode is enabled (or AskUserQuestion works without it on current versions).

### Conflicts With
- Headless / batch invocation of the skill (no interactive user available).
- Codex and other non-Claude-Code agent platforms (declared "Untested").
- Pure-API / SDK invocation paths.

### Related Patterns
- 4-option existing-PRD branch (execute/update/replace/review).
- 4-mode autonomous-execution selection (sequential/parallel/full/manual).
- Crash-recovery 4-option resume menu.

### Related Interceptions
- AskUserQuestion as forced-choice attention-director — the agent cannot accidentally skip past the routing question.

### Theory Linkage
- **compliance-theory** (structure-based): platform-affordance compliance — instead of trusting the LLM to infer the user's intent from free text, the framework structurally constrains both sides of the interaction.
- **autonomy-theory** (graduated-autonomy): the existence of explicit human-in-the-loop tool calls signals that the framework expects user gates rather than full autonomy.
