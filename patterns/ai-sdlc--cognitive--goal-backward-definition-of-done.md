# Pattern: Goal-Backward Definition of Done

## Metadata
- **Framework**: AI-SDLC (plugin v0.8.1)
- **Domain**: cognitive
- **Pattern Type**: goal-reasoning
- **Rigidity**: mandatory
- **Date Cataloged**: 2026-05-11

## Source Evidence

### Primary Source
- **File**: ai-sdlc-plugin/agents/developer.md
- **Lines**: 25-36
- **Quote**:
> ## Definition of Done — read this FIRST and last
>
> A task is NOT done until you have:
>
> 1. Committed the work
> 2. **Rebased onto `origin/main`** (`git fetch origin main && git rebase origin/main`)
> 3. **Pushed the branch to `origin`** (`git push --force-with-lease --set-upstream origin HEAD` — the rebase changed the SHA, so `--force-with-lease` is required and is the ONLY force-push variant permitted; never `--force` / `-f`)
> 4. **Opened a pull request as DRAFT via `gh pr create --draft` and captured the PR URL**
>
> > **Hard rule: you MUST rebase, push, and open the PR. Returning without rebasing, without pushing, or without opening the PR is INCORRECT.** It is not "the orchestrator's job" — it is YOUR job. Rebase + push + PR are not optional cleanup; they are core deliverables on equal footing with the commit itself.
>
> If you find yourself thinking "my role ends at commit, the orchestrator handles push + PR" — that thought is **wrong** and is the exact failure mode this prompt was rewritten to eliminate.

### Additional Occurrences

**Required field gate** (`agents/developer.md` lines 199-209):
> `prUrl` is **REQUIRED** for any successful run. The orchestrator treats `prUrl: null` as a failed run regardless of how many ACs you met or whether the commit landed cleanly.
>
> > **If you returned without `prUrl`, you have failed the task.**

**Definition in CLAUDE.md** ("Done semantics" section):
> All paths: task file is moved to `backlog/completed/` in the originating PR's own diff via the `scripts/check-task-moved.sh` pre-push hook.

**Reviewer DoD** (`.ai-sdlc/review-principles.md` §1 Evidence-First): findings must trace to "a concrete failure" — same backward-from-outcome reasoning applied to reviewer judgments.

**SKILL workflow expectations** (`skills/ai-sdlc-governance/SKILL.md` lines 53-64):
> When given a multi-step task, complete ALL steps before stopping:
> 1. Research the task by reading relevant files
> 2. Plan the approach
> 3. Implement the changes
> 4. Run typecheck, tests, lint, format
> 5. Commit
> 6. Push
> 7. Create a PR (but do NOT merge)
> 8. Report what was done and what remains

## Pattern Description

The framework reasons backward from the desired outcome — "the PR is open, draft, reviewable, with the task lifecycle landed atomically" — and derives every step the agent must perform as a *must-have* deliverable rather than an optional cleanup. The Definition of Done lists four named deliverables on **equal footing**:

1. Commit
2. Rebase
3. Push
4. Open PR (as draft) + capture URL

The framework refuses to treat any one as optional. The `prUrl` field is REQUIRED in the return envelope, and a null `prUrl` is a failed run **regardless of all other success signals** (ACs met, verifications passed, commit landed cleanly). The framing explicitly anticipates the agent's default failure mode ("my role ends at commit") and pre-rebuts it as the exact thought the prompt was rewritten to eliminate.

The pattern also surfaces in:
- **Test reviewer**: defers to codecov for numbers but asks "every new public function should have at least one test" — backward from `code is testable`
- **Refinement reviewer**: Gate 6 (done-state describable) is itself the goal-backward gate: *can a reviewer describe the user-visible end state from the issue body alone?*
- **Sweep step**: Step 0 sweeps merged worktrees because the goal-state is "worktrees only exist for active tasks"

## Underlying Theory

