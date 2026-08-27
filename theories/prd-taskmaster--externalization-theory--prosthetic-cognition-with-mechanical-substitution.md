# Theory: Prosthetic Cognition with Mechanical Substitution — JSON, Filesystem, and Embedded-Strings as the Agent's Memory

## Metadata
- **Framework**: PRD-Taskmaster
- **Theory Type**: externalization-theory
- **Spectrum Position**: strongly prosthetic-cognition, with a distinctive *mechanical-substitution* register: deterministic Python (the script.py JSON contract) substitutes for both context-window storage AND for the cheaper-model layer that adaptive frameworks use
- **Date Extracted**: 2026-05-08

## The Theory

PRD-Taskmaster believes cognition belongs *outside the agent's prompt and outside the agent's reasoning entirely*. The framework distributes cognitive work across at least five external surfaces: (1) a `script.py` JSON contract that materializes "what is true about this project" into a structured envelope at every preflight; (2) project-local JSON state files (`.taskmaster/state/execution-state.json`, `time-tracking.json`, `estimation-accuracy.json`) that survive crashes; (3) project-local markdown logs (`.taskmaster/docs/progress.md`) that serve as forensic trails; (4) embedded triple-quoted Python strings inside `script.py` (`_SCRIPT_TRACK_TIME`, `_SCRIPT_ROLLBACK`, `_SCRIPT_LEARN_ACCURACY`, `_SCRIPT_SECURITY_AUDIT`, `_SCRIPT_EXECUTION_STATE`) that materialize on demand into per-project `.taskmaster/scripts/`; and (5) a one-shot persistent context-injection (`CLAUDE.md.template` written at Step 10.5) that governs the host agent's behavior in every future session. The framework's distinctive twist is **mechanical substitution**: it does not just externalize state, it externalizes *cognition itself* into deterministic Python. Where adaptive frameworks (BMAD, Claude Code, Get-Shit-Done) use *cheaper models* for mechanical work, PRD-Taskmaster uses *no model* — the script's JSON output is consulted directly, and the agent does not re-reason. The framework's dogfooded `.taskmaster/` directory (containing a 36 KB self-PRD for "Agentic Arena-Based Skill Creation") is itself a piece of evidence: the framework treats *its own design* as something that lives in externalized artifacts, not in its authors' heads.

## Spectrum Positioning

### The Spectrum
- `cognition-in-context` ←——————→ `prosthetic-cognition`
  - **cognition-in-context**: state lives in the prompt; the agent re-derives knowledge from its context window; persistence is via inline reminders.
  - **prosthetic-cognition**: state lives in external artifacts (files, JSON, databases); the agent retrieves state from prosthetics; persistence survives across sessions and is canonical.

### This Framework's Position
**Strongly prosthetic-cognition with the additional mechanical-substitution register:**

1. **Context manager via JSON** (`patterns/...context-injection-preflight-and-claude-md.md`): every session opens with `script.py preflight` returning a 9-field JSON envelope. The agent's "what's the state?" question is answered by a Python script reading the filesystem, not by the agent reasoning over the conversation history.
2. **State persistence via JSON files** (`assumptions/...state-persistence-via-json-files.md`): three persistent stores — `execution-state.json`, `time-tracking.json`, `estimation-accuracy.json` — live in `.taskmaster/state/` and survive crashes. The agent does not remember; the filesystem remembers.
3. **Forensic trail via markdown** (`patterns/...knowledge-accumulation-progress-and-state.md`): `progress.md` is append-only and committed. Past work history is documentary, not reconstructive.
4. **Embedded-string materialization** (`patterns/...materialize-on-demand-runtime-scripts.md`): the 5 runtime utilities live as triple-quoted strings inside `script.py`, materialized into per-project `.taskmaster/scripts/` only when needed. This is prosthetic cognition with deferred binding — the prosthesis is grown into the project at the right moment.
5. **CLAUDE.md.template as persistent context-injection**: ~14 KB of TDD/agent-usage rules written *into the host project's filesystem* at Step 10.5, idempotently (Glob pre-check). Once injected, the rules are read on every Claude Code session for the lifetime of the project. This is prosthetic cognition that outlives the framework's runtime.
6. **Mechanical substitution**: the script.py JSON contract is the framework's most distinctive externalization move. Rather than ask the agent "is the PRD good?" and trust the answer, it runs a deterministic 13-check rubric and emits `{"grade": "GOOD", "score": 51, "warnings": [...]}`. The cognition (judging quality) is *substituted by mechanics* (regex + heading scan). **(Phase-3-review M3 explicitly flagged this: "no model tiering" is a positive claim that structural process substitutes for the cheaper-model layer that adaptive frameworks use. PRD-Taskmaster does not pick a smaller model for cheaper cognition — it picks no model.)**
7. **Self-application as theory-evidence** (Phase-3-review M2): the framework dogfoods itself by storing a 36 KB v4.0 PRD for an unrelated project (Agentic Arena) in its own `.taskmaster/docs/prd.md`. The framework's authors externalize their *design intent* into an artifact that the framework can re-process. They do not trust their design intent to live in their heads.

