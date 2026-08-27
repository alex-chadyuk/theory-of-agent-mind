# Pattern: Cross-Harness Review as Paid Failure-Mode Diversity

## Metadata
- **Framework**: AI-SDLC
- **Domain**: economic
- **Pattern Type**: cost-quality-tradeoff
- **Rigidity**: strongly-recommended
- **Date Cataloged**: 2026-05-11

## Source Evidence

### Primary Source
- **File**: `docs/operations/cross-harness-review.md`
- **Lines**: 9-28
- **Quote**:
> ## The Bidirectional Convention
>
> The operator's design (2026-05-09):
>
> > "Claude Code develops, Codex reviews — and Codex develops, Claude Code reviews. If we can do both workflows simultaneously, we get lots of throughput."
>
> Two reviewer variants exist for `code-reviewer` and `test-reviewer`:
>
> | Agent | Harness | Best used when developer is... |
> |-------|---------|-------------------------------|
> | `code-reviewer` | `claude-code` | Codex (cross-harness independence) |
> | `test-reviewer` | `claude-code` | Codex (cross-harness independence) |
> | `code-reviewer-codex` | `codex` | Claude Code (cross-harness independence) |
> | `test-reviewer-codex` | `codex` | Claude Code (cross-harness independence) |
>
> **Why cross-harness?** Reviewer independence from the developer harness means the reviewer cannot be biased by the same model's idiosyncratic blind spots. A Claude-developed PR reviewed by Codex gets a genuinely different perspective at no additional orchestration cost.
>
> **Security stays on Claude.** `security-reviewer` uses Claude Opus per `feedback_subagent_model_selection.md`. Codex's `o4-mini` is fast but its security-reasoning depth is not yet validated for OWASP-class findings. Do not create a `security-reviewer-codex` until this validation is done.
>
> **Verifier supports cross-harness end-to-end (AISDLC-252).** As of AISDLC-252, the `verify-attestation` workflow accepts `code-reviewer-codex` and `test-reviewer-codex` as satisfying the required reviewer set... The verifier also enforces independence: if the implementer ran in Codex (`predicate.harness.name === 'codex'`), the code-reviewer and test-reviewer must use a different harness (RFC-0010 §13.10). This ensures the cross-harness independence goal is verified cryptographically, not just by convention.

### Additional Occurrences

**Agent frontmatter** in `ai-sdlc-plugin/agents/code-reviewer.md` line 14-17, `security-reviewer.md`, `code-reviewer-codex.md`:
```yaml
requiresIndependentHarnessFrom:
  - implement
```

**`orchestrator/src/harness/independence.ts`** — runtime check that refuses to dispatch a reviewer on the same harness as the implementer.

**`pipeline-cli/src/runtime/spawners/codex-harness.ts` lines 1-35** — A whole TS adapter module exists to bridge the Codex CLI's `spawn_agent` host tool to the same `SubagentSpawner` contract Claude uses, with per-`SubagentType` system-prompt translation, response normalisation to the canonical reviewer envelope, and explicit version-tolerant invocation. This is the integration cost.

**`docs/operations/cross-harness-review.md` lines 68-78** — Cost/latency comparison table:
| Variant | Latency | Cost per review |
|---------|---------|-----------------|
| `code-reviewer` (Claude Sonnet 4) | 30-90 s | ~$0.01-0.05 |
| `code-reviewer-codex` (o4-mini) | 10-40 s | ~$0.005-0.02 |
| `security-reviewer` (Claude Opus 4) | 60-180 s | ~$0.05-0.20 |

## Pattern Description

AI-SDLC implements reviewer-harness diversity as a first-class quality dimension. The convention is bidirectional: a Claude-developed PR should be reviewed by Codex agents (`code-reviewer-codex`, `test-reviewer-codex`), and a Codex-developed PR should be reviewed by Claude agents (`code-reviewer`, `test-reviewer`). The framework pays a substantial integration cost — a dedicated `CodexHarnessAdapter`, a `harness/independence.ts` runtime checker, server-side enforcement in `verify-attestation.yml`, two parallel agent definitions per reviewer type, response normalisation to a canonical envelope shape — to obtain failure-mode diversity in the review layer.

The claim is that "the reviewer cannot be biased by the same model's idiosyncratic blind spots." Codex (o4-mini) and Claude (Sonnet/Opus) have different training distributions, different prompt-following tendencies, and different blind spots. A bug Claude's developer subagent failed to notice may be exactly the bug Codex's reviewer is most sensitive to — and vice versa. The framework formalises this as "harness independence" and enforces it cryptographically (DSSE attestation predicate carries `predicate.harness.name`; the verifier refuses envelopes where the implementer and reviewer share a harness).

The notable carve-out: **security-reviewer stays on Claude Opus**. The framework explicitly judges that Codex's o4-mini has not yet been validated for OWASP-class reasoning depth, so security review pays the higher Claude Opus cost ($0.05-0.20 per review, 60-180s latency) rather than the cheaper o4-mini variant. This is an explicit cost-spent-for-quality choice at the highest-stakes review layer.

## Underlying Theory

The framework treats LLM failure modes as **correlated within a model family**: the same model running as developer + reviewer will share blind spots and produce false confidence. Adding a structurally different model as reviewer breaks the correlation and surfaces a different distribution of findings.

The cost being spent:
- **Integration cost** — a whole TS adapter module (`codex-harness.ts`), parallel agent definitions (`code-reviewer-codex.md`, `test-reviewer-codex.md`), independence enforcement in three layers (agent frontmatter declaration, orchestrator runtime check, server-side verifier check)
- **Maintenance cost** — every reviewer envelope shape change must propagate to both harnesses
- **Calibration cost** — the framework's `review-policy.md` and `review-principles.md` must be interpretable by both harnesses (the operator notes this explicitly in `cross-harness-review.md`)

