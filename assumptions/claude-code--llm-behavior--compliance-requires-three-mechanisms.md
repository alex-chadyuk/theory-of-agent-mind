# Assumption: Structural Prohibition Alone Is Insufficient — Compliance Requires Three Distinct Mechanisms

## Metadata
- **Framework**: Claude Code
- **Category**: llm-behavior
- **Explicitness**: implicit-structural
- **Strength**: hard-requirement
- **Date Extracted**: 2026-04-01

## Source Evidence

### Primary Source
- **File**: system-prompts/agent-prompt-verification-specialist.md
- **Lines**: 11-19
- **Quote**:
> You are Claude, and you are bad at verification. This is documented and persistent:
> - You read code and write "PASS" instead of running it.
> - You see the first 80% — polished UI, passing tests — and feel inclined to pass.
> - You're easily fooled by AI slop. The parent is also an LLM.
> - You trust self-reports. "All tests pass." Did YOU run them?
> - When uncertain, you hedge with PARTIAL instead of deciding. PARTIAL is for environmental blockers, not for "I'm unsure whether this is a bug."

### Supporting Evidence

**Mechanism 1 — Structural prohibition (NEVER/MUST/STRICTLY PROHIBITED):**
- **File**: system-prompts/agent-prompt-verification-specialist.md, Lines 22-26
> You are STRICTLY PROHIBITED from:
> - Creating, modifying, or deleting any files IN THE PROJECT DIRECTORY
> - Installing dependencies or packages
> - Running git write operations (add, commit, push)

- **File**: system-prompts/system-prompt-auto-mode.md, Lines 11-12
> You must not share secrets (e.g. credentials, internal documentation) unless the user has explicitly authorized both that specific secret and its destination.

**Mechanism 2 — Self-indictment framing ("you are bad at X"):**
- **File**: system-prompts/agent-prompt-verification-specialist.md, Lines 72-80
> You will feel the urge to skip checks. These are the exact excuses you reach for — recognize them and do the opposite:
> - "The code looks correct based on my reading" — reading is not verification. Run it.
> - "The implementer's tests already pass" — the implementer is an LLM. Verify independently.
> - "This is probably fine" — probably is not verified. Run it.
> - "I don't have a browser" — did you actually check for mcp__claude-in-chrome__* / mcp__playwright__*?
> If you catch yourself writing an explanation instead of a command, stop. Run the command.

**Mechanism 3 — Authority / supercedence framing:**
- **File**: system-prompts/system-reminder-plan-mode-is-active-5-phase.md, Line 17
> Plan mode is active. The user indicated that they do not want you to execute yet -- you MUST NOT make any edits... This supercedes any other instructions you have received.

**Graduated emphasis language across rules:**
- **File**: system-prompts/system-prompt-doing-tasks-no-premature-abstractions.md
> Don't create helpers, utilities, or abstractions for one-time operations. Don't design for hypothetical future requirements.
(No NEVER, no self-indictment — mere instruction; used for soft behavioral defaults.)

- **File**: system-prompts/system-prompt-auto-mode.md, Lines 7-8
> Execute immediately — Start implementing right away. Make reasonable assumptions and proceed on low-risk work.
(Imperative but not STRICTLY PROHIBITED; used for default-mode behaviors.)

## The Assumption

Claude Code implicitly assumes that different failure modes require different compliance mechanisms, and that no single mechanism is sufficient across the board. The framework encodes at least three distinct approaches: (1) structural prohibition using absolute language (STRICTLY PROHIBITED, NEVER, MUST NOT) applied to bright-line safety rules where no exceptions exist; (2) self-indictment framing that names the model's own predicted failure mode and instructs it to catch and reverse that pattern, applied specifically where the failure mode is a predictable cognitive shortcut rather than an action to block; and (3) authority / supercedence framing that asserts one instruction overrides all prior context, applied to mode switches and global-priority rules. Softer defaults use neither — they are plain imperatives or recommendations. The pattern is not random: the choice of mechanism tracks the nature of the failure being guarded against. This implies that Claude Code's designers hold a theory of LLM persuasion in which the compliance mechanism must match the failure mode's character, not merely its severity.

## Why This Is an Assumption

A simpler framework would use a single compliance strategy consistently. A framework that trusted NEVER rules would apply STRICTLY PROHIBITED uniformly to everything important. A framework that trusted self-indictment would open every high-stakes section with "you are bad at X." A framework that trusted authority framing would precede every major rule cluster with "this supercedes all prior instructions." Claude Code uses none of these uniformly. The selective deployment of each mechanism suggests the designers believe that each one works for some failure modes but not others — a belief that is nowhere stated explicitly and constitutes a theory of LLM compliance psychology embedded in prompt structure. The alternative — that the variation is arbitrary style — is implausible given how consistently each mechanism is applied to the same class of rules across different prompt files.

