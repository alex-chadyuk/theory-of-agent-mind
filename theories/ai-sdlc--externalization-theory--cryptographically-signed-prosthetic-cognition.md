# Theory: Cryptographically Signed Prosthetic Cognition

## Metadata
- **Framework**: AI-SDLC
- **Theory Type**: externalization-theory
- **Spectrum Position**: extreme prosthetic-cognition — among the strongest in the analyzed corpus, with a distinctive *cryptographic-attestation* register: cognitive state is not only externalized to files but cryptographically signed so that its authenticity is verifiable across time and harness boundaries

## The Theory

AI-SDLC holds that *no cognitive state can live in the context window*. The framework architects an extensive prosthetic-cognition substrate — declarative governance YAMLs (`agent-role.yaml`, `dor-config.yaml`, `quality-gate.yaml`, `autonomy-policy.yaml`, `trusted-reviewers.yaml`), per-task state files (`.active-task` sentinels, backlog folder-move state machine), conventional anchors (grep-able `(AISDLC-N)` commit subjects, `[ai-sdlc-progress]` prefixes), telemetry streams (`~/.claude/usage-data/tool-sequences.jsonl`), and MCP server tools (`get_governance_context`, `get_review_policy`) — none of which depend on the agent remembering them. Multi-source re-injection layers (SessionStart hook + SubagentStart hook + SKILL autoContext + MCP fallback) ensure that the substrates re-enter context at every harness boundary. But the framework's distinctive move — not seen in peer prosthetic-cognition frameworks like Get-Shit-Done or BMAD — is the *cryptographic signing* of the cognitive artifacts themselves: DSSE attestation envelopes bind reviewer identity (ed25519 keypair) to file-state hashes (`contentHashV4`), making the cognitive record *tamper-evident across time*. This produces *signed cognition*: an audit trail that can be verified weeks later, without trust, by anyone with the public key. The framework's externalization is not just "store the state in files" but "store the state in files whose authenticity is mathematically provable." This is the same prosthetic-cognition theory that Get-Shit-Done holds, taken one step further: not just durable, but verifiable.

## Spectrum Positioning

### The Spectrum

- `cognition-in-context` ←——————→ `prosthetic-cognition`
  - `cognition-in-context`: all working memory lives in the rolling conversation; the framework optimizes context efficiency and in-prompt structure.
  - `prosthetic-cognition`: cognitive state is externalized to durable substrates (files, schemas, signed artifacts) that survive context-window limits and harness boundaries.

### This Framework's Position

**Extreme prosthetic-cognition with cryptographic-attestation register.** AI-SDLC may be the strongest prosthetic-cognition framework in the corpus, edging out Get-Shit-Done by adding the cryptographic-signature layer.

Evidence (prosthetic-cognition substrate):

1. **Declarative governance as YAML resource.** `ai-sdlc--organizational--declarative-governance-as-yaml-resource` — every governance fact (blocked actions, DoR config, autonomy policy, trusted reviewers, quality gates) is a schema-validated YAML file. The agent does not remember the rules; the files remember.

2. **`.active-task` sentinel + worktree isolation.** `ai-sdlc--attention-director--worktree-active-task-sentinel-resolution` + `ai-sdlc--agent-capability--cwd-walk-resolves-active-task` — the agent's "current task" is a sentinel file resolved by walking up from cwd, not a prompt-supplied identifier.

3. **Task-as-state-machine via folder move.** `ai-sdlc--development-workflow--task-as-state-machine-via-folder-move` — task state is encoded as folder location (`backlog/tasks/<id>.md → backlog/completed/<id>.md`). The state machine is the filesystem.

4. **JIT context via MCP.** `ai-sdlc--behavioral--just-in-time-context-via-mcp` + the MCP server's `get_governance_context` / `get_review_policy` tools — context is fetched on demand from external substrates rather than pre-loaded.

5. **Multi-source re-injection.** `ai-sdlc--organizational--session-and-subagent-context-injection` — SessionStart hook, SubagentStart hook, SKILL autoContext, MCP server *all* re-inject the same governance facts. The substrate is re-instantiated at every context boundary.

6. **Conventional grep-able anchors.** `ai-sdlc--cognitive--metacognitive-progress-line-protocol` (`[ai-sdlc-progress]` prefix) + `(AISDLC-N)` commit subjects + `chore: auto-close AISDLC-N` + `chore: auto-sign attestation` — externalized metacognition that inter-process scripts can grep without parsing.

7. **Telemetry stream.** `ai-sdlc--agent-capability--telemetry-enables-pattern-mining` — every tool call is logged to `~/.claude/usage-data/tool-sequences.jsonl`. The agent's behavioral history is externalized for pattern mining.

