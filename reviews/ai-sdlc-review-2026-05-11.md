# Synthesis Review — AI-SDLC Phase 2 Extraction

- **Framework**: AI-SDLC (full autonomous SDLC + Claude Code plugin)
- **Reviewer**: synthesis-reviewer agent
- **Date**: 2026-05-11
- **Source root**: `/Users/chadyuk/Dropbox/Code/meta-think/ai-sdlc/`
- **Entries reviewed**: 47 assumptions + 52 patterns + 65 interceptions = **164 entries** + 479-line framework report
- **Spot-checks performed**: ~14 entries opened and cross-verified against source files

## 1. Coverage Score

**87 / 100**

### Justification

The extraction surface is unusually thorough for a framework of this size (164 entries, every per-category target met or exceeded). Quoted line numbers verified across the spot-check sample land correctly or within ±5 lines; the load-bearing surfaces (hooks, agent prompts, attestation pipeline, DoR gate, orchestrator failure-pattern catalogue, Pattern C worktree isolation, cross-harness independence, AISDLC-218 1-CI-per-PR meta-interception, docs-only short-circuit, chore-commit allowlist, GITHUB_OUTPUT injection defense) are all captured with strong evidence. Implicit-absence assumptions (no prompt-injection scanner, `Agent` tool blocked one level deep) are correctly named as such.

Points deducted for:

- **3 of the 9 named orchestrator failure modes are missing individual interception entries** (RebaseConflict, EnvHookFailure, AttestationVerifyMismatch). Each has a per-mode YAML budget + a dedicated handler file at `pipeline-cli/src/orchestrator/playbook/handlers/{rebase-conflict,env-hook-failure,attestation-verify-mismatch}.ts` worth ~3 entries each. They are subsumed under `orchestrator-budget-per-mode` but the framework report explicitly says "9 named failure modes" should each be captured (5 points).
- **7 review principles, only 6 captured.** "Scope Discipline" (principle 7 in `.ai-sdlc/review-principles.md`) has no entry; the other six are covered (Evidence-First, Deterministic-First, Trust Boundaries, Context Awareness, Severity Honesty, Signal Over Noise). The `behavioral-guardrail--max-files-per-change-limit` entry mentions scope discipline tangentially but doesn't name it as the durable reviewer principle (3 points).
- **`mcp-advisor/`, `dashboard/`, and `dogfood/runner/` were not inspected** (the framework report itself flagged this). Each is a structural surface; at least one entry each would be appropriate even just to record their existence and role (3 points).
- **`.husky/post-rewrite` is not captured** as a pattern or interception. It's an AISDLC-137 mechanism that auto-syncs the parent's `refs/heads/main` after a worktree rebase — directly relevant to the Pattern C / parallel-safety story (1 point).
- **Three SDK languages (sdk-go, sdk-python, sdk-typescript) and the conformance suite are subsumed under one umbrella pattern** (`rfc-spec-conformance-cascade`) without an explicit cross-language-parity assumption entry. The fact that AI-SDLC ships three SDKs to enforce vendor-neutrality is itself an assumption worth surfacing (1 point).
- The `set -euo pipefail` entry counts 6 gate scripts but actually applies to **9 shell files** in the repo (`gh-stacked-pr.sh`, `check-backlog-drift.sh`, `check-orchestrator-state.sh` are missing from its enumeration). Minor (already noted in §3 as an accuracy issue).

## 2. Gaps Found

### Genuine omissions (recommend filling)

1. **Three orchestrator failure modes lack individual interception entries.**
   - `RebaseConflict` (`pipeline-cli/src/orchestrator/playbook/handlers/rebase-conflict.ts`)
   - `EnvHookFailure` (`pipeline-cli/src/orchestrator/playbook/handlers/env-hook-failure.ts`)
   - `AttestationVerifyMismatch` (`pipeline-cli/src/orchestrator/playbook/handlers/attestation-verify-mismatch.ts`)
   - 6 of 9 modes (SecretScan, PushRace, VerificationFailure, ReviewerMajorOrCritical, LongRunningPR, StackedPRBaseSquashed) already have dedicated entries; the asymmetry is unjustified.
   - Each entry should follow the same template as `push-race-with-merge-queue.md`.

