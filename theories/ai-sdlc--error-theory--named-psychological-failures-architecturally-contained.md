# Theory: Named Psychological Failures Architecturally Contained

## Metadata
- **Framework**: AI-SDLC
- **Theory Type**: error-theory
- **Spectrum Position**: hybrid tilting strongly architectural — psychological failure modes are named with incident provenance, but redirected through architectural enforcement rather than addressed through prompt persuasion alone

## The Theory

AI-SDLC holds that LLM agents fail in *named, recurring, psychologically describable* ways — they think the role ends at commit, they paste `[skip ci]` substrings when quoting documentation, they amplify errors made under uncertainty, they fabricate "no rebase needed = success" stories, they treat `prUrl != null` as a synonym for delivery — but the framework refuses to defend against these failures by *talking to the agent harder*. Every psychological failure is logged with an AISDLC incident ID (AISDLC-160/161/162 for "role ends at commit"; AISDLC-218 for "draft-flip economics"; AISDLC-70 for "prose-instead-of-JSON"), then bound into an architectural countermeasure: a hook, a regex, a state-machine handler, a JSON-envelope contract, a cryptographically-signed attestation. The framework's signature line — "mechanical → hook, never LLM" — is the operative principle of this error theory: the *agent* may be the locus of failure, but the *defense* must be a machine. This produces a distinctive shape: AI-SDLC names psychological failure modes more explicitly than Get-Shit-Done (which denies they exist) while spending almost no defensive prompt-budget on them, instead routing each named mode into structural enforcement. The framework treats prompts as insufficient evidence of compliance and treats architecture as the only durable defense.

## Spectrum Positioning

### The Spectrum
- `psychological` ←——————→ `architectural`
  - `psychological`: failures originate in the agent's motivated reasoning, rationalization, premature closure, identity-defense, sycophancy. Defenses are persuasion, self-indictment, rationalization-rebuttal tables, persona binding.
  - `architectural`: failures originate in context decay, state corruption, capability limits, cascade effects, platform constraints. Defenses are tool restriction, hook denial, automated detection, file-distributed state, signed artifacts.

### This Framework's Position

Hybrid tilting strongly architectural. AI-SDLC differs from peer hybrid frameworks (BMAD, Claude Code) in the *direction of redirection*: psychological observations exist throughout the corpus, but every observation terminates in an architectural defense, not a prompt-level countermeasure.

Evidence:

1. **Failure modes carry incident IDs but architectural mitigations.** `ai-sdlc--llm-behavior--agents-think-role-ends-at-commit` documents three production incidents (AISDLC-160/161/162) where the agent stopped at the commit boundary. The defense is *not* a self-indictment block in the developer prompt. It is the `.husky/pre-push` chain that auto-moves the task file (`check-task-moved.sh`), auto-signs the attestation (`check-attestation-sign.sh`), and forbids merging the PR even when the agent claims completion. The naming is psychological; the cage is architectural.

2. **Six-layer redundancy for hard rules.** `ai-sdlc--organizational--six-layer-redundancy-for-hard-rules` enforces "NEVER `gh pr merge`" through six independent channels (agent prompt + agent-role.yaml + SessionStart hook + SubagentStart hook + PreToolUse hook + PermissionRequest hook). Only the first is prompt-mediated; five are architectural. The framework distrusts any single layer because the failure mode is described psychologically (agents *will* attempt the action) but the defense is engineered to make the action impossible even with full prompt-level cooperation.

3. **The "mechanical → hook, never LLM" maxim.** `ai-sdlc--cognitive--mechanical-to-hook-never-llm` and `ai-sdlc--failure-mode-countermeasure--mechanical-vs-semantic-80-20-split` codify the organizing rule: any failure mode that can be detected mechanically must be intercepted by a hook, not by the agent's own judgment. Even where the agent *could* in principle self-correct, the framework refuses to depend on it.

4. **Cryptographic signatures replace trust.** DSSE attestation envelopes bind reviewer identity to file-level state (`contentHashV4`); the chore-commit allowlist defends the attestation against psychological smuggling attacks. The framework's most-distinctive defense is a *signed* artifact, not a persuaded agent.

5. **Threat-model entries name failure modes the framework does NOT defend against.** `ai-sdlc--threat-model--no-explicit-prompt-injection-scanner` reveals the threat model by *absence* — there is no scanner because the framework's defense is structural (read-only Codex sandbox, data-fenced review input). The omission is itself architectural.

