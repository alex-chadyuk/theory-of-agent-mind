# Interception: Anti-Drift via Profile-Sync Drift Detection

## Metadata
- **Framework**: OpenSpec (v1.3.1)
- **Type**: failure-mode-countermeasure
- **Target Failure Mode**: Configuration drift between a project's installed workflow set and the user's global profile preferences — the project still has stale skills/commands that don't reflect what the user has subsequently chosen, leading to inconsistent agent behavior across projects
- **Delivery Mechanism**: structural-constraint (filesystem comparison) + prompt-text (warning injected into agent context)
- **Date Cataloged**: 2026-05-07

## Source Evidence

- **File**: `src/core/profile-sync-drift.ts`
- **Lines**: full file
- **Quote** (illustrative excerpts):
> /**
>  * Detects when a project's installed workflow set drifts from the global profile.
>  * ...
>  * Returns a structured drift report indicating which workflows are present in
>  * the project but not the profile (orphaned), present in the profile but not
>  * the project (missing), or have mismatched configuration.
>  */

> The drift report is surfaced via `openspec status --json` so that agents
> consuming the structured output see the drift signal alongside change state.

- **File**: `src/core/templates/workflows/*.ts`
- **Effect**: When drift is detected, the `openspec status --json` output includes a `drift` field that downstream skills can route on.

## The Interception

### Trigger
Activates on every invocation of `openspec status` (and related commands that surface state). The drift detector compares:
1. Workflows installed in the project (`openspec/skills/` + `openspec/commands/`).
2. Workflows registered in the user's global profile (`~/.openspec/profile/...`).

When the sets diverge — either because the user added/removed workflows globally or because a project was set up against a different profile generation — the drift report fires.

### Redirect
Without drift detection, the agent runs against whatever workflows happen to be installed and silently produces output consistent with stale skills. The interception redirects the agent to *notice* the divergence: the drift signal flows into `openspec status --json`, which every workflow consults at start, so the agent sees "your project workflow set differs from your global profile" before it begins work.

This shifts the failure mode from *silent inconsistency* (different projects use different skill versions without anyone noticing) to *visible inconsistency* (the agent or user is told and can resolve it).

### Mechanism
*Structural-constraint* (deterministic filesystem comparison) + *prompt-text* (the drift report is rendered as guidance in CLI output).

The structural-constraint layer:
- Computes the symmetric difference between project and profile workflow sets.
- Detects mismatches in workflow content (not just presence).
- Emits a structured `drift` field on `openspec status --json`.

The prompt-text layer:
- Workflow skills consult `openspec status --json` first (see `open-spec--attention-director--mandatory-status-json-query.md`).
- The drift signal therefore appears in the agent's context at the start of every workflow.
- Resolution paths (e.g., `openspec init --sync-profile` or similar) are surfaced.

The mechanism's distinctive feature: it composes with the existing *mandatory status query* attention director. Because every workflow already starts with `openspec status --json`, drift detection costs nothing at the agent-prompt level — it piggybacks on an existing required query.

## Failure Mode Analysis

### What Goes Wrong Without This
A user installs OpenSpec in project A two months ago, customizes their global profile, and starts project B today. Project A's workflow set is now stale relative to the global profile. The user opens project A and asks the agent to propose a change. The agent uses the *old* propose skill from project A, which lacks recent guardrails or schema fields the user has since added globally. The proposal is structurally valid but inconsistent with the user's current expectations.

Without drift detection, the failure is silent: nothing tells the agent or user that project A is out-of-step.

### How Common Is This Failure
Highly likely in any system with both per-project and per-user configuration. OpenSpec authors have observed enough cases to dedicate a module (`profile-sync-drift.ts`) to detecting it.

### Model Specificity
Affects all LLMs equally — the failure is in the *configuration substrate*, not in the LLM. The countermeasure is also model-agnostic (filesystem-level).

## Layering

### Layer Depth
First-order failure-mode countermeasure with a meta-interception flavor: it doesn't directly redirect agent reasoning; it ensures the *substrate* the agent reasons over is current. In that sense it guards every other interception that lives in workflow files (most of OpenSpec's prompt-text interceptions).

### Related Interceptions
- `open-spec--attention-director--mandatory-status-json-query` — the host attention director that the drift signal piggybacks on
- `open-spec--priority-override--cli-json-as-source-of-truth` — the same architectural commitment (CLI is authoritative) makes drift detection trustworthy

### Guards Pattern
Guards the *consistent-rules-across-projects* pattern. Also guards the meta-pattern that OpenSpec's prompt-text interceptions actually fire — if the workflows are stale, the interceptions encoded in them are also stale.

### Based On Assumption
- Per-project and per-user configuration both exist and can diverge
- Divergence is often unintentional (user updates global, forgets project; or vice versa)
- Silent divergence is more harmful than visible divergence
- A structural diff is computable and tractable

## Effectiveness

### Evidence of Effectiveness
- Dedicated module suggests authors prioritized this enough to build it.
- Composition with the always-on status query means zero marginal cost at agent-prompt time.
- The drift report is structured (JSON), so downstream automation can act on it.

### Potential Weaknesses
- The drift signal only fires if the agent (or user) consults `openspec status`; if a skill skips the status query, drift goes unnoticed.
- Resolution requires user action (or a sync command); the framework detects but does not auto-resolve, which may cause drift to persist if users ignore warnings.
- Definition of "drift" depends on the comparison semantics — if those semantics are too tight, drift fires for cosmetic differences; if too loose, real inconsistencies are missed.
- Doesn't detect drift between schema-version expectations and the version actually used in change artifacts; that's a separate dimension.

### Comparable Approaches
- **Spec Kit**: no equivalent — the framework's per-project setup is one-shot; the global profile concept doesn't exist in the same way.
- **Claude Code**: hooks and rules are file-based; drift between user-rules and project-rules is mostly handled by precedence rather than detection.
- **BMAD**: agents are project-local; no profile-vs-project drift surface.
- **Cursor**: rule precedence handles divergence at read-time; drift detection per se is not a core concern.

OpenSpec's profile-sync drift detection is **distinctive** — it appears to be the only analyzed framework that explicitly detects and reports configuration drift between scopes.
