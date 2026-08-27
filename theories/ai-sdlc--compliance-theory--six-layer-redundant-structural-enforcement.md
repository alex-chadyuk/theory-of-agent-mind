# Theory: Six-Layer Redundant Structural Enforcement

## Metadata
- **Framework**: AI-SDLC
- **Theory Type**: compliance-theory
- **Spectrum Position**: structure-extreme — the most structure-tilting compliance posture among analyzed frameworks, with prompts treated as the *least* reliable layer rather than the primary one

## The Theory

AI-SDLC holds that compliance is *not* a property the framework can request from an agent; it is a property the framework must *make true at runtime*. Every load-bearing rule is enforced through a chain of independent layers — for hard rules like "NEVER `gh pr merge`," six layers are stacked (agent prompt + agent-role.yaml + SessionStart hook + SubagentStart hook + PreToolUse hook + PermissionRequest hook), and the prompt-layer is the *least* trusted of the six. The framework's signature design principle, "mechanical → hook, never LLM," states that any rule the system can check mechanically must be checked by a hook rather than relying on the agent's adherence. Compliance is therefore not persuaded, not negotiated, not even structurally requested in the OpenSpec sense — it is *architecturally guaranteed* through redundant deny-paths, with each layer assumed to fail and the next layer engineered to catch the failure. Prompts retain a residual role (history-naming psychological failures with incident provenance, repeating hard-rule lists for emphasis), but their function is to provide *behavioral inertia for the typical case*, not to enforce compliance for the adversarial or degraded case. The compliance theory is the engineering of cooperation-resistant defenses.

## Spectrum Positioning

### The Spectrum

- `persuasion-based` ←——————→ `structure-based`
  - `persuasion-based`: compliance is achieved by explaining rules, naming consequences, building agent identity, and aligning agent values. Cialdini principles, persona binding, moral language, supercedence framing.
  - `structure-based`: compliance is achieved by removing options. Tool restriction, hook denial, schema validation, signed artifacts, mode locks.

### This Framework's Position

**Structure-extreme** — AI-SDLC is the most structure-tilting compliance theory among the analyzed frameworks, including Get-Shit-Done and OpenSpec (both strongly structure-based). The distinctiveness is *redundancy depth*: where Get-Shit-Done enforces one or two layers per rule, AI-SDLC stacks six for hard rules.

Evidence:

1. **Six-layer redundancy for hard rules.** `ai-sdlc--organizational--six-layer-redundancy-for-hard-rules` is the signature pattern. The rule "NEVER `gh pr merge`" is enforced in six independent channels: agent prompt hard-rules block + `.ai-sdlc/agent-role.yaml` `blockedActions` list + SessionStart hook `additionalContext` + SubagentStart hook tighter context + PreToolUse `enforce-blocked-actions.sh` regex deny + PermissionRequest `permission-check.sh` deny. The framework explicitly does not trust any single layer.

2. **Mechanical → hook, never LLM.** `ai-sdlc--cognitive--mechanical-to-hook-never-llm` codifies the rule. The maxim appears verbatim in the `.husky/pre-push` comments and shapes the whole pipeline: task-move is a hook, attestation-sign is a hook, coverage check is a hook, skip-CI detection is a hook, content-hash validation is a hook. The LLM is removed from any decision the system can decide mechanically.

3. **Hook-deny overrides prompt-instruction.** `ai-sdlc--priority-override--hook-deny-overrides-prompt-instruction` makes the priority explicit: when prompt-side instructions appear to permit an action and hook-side enforcement denies it, the hook wins. The compliance theory's *resolution rule* favors structure.

4. **JSON envelope contract over prose adherence.** `ai-sdlc--behavioral--json-envelope-contract` + `validateAgentOutput()` reject non-JSON developer returns. The agent cannot comply by *saying* it complied; it must emit a structurally-valid envelope or the framework treats the return as failure (AISDLC-176 retry).

5. **DSSE attestation: compliance as cryptographic fact.** Review approval is not a state the agent can claim; it is a signed envelope binding reviewer identity (`trusted-reviewers.yaml` ed25519 keys) to file-level content (`contentHashV4`). The merge-queue rollup gate `ai-sdlc/pr-ready` checks the signature server-side. Compliance becomes verifiable on a cryptographic timeline that the agent cannot influence.

