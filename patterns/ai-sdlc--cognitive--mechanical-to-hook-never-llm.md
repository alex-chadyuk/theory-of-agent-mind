# Pattern: Mechanical-to-Hook, Never LLM

## Metadata
- **Framework**: AI-SDLC (plugin v0.8.1)
- **Domain**: cognitive
- **Pattern Type**: metacognition (meta-reasoning about when to invoke an LLM vs a deterministic substrate)
- **Rigidity**: mandatory (named as the framework's organizing design principle)
- **Date Cataloged**: 2026-05-11

## Source Evidence

### Primary Source

The maxim is named verbatim in the canonical pre-push hook:

- **File**: `.husky/pre-push`
- **Lines**: 16-20
- **Quote**:
> 3. Auto-sign attestation (AISDLC-133) — when the worktree has an active task + reviewer verdict file but no attestation at current HEAD, signs a chore commit on top + exits 1 with "re-push required". This removes the sign-attestation step from /ai-sdlc execute's LLM responsibility (per the 2026-05-01 "mechanical → hook, never LLM" design discussion).

The exact phrasing — **"mechanical → hook, never LLM"** — is referenced as the rationale for the AISDLC-133 / AISDLC-220 family of changes that moved deterministic operations out of the slash command body.

### Additional Occurrences

**Auto-attestation-sign rationale** (`scripts/check-attestation-sign.sh` header, lines 1-15):
> AISDLC-133: Auto-sign DSSE review attestation in the pre-push hook when verdict files exist. This removes the "sign-attestation" step from the LLM's responsibility per the "anything mechanical → hook/workflow, never LLM" pattern (2026-05-01 design discussion).
>
> Why this exists: `/ai-sdlc execute` Step 10 used to drive signing inline from the slash command body, which (a) consumed model context for a purely deterministic operation and (b) coupled signing to a successful main-session turn. Moving signing into pre-push makes it idempotent, automatic, and survives session restarts.

**Auto-task-move rationale** (CLAUDE.md "Hooks" section + `scripts/check-task-moved.sh`): the task file move from `backlog/tasks/` to `backlog/completed/` is performed by the pre-push hook, NOT by an LLM step in the slash command. The framework reaches for the hook because the move is a deterministic regex-detection + file rename.

**Rebase-resolver's mechanical/semantic split** (`ai-sdlc-plugin/agents/rebase-resolver.md` lines 18-32):
> Your job is to rebase a PR's worktree onto the latest `origin/main`, resolve the mechanical 80% of conflicts that don't need human judgment, and escalate the architectural 20% that do.

The resolver is the **next step up** from a hook — when the operation needs structured judgment but the rules can be enumerated, the framework writes the rules into a subagent prompt rather than letting an unscoped LLM reason about it.

**Review Principle 2 (Deterministic-First)** (`.ai-sdlc/review-principles.md` lines 12-16):
> ## 2. Deterministic-First
>
> If a linter, type checker, test suite, or CI check can catch it, don't report it.
> CI is authoritative for: lint, format, types, test failures, coverage, schemas.

The reviewer-side analog: if a deterministic gate can catch it, the LLM reviewer should not.

**DoR Stage A / Stage B split** (`pipeline-cli/src/dor/stage-b.ts` and `agents/refinement-reviewer.md`): structural / regex / link gates are Stage A (deterministic); semantic gates are Stage B (LLM). Stage A wins on definitive structural blocks — *the LLM doesn't get to override hard structural failures*.

**Triage** (`commands/triage.md`): "The orchestrator does the math; this skill's job is to detect the tracker, resolve the right config root, invoke `cli-admit`, and present the result with full provenance." — the LLM is the *presenter*, not the *decider*.

## Pattern Description

This is the framework's **organizing design heuristic**: for every operation, ask "Is this deterministic? If yes, it goes in a hook/script/CLI. If no, an LLM gets it."

Concretely, the framework asks of each step:
1. **Can the operation be expressed as a finite ruleset?** If yes → script / hook.
2. **Can it be expressed as a regex / structural check?** If yes → hook.
3. **Can it be expressed as a typed function?** If yes → TypeScript module in `pipeline-cli/`.
4. **Does it require judgment that the rules can enumerate?** If yes → a subagent prompt with explicit rules (e.g., `rebase-resolver`'s 5 mechanical rules).
5. **Does it require open-ended judgment?** Only then → an unconstrained LLM call.

The framework's posture is that **(1)–(4) are vastly cheaper, more reliable, and more auditable than (5)** — so the design pushes every operation as far up the determinism stack as it can go.

The maxim **"mechanical → hook, never LLM"** captures the strongest form: when the operation is at level (1) or (2), it MUST go in a hook. Using an LLM there is treated as a design defect to be fixed (AISDLC-133 and AISDLC-220 are both named "fixes" for prior LLM-driven mechanical operations).

This is **not** the same as the two-stage `deterministic-then-semantic` pattern (which is the *output* of this heuristic applied to evaluation surfaces). This pattern is the **organizing principle** that *produces* the two-stage shape — and the cli-does-math, the chore-commit-after-failed-gate, the mechanical-vs-semantic 80/20 rebase split, and the pre-push hook chain are all *applications* of the same heuristic.

## Underlying Theory

The framework's stated cost-asymmetry argument (`VISION.md`): **LLM decisions are expensive and probabilistic; deterministic decisions are cheap and reliable.** The framework reflexively applies this asymmetry at *every* design boundary:

- A deterministic operation costs near-zero, has zero variance, runs in milliseconds, is unit-testable, leaves a hermetic audit trail, and cannot be argued with by the model.
- An LLM operation costs API/subscription budget, has run-to-run variance, runs in seconds-to-minutes, can only be black-box-tested, leaves a less-structured trace, and *can* be rationalized around.

Given that asymmetry, the only principled answer is: **never let the LLM do what a hook can do.** Anywhere the framework finds itself using an LLM for a deterministic operation, the appearance is treated as a bug — leading to refactors like AISDLC-133 (moved attestation signing into a hook), AISDLC-220 (moved task-file moves into a hook), and the 2026-05-01 design discussion that explicitly named the maxim.

Two structural payoffs the framework reaps from this heuristic:

1. **LLM context budget is preserved for the irreducible-judgment cases.** Every mechanical operation moved to a hook gives the model more room to think about the actual hard problem.
2. **Deterministic operations cannot be skipped by a model that "thinks" they're not needed.** A hook fires unconditionally; an LLM step can be rationalized into a no-op. The hook is structurally stronger.

## Mechanism

### Structure

The heuristic produces a *layered* decomposition of every operation:

```
For each pipeline operation:

  level 1 — hook / shell script
    (deterministic, regex-detectable, file-system-driven)
    Examples: pre-push gate chain, task-file move, attestation sign,
              `enforce-blocked-actions.js`, `check-skip-ci-marker.sh`

  level 2 — CLI / TypeScript module
    (deterministic, structural, multi-step but pure)
    Examples: `cli-classify-pr`, `cli-admit` triage composite,
              `cli-incremental-decide`, DoR Stage A evaluator

  level 3 — rule-bounded subagent
    (structured judgment with enumerated rules)
    Examples: `rebase-resolver` with 5 mechanical rules + 4 escalations

  level 4 — unconstrained LLM
    (semantic judgment, open-ended)
    Examples: code-reviewer, security-reviewer, refinement-reviewer (Stage B),
              developer subagent's implementation phase
```

Every step is pushed as far *up* this stack (toward level 1) as the operation's nature allows. Promotion downward (e.g., LLM-driven attestation signing → hook-driven) is treated as the only kind of refactor that should always happen.

### Enforcement

- Code review (`review-principles.md` Principle 2 Deterministic-First) makes the heuristic part of the *reviewer's* mandate — reviewers should down-promote any LLM-driven operation that could be deterministic.
- The framework's commit history names refactors explicitly (AISDLC-133, AISDLC-220, AISDLC-203) as "moved from LLM to hook" — the heuristic is operationalized via versioned tickets, not just custom.
- The 2026-05-01 design discussion is treated as the *named precedent* — referenced in code comments and CHANGELOG entries.

### Variations

- **Hooks for the most mechanical** (pre-push, PreToolUse) — level 1.
- **TypeScript CLIs for multi-step deterministic work** (DoR Stage A, classify-pr, triage admit, incremental-decide) — level 2.
- **Rule-bounded subagents for enumerable-judgment work** (rebase-resolver) — level 3.
- **Unconstrained LLMs only for the residue** (code-reviewer, developer implementation) — level 4.

## Cross-References

### Relies On Assumptions
- `ai-sdlc--agent-capability--deterministic-pipeline-is-cheaper-than-llm-judgment` — the foundational cost-asymmetry assumption that motivates the heuristic
- `ai-sdlc--llm-behavior--agents-amplify-errors-under-uncertainty` — pushing operations to determinism narrows the uncertainty surface

### Protected By Interceptions
- `ai-sdlc--priority-override--hook-deny-overrides-prompt-instruction` — the structural form of "the hook beats the LLM"
- `ai-sdlc--behavioral-guardrail--set-euo-pipefail-pre-push` — preserves hook integrity so the determinism the heuristic relies on actually holds

### Composes With Patterns
The pattern is the **upstream meta-pattern** for many existing entries. The following are all *applications* of this heuristic at specific surfaces:

- `ai-sdlc--cognitive--two-stage-deterministic-then-semantic` — the heuristic applied to evaluation surfaces (DoR, triage, classifier, incremental review). See also the dedicated meta-pattern entry `ai-sdlc--cognitive--deterministic-then-semantic-recursive-meta-pattern` for the recursive form.
- `ai-sdlc--cognitive--cli-does-math-llm-presents` — the heuristic applied to triage scoring
- `ai-sdlc--cognitive--delegate-mechanical-escalate-semantic` — the heuristic applied to rebase conflicts
- `ai-sdlc--failure-mode-countermeasure--auto-attestation-sign-mechanical` — the heuristic applied to attestation signing (AISDLC-133)
- `ai-sdlc--failure-mode-countermeasure--auto-task-move-mechanical-not-llm` — the heuristic applied to task lifecycle moves (AISDLC-220)
- `ai-sdlc--failure-mode-countermeasure--mechanical-vs-semantic-80-20-split` — the 80/20 calibration at the rebase surface
- `ai-sdlc--economic--dor-stage-a-stage-b-deterministic-first` — the heuristic applied to DoR
- `ai-sdlc--llm-behavior--triage-llm-is-a-presenter-not-a-judge` — the heuristic stated as a behavioral norm for the triage LLM
- `ai-sdlc--llm-behavior--reviewers-flag-deterministic-issues-without-correction` — the heuristic at the reviewer surface (don't reflag CI-catchable issues)

### Instances Across Frameworks
- **PRD-Taskmaster** has `prd-taskmaster--organizational--tool-routing-by-determinism` — every operation classified deterministic-script vs judgment-AI. AI-SDLC's distinction is the **named maxim** and the operationalized refactor history (AISDLC-133/-220 etc.) that treats LLM-doing-mechanical-work as a *defect*.
- **OpenSpec** has CLI-JSON contracts for similar deterministic-first routing but doesn't elevate the heuristic to organizing-principle status.
- **Spec Kit** has a deterministic/LLM split between hooks and slash commands but lacks the rule-bounded-subagent intermediate level (level 3 above).
- **BMAD** uses sprint-based isolation rather than determinism-first as its primary organizing axis.

### Theory Linkage
This pattern *is* the operational form of AI-SDLC's **autonomy-theory** (graduated autonomy) at the design-time level: agents get autonomy ONLY over the residue determinism cannot decide. It also undergirds the **error-theory** (architectural side): errors are framed as architectural-design problems (the wrong layer was chosen) rather than agent-judgment problems. It is plausibly the most-load-bearing single design heuristic in the framework — the seed of which most other patterns are instances.

## Economic Attributes
- **Cost Tier**: low (hooks and CLIs are near-free; pushing operations down the stack reduces LLM spend)
- **When to Skip**: never — the heuristic is mandatory; deviations are treated as defects (e.g., AISDLC-133 was opened *because* signing-via-LLM was discovered to deviate)
- **Tradeoff**: gains low-variance auditable execution + LLM context-budget preservation at the cost of substantial engineering investment in the deterministic substrate (TypeScript CLIs, hook scripts, schema-validated YAML, rule catalogs)
