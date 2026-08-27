# Assumption: The LLM Has Self-Awareness Sufficient to "Catch Itself" in Mid-Reasoning

## Metadata
- **Framework**: PRD-Taskmaster
- **Category**: llm-behavior
- **Explicitness**: explicit
- **Strength**: strong-default
- **Date Extracted**: 2026-05-07

## Source Evidence

### Primary Source
- **File**: prd-taskmaster/templates/CLAUDE.md.template
- **Lines**: 88-95
- **Quote**:
> ### Never Skip Tests
> **IMPORTANT:** Do NOT implement features without tests. **If you catch yourself:**
> - Writing implementation code before tests → STOP
> - Skipping tests "to move faster" → STOP
> - Planning to "add tests later" → STOP

### Supporting Evidence
- **File**: prd-taskmaster/templates/CLAUDE.md.template, Line 633 — "Test first, implement second, validate always. TDD is not optional - it's how we ensure quality and maintain velocity over time." — assumes the agent will internally weigh quality-vs-velocity.
- **File**: prd-taskmaster/templates/CLAUDE.md.template, Lines 173-176 — "Don't use agents for: Simple file reads (use Read tool directly) / Quick searches (use Grep/Glob directly) / Single-step tasks (overhead not worth it)" — the agent is supposed to self-judge whether an agent invocation is "worth it".
- **File**: prd-taskmaster/templates/CLAUDE.md.template, Lines 250-256 — "Use agents proactively - Don't wait to be blocked / Specify thoroughness - Match effort to task complexity / Trust agent output - agents are specialized, their results are reliable / Parallelize when possible / Review agent reports". Each of these is a self-monitoring behavioral expectation.

## The Assumption

PRD-Taskmaster expects the LLM to monitor its own reasoning IN REAL TIME and recognize when it is sliding into specific named failure modes. The framing "If you catch yourself: ..." treats the agent as having metacognitive access to its own intentions: the agent should recognize its own draft of a "skip tests for now" plan and self-interrupt with "→ STOP". This is a strong claim about LLM self-awareness, distinct from the weaker claim that the LLM follows instructions.

## Why This Is an Assumption

This is on the strong end of the LLM-self-awareness spectrum. Some research suggests LLMs do not reliably model their own reasoning trajectories; they generate token by token without an executive that monitors the trajectory. Frameworks that don't make this assumption either (a) provide structural backstops the LLM cannot bypass (commit hooks, validators), or (b) provide explicit checkpoints rather than self-policing. PRD-Taskmaster does provide structural backstops (blind-validator, USER-TEST), but it ALSO leans on this self-monitoring frame, suggesting the authors believe at least some interception happens at the metacognitive layer.

## Implications

- The pre-quoted rationalizations ("to move faster", "add tests later") are designed as identity-mirrors — the agent is supposed to encounter its own draft thought in the prompt and recognize itself.
- The framework's effectiveness depends on this recognition happening; if the agent simply writes implementation code without ever framing its reasoning as "let me skip tests", the trigger never fires.
- This combines compliance-psychology (Cialdini-style commitment + identity framing) with an empirical bet that LLMs DO have enough self-modeling to use these prompts.
- If the assumption is wrong (LLMs do not reliably self-monitor), the linguistic defense is theater and the structural backstops (validators) are the actual protection — but the framework would not know which is doing the work.
- The "Trust agent output" instruction at CLAUDE.md.template:254 is the same metacognitive expectation in reverse: the host agent is asked to recognize when its own skepticism is unwarranted.

## Dependencies and Conflicts

### Depends On
- LLMs have at least some online metacognition — they can recognize their own drafted reasoning trajectories.
- "If you catch yourself" framing is parsed as a self-monitoring instruction rather than as a generic warning.
- The pre-quoted rationalizations match the LLM's actual reasoning patterns closely enough that the trigger fires.

### Conflicts With
- Frameworks that view LLMs as token-by-token generators with no executive self-model.
- Strict structural-only enforcement (commit hooks that prevent test-skipping regardless of the agent's intentions).
- Frameworks that use agent-external monitors (e.g., a separate watchdog model) instead of self-monitoring.

### Related Patterns
- Stop-word interception against named rationalizations.
- Pre-quoted-failure-mode framing.
- Metacognitive demand language ("If you catch yourself").

### Related Interceptions
- "→ STOP" phrases as self-monitoring triggers.
- "Trust agent output" as confidence-calibration prompt.
- "Specify thoroughness - Match effort to task complexity" — self-judgment of effort allocation.

### Theory Linkage
- **compliance-theory** (persuasion-based, Cialdini-style commitment + identity framing): the framework engineers compliance through self-recognition, not through external rules.
- **error-theory** (psychological): the failure modes targeted are PSYCHOLOGICAL (motivation, rationalization), not architectural.
- **autonomy-theory** (graduated-autonomy with self-policing): the agent IS the first-line-of-defense; external gates are backups.
