# Assumption: Compliance Is Engineered by Making the Script the Authoritative Source of Truth

## Metadata
- **Framework**: PRD-Taskmaster
- **Category**: llm-behavior
- **Explicitness**: explicit
- **Strength**: hard-requirement
- **Date Extracted**: 2026-05-07

## Source Evidence

### Primary Source
- **File**: prd-taskmaster/SKILL.md
- **Lines**: 21-22, 50, 64
- **Quote**:
> Smart PRD generation with deterministic operations handled by `script.py`.
> AI handles judgment (questions, content, decisions); script handles mechanics.
> ...
> Returns JSON: `has_taskmaster`, `prd_path`, `task_count`, ...
> ...
> Use preflight JSON: if `prd_path` is not null and `task_count > 0`, an existing PRD is found.

### Supporting Evidence
- **File**: prd-taskmaster/SKILL.md, Line 78 — "Use preflight JSON field `taskmaster_method`: `mcp`, `cli`, or `none`." — agent decisions are routed by JSON field values, not by agent recollection.
- **File**: prd-taskmaster/SKILL.md, Lines 152-164 — validation runs via `script.py validate-prd`, returns score/grade/checks; the agent's own assessment of PRD quality is bypassed.
- **File**: prd-taskmaster/script.py, Lines 95-105 — vague-word list is in *code*, not in the SKILL prose. The agent does not get to decide what counts as vague.
- **File**: prd-taskmaster/script.py, Lines 501-512 — task count is computed by formula (`ceil(reqs * 1.5), clamped [10, 40]`), not by agent reasoning.
- **File**: prd-taskmaster/SKILL.md, Lines 58, 72, 86 — explicit "Then proceed to Step N" transitions tied to JSON field values.

## The Assumption

PRD-Taskmaster's compliance theory is: the agent's judgment is intercepted by deterministic script operations whose outputs (JSON) the agent is expected to *trust* and *route on*. Where the agent might drift (deciding if a PRD is good, deciding how many tasks to generate, deciding if vague language is acceptable, deciding if Taskmaster is available, deciding if a session crashed), the script provides an authoritative answer and the agent is structurally pushed to follow it. Compliance is engineered structurally, not via persuasion.

## Why This Is an Assumption

This is a strong-form structure-based-compliance position (per the meta-think compliance-theory taxonomy). The opposite position — persuasion-based compliance, BMAD-style — would have the agent reason about each of these decisions in prose with emphasis markers ("MANDATORY: count requirements carefully ... NEVER let vague words slip through"). PRD-Taskmaster's authors deliberately moved AWAY from prose-with-emphasis (v2.0) toward script-as-source-of-truth (v3.0). The codification artifact is the evidence of an explicit philosophical commitment.

## Implications

- The agent's role is reduced to: ask discovery questions, fill the template, route on JSON, hand off. Almost every objective decision has been moved into the script.
- The places where AI judgment is permitted are explicitly tagged ("**AI judgment**:" in Steps 6, 7, 10.5, 11) — these are the small remainder. Everything else is mechanical.
- Disputes between agent intuition and script verdict are resolved in favor of the script. If `cmd_validate_prd` says NEEDS_WORK, the agent does not argue; if `cmd_calc_tasks` says 18 tasks, the agent does not propose 22.
- This shifts trust from the LLM to the script — which is an interesting trust geometry given the script is itself authored by humans whose verdicts (e.g., the vague-word list, the 1.5x formula) are uncalibrated.
- A bug in `script.py` (e.g., the executive-summary 20–500-word window vs the documented 50-200) propagates as authoritative; the agent has no way to override.
- This also bounds tokens — the agent doesn't waste context arguing with itself about subjective calls; it offloads them.

## Dependencies and Conflicts

### Depends On
- The script is correct (or at least more reliably correct than the LLM's online judgment).
- The agent treats JSON output as authoritative without re-deriving.
- The author's encoded judgments (vague-word list, formulas, thresholds) are good enough.
- The agent does not silently ignore the script when the script disagrees with its inclination.

### Conflicts With
- Persuasion-based compliance frameworks (BMAD).
- Agent-judgment-trust frameworks where the LLM is the final arbiter.
- Frameworks that allow the agent to override scripts based on context.

### Related Patterns
- AI-judgment / script-mechanics separation IS the operationalization.
- JSON-marshaled outputs as `behavioral/context-hygiene`.
- "Use preflight JSON: ..." instructions as `attention-director` interceptions away from agent recollection toward script ground-truth.

### Related Interceptions
- The script's own outputs ARE the interceptions — every JSON field overrides agent reasoning at that step.

### Theory Linkage
- **compliance-theory** (structure-based, far end): this is the framework's defining theoretical position. The codification artifact (v2 → v3) is the evidence of the authors moving toward this end of the spectrum.
- **externalization-theory** (prosthetic-cognition): cognition is distributed between the agent (judgment, content) and the script (mechanics, ground-truth). The script IS the prosthesis.
- **error-theory** (architectural with content-shaped failures): if quality fails, look at the script's verdict and the artifact's content — not at the agent's psychology.