6. **Set -euo pipefail across 9 shell scripts.** `ai-sdlc--behavioral-guardrail--set-euo-pipefail-pre-push` enforces loudness as a compliance property: shell scripts that the agent's commits might run must abort on any error, preventing silent fallthrough into apparent compliance.

7. **Asymmetric psychological-amplifier role.** Prompts carry incident-provenance "history" sections (AISDLC-N references) and moral framing for "honest failure modes," but these are *amplifiers* for the architectural layer, not the enforcement layer itself. The prompt explains *why* the hook will deny; the hook is what makes the denial true.

### What the Opposite Would Look Like

A pure persuasion-based framework (Superpowers, BMAD-PSYCH-leaning) would address `gh pr merge` by *explaining* why agents must not merge — naming the destructive consequences, framing the policy as a value, using "you are about to think X" pre-rebuttals. There would be no PreToolUse hook because the framework would trust agent understanding to produce compliance.

A pure structure-based but non-redundant framework (Get-Shit-Done, OpenSpec) would have one or two layers of enforcement per rule — typically a CLI/tool restriction plus a prompt mention. AI-SDLC's *six* layers reflect a stronger structural posture: even the structural layers are themselves redundant, because any single layer may fail (hook script crashes; agent-role.yaml not loaded; prompt missing in subagent).

## Evidence

### Assumptions Explained

- **[ai-sdlc--threat-model--silent-pass-is-worse-than-noisy-fail](../assumptions/ai-sdlc--threat-model--silent-pass-is-worse-than-noisy-fail.md)** — Compliance must be *visibly enforced*. Silent passes (a layer failing without producing a denial) are rated worse than loud failures. Justifies the redundancy depth.
- **[ai-sdlc--llm-behavior--context-decays-needs-multi-source-re-injection](../assumptions/ai-sdlc--llm-behavior--context-decays-needs-multi-source-re-injection.md)** — Why the prompt-layer cannot be the sole enforcement: context decay erodes prompt-level rules across long horizons, so structural layers must compensate.
- **[ai-sdlc--threat-model--agents-will-touch-config-and-workflows](../assumptions/ai-sdlc--threat-model--agents-will-touch-config-and-workflows.md)** — The framework presumes the agent *will* attempt prohibited actions. Compliance is engineered for the adversarial case.
- **[ai-sdlc--llm-behavior--instruction-fidelity-via-emphasis-and-history](../assumptions/ai-sdlc--llm-behavior--instruction-fidelity-via-emphasis-and-history.md)** — Prompt amplifiers exist (CRITICAL blocks, incident histories) but as inertia-providers, not enforcement.
- **[ai-sdlc--development-workflow--dsse-attestation-binds-review-to-content](../assumptions/ai-sdlc--development-workflow--dsse-attestation-binds-review-to-content.md)** — Compliance must become cryptographic fact: the attestation envelope binds reviewer identity to content hash, removing trust from the agent's self-report.
- **[ai-sdlc--user-interaction--humans-only-merge-policy](../assumptions/ai-sdlc--user-interaction--humans-only-merge-policy.md)** — Even after structural enforcement, the final action (merge) is reserved for humans — the framework's deepest compliance defense is human action, not agent restraint.

### Patterns Explained

- **[ai-sdlc--organizational--six-layer-redundancy-for-hard-rules](../patterns/ai-sdlc--organizational--six-layer-redundancy-for-hard-rules.md)** — *The* signature pattern of the compliance theory.
- **[ai-sdlc--cognitive--mechanical-to-hook-never-llm](../patterns/ai-sdlc--cognitive--mechanical-to-hook-never-llm.md)** — The organising principle.
- **[ai-sdlc--organizational--declarative-governance-as-yaml-resource](../patterns/ai-sdlc--organizational--declarative-governance-as-yaml-resource.md)** — Every policy is a schema-validated YAML resource; compliance is engineered against the schema, not negotiated in prose.
- **[ai-sdlc--organizational--merge-queue-rollup-single-required-check](../patterns/ai-sdlc--organizational--merge-queue-rollup-single-required-check.md)** — One required check (`ai-sdlc/pr-ready`) rolls up multiple verifications, providing a single hard gate that cannot be merged around.
- **[ai-sdlc--behavioral--verify-attestation-as-evidence-gate](../patterns/ai-sdlc--behavioral--verify-attestation-as-evidence-gate.md)** — Compliance becomes a verifiable signature, not an assertion.
- **[ai-sdlc--organizational--pre-push-gate-load-bearing-order](../patterns/ai-sdlc--organizational--pre-push-gate-load-bearing-order.md)** — Three pre-push gates run in a specific order; the *order* itself is part of compliance, since contentHashV4 binds file state.
- **[ai-sdlc--behavioral--json-envelope-contract](../patterns/ai-sdlc--behavioral--json-envelope-contract.md)** — Structural format enforcement: the agent cannot reply in prose and have it count.