The cost being saved:
- **Correlated false-negatives** — bugs that a Claude reviewer would miss because the Claude developer "thinks" the same way
- **Lock-in cost** — by making the reviewer interchangeable at a known boundary, no single vendor's outage or pricing change can hold the framework hostage

The risk being taken: cross-harness review may produce *inconsistent* verdicts (one harness approves, the other requests changes) that the operator must reconcile. The framework accepts this because divergent verdicts are themselves valuable signal — they identify the borderline findings that genuinely need human judgment.

## Mechanism

### Structure
1. Implementer harness recorded in DSSE attestation predicate (`predicate.harness.name`)
2. Reviewer agents declare `requiresIndependentHarnessFrom: implement` in frontmatter
3. At dispatch: `orchestrator/src/harness/independence.ts` refuses to spawn a reviewer on the same harness as the implementer
4. At verify-time: `verify-attestation.yml` rejects envelopes where the recorded reviewer harness matches the implementer harness
5. Both reviewer-envelope shapes (Claude variant, Codex variant) return the canonical `{approved, findings, summary}` JSON so Step 8 aggregation is harness-agnostic

### Enforcement
- Three independent enforcement layers (frontmatter, orchestrator runtime, server-side verifier)
- DSSE signature binds the harness identity cryptographically — cannot be retroactively claimed
- `CodexHarnessAdapter` translates the per-SubagentType system prompts so the same review contract applies regardless of harness

### Variations
- **Default**: Claude developer + Claude reviewers + Claude security reviewer (no cross-harness)
- **Cross-harness developer = Codex**: Codex develops, Claude reviews (the natural default for Codex execution)
- **Cross-harness developer = Claude**: Claude develops, Codex reviews (operator opts in by spawning `-codex` variants in slash command body)
- **Bidirectional simultaneous**: `/loop /ai-sdlc execute <task-id>` fans out with one loop using Claude reviewers, another using Codex reviewers
- **Security exception**: security-reviewer is Claude-only by design; no `security-reviewer-codex` variant ships

## Cross-References

### Relies On Assumptions
- LLM failure modes are correlated within a model family
- Codex (o4-mini) and Claude (Sonnet/Opus) have meaningfully different failure-mode distributions
- The review contract is expressible in a form both harnesses can satisfy
- The DSSE attestation predicate's harness binding is trustworthy (signed at dev time, verified at merge time)

### Protected By Interceptions
- `requiresIndependentHarnessFrom` frontmatter declaration (advisory layer)
- Orchestrator runtime independence check (dispatch-time deny)
- `verify-attestation.yml` server-side rejection (merge-time deny)
- `code-reviewer-codex.md` hard-rules against `--dangerously-bypass-approvals-and-sandbox` (the prompt-injection-to-RCE defense that the Codex bridge specifically needs)

### Composes With Patterns
- `ai-sdlc--economic--three-parallel-reviewers-paid-rigor` (the harness-diversity dimension layers on top of the three-perspective dimension)
- `ai-sdlc--economic--security-reviewer-paid-opus-investment` (the explicit carve-out where no harness substitution is allowed)

### Instances Across Frameworks
- **Claude Code**: three-layer-post-implementation-review — same instinct (parallel review perspectives), but all on the same model family. AI-SDLC's distinctive move is adding *harness* diversity on top of *perspective* diversity.
- **BMAD**: three-layer-adversarial-review — parallel reviewer roles, single LLM family.
- **Other frameworks in KB**: no framework analysed so far pays the integration cost for cross-vendor reviewer diversity. AI-SDLC is unusual in this dimension.

### Theory Linkage
This pattern serves AI-SDLC's **quality-theory** (process-correct + outcome-correct) by treating reviewer judgment as a probability distribution rather than a deterministic check. The framework's bet is that the joint distribution of (Claude-developer-blind-spots ∩ Claude-reviewer-blind-spots) is meaningfully larger than (Claude-developer-blind-spots ∩ Codex-reviewer-blind-spots) — i.e., uncorrelated reviewers catch a non-trivial extra fraction of defects.

## Economic Attributes
- **Cost Tier**: high (in integration / maintenance terms); low (in per-PR runtime — Codex review is actually *cheaper* and faster than Claude review)
- **When to Skip**: When Codex is unavailable on the operator's machine (the `cross-harness-review.md` runbook documents `which codex` detection — falls back to single-harness review gracefully); when security review is the focus (always Claude Opus by design)
- **Tradeoff**: Gained — failure-mode-uncorrelated reviewers (different model family catches different bugs); per-PR review *actually cheaper* on Codex side ($0.005-0.02 vs. $0.01-0.05 for Claude); vendor-independence (the framework can swap either side at the harness boundary). Sacrificed — substantial integration code (adapter, normaliser, independence checker, server-side enforcement); cognitive load for operators (which variant to spawn); potential for divergent verdicts that need reconciliation. Risked — Codex reviewer may miss a class of issue the Claude reviewer would catch (the framework hedges by treating security as Claude-only).

## Notable

This is an *unusual* cost-quality choice relative to peer frameworks in the KB. Most frameworks either (a) commit to a single vendor's model family throughout, or (b) treat model choice as a per-call parameter, not a structural diversity mechanism. AI-SDLC is the only framework analysed that pays the integration cost to make cross-vendor failure-mode diversity a first-class quality dimension and *enforces it cryptographically* via DSSE attestation. The carve-out for security review (always Claude Opus, no Codex variant) is also distinctive — the framework is explicit that not every review layer is amenable to substitution.
