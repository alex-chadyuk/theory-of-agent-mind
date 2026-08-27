# Pattern: Three Parallel Reviewers with Harness Independence

## Metadata
- **Framework**: AI-SDLC (plugin v0.8.1)
- **Domain**: organizational
- **Pattern Type**: fan-out-fan-in (with review-gate component)
- **Rigidity**: mandatory
- **Date Cataloged**: 2026-05-11

## Source Evidence

### Primary Source
- **File**: ai-sdlc-plugin/commands/execute.md
- **Lines**: 527-558
- **Quote**:
> Spawn **only the reviewers in `$SELECTED`** in parallel (single message, N Agent tool calls where 0 ≤ N ≤ 3). For each name in `$SELECTED`, dispatch the matching subagent type per the table above.
>
> Each spawned-reviewer prompt should contain:
> - The review diff (full or delta per the incremental gate)
> - The task title, description, AC list
> - Contents of `.ai-sdlc/review-policy.md` if present
> - The branch name + base (`main`)
>
> Each returns a verdict JSON: `{ approved, findings, summary }`.

### Additional Occurrences

**Agent frontmatter** (`agents/code-reviewer.md`, `test-reviewer.md`, `security-reviewer.md`):
```yaml
requiresIndependentHarnessFrom:
  - implement
```

**Cross-harness rationale** (`skills/ai-sdlc-governance/SKILL.md` Cross-harness review section):
> Two Codex reviewer variants ship alongside the Claude variants:
> | code-reviewer | claude-code | Default code review |
> | test-reviewer | claude-code | Default test review |
> | code-reviewer-codex | codex | Claude-developed PRs reviewed by Codex |
> | test-reviewer-codex | codex | Same as above for test coverage |
>
> All four return the same `{ approved, findings, summary }` envelope — Step 8 aggregation is harness-agnostic.
>
> **`security-reviewer` stays on Claude** for reasoning-heavy OWASP analysis.

**Server-side enforcement** (`orchestrator/src/harness/independence.ts`): the harness independence checker refuses to dispatch a reviewer on the same harness as the implementer. `verify-attestation.yml` enforces server-side at merge gate.

**Operator harness warning** (`commands/execute.md` lines 532-537):
> ```bash
> if which codex >/dev/null 2>&1; then
>   HARNESS_NOTE=""
> else
>   HARNESS_NOTE="⚠ INDEPENDENCE NOT ENFORCED (codex unavailable, fell back to claude-code)"
> fi
> ```

**Aggregation** (Step 8 — `commands/execute.md` lines 559-569): combines `findings` arrays across all reviewers; any `critical`/`major` → enter iteration loop; all approved → proceed.

## Pattern Description

After the developer subagent commits, the framework spawns **three parallel reviewer subagents** in a single LLM-API turn (one message containing three Agent tool calls):

| Reviewer | Focus | Disallowed tools | Harness rule |
|----------|-------|------------------|--------------|
| `code-reviewer` | Logic errors, code quality | Edit, Write, AgentTool | `requiresIndependentHarnessFrom: implement` |
| `test-reviewer` | Test coverage, edge cases | Edit, Write, AgentTool | `requiresIndependentHarnessFrom: implement` |
| `security-reviewer` | OWASP top 10, trust boundaries | Bash, Edit, Write, AgentTool | `requiresIndependentHarnessFrom: implement` |

Each reviewer returns the same envelope `{approved, findings, summary}` so the aggregator can combine verdicts without knowing the harness.

The **independence rule** says: if the developer ran on Claude Code, the code-reviewer and test-reviewer must run on Codex (or vice versa). The framework ships Codex bridge variants (`code-reviewer-codex`, `test-reviewer-codex`) so harness diversity is enforceable. Security reviewer stays on Claude because OWASP analysis benefits more from reasoning depth than from harness independence.

If Codex is unavailable, the framework falls back to claude-code reviewers but **emits a harness note** (`⚠ INDEPENDENCE NOT ENFORCED`) into the aggregated summary so the operator sees the degraded mode.

## Underlying Theory

The framework's belief: **a single agent reviewing its own work has a structural conflict of interest, and parallel review by different perspectives reduces both the false-negative and false-positive rates.** Three convergent benefits:

1. **Three perspectives, three blind spots**: code-reviewer optimises for logic errors; test-reviewer for assertion quality; security-reviewer for trust-boundary violations. A single "review" agent would multiplex these and dilute each. Three specialists produce better recall.
2. **Harness independence**: if the implementer's harness has a systematic blind spot (a model quirk, a context-window optimisation), a reviewer on the *same* harness inherits the blind spot. Cross-harness review breaks the correlation.
3. **Parallel time**: three Agent calls in one message run concurrently in the harness, so the time cost is `max(t1, t2, t3)` rather than `sum`.