The framework's belief about LLM failure: **LLMs are biased toward incremental satisfaction (the commit is "complete enough") and away from holistic outcome verification.** Without a goal-backward DoD, agents stop at the first plausible completion point — the commit — and rely on downstream automation to recover from the gap. The framework's history records this failure 3 times in immediate sequence (AISDLC-160, 161, 162), which is why the developer prompt now repeats the rule and pre-rebuts the temptation.

The goal-backward derivation also gives the framework leverage over LLM hallucination: by naming `prUrl` as REQUIRED rather than aspirational, the framework converts "did you do all the steps?" (which the LLM may answer optimistically) into "did `prUrl` survive the JSON validator?" (which is mechanically checkable). The required-field structure is the externalisation of the goal-backward chain.

## Mechanism

### Structure

```
GOAL: PR is open as draft, reviewable, with task lifecycle complete

⇒ Must-have artefact 1: prUrl in return envelope
⇒ Must-have step: gh pr create --draft (precondition for prUrl)
⇒ Must-have step: git push (precondition for gh pr create)
⇒ Must-have step: git rebase origin/main (precondition for non-stale push)
⇒ Must-have step: git commit (precondition for push)
⇒ Must-have step: pnpm build && test && lint && format:check (precondition for trusted commit)
⇒ Must-have step: implement the AC (precondition for verification passing)
```

Each step is named in the prompt with a "[ai-sdlc-progress] <stage>: <status>" log line so the user-visible chain proves each precondition fired. The return JSON validator enforces the terminal `prUrl` field.

### Enforcement

- The "Definition of Done — read this FIRST and last" heading bookends the prompt
- WRONG-behavior examples are spelled out verbatim with AISDLC-160/161/162 attribution, making the failure mode mentally vivid
- The required-field schema (`prUrl: string | null`) fails the return envelope at the `validate-agent-output.ts` boundary if missing
- The post-DoD anticipation ("If you find yourself thinking 'my role ends at commit'…") interceptions are placed inline with the rule
- Two reinforcement loops: the developer commits + pushes + opens PR before returning; the pre-push hook signs the attestation against the actual head SHA, so a runtime check verifies the PR existence before the next step

### Variations

- **Developer subagent**: the canonical 4-step DoD
- **Refinement reviewer Gate 6**: goal-backward applied to issue authoring (can a human describe the end state?)
- **Test reviewer**: backward from "code under test is exercised by a real assertion"
- **CLAUDE.md task lifecycle**: backward from "task file in backlog/completed/" — file location is the source of truth

## Cross-References

### Relies On Assumptions
- LLMs default to local-incremental completion rather than goal-backward verification
- The desired outcome is concrete enough to enumerate must-have artefacts
- Reframing optional cleanup as a "core deliverable" raises the agent's salience of those steps
- A required schema field is more reliable than a prose-stated requirement

### Protected By Interceptions
- `validate-agent-output.ts` rejects returns with missing `prUrl`
- Pre-push hook (`check-attestation-sign.sh`) cross-validates that a real PR exists before the chore commit can land
- The orchestrator's one-retry-on-contract-violation gives the agent one chance to re-emit on JSON failure but no chance on missing-PR failure

### Composes With Patterns
- `ai-sdlc--behavioral--rebase-before-push-mandatory`
- `ai-sdlc--behavioral--reviewer-json-envelope-contract`
- `ai-sdlc--behavioral--anti-rationalization-pre-rebuttal`
- `ai-sdlc--organizational--task-lifecycle-atomic-with-pr`

### Instances Across Frameworks
- **PRD-Taskmaster** `prd-taskmaster--cognitive--goal-backward-smart-metrics.md` — same goal-backward framing applied to PRD success metrics
- **BMAD** `bmad--cognitive--goal-backward-acceptance-criteria.md` — applied at AC authoring time
- **Claude Code** `claude-code--cognitive--never-delegate-understanding.md` — different shape but same rejection of "the next step will catch it" reasoning

### Theory Linkage
Serves **quality-theory** (outcome-correct end of the spectrum): "good output" is defined by terminal artefacts (open PR, signed attestation, completed task file) rather than by following the right steps. The pattern is what tilts AI-SDLC toward outcome-correct on the spectrum despite its heavy process scaffolding.