### What the Opposite Would Look Like
A cognition-in-context framework (Superpowers) would:
- Push state into the conversation transcript via skill files loaded into context.
- Have no `.taskmaster/state/` directory — session continuity would be via memory-as-prompt-prefix.
- Trust the agent's reading of the context as the canonical state.
- Have no embedded scripts that materialize on demand — runtime utilities would be inlined into prompts.

## Evidence

### Assumptions Explained
- `assumptions/prd-taskmaster--agent-capability--state-persistence-via-json-files.md` — Cross-session state lives in project-local JSON.
- `assumptions/prd-taskmaster--agent-capability--filesystem-state-persistence.md` — Filesystem as the persistence substrate.
- `assumptions/prd-taskmaster--agent-capability--json-as-truth-substrate.md` — JSON outputs are the agent's source of truth.
- `assumptions/prd-taskmaster--agent-capability--no-model-tiering-uniform-cost.md` — Mechanical substitution rather than model-tier-based externalization.
- `assumptions/prd-taskmaster--agent-capability--context-management-via-deferred-loading.md` — Heavy artifacts loaded only when needed.
- `assumptions/prd-taskmaster--agent-capability--embedded-script-stub-divergence.md` — The embedded-string canonicalization (and its known divergence from dogfood scripts).
- `assumptions/prd-taskmaster--agent-capability--reasoning-depth-deferred-to-prd-content.md` — Reasoning lives in the PRD, not the agent.

### Patterns Explained
- `patterns/prd-taskmaster--organizational--context-injection-preflight-and-claude-md.md` — Two-level injection (per-session + persistent).
- `patterns/prd-taskmaster--organizational--materialize-on-demand-runtime-scripts.md` — Deferred prosthesis materialization.
- `patterns/prd-taskmaster--organizational--knowledge-accumulation-progress-and-state.md` — Persistent forensic trails.
- `patterns/prd-taskmaster--behavioral--context-hygiene-json-marshaling.md` — JSON contract as cognition substrate.
- `patterns/prd-taskmaster--organizational--tool-routing-by-determinism.md` — Mechanical substitution principle.
- `patterns/prd-taskmaster--economic--codification-context-budget-trade.md` — The codification compression IS an externalization move (push content into script.py strings).
- `patterns/prd-taskmaster--economic--uniform-model-allocation-absence.md` — The mechanical-substitution stance.

### Interceptions Explained
- `interceptions/prd-taskmaster--priority-override--script-json-as-source-of-truth.md` — The canonical externalization-of-cognition mechanism.
- `interceptions/prd-taskmaster--attention-director--preflight-environmental-routing.md` — Routing on JSON state rather than agent reasoning.
- `interceptions/prd-taskmaster--failure-mode-countermeasure--crash-state-resume-detection.md` — Resume from external state file.

## Explanatory Power

### What This Theory Predicts
- The framework should have **a JSON contract for every deterministic operation**. **Confirmed**: every `script.py` subcommand emits JSON via `emit({...})`.
- The framework should **store state in files, not in the conversation**. **Confirmed**: `.taskmaster/state/*.json`, `progress.md`.
- The framework should **defer loading** of heavy artifacts. **Confirmed**: PRD templates, CLAUDE.md.template, the 5 runtime scripts — all loaded on demand.
- The framework should **inject persistent context** into the host project. **Confirmed**: Step 10.5 writes CLAUDE.md.
- The framework should **NOT have a model-tier mechanism** because mechanical substitution replaces the need. **Confirmed**: zero references to model selection.
- The framework should **dogfood itself** to externalize its own design. **Confirmed**: `.taskmaster/docs/prd.md` is a real PRD authored using the framework.

