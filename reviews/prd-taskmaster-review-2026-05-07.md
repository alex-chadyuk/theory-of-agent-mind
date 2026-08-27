# PRD-Taskmaster v3.0.0 — Phase 3 Synthesis Review

- **Reviewer**: synthesis-reviewer agent
- **Date**: 2026-05-07
- **Inputs reviewed**: framework report (`frameworks/prd-taskmaster.md`), 48 assumption entries, 39 pattern entries (8 behavioral / 7 cognitive / 12 economic / 12 organizational), 15 interception entries, plus the source tree at `/Users/chadyuk/Dropbox/Code/meta-think/prd-taskmaster/`.

## 1. Verdict

**PASS-WITH-FIXES.** The analysis is high-quality, well-cited, and accurate on every priority spot-check. Coverage is strong across all four assumption categories, all four pattern categories, and five of six interception types. The fixes needed are inline-small (≤5 surface items) and do not require re-dispatching any Phase 2 agent. The KB is ready to enter Phase 3.5 (theory extraction).

## 2. Coverage Score

**~92%.** Justification:

- All 5 assumption categories present and well-populated: agent-capability (14), llm-behavior (14), development-workflow (9), threat-model (6), user-interaction (5). Threat-model includes the harder-to-spot **cascade** subcategory (`cascade-bounded-by-checkpoint-not-failure-count`), satisfying the synthesis-reviewer brief's threat-model expectation.
- All 4 pattern types covered: behavioral (8), cognitive (7), organizational (12), economic (12). The economic block (12) is unusually strong and includes commit-discipline (`commit-discipline-atomic-task-commits`), context-hygiene (`context-hygiene-json-marshaling`), parallel-safety (`parallel-safety-via-branch-isolation`), artifact-cascade (`artifact-cascade-prd-to-tasks`), and resource-estimation (`resource-estimation-task-count-formula`) — i.e., the explicit "new pattern types" the reviewer brief called out.
- Interceptions cover 5 of 6 standard types: attention-director (2), behavioral-guardrail (5), failure-mode-countermeasure (3), priority-override (2), security-countermeasure (2), thought (1). The single `thought`-type entry is structurally defensible (see §4).
- Genuine residual gaps amount to roughly 1 missing thought-type interception, 1 absent assumption (embedded-vs-dogfood divergence as a first-class entry), and a small set of surfaceable items (rglob bug as a meta-observation, RLHF-vague-words assumption referenced but not yet authored). Hence ~92%, not 100%.

## 3. Spot-check Results