2. **Review-principle "Scope Discipline" has no entry.**
   - Source: `.ai-sdlc/review-principles.md` §7 (lines covering "Do not flag: Issues deferred to a future phase / Test patterns that differ from your expectation but exist / Code the current PR did not change").
   - The other 6 principles each got their own interception entry; this one is missing.
   - Suggested name: `ai-sdlc--thought--scope-discipline-do-not-flag-unchanged-code.md`.

3. **`.husky/post-rewrite` is not captured.** AISDLC-137 mechanism. Source: `/Users/chadyuk/Dropbox/Code/meta-think/ai-sdlc/.husky/post-rewrite`. Auto-syncs parent's `refs/heads/main` to `origin/main` after a worktree rebase. Relevant as either:
   - A `pattern--organizational--parent-ref-auto-sync-on-rebase` (extension of Pattern C), or
   - An `interception--failure-mode-countermeasure--stale-parent-main-after-rebase` (defense against the "main 10↓" stale-editor failure).

4. **`mcp-advisor/` directory is entirely uncaptured.** The framework report itself flagged this as "not inspected in this structural pass." Worth at minimum one entry recording its purpose (separate MCP server for advisory tools, distinct from the plugin's MCP server) so downstream theory extraction knows it exists.

5. **`dashboard/` (Next.js web dashboard) is uncaptured.** Per framework report, the live operator surface is the TUI, but the dashboard exists. At minimum a pattern note distinguishing TUI (primary) from dashboard (secondary/legacy/web-based) for the operator-interaction story.

6. **`dogfood/` runner architecture is uncaptured.** It's a different orchestration entry-point (`pnpm --filter @ai-sdlc/dogfood watch`) with **different billing** (API key, not subscription) — explicitly called out in CLAUDE.md's "Canonical execution paths" table as "Tier 2 = API key billing." There IS a `subscription-vs-api-key-billing-routing` economic pattern that touches it, but the dogfood/runner subsystem itself (different `SubagentSpawner` impls, different worktree-pool logic) is not surfaced as a pattern.

7. **Conformance suite (`conformance/tests/v1alpha1/`) is not captured as its own pattern.** It is subsumed under `rfc-spec-conformance-cascade`, but the conformance-suite-as-adopter-shipping-contract concept deserves explicit surfacing. Source: `/Users/chadyuk/Dropbox/Code/meta-think/ai-sdlc/conformance/{README.md,runner,tests}`.

8. **Cross-language SDK parity is uncaptured.** `sdk-go/`, `sdk-python/`, `sdk-typescript/` each implement the SAME resource model (adapters, agents, audit, builders, compliance, core, metrics, operator, policy, reconciler, security, telemetry). The framework's bet that vendor-neutrality requires three-language SDK parity is an assumption that should be named. Suggested entry: `ai-sdlc--development-workflow--vendor-neutrality-requires-three-sdk-parity.md`.

9. **`.husky/pre-commit` chain is partially captured.** The drift gate is covered, but `lint-staged` + `pnpm typecheck` (the two front-of-chain commands) are not surfaced as interceptions. They're not exotic but they ARE part of the pre-commit defense surface and should be enumerated.

10. **GitHub workflows `auto-rebase-open-prs.yml`, `auto-enable-auto-merge.yml`, `merge-queue-passthrough.yml`, `release.yml`, `verify-mcp-bundle.yml`, `dor-ingress.yml`, `ai-sdlc-route.yml`, `ai-sdlc-triage.yml`, `ai-sdlc-admit.yml`, `ai-sdlc-fix-ci.yml`, `ai-sdlc-sa-feedback.yml`, `ai-sdlc-slack-issue.yml`, `ai-sdlc.yml`** — only `ai-sdlc-gate.yml`, `verify-attestation.yml`, and `ai-sdlc-review.yml` are deeply mapped. The other 14 are flagged in the framework report but no entries capture their roles. Specifically `auto-rebase-open-prs.yml` is a load-bearing automation in the long-running-PR story and deserves at least one entry.

11. **`paths-ignore` + inline-detector docs-only pattern as a two-event-source pattern.** The `docs-only-pipeline-short-circuit` entry captures the high level, but the *technical* pattern of "GitHub `paths-ignore` only works on `pull_request` events, NOT on `merge_group`, so we need both `paths-ignore` AND an inline `is-docs-only-changeset.mjs` invocation" is an architectural insight that could be its own attention-director or organizational pattern.

### Items confirmed adequately covered (initial concern allayed)

- AISDLC-218 1-CI-per-PR meta-interception: covered by `behavioral--one-ci-run-per-pr-via-draft-flip` + `behavioral-guardrail--draft-pr-until-attestation-complete` + `threat-model--one-ci-run-per-pr-is-the-cost-target`. Good triangulation.
- `set -euo pipefail`: captured (`behavioral-guardrail--set-euo-pipefail-pre-push`). Minor under-enumeration noted below.
- 7 reviewer principles: 6 of 7 captured (Scope Discipline is the gap, see above).
- `validateAgentOutput`: captured (`failure-mode-countermeasure--json-envelope-contract` + `agent-capability--subagent-returns-valid-json-envelope`).
- SessionStart / SubagentStart hooks: captured (`session-start-blocked-actions-injection` + `priority-override--subagent-start-hook-vs-in-prompt` + `llm-behavior--context-decays-needs-multi-source-re-injection`).
- Trusted-reviewers / ed25519: captured indirectly via attestation entries + `verify-attestation-as-evidence-gate`.

## 3. Accuracy Issues

### Verified-correct citations (representative sample)

- `developer.md:135` skip-ci substring rule — verified.
- `developer.md:137-159` progress-line protocol — verified.
- `code-reviewer-codex.md:29-30` dangerous-bypass rule — verified.
- `code-reviewer-codex.md:130` stdin flag rationale — verified.
- `execute.md:19, 818-1040, 898` AISDLC-218 draft-flip — verified.
- `.husky/pre-push:28` `set -euo pipefail` — verified.
- `verify-attestation.mjs:391-438` chore-commit allowlist — verified (regex declaration at line 408; the cited range of 391-438 is the docstring + declaration block — acceptable).
- `verify-attestation.mjs:74-106` GITHUB_OUTPUT heredoc — verified.
- `orchestrator-failure-patterns.yaml:20-58` — verified (9 patterns).
- `harness/independence.ts:27-49` `enforceIndependence` — verified.

### Issues found

1. **`ai-sdlc--behavioral-guardrail--set-euo-pipefail-pre-push.md`** — Source enumeration lists 6 gate scripts; the actual repo has 9 shell files carrying `set -euo pipefail`:
   - Missing: `scripts/gh-stacked-pr.sh:40`, `scripts/check-backlog-drift.sh:51`, `scripts/check-orchestrator-state.sh:20`.
   - Severity: minor (entry's claim is "applied uniformly across every governance script" — true in spirit, but the explicit enumeration undercounts).
   - **Fix proposed: inline edit** to expand the list. See §3.1 below.

2. **`ai-sdlc--security-countermeasure--codex-stdin-redirect-not-args.md`** — The entry describes the mechanism as `codex exec ... - < /tmp/prompt-file.txt` (shell file-redirect with `-` flag). The agent prompt at `code-reviewer-codex.md:117` does specify this. HOWEVER, the actual implementation in `scripts/codex-spawn-agent-bridge.mjs` (which is the canonical `CODEX_SPAWN_AGENT_BIN` bridge for `--spawner codex`) uses **a different mechanism**: it calls `spawn('codex', ['exec', '-s', 'read-only', ..., '--file', promptFile])` with `stdio: ['ignore', 'pipe', 'pipe']` — i.e., `--file` flag NOT stdin redirect. The entry correctly quotes what the AGENT PROMPT says, but the inference "stdin redirect is the structural defense" is partially misleading — the bridge script uses temp-file-with-`--file`, while only the in-agent path (when an agent constructs the Bash command itself) uses stdin redirect. Both achieve the same goal (avoid ARG_MAX + shell-meta), but the entry conflates them.
   - Severity: minor (the high-level claim — "don't pass diff via CLI args" — is correct in both paths).
   - **Fix recommended: not inline** (would require expanding the entry significantly). Add a note acknowledging the two paths.

3. **`ai-sdlc--organizational--pattern-c-worktree-isolation.md`** — `Source Evidence > Primary Source` cites "ai-sdlc/CLAUDE.md (Pattern C routing section)" but no line numbers. Other primary-source entries in the corpus include line numbers. Minor consistency issue.
   - Severity: very minor.
   - **No fix proposed**; line numbers in the long CLAUDE.md can be added in a future maintenance pass.

4. **Failure-mode-countermeasure entries vs the `9 named modes` count.** The `orchestrator-budget-per-mode` entry says "9 named modes covering most observed failure surfaces" but only 6 modes have dedicated entries. This is not a misquote, but the asymmetry is undocumented.
   - Severity: medium (a reader querying for `EnvHookFailure` interception will find nothing).
   - **Fix: dispatch interception-cataloger to create 3 missing entries** (RebaseConflict, EnvHookFailure, AttestationVerifyMismatch) — flagged in §7 verdict.

5. **`ai-sdlc--patterns--organizational--rfc-spec-conformance-cascade.md`** — quotes "30+ RFCs (RFC-0001 through RFC-0033, gaps at 20/21/27)" from the framework report, NOT from a source file directly. The pattern entry's primary-source citation is the framework report's lines 161-170 rather than spec/rfcs/README.md. Acceptable but unusual (most entries cite source files directly).
   - Severity: very minor.

### 3.1 Accuracy Issues Fixed Inline

I have made the following inline edit (≤10 entries threshold satisfied):

- **`ai-sdlc--behavioral-guardrail--set-euo-pipefail-pre-push.md`** — expanded the mechanism + evidence enumeration to list all 9 shell files carrying `set -euo pipefail` (previously listed 6). Edit applied at the "Mechanism" section.

No other inline edits applied; the remaining issues either require larger rewrites or are too minor to warrant editing.

## 4. Contradictions

I found **no hard contradictions** between entries — every entry cross-references plausibly, and the framework's own internal consistency (very high — the project dogfoods its own analysis surfaces) is reflected.

### Soft-conflict candidates (not contradictions; potential consolidations)

1. **`ai-sdlc--organizational--pre-push-gate-load-bearing-order` (pattern) AND `ai-sdlc--priority-override--pre-push-gate-load-bearing-order` (interception)** — same name, intentionally projected through two lenses (pattern = "what is the order"; interception = "how is the order enforced"). Acceptable; the consistency-checker may want to verify they don't drift apart over time.

2. **`ai-sdlc--behavioral--review-input-data-fence` (pattern) AND `ai-sdlc--attention-director--review-input-data-fence` (interception)** — same name. Same justification as above.

3. **`ai-sdlc--organizational--three-parallel-reviewers-with-independence` (pattern) AND `ai-sdlc--organizational--cross-harness-review-with-independence` (pattern)** — two patterns about reviewer architecture but at different abstraction levels (fan-out structure vs harness-independence rule). I confirmed the bodies are NOT duplicates; they describe complementary slices. Acceptable.

4. **Three "three-attempt-iteration-cap" entries:**
   - `patterns/ai-sdlc--behavioral--three-attempt-iteration-cap.md`
   - `interceptions/ai-sdlc--behavioral-guardrail--rebase-resolver-three-attempt-cap.md`
   - `patterns/ai-sdlc--economic--rebase-resolver-three-attempt-cap.md`
   - Three different lenses on the same mechanism (behavioral pattern, guardrail interception, economic cost-cap). Looks intentional, but flag for the consistency-checker — three is a lot of overlap.

5. **Subagent autonomy on harness:** `code-reviewer-codex` declares `requiresIndependentHarnessFrom: [implement]`; the `cross-harness-independence-enforcement` entry says "if the implementer was Codex, the code+test reviewers must NOT be Codex." Both are consistent. However, the `agent-capability--subagents-cannot-spawn-agents` entry says plugin subagents cannot use the `Agent` tool — this is consistent but the *implication* (orchestration moved to slash command body, see AISDLC-69.2 / AISDLC-82 / AISDLC-98) appears in multiple entries with slightly different framing. Not a contradiction; a stylistic redundancy.

## 5. Missing Insights

These are non-obvious observations the analysis should have surfaced. Each one is implied by the entries-already-present but never explicitly stated as a finding.

1. **Layer-redundancy as the framework's primary defense strategy.** The same rule (e.g., "never `gh pr merge`") is enforced in *six* places: the agent prompt "Hard rules", the `agent-role.yaml` `blockedActions` list, the SessionStart hook's `additionalContext`, the SubagentStart hook's tighter context, the PreToolUse `enforce-blocked-actions.sh` hook, and the PermissionRequest `permission-check.sh` hook. **No single entry names "six-layer redundancy" as the architectural pattern.** This is the framework's most-distinctive trait among analyzed frameworks (others typically use 1-3 layers) and deserves a top-level meta-pattern entry like `ai-sdlc--organizational--six-layer-redundancy-for-hard-rules.md`.

2. **The "mechanical → hook, never LLM" maxim is the framework's organising principle, but it's not surfaced as a top-level pattern.** It's quoted in the `.husky/pre-push` comments and referenced in several entries (`failure-mode-countermeasure--auto-task-move-mechanical-not-llm`, `failure-mode-countermeasure--mechanical-vs-semantic-80-20-split`), but it deserves its own cognitive or organizational pattern entry as the central design heuristic. The framework's most-quotable line ("mechanical → hook, never LLM") goes uncaptured as a first-class pattern.

3. **AI-SDLC frames "silent fallback" as a deeper threat than "noisy failure".** This is the basis for `set -euo pipefail`, the `[skip ci]` gate, the merge-queue rebase invalidation handling, and the retired docs-only-fallback workflows. The `silent-ci-suppression-is-the-worst-failure` assumption captures one instance, but the framework's broader **anti-silent-pass posture** (honest failure modes > available silent passes) is a meta-assumption worth surfacing as `ai-sdlc--threat-model--silent-pass-is-worse-than-noisy-fail.md`.

4. **The framework treats *operators* as a population to be retrained, not just supported.** The "decision steward not reviewer" repositioning (captured in `user-interaction--operator-is-decision-steward-not-reviewer`) is one instance, but the broader pattern — frontloaded decisions, paren-quoted-form workaround, promotion-runbook discipline, the "treat them as read-only" remote-agents policy — collectively suggests the framework is *redesigning the operator role*, not just constraining the agents. This meta-observation is implied by multiple entries but never said outright.

5. **The two-stage DoR (deterministic A then LLM B) is mirrored *recursively* across the framework.**
   - DoR itself: Stage A regex/link check → Stage B LLM (`refinement-reviewer`)
   - Reviewer epistemology: Deterministic-First principle (CI checks first, semantic review second)
   - Cascade verification: schema validation first, semantic review second
   - Rebase: mechanical conflicts auto-resolved, semantic conflicts escalate
   - Triage scoring: deterministic + structural + LLM scoring layers
   - **No entry names this recursive structure.** Suggested: `ai-sdlc--cognitive--deterministic-then-semantic-as-recursive-meta-pattern.md`.

6. **The `[ai-sdlc-progress]` prefix is grep-able by design — externalised metacognition.** The `metacognitive-progress-line-protocol` entry captures this but doesn't connect it to the *broader* pattern of grep-able anchors across the framework (e.g., `(AISDLC-N)` in commit subjects for `check-task-moved.sh` to detect; `chore: auto-close AISDLC-N (AISDLC-220)` for the gate's no-op idempotency; `chore: auto-sign attestation for <task-id>` for the chore-commit allowlist). The framework consistently uses **prefix-based markers as inter-process signals** — worth its own pattern.

7. **The framework's *cost asymmetry* argument is its central economic thesis, but is mostly captured as a quote** (`economic--frontloaded-decisions-as-central-thesis`) rather than as the through-line of the economic-pattern corpus. A cross-cutting essay (or a top-level economic pattern) would surface that almost every economic entry — DoR Stage A, mechanical-vs-semantic, draft-flip, docs-only short-circuit, mockspawner — descends from "cheap-now-vs-expensive-later." The economic patterns are individually-strong; the **family-level theory is absent**.

8. **The framework explicitly designs *against operator over-reach*** (operator-as-decision-steward, autonomy-ledger demotion, single-push-owner, hook deny overrides prompt). The companion shape — designing *against operator under-reach* (operator-overrides-as-first-class-signals, soft-mandatory gates with maintainer override, promotion runbooks) — is also captured but the **tension between the two postures** (constrain operators / empower operators) is not explicitly surfaced. This is a candidate for the Phase 3.5 theory work, but the synthesis-extractor should note it.

9. **The `Agent` tool absence in subagents is a *platform constraint shaped into an architectural pattern*.** The framework didn't design the slash-command-body-as-orchestrator pattern by choice; it was forced by Claude Code's empirical behaviour (AISDLC-69.2). The corpus correctly captures the constraint, but the **broader insight — "framework architecture is shaped by platform limits as much as by design intent"** — deserves a meta-observation. It would be relevant to the comparing-frameworks phase: BMAD assumes subagent-spawning works recursively; AI-SDLC is shaped by the opposite assumption being true.

10. **Three SDKs in three languages is a major investment that signals an assumption about vendor-neutrality**, but no entry asks "what does the framework gain by paying three-language-parity cost?" The `rfc-spec-conformance-cascade` mentions the SDKs but doesn't probe the economic / political logic. This is also a Phase 3.5 hook.

## 6. Commendations

Particularly strong findings worth highlighting:

1. **`patterns/ai-sdlc--organizational--pattern-c-worktree-isolation.md`** — exemplary entry. Multi-source synthesis (CLAUDE.md + execute.md + worktree-mutex.ts + .gitignore + Step 0.5 + Step 15), clear theory section, "fan-out without coordination" framing is non-obvious and accurate. The mechanism / structure / enforcement / variations breakdown is a template-worthy example.

2. **`patterns/ai-sdlc--economic--docs-only-pipeline-short-circuit.md`** — the **four-enforcement-layer enumeration** (paths-ignore on PR + inline detection on merge_group + CI rollup detect job + pre-push attestation auto-approve) is precisely the kind of insight that distinguishes a good extraction from a great one. Quoted cost data ("~$0.03-0.15 per docs PR + ~10+ min CI compute") makes the economic argument concrete.

3. **`assumptions/ai-sdlc--threat-model--no-explicit-prompt-injection-scanner.md`** — exemplary `implicit-absence` entry. The "AI-SDLC reveals its threat model not by what it scans, but by what it doesn't" framing is the kind of meta-observation that comparing-frameworks will use heavily. Contrast against GSD's posture is a strong cross-framework probe.

4. **`interceptions/ai-sdlc--security-countermeasure--chore-commit-allowlist.md`** — captures a subtle attack class (chore-commit smuggling) with full provenance (AISDLC-76 / 84 / 85 / 92). The "Meta-security-countermeasure: protects the DSSE attestation pattern's threat model" framing accurately positions this as a meta-defense, not just a defense.

5. **`interceptions/ai-sdlc--security-countermeasure--github-output-heredoc-random-delimiter.md`** — finds a defense almost no other framework would have (256-bit random delimiter to prevent GITHUB_OUTPUT injection). The "even rejection outputs must be unforgeable" theory-linkage line is excellent.

6. **`patterns/ai-sdlc--organizational--artifact-cascade-issue-to-pr.md`** — captures the **12-step derived-artefact cascade** with deterministic-derivation theory. The schema-cascade observation (each artefact has a JSON Schema; producer/consumer/schema table) is structurally insightful.

7. **`assumptions/ai-sdlc--agent-capability--subagents-cannot-spawn-agents.md`** — empirically-grounded with explicit version history (AISDLC-69.2 / 82 / 98). The "platform constraint shaped into architectural pattern" insight, while not made explicit (see §5.9), is implicit in the entry's framing. Strong.

8. **`patterns/ai-sdlc--cognitive--metacognitive-progress-line-protocol.md`** — distinguishes the framework's grep-able `[ai-sdlc-progress]` discipline from generic progress reporting; the "stage commitment as anti-skip" framing is a non-obvious insight about LLM agent behaviour.

9. **`interceptions/ai-sdlc--priority-override--single-push-owner-policy.md`** — captures a subtle distributed-systems insight (atomic re-sign + push requires single-actor control) and the "ownership-by-layer-position, not by runtime-negotiation" theory linkage is precise.

10. **`patterns/ai-sdlc--economic--feature-flag-staged-rollout.md`** — captures the corpus-rigorous-promotion-runbook pattern across four subsystems (DEPS_COMPOSITION, AUTONOMOUS_ORCHESTRATOR, TUI, DoR enforce-mode) with the right level of abstraction. The "defaults are sticky → default-on is a commitment" framing is durable.

## 7. Verdict

**MINOR_REVISIONS**

### Summary

The Phase 2 extraction is genuinely strong: 164 entries with high accuracy across the spot-check sample, exemplary coverage of the load-bearing surfaces, and several patterns (worktree isolation, docs-only short-circuit, chore-commit allowlist, GITHUB_OUTPUT heredoc, AISDLC-218 draft-flip, no-prompt-injection-scanner absence) that are template-worthy. The framework's six-layer redundancy posture and "mechanical → hook, never LLM" maxim are implicit in many entries but not surfaced as top-level meta-patterns — these are the most-noticeable insight-quality gaps.

The minor revisions needed before Phase 3.5 proceeds:

1. **Create 3 missing failure-mode interception entries** (RebaseConflict, EnvHookFailure, AttestationVerifyMismatch) — straightforward, mirror the existing 6 failure-mode entries. Each handler file is at `pipeline-cli/src/orchestrator/playbook/handlers/{rebase-conflict,env-hook-failure,attestation-verify-mismatch}.ts`.
2. **Create the "Scope Discipline" review-principle entry** to match the other 6 principles. Source: `.ai-sdlc/review-principles.md` §7.
3. **Create one entry each for `mcp-advisor/`, `dashboard/`, `dogfood/runner/`** (acknowledged gaps from framework report). These can be lightweight structural-acknowledgement entries.
4. **Create the `.husky/post-rewrite` interception** (AISDLC-137 parent-ref auto-sync). Source: `.husky/post-rewrite`.

Recommended additional **insight-level** entries (would meaningfully raise the analysis ceiling but not block Phase 3.5):

5. `ai-sdlc--organizational--six-layer-redundancy-for-hard-rules.md` — surfaces the framework's most-distinctive trait.
6. `ai-sdlc--cognitive--deterministic-then-semantic-as-recursive-meta-pattern.md` — captures the across-corpus recursion of the two-stage pattern.
7. `ai-sdlc--organizational--mechanical-not-llm-as-organising-principle.md` — promotes the maxim to a first-class pattern.
8. `ai-sdlc--threat-model--silent-pass-is-worse-than-noisy-fail.md` — captures the broader anti-silent-pass posture.
9. `ai-sdlc--organizational--grep-able-prefix-markers-as-inter-process-signals.md` — connects the `[ai-sdlc-progress]` + `(AISDLC-N)` + `chore: auto-*` family.
10. `ai-sdlc--development-workflow--vendor-neutrality-requires-three-sdk-parity.md` — surfaces the three-language-SDK assumption.

If items 1-4 are completed inline before Phase 3.5, accept. Items 5-10 can be added during Phase 3.5 (theory extraction) or deferred to a follow-up.

### Re-dispatch needed?

Not required. The recommended additions are small enough to be done inline rather than via a full Phase 2 re-run. None of the four agents (assumption-extractor, pattern-recognizer, interception-cataloger, framework-analyzer) produced output low-quality enough to warrant re-dispatch.

### Accuracy Issues Fixed Inline

- `ai-sdlc--behavioral-guardrail--set-euo-pipefail-pre-push.md` — expanded the source enumeration from 6 to 9 shell scripts. See §3 issue #1 and §3.1.

No other inline edits made; the remaining accuracy concerns are either too minor to warrant editing or too large to be a "quick fix."