8. **MCP server as trusted substrate.** `ai-sdlc--agent-capability--mcp-server-is-trusted-substrate` — the MCP server is itself an externalized cognitive surface, hosting governance context that the agent can query.

Evidence (cryptographic-attestation register):

9. **DSSE attestation envelopes.** `ai-sdlc--development-workflow--dsse-attestation-binds-review-to-content` + `ai-sdlc--failure-mode-countermeasure--dsse-attestation-content-hash-v4` — review state is signed cognition: ed25519 signature over `{reviewerId, harnessId, contentHashV4}`. Anyone with `trusted-reviewers.yaml` public keys can verify the cognitive record.

10. **`contentHashV4` per-file binding.** `{path, headBlobSha}` map binds cognitive state to file content, surviving sibling-PR rebases. The cryptographic anchor is *file-state*, not commit-SHA.

11. **Verify-attestation as evidence gate.** `ai-sdlc--behavioral--verify-attestation-as-evidence-gate` — the merge-queue rollup gate runs `verify-attestation.mjs` to cryptographically verify the cognitive record before allowing merge. Signed cognition is *enforceable*, not merely durable.

12. **GitHub Output heredoc with 256-bit random delimiter.** `ai-sdlc--security-countermeasure--github-output-heredoc-random-delimiter` — even *rejection signals* must be unforgeable. Cognitive output between processes is cryptographically protected from injection.

13. **Three-language SDK parity.** `sdk-go`, `sdk-python`, `sdk-typescript` — the cognitive substrate (governance resources, schemas, attestation format) is reproduced across three vendor-neutral SDKs. The externalization is *vendor-portable* signed cognition.

### What the Opposite Would Look Like

A pure cognition-in-context framework (Superpowers) optimizes the rolling conversation: skills load context as needed, but cognitive state is the conversation transcript itself. There is no `.active-task` sentinel; the agent remembers what task it's on.

A moderate prosthetic-cognition framework (Spec Kit, Claude Code) externalizes state to files but does not cryptographically sign the externalized record. Cognitive state is durable but not tamper-evident.

AI-SDLC is the first framework in the corpus to make the cognitive substrate *cryptographically verifiable*. The cognitive record becomes a publishable, third-party-verifiable artifact rather than a private workspace.

## Evidence

### Assumptions Explained

- **[ai-sdlc--llm-behavior--context-decays-needs-multi-source-re-injection](../assumptions/ai-sdlc--llm-behavior--context-decays-needs-multi-source-re-injection.md)** — The foundational architectural claim: context is unreliable, so cognition must be externalized.
- **[ai-sdlc--agent-capability--mcp-server-is-trusted-substrate](../assumptions/ai-sdlc--agent-capability--mcp-server-is-trusted-substrate.md)** — MCP as a cognitive substrate, not just a tool.
- **[ai-sdlc--agent-capability--cwd-walk-resolves-active-task](../assumptions/ai-sdlc--agent-capability--cwd-walk-resolves-active-task.md)** — Task identity lives in filesystem position.
- **[ai-sdlc--agent-capability--worktree-isolation-prevents-cross-task-bleed](../assumptions/ai-sdlc--agent-capability--worktree-isolation-prevents-cross-task-bleed.md)** — Cognitive isolation through filesystem isolation.
- **[ai-sdlc--agent-capability--telemetry-enables-pattern-mining](../assumptions/ai-sdlc--agent-capability--telemetry-enables-pattern-mining.md)** — Behavioral history externalized for inter-session learning.
- **[ai-sdlc--development-workflow--task-as-state-machine-via-folder-move](../assumptions/ai-sdlc--development-workflow--task-as-state-machine-via-folder-move.md)** — Task state machine is the filesystem.
- **[ai-sdlc--development-workflow--dsse-attestation-binds-review-to-content](../assumptions/ai-sdlc--development-workflow--dsse-attestation-binds-review-to-content.md)** — Cryptographic-attestation register foundational assumption.
- **[ai-sdlc--development-workflow--conventional-commits-with-aisdlc-references](../assumptions/ai-sdlc--development-workflow--conventional-commits-with-aisdlc-references.md)** — Conventional anchors as grep-able cognitive substrates.
- **[ai-sdlc--agent-capability--model-inherit-decouples-framework-from-tier](../assumptions/ai-sdlc--agent-capability--model-inherit-decouples-framework-from-tier.md)** — The cognitive substrate is portable across model tiers.

### Patterns Explained

