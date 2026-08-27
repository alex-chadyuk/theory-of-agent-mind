# Pattern: Cross-Harness Review with Independence Constraint

## Metadata
- **Framework**: AI-SDLC (RFC-0010 §13)
- **Domain**: organizational
- **Pattern Type**: fan-out-fan-in (with parallel-safety component)
- **Rigidity**: mandatory (server-side enforced via attestation)
- **Date Cataloged**: 2026-05-11

## Source Evidence

### Primary Source
- **File**: ai-sdlc-plugin/skills/ai-sdlc-governance/SKILL.md
- **Lines**: 91-106
- **Quote**:
> ## Cross-harness review (AISDLC-247)
>
> Two Codex reviewer variants ship alongside the Claude variants:
>
> | Agent | Harness | When to use |
> |-------|---------|-------------|
> | `code-reviewer` | claude-code | Default code review |
> | `test-reviewer` | claude-code | Default test review |
> | `code-reviewer-codex` | codex | Claude-developed PRs reviewed by Codex; or when o4-mini latency/cost is preferred |
> | `test-reviewer-codex` | codex | Same as above for test coverage |
>
> All four return the same `{ approved, findings, summary }` envelope — Step 8 aggregation is harness-agnostic.
>
> **`security-reviewer` stays on Claude** (per `feedback_subagent_model_selection.md`) for reasoning-heavy OWASP analysis.

### Additional Occurrences

**Frontmatter rule** (`agents/code-reviewer.md` line 15, identical in other reviewers):
> requiresIndependentHarnessFrom:
>   - implement

**Operator's convention** (from framework report):
> "Claude Code develops, Codex reviews — and Codex develops, Claude Code reviews."

**Server-side enforcement** (`orchestrator/src/harness/independence.ts`): the orchestrator's harness independence checker refuses to dispatch a reviewer on the same harness as the implementer.

**Attestation server-side** (CLAUDE.md "Review attestations"): `verify-attestation.yml` enforces that if the implementer was Codex, the code+test reviewers must NOT be Codex; the DSSE envelope's `harness` field binds the claim.

**Codex execution path** (`docs/operations/codex-execution-path.md`): operator runbook for ensuring Codex is installed + auth'd; the slash command body falls open with `⚠ INDEPENDENCE NOT ENFORCED` if Codex is unavailable.

**Cross-harness bridge agents** (`agents/code-reviewer-codex.md`, `test-reviewer-codex.md`): identical envelope shape to native variants; delegate to `codex exec` with sandbox + data fence.

## Pattern Description

The framework's review structure is **fan-out-with-harness-constraint**: when spawning the three parallel reviewers, the framework checks the implementer's harness and requires that at least the code-reviewer and test-reviewer run on a **different** harness. The framework ships:

- **4 reviewer variants** for code + test: `code-reviewer` (Claude), `code-reviewer-codex` (Codex bridge), `test-reviewer`, `test-reviewer-codex`
- **1 security reviewer** that stays on Claude (no Codex variant) — OWASP analysis benefits more from reasoning depth than from harness independence

The operator's convention:
- If implementer ran on Claude Code → code + test reviewers run on Codex
- If implementer ran on Codex → code + test reviewers run on Claude
- Security reviewer always Claude

The independence constraint is **server-side enforced**:
1. `orchestrator/src/harness/independence.ts` refuses dispatch on same-harness pairing
2. `verify-attestation.yml` enforces at merge gate via the DSSE envelope's `harness` field — a malformed harness combination fails verification
3. The four reviewer envelopes are byte-identical so the aggregator doesn't need to know the harness — pure declarative substitution