6. **Silent-pass is rated worse than noisy-fail.** `ai-sdlc--threat-model--silent-pass-is-worse-than-noisy-fail` and the AISDLC-218 1-CI-per-PR draft-flip story both treat "the agent ran code that silently succeeded under false conditions" as the worst failure class. The defense is `set -euo pipefail` everywhere — an architectural posture that elevates loudness as a safety property.

### What the Opposite Would Look Like

A purely psychological-error-theory framework (Superpowers) would treat the same named failures as cognitive patterns to be interrupted in-prompt: STOP-word tables, rationalization rebuttals, persona-binding identity work, "you are about to think X — instead think Y" pre-rebuttals. There would be no PreToolUse hook denying `gh pr merge` because the framework would trust the agent's understanding of why merging is wrong.

A purely architectural-error-theory framework (Get-Shit-Done) would treat all failures as context-window engineering and would not name AISDLC-style incident IDs at all — failures would be modeled as a function of context utilization percentage, not of recognizable agent thought patterns. There would be no "agents-think-role-ends-at-commit" entry because the framework would not concede that agents *think* failures.

AI-SDLC sits between these positions: it concedes the psychology, denies the prompt-only defense, and routes the diagnosis through architecture.

## Evidence

### Assumptions Explained

- **[ai-sdlc--llm-behavior--agents-think-role-ends-at-commit](../assumptions/ai-sdlc--llm-behavior--agents-think-role-ends-at-commit.md)** — The signature psychological-naming-with-architectural-redirect entry. Three named incidents (AISDLC-160/161/162) where the agent stopped at the commit boundary. The defense is the pre-push gate chain, not a self-indictment block.
- **[ai-sdlc--llm-behavior--agents-amplify-errors-under-uncertainty](../assumptions/ai-sdlc--llm-behavior--agents-amplify-errors-under-uncertainty.md)** — The cost-asymmetry argument from VISION §2. Mid-execution uncertainty is treated as a *predictable* psychological failure with an *architectural* defense (the DoR gate refuses dispatch until open questions resolve).
- **[ai-sdlc--llm-behavior--agents-write-ci-skip-tokens-when-quoting](../assumptions/ai-sdlc--llm-behavior--agents-write-ci-skip-tokens-when-quoting.md)** — Named psychological behavior (agents paste `[skip ci]` substrings while quoting documentation). The defense is `scripts/check-skip-ci-marker.sh` + the paren-quoted-form workaround — architectural, not persuasive.
- **[ai-sdlc--threat-model--silent-pass-is-worse-than-noisy-fail](../assumptions/ai-sdlc--threat-model--silent-pass-is-worse-than-noisy-fail.md)** — Posture-level statement that the framework prefers loud failures to silent passes. Justifies `set -euo pipefail`, the `[skip ci]` gate, and the docs-only-fallback retirement.
- **[ai-sdlc--threat-model--agent-as-self-approval-adversary](../assumptions/ai-sdlc--threat-model--agent-as-self-approval-adversary.md)** — The framework names the failure psychologically ("the agent that implemented will approve its own work if allowed") and defends architecturally (`requiresIndependentHarnessFrom: implement` + cross-harness independence enforcement).
- **[ai-sdlc--threat-model--prompt-injection-to-rce-via-diff](../assumptions/ai-sdlc--threat-model--prompt-injection-to-rce-via-diff.md)** — Psychological threat (LLM follows instructions in untrusted diff content) is contained architecturally (data-fence + read-only Codex sandbox + no `--dangerously-bypass-approvals-and-sandbox`).
- **[ai-sdlc--llm-behavior--context-decays-needs-multi-source-re-injection](../assumptions/ai-sdlc--llm-behavior--context-decays-needs-multi-source-re-injection.md)** — The architectural-side acknowledgment: context decay is real and is countered by multi-source re-injection (SessionStart hook + SubagentStart hook + MCP get_governance_context + SKILL autoContext).
- **[ai-sdlc--threat-model--silent-ci-suppression-is-the-worst-failure](../assumptions/ai-sdlc--threat-model--silent-ci-suppression-is-the-worst-failure.md)** — The first-quoted instance of the silent-pass posture; subsumed under the broader `silent-pass-is-worse-than-noisy-fail` meta-assumption.

### Patterns Explained