### Interceptions Explained

- **[ai-sdlc--priority-override--hook-deny-overrides-prompt-instruction](../interceptions/ai-sdlc--priority-override--hook-deny-overrides-prompt-instruction.md)** — The priority-resolution rule: hook beats prompt.
- **[ai-sdlc--priority-override--subagent-start-hook-vs-in-prompt](../interceptions/ai-sdlc--priority-override--subagent-start-hook-vs-in-prompt.md)** — Subagent hook re-injects the same rules at a *different layer* so subagents don't escape the SessionStart context.
- **[ai-sdlc--behavioral-guardrail--never-merge-prs](../interceptions/ai-sdlc--behavioral-guardrail--never-merge-prs.md)**, **[ai-sdlc--behavioral-guardrail--never-close-prs-or-issues](../interceptions/ai-sdlc--behavioral-guardrail--never-close-prs-or-issues.md)**, **[ai-sdlc--behavioral-guardrail--never-force-push-without-lease](../interceptions/ai-sdlc--behavioral-guardrail--never-force-push-without-lease.md)** — The prompt-side layer of the six-layer redundancy. Each appears as a prompt rule *and* as a hook regex.
- **[ai-sdlc--security-countermeasure--chore-commit-allowlist](../interceptions/ai-sdlc--security-countermeasure--chore-commit-allowlist.md)** — Even auto-commit messages from the framework's own hooks must match an allowlist; the structural-enforcement layer is itself adversarially-bounded.
- **[ai-sdlc--security-countermeasure--github-output-heredoc-random-delimiter](../interceptions/ai-sdlc--security-countermeasure--github-output-heredoc-random-delimiter.md)** — 256-bit random delimiter prevents injection of forged compliance signals through GITHUB_OUTPUT.
- **[ai-sdlc--security-countermeasure--permitted-external-paths-allowlist](../interceptions/ai-sdlc--security-countermeasure--permitted-external-paths-allowlist.md)** — Per-task allowlist for cross-repo writes, checked by the same PreToolUse hook that enforces `blockedPaths`.
- **[ai-sdlc--behavioral-guardrail--set-euo-pipefail-pre-push](../interceptions/ai-sdlc--behavioral-guardrail--set-euo-pipefail-pre-push.md)** — Loudness as compliance property; silent fallthrough is unavailable.
- **[ai-sdlc--priority-override--single-push-owner-policy](../interceptions/ai-sdlc--priority-override--single-push-owner-policy.md)** — Distributed-systems compliance: only one actor may push at a time to prevent race-window forgery.

## Explanatory Power

### What This Theory Predicts

1. **New hard rules will be added at multiple layers simultaneously**, not as a single prompt edit. When the framework discovers a new forbidden action, the response will be agent-role.yaml + hook + prompt + (optionally) GitHub Actions check.
2. **Compliance failures will surface as "which layer failed"** rather than "the agent disobeyed." Post-mortems will trace the failure to the missing layer, not to agent psychology.
3. **The prompt layer will shrink relative to the structural layer over time.** Hooks, schemas, attestation rules will grow faster than prompt length.
4. **Loose-compliance regions (soft-mandatory gates) will carry explicit override mechanisms** with role-checked maintainer authorization. Persuasion will appear only in *advisory* regions, never in *hard-mandatory* regions.
5. **Compliance debugging tooling will outpace compliance prompt-engineering.** Telemetry, drift monitors, calibration logs will accumulate.

### Predictions Confirmed

