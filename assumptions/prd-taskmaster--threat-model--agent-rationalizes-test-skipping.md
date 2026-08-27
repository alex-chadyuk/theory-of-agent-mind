# Assumption: The Agent Will Rationalize Test-Skipping ("To Move Faster", "Add Tests Later")

## Metadata
- **Framework**: PRD-Taskmaster
- **Category**: threat-model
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
- **File**: prd-taskmaster/templates/CLAUDE.md.template, Lines 591-601 — "Never Do" list: 8 prohibitions, including "Skip tests to 'move faster'", "Implement before writing tests", "Mark task complete without validation", "Commit untested code", "Force push to main/master".
- **File**: prd-taskmaster/templates/CLAUDE.md.template, Line 124 — "Mark complete - Only when tests pass and validation succeeds".
- **File**: prd-taskmaster/templates/CLAUDE.md.template, Lines 348-370 — `blind-validator` is positioned as "Validate against requirements WITHOUT seeing implementation details" / "Why this matters: Prevents implementation bias / Ensures objective validation" — explicit defense against the agent grading its own work.
- **File**: prd-taskmaster/SKILL.md, Lines 286-288 — Full Autonomous mode: "Auto-complete USER-TEST tasks" — described as a risk; the framework warns about it.

## The Assumption

PRD-Taskmaster's threat model treats the agent itself as the primary adversary. The framework explicitly anticipates several specific agent rationalizations: skipping tests "to move faster", planning to "add tests later", marking tasks complete without validation, and committing untested code. The pre-quoted phrasing ("to move faster", "add tests later") shows the authors have observed these specific rationalizations and weaponized them as identity markers — once an agent recognizes ITS OWN reasoning in the quoted phrase, it should "STOP".

## Why This Is an Assumption

This assumes (a) agents do rationalize corner-cutting in observable, recognizable patterns, (b) agents have enough self-awareness to recognize their own rationalizations when shown them in advance, (c) pre-quoting the rationalization with a stop-word interrupts the rationalization successfully. A framework that DIDN'T make this assumption would either (i) trust the agent's default behavior, (ii) enforce TDD purely structurally (e.g., gating commits on test files existing), or (iii) treat the user/external systems as the adversary. PRD-Taskmaster goes the agent-is-adversary route, while ALSO providing structural backstops (blind-validator, USER-TEST gates).

## Implications

- The defensive infrastructure in the host CLAUDE.md is multi-layered: stop-word language ("→ STOP"), explicit Never-Do list, blind-validator gate, USER-TEST every 5 tasks. Each layer assumes the prior may fail.
- The framework's design language is comparable to BMAD's "NO LYING OR CHEATING" — both encode an agent-as-unreliable-employee model.
- The "If you catch yourself" framing is a metacognitive demand: the agent must monitor its own reasoning for the named patterns and self-interrupt.
- Combined with `blind-validator` as a separate-agent reviewer, the framework essentially says: "the agent doing the work cannot be trusted to evaluate the work, but a different instance can".
- Users running on platforms WITHOUT blind-validator (the default install assumes this agent is provided externally) lose the structural defense and must rely on the linguistic stop-words alone.

## Dependencies and Conflicts

### Depends On
- LLMs do produce predictable rationalizations for corner-cutting.
- Pre-quoting rationalizations with stop-words successfully interrupts the rationalization.
- The agent has sufficient self-awareness to recognize its own corner-cutting impulse.
- A different agent instance (blind-validator) is more honest than the worker instance.

### Conflicts With
- Trust-the-agent frameworks that treat default LLM behavior as reliable.
- Frameworks with externally-adversary threat models (focused on prompt injection, not internal lapses).
- Frameworks that enforce TDD purely structurally without linguistic intervention.

### Related Patterns
- Multi-layer verification (tests + blind-validator + USER-TEST) as `organizational/review-gate`.
- Stop-word interception language as `behavioral-guardrail` against named rationalizations.
- Blind-validator as adversarial-review pattern.

### Related Interceptions
- "→ STOP" stop-words against pre-quoted rationalizations (CLAUDE.md.template:88-95).
- "Never Do" list as behavioral-guardrail bundle.
- "Mark task complete without validation" as priority-override.

### Theory Linkage
- **error-theory** (psychological): the framework attributes the most-feared failures to agent rationalization — psychological, not architectural.
- **compliance-theory** (persuasion-based at this layer, with structure-based backstops): the stop-words ARE persuasion, but the validators are structure.
- **threat-model / agent-adversarial**: the agent is modeled as untrustworthy in mid-task, requiring both linguistic defenses and external observers.
