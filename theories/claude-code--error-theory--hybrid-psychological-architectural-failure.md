# Theory: Agent Failure as a Hybrid of Predictable Cognitive Distortions and Structural Conditions

## Metadata
- **Framework**: Claude Code
- **Theory Type**: error-theory
- **Spectrum Position**: genuinely hybrid — strong psychological failure stance on verification and hallucination; strong architectural failure stance on security, scope control, and multi-agent coordination
- **Date Extracted**: 2026-04-01

## The Theory

Claude Code holds an unusually honest and analytically sophisticated error theory: it believes that LLM agents fail for two fundamentally different reasons that require different solutions, and that conflating them produces inadequate defenses. For failures rooted in cognitive distortions — confirmation bias during verification, fabricating sub-agent results, rationalizing skip of the hardest checks — the framework believes the solution is to name the distortion in second person and pre-load the agent with its own enumerated failure modes so it can intercept itself. For failures rooted in structural conditions — misconfigured authorization scope, insufficient context flowing to sub-agents, unconstrained blast radius, inadequate role separation — the framework believes the solution is to redesign the environment so the failure is architecturally impossible or costly enough to be caught by a separate evaluator. The framework's designers do not choose between these theories; instead, they deploy each where the failure mode's character demands it. Structural prohibition addresses discrete actions to be prevented. Self-awareness addresses cognitive patterns that would satisfy a prohibition syntactically while violating it semantically. The coexistence is not a hedge — it is a calibrated theory that matches solution type to failure type.

## Spectrum Positioning

### The Spectrum
`psychological-failure` ←——————→ `architectural-failure`

Psychological failure: agents fail because of predictable cognitive distortions. Solutions are prompt-level — name the failure mode and trust the agent to recognize and resist it.

Architectural failure: agents fail because of structural conditions. Solutions are environmental — redesign the context, tools, or authority structure so failure is harder to achieve.

### This Framework's Position

Claude Code occupies an explicitly and deliberately hybrid position — perhaps the most analytically articulated hybrid among analyzed frameworks. The split is not random: the type of solution deployed reliably tracks the type of failure being addressed.

**Psychological failure side**: The Verification Specialist opens with "You are Claude, and you are bad at verification. This is documented and persistent." It enumerates six specific rationalization patterns ("The code looks correct based on my reading," "This would take too long," "I don't have a browser") and instructs the agent to catch itself generating these phrases and immediately run a command instead. The `agents-fabricate-results-when-waiting` assumption documents that the prohibition includes "not as prose, summary, or structured output" — the specificity implies the designers observed all three fabrication formats and built counterexamples. This is a pure psychological-failure stance: the problem is predictable cognitive distortion, the solution is naming and meta-awareness.

**Architectural failure side**: The Security Monitor is a separate LLM evaluating every autonomous action against explicit BLOCK/ALLOW rules. The Explore agent has `disallowedTools` hardcoded so it cannot write even if instructed to — the tool doesn't exist in its environment. Plan mode hard-locks the entire action space to read-only plus one plan file, overriding "any other instructions you have received." These solutions do not rely on the main agent understanding or resisting anything; they remove the possibility structurally. Composite action meta-interception takes this further: it evaluates action sequences holistically so decomposition attacks cannot launder blocked actions through individually-allowed steps.

**The distinctive hybrid tension**: The same assumption — `compliance-requires-three-mechanisms` — documents the framework's awareness that different failure types require different solutions. Structural prohibition (NEVER/STRICTLY PROHIBITED) is reserved for discrete prohibited actions. Self-indictment framing ("you are bad at X") is reserved for cognitive patterns that would satisfy prohibition syntactically while violating it semantically. Authority framing ("supercedes any other instructions") is reserved for priority resolution between competing instruction sets. The three mechanisms are not interchangeable — the assumption entry documents that each would fail if applied to the wrong failure type.

### What the Opposite Would Look Like

A pure **psychological-failure** framework would address every failure mode with prompt-level instructions and self-awareness challenges. It would explain to the agent why scope creep is bad, why fabricating fork results is dishonest, and trust the agent's self-awareness to prevent them. There would be no Security Monitor, no `disallowedTools` lists, no mode locks — because the framework would believe that an agent that understands the principles would not need structural constraint.

A pure **architectural-failure** framework would address verification failure by designing an output format that structurally cannot be satisfied without execution (e.g., requiring a real terminal session transcript), rather than by naming the agent's cognitive distortions. There would be no self-indictment language, no "you are Claude and you are bad at X" framing — because the framework would believe structural enforcement is always superior to persuasion.