- 9 hooks (5 plugin + 2 project + 2 husky) + 17 GitHub Actions workflows + 9 pre-push-style gates outweigh the prompt-budget of all 8 agent definitions combined.
- Soft-mandatory gates declare `override: { requiredRole: maintainer }` (`quality-gate.yaml`); hard-mandatory gates do not offer the override.
- The autonomy ledger, sa-scoring, calibration log, and drift monitor are extensive compliance-telemetry surfaces.
- AISDLC-218 (1-CI-per-PR) was solved by adding *more* hooks (draft-flip via `gh pr ready`), not by editing prompts.

### Predictions Not Yet Tested

- **Ablating a single redundant layer should produce small effectiveness drops**: if the theory is correct, removing the agent-role.yaml `blockedActions` list while keeping the hook should produce a much smaller regression than removing the hook while keeping the YAML. Testable by counterfactual run.
- **Adopters who skip the hooks but keep the prompts should see worse compliance than adopters who keep the hooks but use stripped-down prompts.** Conformance suite adopters provide a natural experiment.
- **The framework should resist any redesign that moves enforcement back into the prompt** (e.g., a proposal to consolidate hooks into a single `policy-prompt.md` injected via SessionStart). The theory predicts active rejection of such proposals on principle.

## Cross-Framework Comparison

| Framework | Spectrum Position | Key Evidence |
|-----------|------------------|--------------|
| AI-SDLC | structure-extreme | Six-layer redundancy for hard rules; "mechanical → hook, never LLM" maxim; DSSE cryptographic attestation; hook-deny-overrides-prompt-instruction priority rule |
| Get-Shit-Done | strongly structure-based | File-based state locks, checkpoint gates, scope-boundary enforcement; minimal persuasion |
| OpenSpec | strongly structure-based | Zod-validated markdown grammar, workflow DAG rules, filesystem-as-completion, CLI-emitted instructions |
| Claude Code | three-register hybrid | Structural prohibition + self-indictment + authority framing; calibrated to failure type |
| Spec Kit | moderately structure-based | Template-shaped structural correction, no architectural enforcement |
| BMAD-METHOD | center-hybrid | Layered psychological + structural; persona + step-files + moral language + HALT |
| PRD-Taskmaster | bifurcated (structure in skill, persuasion in template) | Skill body is regex/validator structure; CLAUDE.md.template carries STOP-words |
| Superpowers | strongly persuasion-based | Cialdini/Meincke principles, anti-rationalization tables, persona binding |

AI-SDLC's compliance theory is *the most structure-extreme* of the 7 analyzed frameworks because no other framework stacks six independent enforcement layers per hard rule, no other framework cryptographically signs reviewer compliance into a DSSE envelope, and no other framework codifies "mechanical → hook, never LLM" as its central design heuristic.

## Interactions With Other Theories

- **Error Theory**: The structure-extreme compliance posture is the engineered consequence of the architectural-tilt of the error theory. Named psychological failures → architectural defenses → six-layer redundancy. Error theory diagnoses; compliance theory cures.
- **Quality Theory**: Process-correct-with-cryptographic-floor depends on the compliance theory's structural enforcement: quality cannot be a process the agent *claims* to follow; it must be a process the architecture *makes true* and that the attestation envelope *records*. The compliance theory makes the quality theory enforceable.
- **Specification Theory**: The DoR gate is the compliance-theory seam between the collaborative-discovery upstream phase and the formal-translation downstream phase. The gate is structural; it cannot be persuaded.
- **Autonomy Theory**: Graduated autonomy is enforceable only because the compliance theory makes the floor cryptographically auditable. The autonomy ledger's promotion/demotion criteria are structural compliance facts (≥10 tasks, ≥0.95 approval, 1.0 test-pass), not narrative judgments.
- **Novelty Theory**: Deterministic-then-semantic routing is the compliance-theory's adaptive escape hatch: for the cases architecture cannot reach (semantic conflict, ambiguous DoR), the framework escalates to LLM judgment — but only after the deterministic layer has confirmed structural compliance is impossible.
- **Externalization Theory**: Compliance state lives outside the context window: `.active-task` sentinels, `.ai-sdlc/agent-role.yaml`, MCP get-governance-context, DSSE envelopes. The compliance theory is enforceable across long horizons only because the externalization theory provides durable cognitive substrates.
