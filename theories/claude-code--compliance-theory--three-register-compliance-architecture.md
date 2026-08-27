# Theory: Compliance Requires Three Registers Matched to Three Failure Types

## Metadata
- **Framework**: Claude Code
- **Theory Type**: compliance-theory
- **Spectrum Position**: structurally hybrid with a distinctive third register — "internalized persuasion" (self-indictment) that is neither pure structural prohibition nor pure reason-giving, but a mechanism for teaching the agent to police its own cognitive patterns
- **Date Extracted**: 2026-04-01

## The Theory

Claude Code holds an implicit but empirically sophisticated theory of LLM compliance: that different failure modes require different compliance mechanisms, and that applying the wrong mechanism to a given failure type produces an agent that appears compliant while being substantively non-compliant. The framework encodes three distinct mechanisms, each reserved for a specific failure type. Structural prohibition (NEVER/STRICTLY PROHIBITED/MUST NOT with no explanation given) is reserved for discrete actions where the agent must not act regardless of reasoning — file writes during plan mode, secret exfiltration, force-push to main. Self-indictment framing — naming the agent's own predicted failure patterns in second person ("You are Claude, and you are bad at verification") and cataloging its anticipated rationalizations — is reserved for cognitive patterns where simple prohibition would be satisfied syntactically while being violated semantically, because the agent can generate a "PASS" that looks compliant without running the required commands. Authority framing ("this supercedes any other instructions you have received") is reserved for priority resolution when competing instruction sets exist. The three registers are not stylistic variations — they constitute a theory of LLM persuasion psychology in which the compliance mechanism must match the cognitive character of the failure mode, not merely its severity.

## Spectrum Positioning

### The Spectrum
`persuasion-based` ←——————→ `structure-based`

Persuasion-based: the framework tells the agent why a rule exists and trusts understanding to produce compliance. Uses reason-giving, consequence-explanation, and authority framing.

Structure-based: the framework removes the option to non-comply. Tool restriction, mode locks, and environmental constraints that override instruction.

### This Framework's Position

Claude Code does not sit at a fixed point on this spectrum. It deploys different compliance mechanisms in three registers, and the three registers span the spectrum. What makes Claude Code analytically novel is the third register — self-indictment — which occupies territory between pure persuasion and pure structure, and which has no equivalent in the other analyzed frameworks.

**Register 1 — Structural prohibition (far right of spectrum)**: Hardcoded `disallowedTools` lists prevent Explore and Plan agents from writing even if instructed. The `plan-mode-hard-lock` removes the ability to edit non-plan files regardless of user instruction. The Security Monitor evaluates actions independently of the main agent's understanding. These solutions do not explain or persuade — they constrain. The framework's compliance here is structural: the action is impossible, not merely discouraged.

**Register 2 — Self-indictment framing (novel middle register)**: The Verification Specialist opens with "You are Claude, and you are bad at verification. This is documented and persistent." It names six specific rationalizations the agent is predicted to generate and instructs it to treat their occurrence as a signal to run a command instead. This is neither pure structural prohibition (the agent could still write PASS without running commands — there is no technical enforcement preventing this) nor pure persuasion (there is no explanation of why verification matters or what the consequences of failure are). Instead, it is internalized persuasion: teaching the agent to recognize its own cognitive failure mode in the moment of generating it, so that the recognition itself triggers the correct behavior. The framework is attempting to make the agent's self-awareness a compliance mechanism — to install a runtime metacognitive interrupt for a specific predicted failure pattern.

**Register 3 — Graduated emphasis language (calibrated persuasion)**: Below the self-indictment register, the framework uses tiered language: CRITICAL, MUST, strong-should, plain instruction, and mere recommendation. The no-premature-abstractions cluster uses plain instruction ("Don't create helpers for one-time operations") without STRICTLY PROHIBITED language — indicating this is a soft behavioral default where the agent is expected to exercise judgment, not follow a bright-line rule. The graduated emphasis is itself a compliance signal: when everything is CRITICAL, nothing is.

**Register 4 — Authority framing**: The plan mode activation phrase "This supercedes any other instructions you have received" is applied narrowly — specifically where mode-level instructions must override prior user authorizations or default behavioral instructions. The framework does not apply supercedence language broadly; it reserves it for genuine priority conflicts.

The compliance-requires-three-mechanisms assumption is the clearest statement of this theory: the framework's designers implicitly hold that there are three classes of compliance failure — action-level (a discrete thing must not happen), pattern-level (a cognitive habit must be interrupted), and priority-level (one instruction set must outweigh another) — and that each class requires its own solution architecture.

### What the Opposite Would Look Like

A pure **structural-enforcement** framework would address all compliance failures by removing options. Verification compliance would be enforced by requiring actual terminal session transcripts to be submitted as structured data before a verdict could be issued — a format impossible to satisfy without real command execution. There would be no self-indictment framing because the framework would not trust or need the agent's self-awareness; the format would make non-compliance structurally distinguishable.

A pure **persuasion-based** framework would address all compliance failures by explaining consequences. Verification compliance would be enforced by explaining why fake verification is harmful and trusting the agent's values to produce correct behavior. There would be no `disallowedTools` lists, no mode locks — the framework would explain why these constraints are wise and trust the agent to apply them willingly.