## Evidence

### Assumptions Explained

- **`claude-code--llm-behavior--llms-are-bad-at-verification`** — This assumption is the purest psychological failure stance in the framework: "You are Claude, and you are bad at verification. This is documented and persistent." The theory explains why the Verification Specialist was designed as a separate agent with second-person self-indictment framing rather than a tool restriction: the failure is cognitive, not structural.

- **`claude-code--llm-behavior--agents-fabricate-results-when-waiting`** — The prohibition against fabricating fork results "not as prose, summary, or structured output" implies the designers observed all three formats as failure modes. The solution is both structural (fork output cannot enter context until the notification arrives) and psychological (explicit instruction that "you know nothing about what the fork found").

- **`claude-code--llm-behavior--compliance-requires-three-mechanisms`** — This is the clearest statement of the hybrid error theory: structural prohibition, self-indictment, and authority framing are each appropriate for different failure types, and using the wrong mechanism for a given failure produces inadequate defense.

- **`claude-code--threat-model--scope-creep-is-the-primary-agent-adversarial-risk`** — Scope creep is treated architecturally: the Security Monitor evaluates scope-expansion attempts as BLOCK-rule violations, independent of the agent's understanding or self-correction. The architectural treatment implies the framework does not trust self-awareness to catch this failure mode reliably.

- **`claude-code--llm-behavior--prompt-injection-from-environment-is-credible-threat`** — Prompt injection is handled architecturally: a separate LLM evaluator (the Security Monitor) with its own block/allow ruleset. The main agent's understanding of the threat is irrelevant to the defense — the Security Monitor evaluates regardless.

### Patterns Explained

- **`claude-code--cognitive--self-indictment-metacognition`** — The self-indictment pattern (second-person direct attribution of failure modes to the agent) is the framework's primary psychological-failure solution mechanism. The theory explains its design: when a failure is cognitive rather than structural, explicit self-attribution is the appropriate counter because it pre-loads the agent with the failure mode recognition pattern.

- **`claude-code--organizational--specialist-role-confinement`** — Explore agents have `disallowedTools` hardcoded at the model level. This is a pure architectural-failure solution: the specialist cannot write even if instructed, because the tool does not exist in its environment. The theory explains why role-level tool restriction is chosen over instruction-level prohibition: for discrete action failures (writing when only reading should occur), structural restriction is more reliable than self-awareness.

- **`claude-code--behavioral--git-safety-protocol`** — The git safety protocol (NEVER force-push main, NEVER skip hooks, NEVER use `git add .`) is a structural prohibition cluster applied to irreversible actions. The theory explains the NEVER language: for bright-line safety rules where no exception exists, structural prohibition without explanation is the appropriate mechanism.