- **[ai-sdlc--organizational--session-and-subagent-context-injection](../patterns/ai-sdlc--organizational--session-and-subagent-context-injection.md)** — Multi-source re-injection.
- **[ai-sdlc--organizational--declarative-governance-as-yaml-resource](../patterns/ai-sdlc--organizational--declarative-governance-as-yaml-resource.md)** — Cognitive state as schema-validated YAML.
- **[ai-sdlc--behavioral--just-in-time-context-via-mcp](../patterns/ai-sdlc--behavioral--just-in-time-context-via-mcp.md)** — JIT context retrieval.
- **[ai-sdlc--organizational--pattern-c-worktree-isolation](../patterns/ai-sdlc--organizational--pattern-c-worktree-isolation.md)** — Filesystem-based cognitive isolation.
- **[ai-sdlc--cognitive--metacognitive-progress-line-protocol](../patterns/ai-sdlc--cognitive--metacognitive-progress-line-protocol.md)** — Grep-able externalized metacognition.
- **[ai-sdlc--organizational--artifact-cascade-issue-to-pr](../patterns/ai-sdlc--organizational--artifact-cascade-issue-to-pr.md)** — 12-step derived-artefact cascade; each artifact is a cognitive substrate.
- **[ai-sdlc--organizational--rfc-spec-conformance-cascade](../patterns/ai-sdlc--organizational--rfc-spec-conformance-cascade.md)** — Three-language SDK parity carries the cognitive substrate across vendor boundaries.
- **[ai-sdlc--behavioral--verify-attestation-as-evidence-gate](../patterns/ai-sdlc--behavioral--verify-attestation-as-evidence-gate.md)** — Signed cognition is enforceable.
- **[ai-sdlc--behavioral--incremental-review-content-hash-skip](../patterns/ai-sdlc--behavioral--incremental-review-content-hash-skip.md)** — `contentHashV4` lets prior cognitive verdicts carry forward.

### Interceptions Explained

- **[ai-sdlc--attention-director--session-start-blocked-actions-injection](../interceptions/ai-sdlc--attention-director--session-start-blocked-actions-injection.md)** — Substrate-to-context injection at session start.
- **[ai-sdlc--priority-override--subagent-start-hook-vs-in-prompt](../interceptions/ai-sdlc--priority-override--subagent-start-hook-vs-in-prompt.md)** — Substrate re-injection at subagent boundaries.
- **[ai-sdlc--attention-director--mcp-get-governance-context-fallback](../interceptions/ai-sdlc--attention-director--mcp-get-governance-context-fallback.md)** — MCP as fallback substrate.
- **[ai-sdlc--attention-director--worktree-active-task-sentinel-resolution](../interceptions/ai-sdlc--attention-director--worktree-active-task-sentinel-resolution.md)** — Filesystem-resolved task identity.
- **[ai-sdlc--attention-director--skill-autocontext-load-on-session-start](../interceptions/ai-sdlc--attention-director--skill-autocontext-load-on-session-start.md)** — SKILL as autoContext substrate.
- **[ai-sdlc--failure-mode-countermeasure--dsse-attestation-content-hash-v4](../interceptions/ai-sdlc--failure-mode-countermeasure--dsse-attestation-content-hash-v4.md)** — Cryptographic-signature register's signature instance.
- **[ai-sdlc--failure-mode-countermeasure--auto-attestation-sign-mechanical](../interceptions/ai-sdlc--failure-mode-countermeasure--auto-attestation-sign-mechanical.md)** — Signed cognition is produced mechanically.
- **[ai-sdlc--security-countermeasure--github-output-heredoc-random-delimiter](../interceptions/ai-sdlc--security-countermeasure--github-output-heredoc-random-delimiter.md)** — Inter-process cognitive signals are cryptographically unforgeable.
- **[ai-sdlc--security-countermeasure--chore-commit-allowlist](../interceptions/ai-sdlc--security-countermeasure--chore-commit-allowlist.md)** — The attestation substrate is defended against psychological smuggling.

## Explanatory Power

### What This Theory Predicts

1. **New cognitive needs should be solved by adding externalized substrates**, not by extending agent prompts. Predict: if the framework discovers a new state-tracking need (e.g., "agent must remember which review round we're in"), the response will be a new file/schema, not a prompt addition.
2. **The cryptographic-attestation register should extend to more artifacts over time** — security-scan results, conformance verdicts, autonomy promotions could each become signed envelopes.
3. **Three-language SDK parity is the externalization theory's vendor-portability claim** — the cognitive substrate must work across language ecosystems because vendor-neutrality is part of the theory.
4. **Multi-source re-injection should expand with new context boundaries.** Predict: if a new context boundary emerges (e.g., a different harness type), a new re-injection layer will be added rather than relying on the agent to carry state across.
5. **The framework should resist any redesign that reduces externalization.** Proposals to "simplify by removing the .active-task sentinel" should be rejected on principle.
6. **Adopters who skip externalization should report context-window-related failures at higher rates.**

