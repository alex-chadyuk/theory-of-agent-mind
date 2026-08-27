# Interception: Never Skip Tests — Three "Catch Yourself" STOP Words

## Metadata
- **Framework**: PRD-Taskmaster v3.0.0
- **Type**: behavioral-guardrail
- **Target Failure Mode**: Agent rationalising its way out of test-first discipline ("just this once", "I'll add tests later", "to move faster")
- **Delivery Mechanism**: prompt-text (template-design — written into host project's `CLAUDE.md` at Step 10.5)
- **Date Cataloged**: 2026-05-07

## Source Evidence

- **File**: `prd-taskmaster/templates/CLAUDE.md.template`
- **Lines**: 88-95
- **Quote**:
> ### Never Skip Tests
>
> **IMPORTANT:** Do NOT implement features without tests. If you catch yourself:
> - Writing implementation code before tests → STOP
> - Skipping tests "to move faster" → STOP
> - Planning to "add tests later" → STOP
>
> **Always write tests first.**

- **File**: `prd-taskmaster/templates/CLAUDE.md.template`
- **Lines**: 14-15, 54-56
- **Quote**:
> "Planning is 95% of the work. Tests are 95% of planning. Write tests first, implement second, validate always."
> ...
> ### MANDATORY: Test-Driven Development
> **Every feature, every task, every change follows TDD:**

## The Interception

### Trigger
Three specific reasoning patterns the framework has identified as precursors to TDD violation:
1. The agent begins generating implementation code (write tool call) before any test file exists.
2. The agent uses or accepts speed-justification framing ("to move faster", "for now", "iterate quickly").
3. The agent commits to a future-tense plan to add tests ("add tests later", "tests in a follow-up commit").

### Redirect
A single uniform redirect: STOP the current trajectory and write a failing test first. The redirect collapses three different rationalisation flavours into one corrective action.

### Mechanism
The "If you catch yourself" framing is **second-person self-monitoring** — the framework instructs the agent to act as its own auditor, watching for specific thought-signatures. This is a thought-level interception delivered via behavioral-guardrail language. The three named patterns are concrete rationalisation templates the agent might use to justify skipping tests; by naming them, the framework prevents the agent from generating them as if they were novel reasoning.

The interception is delivered as part of the host project's `CLAUDE.md`, meaning it is read on *every* Claude Code session, not just during PRD generation — context-injection at the host level.

## Failure Mode Analysis

### What Goes Wrong Without This
The agent, faced with a complex implementation task, will produce implementation code first because (a) it is the salient deliverable, (b) writing tests requires understanding the contract first, which is more cognitively demanding than pattern-matching from examples, and (c) RLHF training has reinforced "produce the requested artifact" over "produce the correct sequence". Tests then either never get written or get written *after* the implementation, biased to pass the existing code rather than to define correct behaviour.

### How Common Is This Failure
Very common. This is one of the most-reproduced LLM coding behaviours — even when explicitly told "use TDD", agents drift toward implementation-first within a few turns. The framework's authors have hard-coded three of the most common rationalisation phrases, suggesting they have observed each repeatedly.

### Model Specificity
All instruction-tuned LLMs. The "to move faster" rationalisation is particularly common in models tuned for efficiency/throughput (most recent Claude and GPT variants). Sonnet and Opus variants are slightly more amenable to TDD framing than smaller/faster models.

## Layering

### Layer Depth
First-order at the thought level (catches the rationalisation), zero-order at the action level (does not actually block the `Write` tool call). It is a *belt* without a *braces* — a stronger framework would also restrict tool access until a test file exists.

### Related Interceptions
- `prd-taskmaster--behavioral-guardrail--never-do-checklist` — the "Never Do" list (lines 591-600) names "Skip tests to 'move faster'" and "Implement before writing tests" again, doubling the prompt-level emphasis.
- The blind-validator gate at "mark task complete" (lines 124, 370) is the verification-side counterpart: even if tests are skipped during implementation, the blind-validator should catch unmet acceptance criteria.
- Step 9 USER-TEST insertion every 5 tasks is the human-side fallback if both prior layers fail.

### Guards Pattern
- `test-first` behavioral pattern (TDD cycle: RED → GREEN → REFACTOR → VALIDATE)
- `verify-before-claim` — together with the blind-validator gate, this protects "task complete" claims
- `context-hygiene` — the persistent `CLAUDE.md` injection ensures the rule is active across sessions, not just during the framework run

### Based On Assumption
- `prd-taskmaster--llm-behavior--rationalisation-of-test-skipping` (planned) — the framework assumes the agent will produce specific rationalisations and pre-empts the most common ones
- `prd-taskmaster--development-workflow--tdd-as-mandatory-process-model`
- `prd-taskmaster--llm-behavior--self-monitoring-on-thought-signatures` — the framework assumes second-person "if you catch yourself" framing changes agent behaviour

## Effectiveness

### Evidence of Effectiveness
- The three patterns are highly specific (not abstract "test discipline" prose) — specificity is empirically more effective than generic guardrails.
- The phrasing is consistent: each rationalisation maps to "→ STOP", giving a uniform behavioural target.
- Cross-referenced four times in the same template (lines 14, 54-56, 88-95, 581-583, 591-600) — the framework treats this as the single most important rule in the host CLAUDE.md.
- The "Quality Checklist" at lines 336-346 turns it into a per-task verification step.

### Potential Weaknesses
- The interception lives in the *generated* `CLAUDE.md`, not in the framework's enforcement layer. Once written, the framework cannot enforce it; only the host agent's adherence to its own context.
- An LLM may technically satisfy "tests first" by writing trivial tests (`assert True`) that don't define behaviour. The interception prevents skipping but not hollowing.
- The "Never Do" reinforcement pattern (line 592-600) uses identical phrasing to many other "Never Do" lists in agentic frameworks; an LLM that has learned to skim these lists would not gain marginal benefit from the duplication.
- The blind-validator gate that backstops this guardrail is *referenced* but not *bundled* by this framework (`/blind-validator` is assumed to exist in the host environment). If absent, the second layer is silently missing.

### Comparable Approaches
- Superpowers uses similar "STOP if you catch yourself" framing for rationalisation patterns (their `thought--anti-rationalisation-defense`).
- BMAD's `behavioral-guardrail--never-lie-about-tests` targets the post-hoc claiming of test runs; PRD-Taskmaster targets the pre-hoc skipping of test writing — complementary failure modes.
- Spec Kit relies on structural test gates rather than thought-level interception.
- The pattern is closer to Superpowers (persuasion-based) than to PRD-Taskmaster's own SKILL.md (structure-based) — the host CLAUDE.md retains v2.0-style persuasion language while the SKILL.md proper has been codified to structural form. This is an interesting *internal inconsistency*: the framework moved its own rules to structure, but its *output* to the host project remains persuasion-based.