The framework's commitment to harness independence is server-enforced at the attestation verifier — a missing or wrongly-harnessed reviewer breaks the DSSE envelope verification and blocks merge. The pattern isn't aspirational; it's structurally bound.

## Mechanism

### Structure

```
Step 7 (assemble context):
  git diff origin/main...HEAD > /tmp/pr-diff-<task>.txt
  git diff --name-only origin/main...HEAD > /tmp/pr-files-<task>.txt

Step 7a (deterministic classifier, optional):
  cli-classify-pr → selected reviewer subset (0-3 names)

Step 7a-bis (incremental gate, optional):
  cli-incremental-decide → skip / delta-only / full

Step 7b (fan-out in single message):
  Agent(code-reviewer | code-reviewer-codex, prompt_code)
  Agent(test-reviewer | test-reviewer-codex, prompt_test)
  Agent(security-reviewer, prompt_security)
  [Three calls in ONE message — harness runs them in parallel]

Step 8 (fan-in aggregation):
  combined_findings = code.findings + test.findings + security.findings
  if any critical/major → enter iteration loop (Step 9)
  else → APPROVED, proceed to Step 10
```

### Enforcement

- The slash command body explicitly spawns N Agent calls in *single message* for parallelism
- `requiresIndependentHarnessFrom: implement` in agent frontmatter is a declarative claim
- `orchestrator/src/harness/independence.ts` refuses to dispatch a reviewer on the implementer's harness when the rule is set
- `verify-attestation.yml` enforces server-side at merge gate: if implementer was Codex, code+test reviewers must NOT be Codex
- `HARNESS_NOTE` is prepended to the aggregated summary on degraded mode so the operator always sees the warning
- The four reviewer variants (`code-reviewer`, `code-reviewer-codex`, `test-reviewer`, `test-reviewer-codex`) exist precisely to enable swap-on-demand

### Variations

- **Default Claude-only**: all three reviewers on claude-code; degraded mode (`HARNESS_NOTE` prepended)
- **Cross-harness** (Codex available): code + test on Codex, security on Claude; "INDEPENDENCE ENFORCED"
- **Classifier-scoped** (Step 7a): only the subset of reviewers the deterministic classifier selected runs (e.g., `[security]` only)
- **Incremental-skipped** (Step 7a-bis): if content-hash matches prior approval, no reviewers spawn; auto-approved verdicts written directly
- **CI-side fallback** (`ai-sdlc-review.yml`): if local attestation is missing, CI runs the reviewers cost-saver style with the operator's API key

## Cross-References

### Relies On Assumptions
- Three perspectives produce better review than one
- Harness blind spots are correlated within a harness and uncorrelated across harnesses
- Three Agent calls in one message run in parallel in the harness
- The aggregation is harness-agnostic if the envelope is identical

### Protected By Interceptions
- `orchestrator/src/harness/independence.ts` server-side independence check
- `verify-attestation.yml` server-side at merge gate
- `<REVIEW_INPUT>` data fence prevents prompt injection from diff content (codex bridges)
- Reviewer agents have `disallowedTools: [Edit, Write, AgentTool]` to prevent self-modification

### Composes With Patterns
- `ai-sdlc--behavioral--review-input-data-fence` (codex bridge data hygiene)
- `ai-sdlc--cognitive--evidence-first-reviewer-epistemology`
- `ai-sdlc--behavioral--verify-attestation-as-evidence-gate`
- `ai-sdlc--organizational--classifier-gated-reviewer-subset`
- `ai-sdlc--organizational--incremental-review-content-hash-skip`

### Instances Across Frameworks
- **BMAD** `bmad--organizational--parallel-review-layers.md` — parallel review but not with harness independence
- **PRD-Taskmaster** `prd-taskmaster--behavioral--verify-before-claim-blind-validator.md` — blind validation but not parallel multi-perspective
- **Claude Code** `claude-code--cognitive--multi-perspective-plan-agents.md` — multi-perspective but at plan time, not review time
- **Spec Kit** has reviewer roles but not parallel multi-harness
- AI-SDLC is the only analyzed framework with **cross-harness review enforcement** as a server-side rule

### Theory Linkage
Serves **quality-theory** (process-correct with outcome-correct safety): the parallel multi-perspective + harness independence is the structural defence against single-perspective blind spots. Also serves **error-theory** (architectural): the framework treats single-agent self-review as a known failure mode and engineers cross-harness diversity as the defence.

## Economic Attributes
- **Cost Tier**: high (3 reviewer LLM calls per dispatch, optionally on a second harness)
- **When to Skip**: Step 7a classifier may reduce N to 0-2 reviewers; Step 7a-bis incremental gate may skip all reviewers on content-hash match
- **Tradeoff**: gains structural review diversity + harness independence at the cost of 3x the reviewer LLM spend per PR
