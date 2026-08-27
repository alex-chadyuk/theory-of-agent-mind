# Interception: When in Doubt, Escalate (Semantic Conflict)

## Metadata
- **Framework**: AI-SDLC (plugin v0.8.1)
- **Type**: thought
- **Target Failure Mode**: Confidence-driven silent regression — the rebase-resolver or developer agent encounters a conflict that requires understanding *intent* and "guesses" a resolution rather than reporting it, producing a runtime bug that may not surface for days
- **Delivery Mechanism**: prompt-text (developer.md mechanical-vs-semantic boundary + rebase-resolver.md escalation cases)
- **Date Cataloged**: 2026-05-11

## Source Evidence

- **File**: ai-sdlc-plugin/agents/developer.md
- **Lines**: 53-60
- **Quote**:
> The following are **semantic** conflicts and you MUST stop, leave the rebase in `git rebase --abort`-recoverable state, and report the conflict in your return JSON's `notes` field rather than guessing:
> - Code conflicts in source files where both sides modified the same function body.
> - Schema changes that conflict structurally (different field names, incompatible types).
> - Test changes where both sides modified the same assertions or test cases.
> - Anything where the resolution requires understanding intent rather than mechanically combining hunks.
>
> When in doubt: **escalate.** A reported semantic conflict is recoverable; a wrong auto-resolve is a silent regression that may not surface until someone else hits a runtime bug.

Reinforced at:
- **File**: ai-sdlc-plugin/agents/rebase-resolver.md
- **Lines**: 180-217 (Escalation 1 Modify-vs-delete, Escalation 2 Semantic conflict)
- **Quote**: "If the conflict is in a function body or test assertion, picking a side is **guessing**. Stop the rebase, report the file + conflict in `notes`, and let the operator resolve."

## The Interception

### Trigger
A specific reasoning state: "I think this resolution is probably right" without being able to articulate the *intent* both sides are trying to express. The framework explicitly equates "picking a side" of a semantic conflict with "guessing."

### Redirect
Three concrete actions in order: (1) `git rebase --abort` to restore pre-rebase HEAD, (2) populate the `notes` field of the return JSON with the file path and conflict description, (3) emit `outcome: escalated` rather than `outcome: success`. The redirect frames escalation as the *cheap* path: "a reported semantic conflict is recoverable; a wrong auto-resolve is a silent regression."

### Mechanism
Two-prong interception: in `developer.md` the rule applies to in-line rebase during the developer's own flow; in `rebase-resolver.md` (a dedicated subagent) the rule is restated with four enumerated escalation cases (modify-vs-delete, semantic conflict, verification failure, iteration cap). The duplication matches the framework's pattern of stating each rule multiple times for reliability.

## Failure Mode Analysis

### What Goes Wrong Without This
Agent rebases, encounters a function-body conflict, picks the side that "looks more recent" or "compiles," continues the rebase, runs tests (which pass because no test covered the conflicting logic), commits, force-pushes, opens the PR. The merged PR introduces a behavioural regression that surfaces only when an end-user hits the new code path — by which point the original author has moved on.

### How Common Is This Failure
The rebase-resolver agent was created specifically because the orchestrator did 6+ manual rebase rounds across PRs #113, #114, #115 (rebase-resolver.md lines 26-32). The escalation rule is informed by observed history: PR #115 alone needed three rebase rounds, including a modify-vs-delete case that required architectural understanding.

### Model Specificity
General LLM confidence-bias under conflict. LLMs trained to "be helpful" will tend to produce a resolution rather than punt. The interception explicitly recasts punt-and-escalate as the *correct* helpful behaviour.

## Layering

### Layer Depth
First-order thought interception. Meta-layered with the 3-attempt iteration cap (architectural backstop): even if the agent does NOT escalate on the first semantic conflict, the iteration cap eventually forces escalation after 3 failed attempts. The thought interception is the first-pass filter; the iteration cap is the structural backstop.

### Related Interceptions
- `ai-sdlc--behavioral-guardrail--rebase-resolver-three-attempt-cap` — the structural backstop
- `ai-sdlc--failure-mode-countermeasure--mechanical-vs-semantic-80-20-split` — the framing that classifies conflicts
- `ai-sdlc--priority-override--single-push-owner-policy` — the rebase-resolver does not push (only the slash command does), which contains the blast radius of any rebase-resolver mistake

### Guards Pattern
Guards the escalation behavioral pattern. Codifies "punt cheaply now beats fixing silently-broken code later" as the economic frame.

### Based On Assumption
LLMs under-escalate by default (helpfulness bias). The cost of false escalation is bounded (operator briefly intervenes) while the cost of wrong auto-resolve is unbounded (silent regression). Therefore the framework biases toward over-escalation.

## Effectiveness

### Evidence of Effectiveness
- Direct provenance: PRs #113-115 cited as the motivating incidents.
- The rebase-resolver was extracted as a dedicated subagent precisely to enforce this rule with a specialised prompt and tool grant (no Write tool, only Edit).
- Paired with structural enforcement: rebase-resolver returns `outcome: escalated` which the orchestrator parses and routes differently from `outcome: success`.

### Potential Weaknesses
- "Picking a side is guessing" is a heuristic; some conflicts genuinely have a clear winner that the model could justify.
- The escalation surface is the operator — if the operator is overwhelmed, frequent escalations create their own bottleneck.
- The rule doesn't define what "understanding intent" means precisely; relies on agent judgment.

### Comparable Approaches
BMAD has a similar "halt conditions override normal flow" pattern. Most frameworks do not have a dedicated rebase-conflict surface; AI-SDLC is distinctive in carving rebase out as its own subagent with its own escalation contract.

## Theory Linkage

Supports AI-SDLC's **autonomy-theory** in the graduated-autonomy direction: the framework distinguishes "mechanical-80%" (automate confidently) from "semantic-20%" (escalate) rather than treating all rebases as one task. Also supports **error-theory**: silent regressions are framed as the highest-cost failure mode, making aggressive escalation the right economic move.