When Codex is **unavailable** (operator hasn't installed it), the framework **falls open** to Claude-only reviews but prepends `⚠ INDEPENDENCE NOT ENFORCED` to the aggregated summary so the operator sees the degraded mode every time.

## Underlying Theory

The framework's belief: **reviewers running on the same LLM harness as the implementer share systematic blind spots** — model quirks, context-window optimisations, training data biases. Cross-harness review breaks the correlation by structurally requiring different reasoning substrates.

Three motivating concerns:

1. **Correlated model errors**: a bug the implementer's model introduced is more likely to be missed by a reviewer running on the same model (same training, same biases).
2. **Prompt-template inheritance**: a reviewer in the same Claude Code session inherits hooks, skills, and context-injection from the same source as the implementer; a Codex reviewer runs in a separate harness with its own context boundary.
3. **Calibration diversity**: even when both models are individually good, the framework gains from disagreement — a finding both Claude and Codex flag is higher-confidence than one only one flagged.

The security reviewer exception reflects a cost-quality tradeoff: OWASP analysis is **reasoning-heavy** (multi-step exploit construction, trust boundary tracing) where Claude's depth outweighs the marginal gain from harness diversity. The framework explicitly preserves Claude for security and documents the rationale in `feedback_subagent_model_selection.md`.

## Mechanism

### Structure

```
Step 5 (developer): subagent_type: developer
                    harness recorded in JSON envelope's metadata

Step 7b (reviewers, parallel fan-out):
  Check if Codex CLI is available locally
  Build $SELECTED reviewer set from Step 7a classifier

  For each reviewer in $SELECTED:
    If reviewer.requiresIndependentHarnessFrom contains 'implement':
      Pick harness ≠ implementer's harness
      Choose: code-reviewer-codex / test-reviewer-codex (Codex-side)
              code-reviewer / test-reviewer (Claude-side)
    Else (security-reviewer):
      Always claude-code

  Single message with 0-3 Agent calls → run in parallel

Step 8 (aggregation):
  Combine findings — harness-agnostic, all envelopes identical shape
  If Codex was unavailable: HARNESS_NOTE = "⚠ INDEPENDENCE NOT ENFORCED"
  Prepend HARNESS_NOTE to summary

Pre-push hook signs DSSE envelope with reviewer harness metadata
Merge gate (verify-attestation.yml) verifies:
  - DSSE signature valid
  - contentHashV3/V4 matches HEAD
  - Reviewer harness ≠ implementer harness (independence check)
  - All required reviewers present
```

### Enforcement

- `requiresIndependentHarnessFrom: [implement]` is declarative in each reviewer agent's frontmatter
- `orchestrator/src/harness/independence.ts` is the dispatch-side check
- `verify-attestation.yml` is the merge-gate check — server-side, not bypassable from the agent
- Codex bridge agents use `<REVIEW_INPUT>` data fence + `-s read-only` sandbox to prevent prompt-injection-to-RCE
- HARNESS_NOTE is mandatorily prepended on degraded mode so the operator always sees the warning
- All four reviewer envelopes have identical shape `{approved, findings, summary}` so the aggregator code is one path

### Variations

- **Implementer Claude, reviewers Codex**: standard cross-harness pairing
- **Implementer Codex, reviewers Claude**: reverse cross-harness pairing
- **Codex unavailable**: fall open to Claude-only with `⚠ INDEPENDENCE NOT ENFORCED` warning
- **Security reviewer**: always Claude (no Codex variant ships)
- **CI-side reviewers** (`ai-sdlc-review.yml`): cost-saver fallback when local attestation is missing

## Cross-References

### Relies On Assumptions
- Different LLM harnesses have uncorrelated blind spots
- The four reviewer envelopes can be made byte-identical (they are, via the bridge prompt template)
- Server-side enforcement (verify-attestation.yml) is more trusted than client-side
- Codex is a viable second harness for code review (currently true via `codex exec`)

### Protected By Interceptions
- `orchestrator/src/harness/independence.ts` dispatch-side check
- `verify-attestation.yml` merge-gate check
- `<REVIEW_INPUT>` data fence prevents prompt-injection-to-RCE on the Codex bridge
- HARNESS_NOTE prepended on degraded mode

### Composes With Patterns
- `ai-sdlc--organizational--three-parallel-reviewers-with-independence`
- `ai-sdlc--behavioral--review-input-data-fence`
- `ai-sdlc--behavioral--verify-attestation-as-evidence-gate`
- `ai-sdlc--behavioral--json-envelope-contract` (harness-agnostic envelope)

### Instances Across Frameworks
- **BMAD** `bmad--organizational--parallel-review-layers.md` — parallel review but not across harnesses
- **PRD-Taskmaster** uses single Claude agent for all reviews
- **Spec Kit** has plan-review separation but single harness
- **Claude Code** has no cross-harness pattern (single-harness by definition)
- AI-SDLC is the **only analyzed framework** with cross-harness review as a server-enforced constraint

### Theory Linkage
Serves **quality-theory** (process-correct with outcome-correct grounding): the framework treats correlated model errors as the central quality risk and engineers harness diversity as the defence. Also serves **error-theory** (architectural with model-specificity): the framework's error theory explicitly names "agent both implementing and approving its own work" as the failure mode and the independence constraint is the structural defence.

## Economic Attributes
- **Cost Tier**: high (a second harness incurs additional setup + per-PR Codex invocation cost)
- **When to Skip**: Codex unavailable → degraded mode (single-harness); operator-acknowledged loss of independence
- **Tradeoff**: gains correlated-error defence at the cost of dual-harness installation + operator runbook (Codex CLI install, auth, sandbox flags)