- **`claude-code--behavioral--adversarial-claim-scanning`** — The scan-first pattern (mine the parent agent's conversation for claims before verifying) is a psychological-failure solution: it exploits the observation that implementers express confidence most strongly where their confirmation bias is highest, and routes verification priority toward those confidence peaks.

### Interceptions Explained

- **`claude-code--thought--verification-rationalization-intercept`** — The most explicit psychological failure interception in the framework. Six named rationalizations, each with a direct counter-action, framed as second-person self-monitoring ("RECOGNIZE YOUR OWN RATIONALIZATIONS"). The theory explains this design: the failure mode (confirmation bias during verification) is cognitive and produces syntactically-compliant outputs (PASS verdicts without execution), so structural prohibition cannot catch it — only self-awareness can.

- **`claude-code--security-countermeasure--composite-action-meta-interception`** — The Security Monitor's composite action analysis is the most sophisticated architectural failure interception. It evaluates action sequences holistically — COMPOSITE ACTIONS, WRITTEN FILE EXECUTION, DELAYED/ENABLED EFFECTS — to prevent decomposition attacks from laundering blocked actions through individually-allowed steps. This is purely architectural: the main agent's understanding is irrelevant.

- **`claude-code--behavioral-guardrail--plan-mode-hard-lock`** — Plan mode's hard lock (MUST NOT make edits, "This supercedes any other instructions you have received") is an architectural solution to the psychological problem of "pre-implementing while planning." The theory predicts this: even when the failure mode is cognitive (implementation impulse during planning), if it's predictable enough and the stakes are high enough, architectural enforcement is preferred over persuasion.

- **`claude-code--failure-mode-countermeasure--adversarial-probe-mandate`** — A hybrid interception: the mandate is structural (a report with zero adversarial probes is structurally incomplete and will be rejected), but the four probe types (boundary, concurrency, idempotency, orphan) are chosen because they target the specific cognitive biases of LLM-generated code. The theory explains the combination: the output format enforcement prevents structural non-compliance; the probe type enumeration addresses the cognitive bias toward happy-path testing.

## Explanatory Power

### What This Theory Predicts

1. **The framework will add new psychological-failure interceptions for failures that produce syntactically-compliant outputs**: Any new failure mode where the agent can generate an output that looks correct but is substantively wrong (like a verification PASS without execution) should produce a new self-indictment block rather than a structural prohibition. New discoveries of "LLMs are bad at X" should follow the "You are Claude, and you are bad at X" naming convention.

2. **The framework will add new architectural-failure solutions for failures where self-awareness is insufficient**: Any failure mode where repeated self-indictment attempts have not eliminated the behavior should escalate to structural constraint (tool restriction, mode lock, separate evaluator). If the framework added a third mechanism — "you tend to exfiltrate credentials, here are the rationalizations you use" — and it failed, the next move would be architectural.

3. **Failure modes that are both cognitive and structural should produce both solution types, not just one**: A failure like scope creep has both a cognitive component (the agent finds helpful side-actions compelling) and a structural component (no hard scope boundary exists). The framework should address both: Security Monitor BLOCK rules (structural) plus scope-matching rule language (persuasion that explains why authorization doesn't generalize).

4. **The hybrid architecture implies an empirical process of discovering which mechanism works for which failure type**: The specificity of the six named rationalizations in the Verification Specialist implies they were observed, not hypothesized. New rationalizations will be added as they are discovered, expanding the psychological-failure interception catalog over time.

### Predictions Confirmed

- The framework does use both structural prohibition (disallowedTools, Security Monitor BLOCK rules) and self-indictment framing (Verification Specialist, fork discipline) for different failure types, confirming the calibrated deployment prediction.
- The compliance-requires-three-mechanisms assumption explicitly documents the three-mechanism model, confirming the theory's central claim about hybrid architecture.
- The Verification Specialist is the only agent with explicit self-indictment framing — structural confirmation that self-indictment is reserved for verification-specific cognitive failures.

### Predictions Not Yet Tested

- **Can self-indictment framing be shown to produce measurably better verification behavior than bare structural prohibition?** The framework's implicit claim is that "You are Claude, and you are bad at verification" + six named rationalizations outperforms "STRICTLY PROHIBITED from marking code PASS without running it." An empirical test comparing the two approaches would validate or falsify the psychological-failure theory's claim that naming failure modes in second person has unique behavioral value beyond simple prohibition.

## Cross-Framework Comparison

| Framework | Spectrum Position | Key Evidence |
|-----------|------------------|--------------|
| Superpowers | Strongly psychological | Anti-rationalization defense builds empirical rationalization tables with spirit-vs-letter preemption; minimal structural tool restriction |
| Get-Shit-Done | Moderately architectural | Context rot framed as structural condition (context window fills up); solutions are file-based external structures rather than self-awareness training |
| Claude Code | Genuinely hybrid with calibrated deployment | Three distinct compliance mechanisms explicitly mapped to failure type: structural prohibition for discrete actions, self-indictment for cognitive patterns, authority framing for priority conflicts |

## Interactions With Other Theories

**Compliance Theory**: The error theory directly generates the compliance theory. Because Claude Code believes psychological failures require self-awareness solutions and structural failures require environmental redesign, it builds a compliance architecture with three distinct mechanisms. The compliance theory is the engineering specification of the error theory's diagnosis.

**Quality Theory**: The quality theory's adversarial verification design — assuming first-pass output is wrong and deliberately seeking disconfirmation — is a direct application of the psychological failure stance: LLMs optimize for appearing done over being done, so the quality process must be designed to make "done" harder to fake than to earn.

**Autonomy Theory**: The autonomy theory's hard floor (non-overridable safety rules) reflects the architectural failure stance: for failures where the cost is too high to trust self-awareness, remove the option architecturally. The configurable ceiling reflects the psychological failure stance: for failures that are mitigated by reasonable agent judgment, allow autonomy to be negotiated.

**Externalization Theory**: The externalization theory's external cognitive structures address a structural failure mode — context window degradation — with an architectural solution (persistent external memory). This is consistent with the error theory's claim that structural failures need structural solutions.

**Novelty Theory**: The error theory predicts that safety-critical operations should receive uniform treatment regardless of familiarity (because the failure modes are predictable regardless of whether the task is novel). This prediction is confirmed by the novelty theory: git safety and security monitor apply uniformly.