- **[ai-sdlc--cognitive--mechanical-to-hook-never-llm](../patterns/ai-sdlc--cognitive--mechanical-to-hook-never-llm.md)** — The operative principle. If a failure can be detected mechanically, the LLM must not be in the loop.
- **[ai-sdlc--organizational--six-layer-redundancy-for-hard-rules](../patterns/ai-sdlc--organizational--six-layer-redundancy-for-hard-rules.md)** — Six channels enforce the same rule because no single layer (least of all the prompt) can be trusted.
- **[ai-sdlc--organizational--failure-pattern-playbook-state-machine](../patterns/ai-sdlc--organizational--failure-pattern-playbook-state-machine.md)** — Nine named failure modes, each with a budget, a handler, and a state-machine transition. The pattern is "name the psychology, run the architecture."
- **[ai-sdlc--behavioral--verify-attestation-as-evidence-gate](../patterns/ai-sdlc--behavioral--verify-attestation-as-evidence-gate.md)** — The architectural defense against "agent self-reports completion."
- **[ai-sdlc--cognitive--anti-rationalization-pre-rebuttal](../patterns/ai-sdlc--cognitive--anti-rationalization-pre-rebuttal.md)** — The rare prompt-level psychological defense (e.g., "do not assume `prUrl != null` means success"). Even this lives next to mechanical guards; the prompt is the secondary layer.

### Interceptions Explained

- **[ai-sdlc--thought--my-role-ends-at-commit](../interceptions/ai-sdlc--thought--my-role-ends-at-commit.md)** — Direct in-prompt rebuttal of the named failure mode, but it sits *alongside* the architectural pre-push chain rather than in place of it.
- **[ai-sdlc--thought--prurl-set-equals-success](../interceptions/ai-sdlc--thought--prurl-set-equals-success.md)** and **[ai-sdlc--thought--prurl-set-no-rebase-success-confusion](../interceptions/ai-sdlc--thought--prurl-set-no-rebase-success-confusion.md)** — Two thought-interceptions naming specific rationalization patterns; both are backed by architectural verifiers (`verify-attestation.mjs`, the merge-queue rollup gate).
- **[ai-sdlc--priority-override--hook-deny-overrides-prompt-instruction](../interceptions/ai-sdlc--priority-override--hook-deny-overrides-prompt-instruction.md)** — The clearest statement of the architectural-tilt: when prompt instruction and hook denial conflict, hook wins. The agent's understanding cannot override the cage.
- **[ai-sdlc--failure-mode-countermeasure--cross-harness-independence-enforcement](../interceptions/ai-sdlc--failure-mode-countermeasure--cross-harness-independence-enforcement.md)** — Architectural defense against the self-approval adversary: harness independence is checked server-side by `verify-attestation.yml`, not promised in-prompt.
- **[ai-sdlc--security-countermeasure--chore-commit-allowlist](../interceptions/ai-sdlc--security-countermeasure--chore-commit-allowlist.md)** — Architectural defense against psychological smuggling (an agent paraphrasing a chore commit subject to slip past the attestation gate).
- **[ai-sdlc--failure-mode-countermeasure--json-envelope-contract](../interceptions/ai-sdlc--failure-mode-countermeasure--json-envelope-contract.md)** — AISDLC-70 (the prose-instead-of-JSON incident) named the failure; `validateAgentOutput` is the architectural cage.

## Explanatory Power

### What This Theory Predicts

1. **Every newly-discovered psychological failure mode should be paired with an architectural mitigation, not a prompt-only mitigation.** When AI-SDLC discovers a new failure pattern (via the `/detect-patterns` n-gram engine), the response should be a new hook, a new regex, or a new gate — never solely a prompt edit.
2. **Prompt-level rebuttals should exist but should always sit alongside an architectural backstop.** Pure-prompt interceptions ("anti-rationalization pre-rebuttal") should be the minority, and each should have a corresponding hook/gate.
3. **Failure modes the architecture cannot reach should be conceded as out of scope** rather than addressed psychologically. The `no-explicit-prompt-injection-scanner` posture is the canonical example: rather than build a psychological prompt-injection defense, the framework states the absence and routes the threat through structural defenses (read-only sandbox, data fence).
4. **The framework should grow architecturally faster than it grows prompt-wise.** Hook count, schema count, and gate count should increase faster than agent prompt length over time.
5. **Naming incidents with AISDLC IDs is a defensive ritual.** Failure modes that get incident IDs should get higher-priority architectural defenses than failure modes the framework merely suspects.