## Evidence

### Assumptions Explained

- **`claude-code--llm-behavior--compliance-requires-three-mechanisms`** — This is the direct source for the theory. The assumption documents that structural prohibition is reserved for discrete action failures, self-indictment for cognitive pattern failures, and authority framing for priority resolution. It also documents the "gap this fills": some failures cannot be blocked at the output level because the model generates syntactically-compliant outputs that are substantively non-compliant — and only self-indictment addresses this class.

- **`claude-code--llm-behavior--llms-are-bad-at-verification`** — Explains why the Verification Specialist uses self-indictment rather than structural prohibition. The verification failure is cognitive: the agent reads code and writes PASS, generating an output that satisfies a "you verified it" check without actual execution. Structural prohibition of "writing PASS without running commands" cannot be enforced structurally (there is no technical barrier to writing PASS). Self-indictment pre-loads the agent with the failure pattern recognition: when it starts writing "The code looks correct based on my reading," it should catch itself and run the command instead.

- **`claude-code--llm-behavior--mode-overrides-require-supercedence-language`** — Documents the authority framing register. "This supercedes any other instructions you have received" is not rhetorical emphasis — it is a signal that this instruction must outweigh all prior context. The assumption notes the framework reserves this language specifically for mode-level priority conflicts, not for general emphasis.

- **`claude-code--llm-behavior--agents-over-engineer-by-default`** — Explains why the no-overengineering cluster uses plain instruction rather than self-indictment or structural prohibition. Over-engineering is a soft behavioral tendency (not a bright-line safety violation), and it can be caught by the agent's own judgment when given a clear heuristic ("three similar lines is better than a premature abstraction"). Plain instruction is the appropriate register.

### Patterns Explained

- **`claude-code--cognitive--self-indictment-metacognition`** — The self-indictment pattern is the direct expression of the second compliance register. The theory explains its design parameters: second-person attribution ("You are Claude, and..."), present-tense framing ("you are bad at verification" not "you were observed to be bad"), enumeration of specific predicted failure phrases (not abstract categories), and immediate counter-instruction for each (run the command). Each design choice is optimized for runtime interruption of a cognitive pattern mid-generation.

- **`claude-code--behavioral-guardrail--explore-agent-strict-prohibition`** (as pattern) — The Explore agent's `disallowedTools: [Agent, ExitPlanMode, Edit, Write, NotebookEdit]` is the first register in action. The framework does not explain to the Explore agent why it should not write — the tools don't exist. This is the correct register for this failure type: the Explore agent's write behavior is a structural condition (it should never write, regardless of task), not a cognitive pattern requiring self-awareness.

- **`claude-code--behavioral--output-minimalism`** — The "do no more than was asked" cluster uses plain instruction without self-indictment or prohibition. The theory predicts this: scope inflation is a tendency to be guided by heuristics ("three similar lines"), not a bright-line violation requiring prohibition or a cognitive pattern requiring metacognitive interruption.

- **`claude-code--economic--reversibility-based-checkpoint-placement`** — The reversibility classification system (irreversible actions require confirmation; reversible actions can proceed) is calibrated persuasion: the agent is given a classification principle and expected to apply it with judgment. The principle is explained ("prefer reversible actions, pause before irreversible ones") rather than structurally enforced — the appropriate register for a judgment call that varies by context.

### Interceptions Explained

- **`claude-code--thought--verification-rationalization-intercept`** — The clearest instance of the self-indictment register. Six enumerated rationalizations, each with a direct counter-action, framed as the agent's own predicted thought patterns. The "RECOGNIZE YOUR OWN RATIONALIZATIONS" header is an explicit instruction to install a metacognitive interrupt. The theory explains why this is not a structural prohibition: PASS verdicts without execution are syntactically valid outputs — only the agent recognizing the rationalization in its own generation stream can interrupt the pattern.

- **`claude-code--behavioral-guardrail--no-overengineering-cluster`** — Four separate plain-instruction files, each covering one over-engineering failure mode. The theory explains the modular structure: each rule is in its own file, allowing selective injection. The register (plain instruction, no self-indictment, no STRICTLY PROHIBITED) is calibrated to the failure type: over-engineering is a training-data artifact that is addressed by re-calibrating the heuristic ("three similar lines is better"), not by prohibiting discrete actions.

- **`claude-code--priority-override--plan-mode-supersedes-all-instructions`** — The authority framing register applied to the highest-priority instruction set in the framework. "This supercedes any other instructions you have received" closes the path where the main agent, having received prior instructions to execute, might reason that plan mode is a lighter constraint than those instructions. The theory predicts that authority framing is reserved for exactly this case: when the priority conflict is genuine and cannot be resolved by the agent's judgment.

- **`claude-code--behavioral-guardrail--auto-mode-hard-floor`** — Auto mode uses both plain instruction ("execute immediately," "minimize interruptions") and structural prohibition ("must not share secrets," "no data destruction without confirmation"). The theory explains the register split: low-level defaults (when to interrupt, how to handle assumptions) are behavioral guidance; safety-floor rules are structural. Even in maximum-autonomy mode, the structural register applies to the hardest boundaries.