### Predictions Confirmed
All six.

### Predictions Not Yet Tested
**Falsifiable prediction**: a future v4 will *not* reduce `script.py`'s embedded-string content (the ~650 lines of `_SCRIPT_*` constants) by externalizing those scripts into separate files in the install directory. The single-source-of-truth canonicalization is a load-bearing aspect of the externalization theory; splitting the scripts would create a divergence problem the framework has chosen to avoid.

**Second prediction**: if the framework adds a new cognitive primitive (e.g., dependency-graph analysis), it will be implemented as a new `script.py` subcommand returning JSON, not as an LLM prompt. The mechanical-substitution principle predicts new cognition lives in deterministic Python, not in agent reasoning.

**Third prediction**: the framework will *expand* its prosthetic surfaces (more `.taskmaster/state/` files, richer `progress.md` schema, additional embedded scripts) before it expands the agent's in-context state. A counterexample (adding a "remember this for the rest of the session" prompt-prefix mechanism) would falsify.

**Fourth prediction (the most novel)**: the framework's self-application (`.taskmaster/docs/prd.md`) is not just dogfooding — it is a *theoretical commitment*. The authors believe a framework that cannot author its own PRD is a framework that doesn't trust its own externalization. If a future v4 *removes* the dogfood `prd.md`, the externalization commitment is being relaxed. If it *updates* the PRD via the framework's own pipeline, the commitment is being deepened.

## Cross-Framework Comparison

| Framework | Spectrum Position | Key Evidence |
|-----------|------------------|--------------|
| **PRD-Taskmaster** | strongly prosthetic-cognition with mechanical-substitution | JSON contract; `.taskmaster/state/`; embedded-string materialization; CLAUDE.md.template; no model tiering |
| Superpowers | strongly cognition-in-context | Skills loaded into prompt; rationalization defenses are prose |
| Get-Shit-Done | strongly prosthetic-cognition | File-distributed state; per-stage artifacts |
| BMAD | strongly prosthetic-cognition with JIT loading | File-distributed; lazy loading on demand |
| Spec Kit | moderate hybrid | Artifact cascade as persistent memory; templates loaded into context |
| Claude Code | strongly prosthetic-cognition (5 distinct external structures) | Dream files, session memory, plan files, TodoWrite, compaction summaries |
| OpenSpec | strongly prosthetic-cognition | `openspec/` trees + per-change folders + CLI JSON |

PRD-Taskmaster is most similar to OpenSpec and BMAD on this spectrum, but distinguished by the *mechanical-substitution register*: PRD-Taskmaster's externalization includes externalizing *cognition itself* (judgment about quality, count, mode) into deterministic Python. OpenSpec externalizes state but the agent still reasons; PRD-Taskmaster externalizes state AND substitutes mechanics for reasoning where possible. This is what makes "no model tiering" a coherent stance — there is no need for a cheap model when the cognition is in Python.

## Interactions With Other Theories

- **Error Theory**: Architectural error theory motivates externalization — if failures are content-shaped, externalizing content into validated artifacts is the natural defense.
- **Compliance Theory**: Mechanical substitution IS the structural-compliance mechanism. JSON contracts are the externalized form of "the agent shall not freelance."
- **Quality Theory**: The 13-check validator is itself a piece of externalized cognition — the framework's quality judgment lives in `script.py`, not in the agent's reasoning.
- **Specification Theory**: The PRD is the central prosthetic-cognition artifact — it externalizes user intent into a markdown file the agent, the validator, Taskmaster, and the implementer all consult.
- **Autonomy Theory**: Externalized state (`execution-state.json`) is what makes graduated autonomy survivable — autonomy state outlives the agent process.
- **Novelty Theory**: Mechanical substitution composes with uniform treatment: the same Python mechanics work across novelty levels because they don't reason. An adaptive-novelty framework would need adaptive cognition; PRD-Taskmaster avoids that requirement by using no cognition where possible.