### Predictions Confirmed

- The 9 named orchestrator failure modes each carry a budget + state-machine handler + (in most cases) a dedicated handler.ts file. Architecture, not prompt.
- The 7 hooks + 17 GitHub Actions workflows + 9 pre-push gates dwarf the prompt-budget of all 8 agent definitions combined.
- AISDLC-218's "1-CI-per-PR" psychological failure mode got an architectural fix (draft-flip with `gh pr ready`), not a prompt addendum.
- The `[skip ci]` substring-paste psychological failure produced `check-skip-ci-marker.sh` (architecture) plus a paren-quoted-form workaround (prompt-side mitigation as backup).

### Predictions Not Yet Tested

- **Architectural defenses should outlast model upgrades.** If the theory is correct, AI-SDLC's defenses should degrade less across Claude model generations than BMAD's (which depends on moral-language compliance) or Superpowers' (which depends on rationalization-table currency). Testing requires comparing defense effectiveness across Sonnet 4.5 → 4.7 → 5.0.
- **Removing the prompt-level rebuttals should produce smaller effectiveness drops than removing the hooks.** Ablation: stripping `my-role-ends-at-commit` from the developer prompt while keeping the pre-push chain should produce smaller behavioral regressions than the reverse.
- **AI-SDLC adopters who keep the prompts but disable the hooks should report markedly worse outcomes than adopters who keep the hooks but use stripped-down prompts.** Empirically testable by surveying conformance-suite adopters.

## Cross-Framework Comparison

| Framework | Spectrum Position | Key Evidence |
|-----------|------------------|--------------|
| AI-SDLC | hybrid tilting strongly architectural | Named psychological failures (AISDLC-160/161/162, AISDLC-70, AISDLC-218) with architectural defenses (pre-push gates, six-layer redundancy, JSON envelope contract, DSSE attestation) |
| BMAD-METHOD | center-psychological tilting architectural | Moral language + step-file architecture; "NO LYING" prompt-side plus frozen content cage |
| Claude Code | genuinely hybrid | Self-indictment register for verification + structural prohibition for security; three registers matched to failure type |
| Get-Shit-Done | strongly architectural | Context-rot curve, fresh context per agent, no psychological naming |
| Spec Kit | moderate cognitive (between psychological and architectural) | Cognitive quality failure as primary threat; template-shaped corrections |
| OpenSpec | moderate architectural | State cascade and presumption; CLI-emitted ground truth |
| PRD-Taskmaster | strongly architectural with psychological secondary | Vague-language regex; psychological rebuttals bifurcated into the generated CLAUDE.md.template |
| Superpowers | strongly psychological | Rationalization-as-primary-threat; STOP-words, Cialdini principles, persona binding |

Among the hybrid frameworks, AI-SDLC is the *least prompt-trusting*: it names more psychological failures than Get-Shit-Done, but it spends less prompt-budget rebutting them than BMAD or Claude Code. The signature move is "diagnosed in language, cured in machinery."

## Interactions With Other Theories

- **Compliance Theory**: The architectural-tilt of the error theory directly predicts the structure-extreme of the compliance theory. If psychological failures are contained architecturally, compliance must be engineered (six-layer redundancy, hook-deny-overrides-prompt) rather than persuaded.
- **Quality Theory**: Process-correct-with-cryptographic-floor is the natural mate of "name the psychology, run the architecture" — the DSSE attestation is *evidence* that the architectural process executed, not testimony that the agent complied.
- **Specification Theory**: Collaborative-discovery-then-formal-translation across the DoR gate is the upstream defense against `agents-amplify-errors-under-uncertainty` — psychological failure named, then bounded by an architectural seam (the DoR pass).
- **Autonomy Theory**: Graduated-autonomy with humans-as-decision-stewards is the autonomy-shaped expression of the same error theory — humans take the ambiguous-decision role precisely because the agent's psychological failures cluster around uncertainty.
- **Novelty Theory**: Deterministic-then-semantic routing is the architectural expression of "do not let the agent decide when the architecture would suffice"; novel cases escalate to semantic reasoning *only after* the deterministic layer has been exhausted.
- **Externalization Theory**: Prosthetic cognition (`.active-task` sentinels, MCP get-governance-context, attestation envelopes) is the substrate that makes architectural containment durable — the architecture only works because the cognitive state lives outside the fragile context window.