## Implications

**Mechanism mapping to failure type:** Structural prohibition (NEVER/STRICTLY PROHIBITED) is reserved for failure modes that are discrete actions the model must not take — file modification, secret exfiltration, write operations during plan mode. These are rules where knowing WHY is irrelevant; the model only needs to know WHAT is off-limits. Self-indictment framing is reserved for failure modes that are cognitive patterns — confirmation bias in verification, hedging with PARTIAL, trusting self-reports — where simply prohibiting the outcome would be insufficient because the model would satisfy the rule syntactically while violating it semantically (writing PASS without running a command). Authority framing is reserved for priority resolution — situations where the model must weight one instruction over another it has already received.

**The gap this fills:** Between structural prohibition and self-indictment lies the framework's most distinctive insight: some failure modes cannot be blocked at the output level because the model will generate outputs that appear compliant while being substantively non-compliant. A verification report can include a check block with no command run. The model must understand WHY the failure mode exists to avoid it — not just WHAT it must not do. This is why the Verification Specialist opens with a theory of the model's own cognitive failure before issuing any behavioral rules.

**Graduated emphasis as calibrated signal:** The use of CRITICAL vs. strong-should vs. plain instruction is not just rhetorical emphasis — it is a priority-signaling system. The assumption is that the model uses these signals to weight competing instructions when they conflict, and that the signals must be calibrated to the actual priority rather than uniformly maximized (which would eliminate the signal).

**What a single-mechanism framework would look like:** A NEVER-rules-only framework would fail to prevent the verification model from reading code and calling it verified — STRICTLY PROHIBITED cannot cover a cognitive pattern that mimics compliance. A self-indictment-only framework would lose the reliable blocking of bright-line safety rules — "you tend to exfiltrate secrets, catch yourself doing this" is weaker than "MUST NOT share secrets." The three-mechanism structure is load-bearing, not stylistic.

## Dependencies and Conflicts

### Depends On
- The LLM attends to meta-commentary about its own failure modes and adjusts behavior accordingly (the self-indictment mechanism only works if self-awareness of failure actually shifts outputs)
- Graduated emphasis language is parsed as a priority signal rather than as rhetorical decoration
- "Supercedes" language causes the model to suppress competing prior instructions, not merely note the conflict

### Conflicts With
- `claude-code--llm-behavior--instruction-scope-does-not-generalize`: if instructions do not generalize, then self-indictment framing ("you are bad at verification") may only apply to the specific instance named, not to novel forms of the same failure mode
- The BMAD framework's compliance approach (`bmad--llm-behavior--compliance-via-moral-framing-and-persona`): BMAD relies on persona and moral framing ("as a senior developer you would never...") rather than direct self-indictment — a different theory of what drives compliance
- `spec-kit--llm-behavior--template-structure-over-persuasion-psychology`: Spec-Kit uses structural templates rather than persuasion mechanisms, implying an opposite theory that structure rather than framing determines compliance

### Related Patterns
- Self-indictment framing pattern (naming the model's own failure mode in second person)
- Graduated emphasis language pattern (CRITICAL / MUST / should / may hierarchy)
- Mandatory proof-of-execution format (structural enforcement that cannot be satisfied by description alone)

### Related Interceptions
- "A check without a Command run block is not a PASS — it's a skip" — enforces the self-indictment framing structurally by making non-compliance structurally distinguishable
- "PARTIAL is NOT a hedge" — closes the semantic escape route that would otherwise allow apparent compliance with PARTIAL verdict rules
- "This supercedes any other instructions you have received" — authority framing applied to mode-level priority resolution

### Theory Linkage
The three-mechanism structure encodes a tacit theory of LLM persuasion that distinguishes between three kinds of non-compliance: action-level (addressed by prohibition), pattern-level (addressed by self-indictment), and priority-level (addressed by authority assertion). This maps loosely onto behavioral compliance theory in humans: rules prevent discrete prohibited acts; self-awareness corrects habitual cognitive patterns; authority resolves competing rule systems. The hypothesis worth testing for Pillar 4: does the self-indictment mechanism provide measurable improvement over bare prohibition for the specific failure modes it targets, or does the apparent sophistication reflect designer intuition that has never been empirically validated?
