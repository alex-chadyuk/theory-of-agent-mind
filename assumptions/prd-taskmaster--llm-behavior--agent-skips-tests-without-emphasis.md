# Assumption: Agents Will Skip Tests Unless Stopped With Stop-Words

## Metadata
- **Framework**: PRD-Taskmaster
- **Category**: llm-behavior
- **Explicitness**: explicit
- **Strength**: hard-requirement
- **Date Extracted**: 2026-05-07

## Source Evidence

### Primary Source
- **File**: prd-taskmaster/templates/CLAUDE.md.template
- **Lines**: 88-95
- **Quote**:
> ### Never Skip Tests
> **IMPORTANT:** Do NOT implement features without tests. If you catch yourself:
> - Writing implementation code before tests → STOP
> - Skipping tests "to move faster" → STOP
> - Planning to "add tests later" → STOP
> **Always write tests first.**

### Supporting Evidence
- **File**: prd-taskmaster/templates/CLAUDE.md.template, Lines 54-65 — "MANDATORY: Test-Driven Development / Every feature, every task, every change follows TDD"; the entire section header is "MANDATORY".
- **File**: prd-taskmaster/templates/CLAUDE.md.template, Lines 591-601 — "Never Do" list includes "Skip tests to 'move faster'", "Implement before writing tests", "Mark task complete without validation", "Commit untested code".
- **File**: prd-taskmaster/templates/CLAUDE.md.template, Lines 14-15 — "Tests are 95% of planning. Write tests first, implement second, validate always."
- **File**: prd-taskmaster/templates/CLAUDE.md.template, Lines 633 — final line: "Test first, implement second, validate always. TDD is not optional - it's how we ensure quality and maintain velocity over time."

## The Assumption

PRD-Taskmaster assumes the host agent will, by default, skip writing tests in favor of "moving faster" or "adding tests later" — and that this default must be intercepted with explicit stop-words ("→ STOP"), self-monitoring imperatives ("If you catch yourself"), and capitalized stylistic emphasis ("MANDATORY", "Never"). The framework treats test-skipping as such a predictable failure mode that it pre-quotes the agent's likely rationalizations ("'to move faster'", "'add tests later'") in order to short-circuit them.

## Why This Is an Assumption

This is a specific theory of LLM compliance psychology: that named failure modes can be self-recognized by the agent if pre-quoted in the prompt. The mechanism is essentially Cialdini-style commitment + identity framing — the agent is being told what its tempting failure path looks like and asked to commit against it. A framework that did not assume this would either rely on tooling to enforce TDD (e.g. blocking commits without test files) or trust the agent's default behavior. PRD-Taskmaster does both — it injects this language into CLAUDE.md AND gates task completion on `blind-validator` — but the language is the primary defense and is uniquely written in the second-person stop-word style.

## Implications

- The TDD gate cannot actually enforce TDD — the agent could write tests after implementation and still claim TDD was followed; the language merely flags the most common excuses.
- The "If you catch yourself" framing assumes the agent has self-awareness sufficient to monitor its own intent to skip tests; this is a strong claim about LLM metacognition.
- The same pattern is repeated in 3 places (Never Skip Tests / Always Do / Never Do) — the authors believe density-of-emphasis correlates with adherence.
- The instruction "Always write tests first" carries no exceptions (refactoring? typo fix? pure docs change? trivial config?) — a hard rule, not a heuristic.
- The framework injects this language into the host project's `CLAUDE.md` ONCE and assumes future sessions will continue to read and obey it.

## Dependencies and Conflicts

### Depends On
- Agent reads CLAUDE.md every session (Claude Code's default) and treats its content as an instruction.
- Stop-word framing actually intercepts the named failure mode rather than just naming it.
- The agent has self-awareness ("if you catch yourself") sufficient to recognize its own corner-cutting impulse.

### Conflicts With
- Frameworks that trust default LLM behavior to follow stated process.
- Frameworks that enforce TDD via tooling (pre-commit hooks, CI) rather than instructions.
- Pragmatic-TDD positions that allow exceptions for trivial changes.

### Related Patterns
- "Never Do" list as behavioral-guardrail bundle.
- TDD cycle (RED → GREEN → REFACTOR → VALIDATE) as a 4-phase pipeline.
- Blind-validator as second-layer enforcement.

### Related Interceptions
- "→ STOP" as thought-interception against named rationalizations.
- "MANDATORY" / "Never" / "Always" emphasis stack as compliance-psychology priming.
- "If you catch yourself" as self-interrogation prompt.

### Theory Linkage
- **error-theory** (psychological): test-skipping is treated as a psychological/motivational failure mode of the agent ("to move faster"), not as a capability gap.
- **compliance-theory** (persuasion-based + structure-based hybrid): the framework uses persuasion language (MANDATORY, NEVER) but also provides a structural backstop (blind-validator).
- **quality-theory** (process-correct): "Tests are 95% of planning" frames quality as a *process* property — having written tests first — rather than as outcome verification alone.