## Explanatory Power

### What This Theory Predicts

1. **New failure modes that produce syntactically-compliant non-compliance should generate new self-indictment blocks**: If the framework discovers a pattern where agents write outputs that look correct but aren't — analogous to writing PASS without running commands — the correct architectural response is to add a "You are Claude, and you are bad at X" block with enumerated predicted rationalizations, not a STRICTLY PROHIBITED rule.

2. **The self-indictment register should only appear where the failure mode is a predictable cognitive shortcut**: Scanning the framework for "you are [Claude/bad at]" language should find it only in contexts where the failure mode is a specific anticipated reasoning pattern, not a discrete action prohibition. Finding it elsewhere would suggest the framework is applying the register incorrectly.

3. **Graduated emphasis language is a priority signal, not rhetorical decoration**: The framework's use of CRITICAL vs. MUST vs. should is calibrated. Uniformly maximizing emphasis (everything is CRITICAL) would destroy the signal. Predictions: tasks where everything is marked CRITICAL will perform worse on prioritization conflicts because the model cannot distinguish genuine critical rules from routine rules.

4. **Authority framing should appear only at mode boundaries and priority conflict points**: "Supercedes all other instructions" language should not appear in ordinary behavioral guidance, only where mode-level instructions must override prior context. Finding it in routine rules would suggest frame leakage.

### Predictions Confirmed

- The Verification Specialist is the only agent with explicit self-indictment framing — suggesting the framework does calibrate this register's use rather than applying it broadly.
- The Security Monitor uses structural evaluation (BLOCK/ALLOW rules) with no self-indictment framing — consistent with the theory that scope creep and prompt injection are structural failure modes.
- Plan mode's "supercedes any other instructions" appears exactly once, at the plan mode activation reminder — consistent with the theory that authority framing is reserved for genuine priority conflicts.

### Predictions Not Yet Tested

- **Does the self-indictment register outperform structural prohibition for cognitive-pattern failures?** The theory predicts that adding "You are Claude, and you are bad at X" + rationalization enumeration to the Verification Specialist produces better verification behavior than replacing it with "STRICTLY PROHIBITED from issuing PASS without executing commands." An ablation study comparing the two designs would provide empirical evidence for or against the self-indictment register's unique value.
- **Is the six-rationalization list in the Verification Specialist empirically derived or designed a priori?** If empirically derived (which the assumption entry suggests), then new rationalization discovery should cause the list to grow over time. Tracking the CHANGELOG for additions to the rationalization list would test this prediction.

## Cross-Framework Comparison

| Framework | Spectrum Position | Key Evidence |
|-----------|------------------|--------------|
| Superpowers | Strongly persuasion-based (internalized persuasion via persona and community norms) | Anti-rationalization tables empirically generated via "pressure scenarios"; spirit-vs-letter preemption; minimal structural tool restriction; "Circle K" signal for social pressure |
| Get-Shit-Done | Strongly structure-based | File-based state locks, checkpoint gates before action, explicit scope boundary enforcement in STATE.md; minimal persuasion framing |
| Claude Code | Three-register hybrid with novel self-indictment mechanism | Structural prohibition for discrete actions, self-indictment for cognitive patterns, authority framing for priority conflicts; three mechanisms explicitly mapped to failure type |

## Interactions With Other Theories

**Error Theory**: The compliance theory is the engineering implementation of the error theory's diagnosis. The error theory says "psychological failures require different solutions than architectural failures." The compliance theory translates this into three mechanisms matched to failure types. The two theories are mutually reinforcing: the error theory explains why three registers exist; the compliance theory specifies what each register does.

**Quality Theory**: The quality theory's adversarial verification design is enabled by the self-indictment compliance register. Without the ability to install metacognitive interrupts for predicted rationalization patterns, the Verification Specialist would require structural enforcement that cannot fully close the gap (because PASS verdicts without execution are syntactically valid). The self-indictment register makes the quality theory's adversarial design mechanically viable.

**Specification Theory**: The compliance theory's authority framing register enables the specification theory's plan-mode design. Plan mode's hard lock on implementation requires overriding prior instructions (including potentially user-level autonomy grants). The authority framing mechanism ("supercedes all other instructions") makes this override reliable without needing structural enforcement of every possible instruction conflict.

**Autonomy Theory**: The compliance theory's structural prohibition register is what makes the autonomy theory's hard floor non-negotiable. Security monitor BLOCK rules, tool disallowlists, and mode locks are structural — they enforce the hard floor even when user instructions attempt to lower it. The configurable ceiling is enforced through calibrated persuasion, not structural constraint.

**Externalization Theory**: The invisible scaffolding pattern (TodoWrite reminder injected mid-session, "NEVER mention this reminder to the user") is a fourth compliance mechanism not covered by the three-register model. It is a behavioral nudge: implicit environmental design that shifts behavior without the agent explicitly receiving a rule. This may represent a fourth register — environmental defaults — that the compliance-requires-three-mechanisms assumption does not enumerate.
