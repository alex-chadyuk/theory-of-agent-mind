# Pattern: Perspective via Cross-Harness Reviewer Diversity

## Metadata
- **Framework**: AI-SDLC (plugin v0.8.1)
- **Domain**: cognitive
- **Pattern Type**: perspective-taking
- **Rigidity**: mandatory (when Codex is available)
- **Date Cataloged**: 2026-05-11

## Source Evidence

### Primary Source
- **File**: ai-sdlc-plugin/agents/code-reviewer-codex.md
- **Lines**: 17-21
- **Quote**:
> ## Why this agent exists
>
> The operator's cross-harness review convention: "Claude Code develops, Codex reviews — and Codex develops, Claude Code reviews." This agent is the **Codex-side reviewer** for Claude-developed PRs. It gives the pipeline harness independence: reviewer verdicts are structurally identical regardless of whether they came from a Claude agent or a Codex agent.

### Additional Occurrences

**Framework report on multi-perspective review** (`ai-sdlc.md` line 35):
> **Multi-perspective review with independence.** Three parallel reviewers (`code`, `test`, `security`) optionally on independent harnesses; DSSE attestation envelopes (`contentHashV3` + `contentHashV4`) bind reviewer identity to file-level state.

**Three reviewer perspectives** (`agents/code-reviewer.md`, `test-reviewer.md`, `security-reviewer.md`):
- code-reviewer: logic errors, code quality, conventions
- test-reviewer: test coverage, assertion quality, edge cases
- security-reviewer: OWASP top-10, trust boundaries

**Security exception** (`skills/ai-sdlc-governance/SKILL.md` line 104):
> **`security-reviewer` stays on Claude** (per `feedback_subagent_model_selection.md`) for reasoning-heavy OWASP analysis.

## Pattern Description

The framework structures review as **multi-perspective with optional harness diversity**. Two orthogonal axes:

| Axis | Perspectives |
|------|--------------|
| Domain | code (logic) / test (coverage) / security (OWASP) |
| Harness | claude-code / codex |

By default, all three reviewers run on Claude (single harness, three perspectives). With Codex installed, the framework swaps `code-reviewer` and `test-reviewer` to their Codex variants while keeping `security-reviewer` on Claude. This produces:
- **Cross-harness diversity** for code + test (different reasoning substrates)
- **Reasoning depth** for security (Claude's strength)
- **Three perspectives** preserved across all dispatches

The pattern is the **cognitive complement** of `ai-sdlc--organizational--cross-harness-review-with-independence`: that pattern describes the organisational mechanism (server-enforced independence); this pattern names the cognitive theory (perspective-taking via deliberate substrate diversity).

The framework's reasoning is explicit: a reviewer on the same harness as the implementer inherits correlated blind spots. The pattern engineers diversity not as random variation but as deliberate perspective-taking across substrates known to have different blind-spot profiles.

## Underlying Theory

The framework's belief: **better review comes from genuinely different perspectives, and harness diversity is a structural way to ensure genuine difference.** Three motivations:

1. **Correlated errors**: a model's training data + prompt-template inheritance produce correlated reasoning. Single-harness review inherits the correlation; cross-harness review breaks it.

2. **Specialised domains, specialised models**: security analysis benefits from Claude's reasoning depth; code/test review benefits from harness diversity. The framework's choice (`security-reviewer` stays on Claude) reflects this domain-specific specialisation.

3. **Specification-shaped review**: each reviewer focuses on a different aspect of "is this PR good?" Combining them gives multi-aspect coverage. The cross-harness layer adds substrate diversity on top.

The pattern reflects the framework's preference for **structural diversity over LLM-derived diversity**. Asking one Claude agent to "consider multiple perspectives" produces correlated answers; running two different harness reviewers in parallel produces uncorrelated ones.

## Mechanism

### Structure

```
Default review (Claude-only):
  Three parallel reviewers, all claude-code:
    - code-reviewer        (perspective: logic)
    - test-reviewer        (perspective: coverage)
    - security-reviewer    (perspective: OWASP)

With Codex available:
  Three parallel reviewers, mixed harness:
    - code-reviewer-codex   (perspective: logic, harness: codex)
    - test-reviewer-codex   (perspective: coverage, harness: codex)
    - security-reviewer     (perspective: OWASP, harness: claude-code — stays for reasoning depth)

Aggregation (Step 8):
  All four reviewer envelopes have identical {approved, findings, summary} shape
  Aggregator combines findings without knowing the harness
  HARNESS_NOTE prepended to summary if Codex unavailable (degraded mode visible)
```

### Enforcement

- Three reviewer agent files (Claude variants) + two more (Codex variants for code + test) = 5 agents shipped
- `security-reviewer` has no Codex variant by design (`feedback_subagent_model_selection.md` documents the rationale)
- The four code/test reviewer envelopes are byte-identical so the aggregator is harness-agnostic
- Codex bridge agents use the `<REVIEW_INPUT>` data fence to ensure the cross-harness boundary doesn't reduce safety
- `HARNESS_NOTE` is always prepended on degraded mode so the operator sees when harness diversity is unavailable

### Variations

- **Default**: 3 Claude reviewers
- **Cross-harness**: 2 Codex + 1 Claude
- **Reverse cross-harness** (Codex-developed): 2 Claude + 1 Claude (security always Claude)
- **Classifier-scoped subset** (Step 7a): may reduce to 1 or 2 reviewers if the deterministic classifier scopes review down

## Cross-References

### Relies On Assumptions
- Different LLM harnesses have uncorrelated blind spots
- Three reviewer perspectives (code/test/security) cover the relevant review dimensions
- Security analysis benefits from reasoning depth more than from harness diversity
- The envelope shape can be made byte-identical across harnesses

### Protected By Interceptions
- `<REVIEW_INPUT>` data fence on Codex bridges
- Codex `-s read-only` sandbox
- Server-side independence enforcement (verify-attestation.yml)
- HARNESS_NOTE visibility on degraded mode

### Composes With Patterns
- `ai-sdlc--organizational--cross-harness-review-with-independence` (organisational mechanism)
- `ai-sdlc--organizational--three-parallel-reviewers-with-independence`
- `ai-sdlc--behavioral--review-input-data-fence`
- `ai-sdlc--cognitive--evidence-first-reviewer-epistemology`

### Instances Across Frameworks
- **BMAD** `bmad--cognitive--perspective-taking-roundtable.md` — multi-perspective but same-harness
- **PRD-Taskmaster** has single-perspective review (one validator agent)
- **Claude Code** `claude-code--cognitive--multi-perspective-plan-agents.md` — multi-perspective at plan time
- **Spec Kit** has plan-review-impl roles but same harness
- AI-SDLC is unique in operationalising cross-harness diversity as a cognitive pattern

### Theory Linkage
Serves **quality-theory** (process-correct via structural diversity): the framework treats correlated blind spots as the central quality risk and engineers harness diversity as the cognitive defence. Also serves **compliance-theory** (structure-based): the diversity is structurally enforced via separate agent files + server-side checks, not relying on LLM goodwill.

## Economic Attributes
- **Cost Tier**: high (a second harness installation + per-PR Codex invocation cost)
- **When to Skip**: Codex unavailable → fall back to Claude-only with HARNESS_NOTE; the framework prefers degraded-but-three-perspective over single-perspective
- **Tradeoff**: gains substrate-level perspective diversity at the cost of dual-harness operator infrastructure
