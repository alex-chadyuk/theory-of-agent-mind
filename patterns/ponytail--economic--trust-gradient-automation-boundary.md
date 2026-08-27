# Pattern: Trust-Gradient Automation Boundary (Skip-Note as the Only Checkpoint)

## Metadata
- **Framework**: Ponytail
- **Domain**: economic
- **Pattern Type**: automation-boundary / human-attention-allocation
- **Rigidity**: mandatory (the gradient is the autonomy model)
- **Date Cataloged**: 2026-06-15

## Source Evidence

### Primary Source
- **File**: skills/ponytail/SKILL.md
- **Lines**: 64-74 (the gradient) + 48, 50, 80-81 (the checkpoint + escalation)
- **Quote**:
> | **lite** | Build what's asked, but name the lazier alternative in one line. User picks. |
> | **full** | The ladder enforced. ... |
> | **ultra** | YAGNI extremist. ... challenge the rest of the requirement in the same breath. |
> [...]
> Complex request? Ship the lazy version and question it in the same response ... Never stall on an answer you can default.
> [...]
> User insists on the full version → build it, no re-arguing.

### Additional Occurrences
- `skills/ponytail/SKILL.md:50`: "Mark deliberate simplifications with a `ponytail:` comment ... simple reads as intent, not ignorance." — the lightweight, in-code checkpoint.
- `skills/ponytail/SKILL.md:54`: "Then at most three short lines: what was skipped, when to add it." — the 3-line skip-note is the human-review surface.
- `skills/ponytail/SKILL.md:61`: format `[code] → skipped: [X], add when [Y].`
- `README.md:182-183` (FAQ): "**What if I really need the 120-line cache class?** You don't. Insist anyway and he'll build it." — escalation by user insistence.

## Pattern Description

Ponytail's automation boundary is a *trust gradient* selected by the intensity dial, combined with a single, lightweight human-checkpoint mechanism:

**The gradient (autonomy increases with intensity):**
- **lite**: the agent only *names* the lazier option; the human makes the call ("User picks"). Human-in-the-loop on every economization decision.
- **full**: the agent *applies* the ladder autonomously but *surfaces* what it skipped (the 3-line skip-note). Human reviews the skip-list, not each step.
- **ultra**: the agent not only economizes autonomously but *challenges the requirement itself*. Maximum agent autonomy.

**The checkpoint (minimal human attention):** the agent ships the lazy version *autonomously* — there is no per-step approval gate. The human's only review surface is the `ponytail:` comment + the ≤3-line skip-note, and escalation is by exception ("User insists → build it"). Human attention is spent *only on the skip-list*, not on approving each decision.

This is a radically cheap use of human attention compared to SDLC frameworks' dense approval gates. The agent acts first; the human audits the (tiny, structured) record of what was skipped and escalates only when they disagree.

## Underlying Theory

The belief: human attention is the most expensive resource in the loop, and spending it on per-step approval of *minimization decisions* is wasteful — minimization is low-risk (it removes speculative code, which is recoverable) and the agent can do it autonomously. What the human *does* need is visibility into what was skipped, so the framework gives them exactly that, in a bounded form (3 lines + in-code comments) that costs minimal reading time.

The escalation model ("User insists → build it, no re-arguing," `SKILL.md:80-81`) reflects an *exception-based* control philosophy: default to autonomous action, and let the human intervene only on the rare disagreement, with no friction (no re-arguing). This minimizes both the human's routine attention (no approval gates) and the friction of override (instant compliance).

The intensity dial lets the human set how much autonomy to grant *up front*, once, rather than per-decision — converting a stream of per-step trust decisions into a single standing posture.

## Mechanism

### Structure
A 3-level autonomy gradient (lite=advisory / full=autonomous-with-disclosure / ultra=autonomous-and-challenging) + a single human-checkpoint (the `ponytail:` comment + 3-line skip-note) + exception-based escalation (user insistence).

### Enforcement
- The gradient is enforced by the mode filter (each level injects its own behavior).
- The skip-note format is a mandatory rule (`SKILL.md:61`).
- The `ponytail:` comment convention makes skips greppable (harvested by `ponytail-debt`).
- Escalation is unconditional: insistence → build it.

### Variations
- **Review/audit/debt skills are read-only** (apply nothing) — see `ponytail--economic--read-only-report-skills-apply-nothing.md`. For the *actual deletion* of code, the human stays fully in the loop; the agent only proposes.

## Cross-References

### Relies On Assumptions
- Minimization is low-risk and recoverable, so it can be automated without per-step approval.
- Human attention is the scarcest resource and should be spent only on the skip-list + exceptions.
- A structured skip-note + in-code comment gives sufficient visibility at minimal reading cost.

### Protected By Interceptions
- "When NOT to be lazy" (`SKILL.md:76-92`) bounds the autonomy: even at ultra, the agent cannot autonomously cut safety/validation.
- The skip-note requirement prevents autonomous skipping from being *silent* (invisible to the human).

### Composes With Patterns
- `ponytail--economic--intensity-dial-as-economy-interface.md` (the dial IS the autonomy selector)
- `ponytail--economic--ceiling-comment-deferred-debt-ledger.md` (the checkpoint's audit trail)
- `ponytail--economic--read-only-report-skills-apply-nothing.md` (deletion keeps the human in the loop)

### Instances Across Frameworks
- **PRD-Taskmaster** (`prd-taskmaster--economic--four-mode-autonomy-ladder.md`, `--fixed-checkpoint-cadence-every-five-tasks.md`), **BMAD** (`bmad--economic--checkpoint-distribution-asymmetry.md`), **Spec Kit** (`spec-kit--economic--handoff-based-human-checkpoints.md`), **AI-SDLC** (`ai-sdlc--economic--earned-autonomy-ledger.md`) all place explicit human checkpoints in a workflow. Ponytail is distinctive: it has *no workflow checkpoints at all* — the only human-review surface is the in-code `ponytail:` comment + 3-line skip-note, reviewed asynchronously, with exception-based escalation. It spends the least human attention of any KB framework, consistent with its near-zero process spend.

### Theory Linkage
Serves the asymmetric-rigor pattern: by spending almost nothing on process, Ponytail also spends almost nothing on human checkpoints. The skip-note is the minimal viable human-attention checkpoint — just enough to keep skips auditable, not so much as to gate the agent. It is the automation-boundary expression of "the cheapest token is the one never generated," applied to human attention: the cheapest approval is the one never solicited.

## Economic Attributes
- **Cost Tier**: low (human attention) — the human reads a 3-line skip-note and in-code comments, not an approval queue.
- **When to Skip**: Set to `lite` when the agent's judgment is untrusted (human reviews each lazier-option suggestion). Set to `off` to remove the autonomy entirely. The skip-note checkpoint itself is never skipped at full/ultra — it is what keeps autonomous skipping auditable.
- **Tradeoff**: Trades per-step human control (expensive attention) for autonomous agent action + a lightweight audit trail. Gains minimal human-attention cost and no workflow friction; sacrifices the early-catch safety of approval gates — mitigated by the carve-out floors (the agent cannot autonomously cut safety) and the greppable skip-list (the human can audit and `ponytail-debt`-harvest after the fact). Escalation is frictionless, so the cost of an autonomy mistake is just "ask for the full version."
