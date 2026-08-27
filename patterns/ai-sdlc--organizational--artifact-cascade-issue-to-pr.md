# Pattern: Artifact Cascade — Issue → DoR → Contract → Branch → PR → Attestation

## Metadata
- **Framework**: AI-SDLC (RFC-0011 + RFC-0012)
- **Domain**: organizational
- **Pattern Type**: artifact-cascade
- **Rigidity**: mandatory
- **Date Cataloged**: 2026-05-11

## Source Evidence

### Primary Source
- **File**: ai-sdlc-plugin/commands/execute.md
- **Lines**: throughout Steps 1-13
- **Quote**:
> ## Step 1 — Validate the task
> Read the task with `mcp__backlog__task_view` to render its full structure. Then verify:
> - **Status** is `To Do` or `In Progress` … If `Needs Clarification`, refuse — the Definition-of-Ready gate flagged the task as not yet executable.
>
> ## Step 2 — Compute branch name
> The branch pattern lives in `.ai-sdlc/pipeline.yaml` under `spec.backlog.branching.pattern` …
>
> ## Step 5 — Invoke the developer subagent
> Spawn the `developer` agent against the worktree. Build the prompt from the task content: title / description / ACs / refs / permittedExternalPaths …
>
> ## Step 10 — Mark task Done + write verdicts file + commit
> Build `acceptanceCriteriaCheck` — list all AC indices `[1..N]` by default. If reviewers explicitly contested any AC ("AC #3 not actually met" wording), drop those indices.

### Additional Occurrences

**Artifact graph** (from framework report):
- `Issue / Task` (`backlog/tasks/<id>.md` or GitHub Issue) — source artefact
- `DoR Verdict` (`.ai-sdlc/dor-corpus/` calibration log) — gate verdict on the issue
- `Developer Contract` (Step 5 prompt) — derived from task title, description, ACs, references, permittedExternalPaths
- `Branch` (`ai-sdlc/<issueIdLower>-<slug>`) — derived from issue ID + slug
- `Worktree` (`.worktrees/<task-id-lower>/`) — derived from branch
- `.active-task` sentinel — derived from task ID
- `Commit message` — derived from conventional commit type + task ID
- `Reviewer verdicts` (`.ai-sdlc/verdicts/<task-id-lower>.json`) — derived from reviewer agents reading the diff
- `DSSE attestation envelope` (`.ai-sdlc/attestations/<sha>.dsse.json`) — derived from verdicts + HEAD SHA
- `Pull Request` — derived from commit + PR title template + composed body
- `Sibling PRs` — derived from `permittedExternalPaths` + developer's filesChangedExternal
- `Final task file move` — `backlog/tasks/<id>.md → backlog/completed/<id>.md`

**Templates** (from `.ai-sdlc/pipeline.yaml`): `spec.backlog.branching.pattern`, `spec.backlog.pullRequest.titleTemplate`

**Schema cascade** (from framework report lines 161-170):
- `spec/schemas/artifacts/implementation.schema.json`
- `spec/schemas/artifacts/plan.schema.json`
- `spec/schemas/artifacts/pr.schema.json`
- `spec/schemas/artifacts/review.schema.json`
- `spec/schemas/artifacts/validation.schema.json`

## Pattern Description

A backlog task ships through a strict **cascade of derived artefacts**, each layer constraining the next:

```
Issue / Task (the original ask)
   │
   ↓ DoR Two-Stage Gate
DoR Verdict (admit | needs-clarification)
   │
   ↓ Step 5: build dev prompt
Developer Contract (task title + description + ACs + refs + permittedExternalPaths)
   │
   ↓ Step 2: compute branch
Branch Name (ai-sdlc/<issueIdLower>-<slug>)
   │
   ↓ Step 3: git worktree add
Worktree (.worktrees/<task-id-lower>/) + .active-task sentinel
   │
   ↓ Step 5b: developer subagent
Commit (conventional-commit type + scope + (TASK-ID) suffix)
   │
   ↓ Step 7b: 3 parallel reviewers
Reviewer Verdicts (.ai-sdlc/verdicts/<task-id-lower>.json)
   │
   ↓ Pre-push hook: sign DSSE
Attestation Envelope (.ai-sdlc/attestations/<HEAD-sha>.dsse.json with contentHashV3 + V4)
   │
   ↓ Step 11b: gh pr create --draft
Pull Request (title from pipeline.yaml template, body from composed sections)
   │
   ↓ Step 12: cross-repo writes
Sibling PRs (companion PRs per permittedExternalPaths)
   │
   ↓ Pre-push hook: task-moved
Task file moved to backlog/completed/<task-id>.md
   │
   ↓ Step 13: gh pr ready
PR flipped to ready_for_review → CI fires once → merge gate
```

Each layer:
1. **Has a schema** (where formal — `spec/schemas/artifacts/*.schema.json`)
2. **Derives deterministically from the previous layer** (no LLM creativity where a template suffices)
3. **Is verified by a downstream consumer** (verify-attestation, merge-queue rollup, reviewer JSON envelope contract)
4. **Has explicit cleanup** (`.active-task` deletion at Step 15)

## Underlying Theory

The framework's belief: **a complex SDLC flow is best decomposed as a chain of derived artefacts, each cheaper to verify than to create.** Three motivating ideas:

1. **Derivation determinism**: when the next layer is template-derivable from the previous (branch name from issue ID + slug; PR title from pipeline.yaml template), the framework does not delegate to LLM creativity. The template + a `compute-slug.mjs` script does the job deterministically.