### Predictions Confirmed

- AISDLC-193.1 added `contentHashV4` (per-file binding) precisely to make the cognitive substrate survive a previously-uncovered context boundary (sibling-PR rebase).
- Three-language SDKs (`sdk-go`, `sdk-python`, `sdk-typescript`) each implement the same resource model, schemas, and adapters — the cognitive substrate is vendor-portable.
- The MCP server (`get_governance_context`, `get_review_policy`) was added as a *fourth* re-injection layer after SessionStart/SubagentStart/SKILL — substrate expansion as predicted.
- The conformance suite (`conformance/tests/v1alpha1/`) tests that adopter implementations preserve the externalization substrate (resource format, schema compliance, attestation verifiability).
- AISDLC-218's draft-flip is itself an externalized cognitive signal (the PR's draft state encodes "attestation not yet complete") — even runtime state has external substrates.

### Predictions Not Yet Tested

- **DSSE envelopes from one harness should be verifiable by another framework's tooling**, demonstrating the substrate's vendor-portability claim empirically. Testable by reading AI-SDLC envelopes from a non-AI-SDLC consumer.
- **Adopters who keep prompts but remove the MCP server should observe context-decay failures** more often than adopters who keep MCP and use stripped-down prompts.
- **The framework's substrate should accumulate state usefully over months**: telemetry streams should enable pattern mining that yields new short-circuits, the calibration log should improve DoR Stage A precision over time, the sa-scoring feedback store should improve admission accuracy.

## Cross-Framework Comparison

| Framework | Spectrum Position | Key Evidence |
|-----------|------------------|--------------|
| AI-SDLC | extreme prosthetic-cognition with cryptographic-attestation register | YAML governance + .active-task sentinel + MCP JIT + DSSE attestation + contentHashV4 + three-language SDK parity + grep-able anchors |
| BMAD-METHOD | strongly prosthetic-cognition with JIT loading | Step-file architecture, token budgets, file-distributed cognition |
| Claude Code | strongly prosthetic-cognition against unreliable context | Dream topic files + session memory + plan files + TodoWrite + compaction summaries |
| Get-Shit-Done | strongly prosthetic-cognition via files | Fresh context per agent; file-based state; SUMMARY.md distrust |
| Spec Kit | moderate hybrid (artifact cascade as external + templates in context) | Templates as in-context procedural cognition + artifact files as persistent external memory |
| OpenSpec | strong prosthetic-cognition (filesystem + CLI) | Per-change folders, checkbox tasks, CLI-emitted JSON instructions |
| PRD-Taskmaster | strongly prosthetic-cognition with mechanical substitution | Python script JSON contract substitutes for context; mechanical-substitution register |
| Superpowers | strongly cognition-in-context via skills | Skills load into context; minimal external state; transcript-resident cognition |

AI-SDLC's externalization theory is *the only one in the corpus that makes prosthetic cognition cryptographically tamper-evident* — peer prosthetic frameworks externalize state durably; AI-SDLC externalizes it verifiably.

## Interactions With Other Theories

- **Error Theory**: The architectural-tilt of the error theory directly produces the externalization theory: if psychological failures must be contained architecturally, the architecture must persist outside the fragile context window. Externalization is the substrate of architectural containment.
- **Compliance Theory**: Six-layer redundancy depends on the externalization substrate — the YAML files, hook scripts, schemas, and DSSE envelopes are the durable substrates that the redundant enforcement layers operate against. Without externalization, compliance is per-session ephemeral.
- **Quality Theory**: The DSSE attestation is *the* externalization theory's quality artifact — signed cognition is the form quality takes. The two theories are co-implementing: quality is signed, and signatures are quality.
- **Specification Theory**: The DoR config, calibration log, dor-corpus, refinement-verdict.v1 schema are externalized substrates for specification work. The DoR gate is enforceable only because specification state lives in files.
- **Autonomy Theory**: The autonomy ledger, sa-scoring exemplar bank, feedback store, drift monitor are all externalized substrates for measuring earned autonomy across long horizons. Autonomy works because the externalization theory carries trust history.
- **Novelty Theory**: The deterministic-then-semantic meta-pattern requires externalized state to recurse against — content hashes, schemas, sentinels, JSON envelopes are the substrates that the deterministic layer queries. Adaptive treatment is only possible because the substrate is externalized.