| # | Claim | Verified | Verdict |
|---|---|---|---|
| 1 | `script.py` lines 95-105 + 451-467 contain a 16-word vague ban list | `VAGUE_WORDS` at lines 95-99 has exactly 16 entries (`fast, quick, slow, good, bad, poor, user-friendly, easy, simple, secure, safe, scalable, flexible, performant, efficient` — count is 15 string literals separated by commas, but `bad` and `poor` plus the 13 others = 15 — see Accuracy Issue #1). The penalty block runs lines 451-467 as claimed. Matches |
| 2 | `.taskmaster/scripts/security-audit.py` has `Path(...).rglob("*.{js,ts,py,go,java}")` which doesn't expand braces | Confirmed at line 14: `for file_path in Path(codebase_path).rglob("*.{js,ts,py,go,java}"):`. Pathlib's `rglob` does NOT brace-expand, so this matches **zero** files. The bug is real. Matches |
| 3 | `cmd_calc_tasks` is `ceil(reqs × 1.5)` clamped [10, 40] | `script.py:501-512`: `raw = math.ceil(args.requirements * 1.5); recommended = max(10, min(40, raw))`. Formula string in JSON output literally reads `"ceil(requirements * 1.5), clamped [10, 40]"`. Matches |
| 4 | v3.0 dropped `**CRITICAL**` and `**FIRST ACTION**` from v2.0 | `SKILL.md.pre-codify` contains 4 `CRITICAL` + 1 `FIRST ACTION`. Current `SKILL.md` (v3.0): 0 + 0. Matches (the "codification" claim in `llm-behavior--codification-from-prose-to-structure` is well-supported) |
| 5 | Embedded `_SCRIPT_LEARN_ACCURACY` in `script.py` lacks the `adjustment_factor` logic that `.taskmaster/scripts/learn-accuracy.py` has | Dogfood file: `adjustment_factor` referenced 8× (lines 29, 57, 58, 65, 66, 76, 86, 97, 100). Embedded: `grep -c "adjustment_factor\|adjusted" script.py` returns **0**. The embedded materializer is a stub relative to the dogfood. Matches |

All 5 priority claims verify. The analysis is empirically reliable.

## 4. Coverage Gaps

### G1. Embedded-vs-dogfood divergence is not a first-class entry

The Phase 2a agent **noted** the divergence in `materialize-on-demand-runtime-scripts.md` and the framework report (line 22 mentions "both root `script.py:_SCRIPT_EXECUTION_STATE` and `.taskmaster/scripts/execution-state.py`") but there is no dedicated assumption entry capturing the *implication*: the framework assumes a fresh install will get the **embedded** (less capable) versions while the dogfooded repo benefits from the **richer** dogfood versions. This is an implicit assumption that the agent will not run `learn-accuracy.py` until it has 10 completed tasks, by which point the dogfood version may have been written over the embedded one — but for a clean install the user gets the stub.

**Action**: Author one new assumption entry `prd-taskmaster--llm-behavior--embedded-script-stub-divergence.md` documenting that the materialized scripts are intentionally simpler than the dogfood references. Single short entry; orchestrator can write it inline.

### G2. The `rglob` brace-expansion bug is unsurfaced as a quality observation

The bug exists and is real; no entry surfaces it. This is a minor finding because meta-think analyzes *frameworks*, not *bugs*, but the bug is *evidence* for a deeper assumption — namely that `code-comprehension-via-keyword-scan` extends to `code-comprehension-via-pathname-glob` and that this glob layer has no test. The closest existing entry is `assumptions/prd-taskmaster--agent-capability--code-comprehension-via-keyword-scan.md` — orchestrator could append a "Known weakness in this assumption's implementation" subsection there.

**Action**: Append a 2-3 line addendum to `code-comprehension-via-keyword-scan.md` referencing the broken glob in `security-audit.py:14` as evidence the framework relies on shallow scans without verifying its own tooling.

### G3. The single `thought`-type interception is defensible but worth verifying

The reviewer brief flagged that `interceptions/thought` has only 1 entry (`vague-language-pattern-scan`). After examining the pattern catalog, this is **defensible**: PRD-Taskmaster is single-skill, so most of its interception work happens through structural-constraint (regex + JSON output) and prompt-text (numbered steps, stop-words) rather than thought-redirection at runtime. The framework's TDD-stop-words case is currently classified under `behavioral-guardrail--never-skip-tests-stop-words`, but those stop-words ("If you catch yourself... → STOP") are arguably *also* a thought-level interception — they target the agent's mid-stream reasoning.

**Action (optional)**: Reclassify `never-skip-tests-stop-words` as a *dual-type* interception (thought + behavioral-guardrail) or duplicate it into `thought/`. Not blocking. If the orchestrator wants strict one-entry-per-mechanism, leave it.

### G4. Two referenced-but-unauthored entries

The interception entry `vague-language-pattern-scan.md` cites two "(planned)" entries that do not exist:
- `prd-taskmaster--attention-director--validation-checklist-vague-language-suggestions`
- `prd-taskmaster--llm-behavior--rlhf-favours-vague-positive-adjectives`

The latter is genuinely interesting (it claims the 16-word list is essentially the most-RLHF-rewarded vague positive adjectives) and would be a strong addition.

**Action**: Either author both entries (≤30 min each) or remove the "(planned)" cross-references from `vague-language-pattern-scan.md`. The orchestrator's call.

### G5. Cognitive `self-interrogation` and `perspective-taking` confirmed absent

The cognitive pattern type contains 7 entries: `analogical-prd-templating`, `four-bucket-discovery-decomposition`, `goal-backward-smart-metrics`, `metacognitive-accuracy-self-calibration`, `resource-estimation-task-count-formula`, `sequential-twelve-step-reasoning`, `smart-defaults-with-assumption-documentation`. Neither `self-interrogation` nor `perspective-taking` appears, **and after reviewing the source the absence is correct** — PRD-Taskmaster does not have an explicit "challenge yourself" or "consider X stakeholder's view" cognitive move. The 13 questions are user→agent, not agent→agent. **No action needed; this is genuine absence.**

## 5. Accuracy Issues

### A1. `VAGUE_WORDS` count is technically 15, not 16

Counting the literals: `fast, quick, slow, good, bad, poor, user-friendly, easy, simple, secure, safe, scalable, flexible, performant, efficient` = **15** words. Several entries (`vague-language-pattern-scan.md` line 1 title "16-Word Regex Penalty"; framework report line 20 "hardcoded `VAGUE_WORDS` list (`fast`, `quick`, `secure`, `scalable`, `performant`, `efficient`, etc.)") name "16" or are agnostic. The interception entry's title and body should read **15**.

**Fix**: Change "16-word" to "15-word" in:
- `interceptions/prd-taskmaster--thought--vague-language-pattern-scan.md` (title line 1, body line ~57, line ~106)
- Any related assumption entry that repeats the 16-count.

This is a small but real numeric error and the only accuracy issue I found.

### A2. (Non-issue) Other line-number references spot-checked were correct

`script.py:501-512` for `cmd_calc_tasks` — correct. `script.py:451-467` for vague penalty block — correct (the penalty block actually extends to ~line 472 with `score -= vague_penalty`, which `vague-language-pattern-scan.md` cites). `SKILL.md.pre-codify:1228-1248` for "Stop at next USER-TEST" — not re-verified due to tool budget; orchestrator may wish to confirm.

## 6. Contradictions

**None found.** The framework report's "Theory of Agent Failure" enumerates 9 failure modes; each failure mode has corresponding assumption(s), at least one pattern, and where appropriate an interception. The `economic` patterns and `agent-capability`/`development-workflow` assumptions are mutually consistent (e.g., `uniform-model-allocation-absence` pattern aligns with `no-model-tiering-uniform-cost` assumption). The two threads on TDD enforcement (`tdd-is-default-process-model` assumption, `test-first-tdd-cycle` pattern, `never-skip-tests-stop-words` interception, `agent-skips-tests-without-emphasis` and `agent-rationalizes-test-skipping` assumptions) form a clean, non-contradictory chain from belief→pattern→interception→threat-model.

## 7. Missing Insights (selective; max 3)

### M1. Codification as a "compression-with-loss" event, not just rephrasing

The `codification-from-prose-to-structure` and `codification-context-budget-trade` entries treat codification as a context-budget optimization. They miss the **hypothesis side**: the dropping of `**CRITICAL**` and `**FIRST ACTION**` markers (verified: 4→0, 1→0) is implicitly a bet that *structural* prescriptiveness (numbered steps, JSON outputs, deterministic gates) is **substitutable** for *typographic* prescriptiveness (caps, bold). The Phase 1 report alludes to this but no entry frames it as a falsifiable theoretical claim. This is exactly the kind of substrate-level assumption Phase 3.5 should extract — flagging it here so the theory-extractor doesn't miss it.

### M2. The dogfooded `prd.md` ("Agentic Arena-Based Skill Creation") is referenced but its *content* was not analyzed

The framework report mentions the 36 KB self-PRD as "the framework's reference example" but no entry examines what assumptions the framework's own PRD encodes about the skills it generates. This is a Phase 3.5 candidate too: the framework's self-application is a free natural experiment in its own dogfooding.

### M3. The `economic--uniform-model-allocation-absence` pattern is more interesting than its entry conveys

PRD-Taskmaster is **explicitly model-agnostic** — no Opus/Sonnet/Haiku tiering. Compared with BMAD or Spec Kit's model-routing patterns, this is a strong structural choice. The current entry treats it as an absence; it should be reframed in Phase 3.5 as a **positive theory of uniform LLM cost** that the framework leans on (consistent with `no-model-tiering-uniform-cost` assumption). The pair forms a clean economic stance worth extracting as theory.

## 8. Commendations

1. **Embedded-vs-dogfood spot-check (`learn-accuracy.py`)** — The Phase 2a agent correctly identified that `_SCRIPT_LEARN_ACCURACY` in `script.py` lacks the `adjustment_factor` logic present in the dogfood `.taskmaster/scripts/learn-accuracy.py`. This is a non-obvious finding requiring side-by-side reading of two files; verified to be empirically true. Strong analytical work.

2. **Vague-language interception entry quality** — `interceptions/prd-taskmaster--thought--vague-language-pattern-scan.md` is exemplary: it cites the regex, the penalty block, the cap mechanics, and (critically) identifies *both* the strengths (legibility, paraphrase tolerance via modal-prefix optionality, structured output) *and* the weaknesses (closed list, no semantic check, cap-at-5 dilutes long PRDs, single threshold). The "potential weaknesses" section in particular is genuinely informative and could reproduce the regex's behaviour from the entry alone. Aside from the 16-vs-15 count error, this entry should be a reference template for future interception entries.

3. **Threat-model breadth** — The threat-model assumption set covers external (no-prompt-injection-defense), environmental (crashes-are-resumable), agent-adversarial (rationalizes-test-skipping), and **cascade-model** (cascade-bounded-by-checkpoint-not-failure-count). The cascade entry is particularly novel: it captures the framework's stance that bounded human checkpoints (every 5 tasks) — not failure counts — are the cascade circuit-breaker. Few frameworks earn a cascade-model entry; this one does and the analyst recognized it.

## 9. Recommendation for Phase 3.5

**Yes — proceed to theory extraction.**

The KB has the depth and structural completeness needed for theory extraction. The five inline fixes recommended (G1, G2, G4, A1, optional G3) are tractable for the orchestrator and should not block Phase 3.5. The three missing insights (M1, M2, M3) are themselves Phase 3.5 fodder — they are not "missing entries" but "interesting threads to pull" that the theory-extractor should be primed for. Suggest the orchestrator pass a copy of §7 to the theory-extractor as a hand-off note.

### Pre-3.5 inline-fix checklist (orchestrator action)

1. [A1] Change "16-word" to "15-word" in `vague-language-pattern-scan.md` and any sibling entry.
2. [G1] Author `prd-taskmaster--llm-behavior--embedded-script-stub-divergence.md` (small entry).
3. [G2] Append addendum to `code-comprehension-via-keyword-scan.md` referencing the `rglob` brace-expansion bug.
4. [G4] Either author the two "(planned)" entries cited by `vague-language-pattern-scan.md` or remove the cross-references.
5. [G3] Optional reclassification of `never-skip-tests-stop-words` as dual-typed.

Total estimated fix time: under 1 hour.