2. **Cross-layer verification**: each artefact is consumed by the next layer's verifier (DoR verdict consumed by Step 1; commit SHA consumed by attestation signer; attestation consumed by verify-attestation). The cascade structure is itself the verification chain.

3. **Audit trail**: at any point, an operator can trace from the merged PR back through attestation → reviewer verdicts → commit → contract → DoR verdict → issue. The cascade is debuggable because each step preserves the inputs to the next.

The cascade composes with **artifact cleanup discipline** (`.active-task` deletion, task file move to `completed/`) so the trail doesn't pollute future tasks.

## Mechanism

### Structure

Each cascade step has a name, a producer, a consumer, and (where formal) a schema:

| Step | Producer | Consumer | Schema |
|------|----------|----------|--------|
| Issue → DoR Verdict | `cli-admit` + refinement-reviewer | Step 1 of /ai-sdlc execute | `refinement-verdict.v1.schema.json` |
| Task → Dev Contract | `buildDeveloperPrompt()` | developer subagent | (prompt template, no schema) |
| Issue ID + slug → Branch | `compute-slug.mjs` + `pipeline.yaml` | `git worktree add` | (pipeline.yaml pattern) |
| Branch → Worktree | `git worktree add` | developer's cwd | (filesystem) |
| Code changes → Commit | developer agent | reviewer agents | (conventional-commit lint) |
| Diff → Reviewer Verdicts | reviewer agents | aggregator (Step 8) | reviewer JSON envelope |
| Verdicts + HEAD SHA → Attestation | `sign-attestation.mjs` | `verify-attestation.yml` | `attestation.v3.schema.json` |
| Commit + template → PR | `gh pr create --draft` | merge-queue rollup | (PR body schema) |
| permittedExternalPaths → Sibling PR | Step 12 | sibling repo's CI | (filesystem allowlist) |
| Task ID + commit → Task File Move | `check-task-moved.sh` | merge gate | (filesystem) |

### Enforcement

- `spec/schemas/artifacts/*.schema.json` defines the formal artefact schemas
- Templates live in `.ai-sdlc/pipeline.yaml` (branching pattern, PR title template)
- Compute scripts are deterministic (no LLM); `compute-slug.mjs`, `sign-attestation.mjs --print-content-hash`
- Verifiers consume the upstream artefact and fail on mismatch (verify-attestation rejects on contentHash mismatch)
- The cascade is dogfooded — the framework's own development uses the same cascade
- Cleanup discipline: Step 0 sweep removes merged worktrees; Step 15 deletes `.active-task`; check-task-moved.sh ensures task file moves

### Variations

- **Code path** (full cascade): developer + reviewers + attestation + main PR
- **Docs-only path** (AISDLC-215): bypasses attestation pipeline via `paths-ignore` + inline `is-docs-only-changeset` check
- **Cross-repo path** (Step 12): additional sibling PRs derived from `permittedExternalPaths`
- **Rebase path** (`/ai-sdlc rebase`): re-derives content hash + re-signs attestation if changed

## Cross-References

### Relies On Assumptions
- Each derived artefact can be computed from the previous (no creative leap needed)
- Schemas at each layer prevent malformed cascades
- Verifiers consuming upstream artefacts catch cross-layer mismatches
- The cascade is debugger-friendly (each step preserves inputs)

### Protected By Interceptions
- Schema validation at each layer
- `verify-attestation.yml` catches cascade breaks (e.g., contentHash mismatch from a rebase)
- The merge-queue rollup is the final verification gate
- `enforce-blocked-actions.sh` prevents agents from tampering with cascade artefacts

### Composes With Patterns
- `ai-sdlc--cognitive--step-0-15-pipeline-decomposition` (the cascade is the artefact projection of the pipeline)
- `ai-sdlc--organizational--definition-of-ready-two-stage-gate` (DoR is the cascade's first verification)
- `ai-sdlc--behavioral--verify-attestation-as-evidence-gate` (attestation binds the cascade cryptographically)
- `ai-sdlc--organizational--declarative-governance-as-yaml-resource` (templates + schemas)

### Instances Across Frameworks
- **Spec Kit** has constitution → spec → plan → tasks → impl cascade; AI-SDLC's cascade is narrower (per task) but more verifier-rich
- **BMAD** `bmad--organizational--artifact-cascade-context-chain.md` — REQUIREMENTS → ROADMAP → CONTEXT → PLAN; AI-SDLC's cascade is execution-time, BMAD's is planning-time
- **OpenSpec** has CLI-JSON artifact graphs at similar granularity
- **PRD-Taskmaster** `prd-taskmaster--organizational--artifact-cascade-prd-to-tasks.md` — PRD → tasks; less elaborate post-task cascade

### Theory Linkage
Serves **specification-theory** (formal-translation side): the cascade is the framework's mechanism for translating issue intent into a verifiable chain of derivable artefacts. Also serves **quality-theory** (process-correct grounded by outcome verification): the cascade's correctness is verified at every layer, not just at the end.

## Economic Attributes
- **Cost Tier**: medium (schemas + verifiers + templates need maintenance; cascade execution is cheap)
- **When to Skip**: docs-only path skips attestation + reviewers; auto-pass DoR rules skip the gate for trusted automated PRs
- **Tradeoff**: gains end-to-end traceability + cross-layer verification at the cost of formalising every artefact's schema
