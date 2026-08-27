# Pattern: CLI-Does-Math / LLM-Presents-Result

## Metadata
- **Framework**: AI-SDLC (plugin v0.8.1)
- **Domain**: cognitive
- **Pattern Type**: resource-estimation (with self-interrogation component)
- **Rigidity**: strongly-recommended
- **Date Cataloged**: 2026-05-11

## Source Evidence

### Primary Source
- **File**: ai-sdlc-plugin/commands/triage.md
- **Lines**: 9-14
- **Quote**:
> Triage issue `$ARGUMENTS` by running it through `@ai-sdlc/orchestrator`'s admission composite — the RFC-0008 §A.6 implementation (`P_admission = SA × D-pi_adjusted × ER × (1 + HC)` with pillar breakdown and tension flags). The orchestrator does the math; this skill's job is to detect the tracker, resolve the right config root, invoke `cli-admit`, and present the result with full provenance.

### Additional Occurrences

**Step 7a classifier** (`commands/execute.md` lines 374-388):
> ```bash
> CLASSIFIER_JSON=$(node "$PIPELINE_CLI_BIN/cli-classify-pr.mjs" classify \
>   --paths-file "/tmp/pr-files-${TASK_ID}.txt" …)
> SELECTED=$(printf '%s' "$CLASSIFIER_JSON" | jq -r '.reviewers | join(" ")')
> echo "[ai-sdlc-progress] Step 7a: classifier decision: [$SELECTED] (confidence: $CONFIDENCE, fellOpen: $FELL_OPEN)"
> ```

The LLM doesn't decide which reviewers to spawn; `cli-classify-pr.mjs` produces a structured verdict the LLM only routes.

**Step 7a-bis incremental decide** (lines 489-505): `cli-incremental-decide.mjs` produces a `{skip, deltaOnly, reason, currentContentHash, lastReviewedSha, deltaSize}` envelope; the LLM only reads its fields and dispatches accordingly.

**Step 1.5 dependency preflight**: `cli-deps.mjs preflight $TASK_ID` returns `{ok, reason, blockers, dangling}`; the LLM only reports the structured failure on `ok: false`.

**Triage rendering** (`commands/triage.md` lines 102-145): the LLM is responsible *only* for emitting:
> 1. Verdict line — admitted/rejected, composite, confidence
> 2. Dimensions table — SA, D-π, M-φ, E-ρ, E-τ, HC, C-κ
> 3. Pillar breakdown — Product / Design / Engineering signals
> 4. Tensions — each flag with type + interpretation

— none of the numbers, formulas, or pillar mappings are LLM-derived. The LLM is a renderer.

**Triage operational note**: "If `pnpm --filter @ai-sdlc/dogfood admit` is unavailable …, say so explicitly. Do not fall back to a prose heuristic."

## Pattern Description

For any task that admits a deterministic computation — admission scoring, reviewer selection, incremental review decision, dependency readiness, branch slug computation, content-hash comparison — the framework routes the computation through a TypeScript CLI binary and constrains the LLM to be the **router + presenter** rather than the **decider**. The LLM:

1. Detects which CLI to call (e.g., classifier vs. incremental-decide)
2. Resolves the inputs (config root, paths file, comments file)
3. Invokes the CLI via `Bash`
4. Parses the structured JSON envelope it returns
5. Renders the verdict to the user with full provenance
6. **Refuses to compute the result itself** — the triage prompt explicitly states "Do not fall back to a prose heuristic"

The LLM is forbidden from approximating the CLI's job in the LLM's own reasoning, even when the inputs are simple enough that the LLM could "just compute" the answer.

## Underlying Theory

Two convergent theories:

1. **Reproducibility**: An LLM's same-input computation is not deterministic; rerunning gives variance. A CLI binary is deterministic, version-pinned, and testable. For load-bearing decisions (admission, reviewer selection, dependency block), determinism is the only way to make the loop debuggable — operators need to be able to ask "why did this task get rejected?" and trace it to specific input fields. An LLM's chain-of-thought is not a substitute for the trace.

2. **Anti-hallucination via externalisation**: When the LLM is asked to compute, it can rationalise, sycophant, or pattern-match. When the LLM is asked to *render*, it can only emit what the CLI returned. The boundary makes hallucination structurally impossible at this layer — the LLM cannot invent a `confidence: 0.9` number; it can only echo the one in the JSON.

The framework's `triage.md` makes the rule explicit in its closing notes: "Do not fall back to a prose heuristic." Even a single such fallback would erode the determinism guarantee the rest of the loop relies on.

## Mechanism

### Structure

```
LLM receives task
  ├── Identify the deterministic CLI for this kind of decision
  ├── Resolve inputs (paths, config root, environment)
  ├── Invoke CLI via Bash (`node "$PIPELINE_CLI_BIN/cli-XXX.mjs" …`)
  ├── Parse JSON output with jq
  ├── Branch on the structured verdict
  └── Render to user with provenance (which CLI, which inputs, which version)
LLM does NOT:
  - Compute the verdict itself
  - Approximate or fall back to "best guess" when CLI is unavailable
  - Edit or override CLI output
```

The CLI binaries follow a common contract:
- yargs entrypoint in `pipeline-cli/bin/cli-*.mjs`
- Fail-open default on internal error (e.g., classifier returns ALL_REVIEWERS rather than skipping)
- Structured JSON to stdout, structured provenance to stderr
- Hermetic Runner injection so tests can drive the CLI without side effects

### Enforcement

- The slash command bodies are prescriptive bash recipes; the LLM follows the recipe rather than improvising
- `pnpm --filter ... exec cli-X` is forbidden (CLAUDE.md "CI behavior"): the direct-node invocation `node "$PIPELINE_CLI_BIN/cli-X.mjs"` is mandatory because `pnpm exec` silently fails with `Command not found` while `|| echo <fallback>` safety nets fire
- Each CLI has hermetic tests in colocated `.test.ts` files
- The `--enrich-from-state` / `--config-root` / `--paths-file` flags push state into the CLI's input boundary, leaving the LLM with no excuse to recompute

### Variations

- **Triage** (`/ai-sdlc triage`): `cli-admit` produces the admission score; the LLM presents the dimensions table + pillar breakdown + tensions
- **Step 7a classify**: `cli-classify-pr` produces the reviewer subset; the LLM dispatches
- **Step 7a-bis incremental**: `cli-incremental-decide` produces the skip/delta/full decision; the LLM follows
- **Step 1.5 preflight**: `cli-deps preflight` produces the readiness verdict; the LLM aborts or proceeds
- **Step 2 compute branch**: `compute-slug.mjs` produces the kebab-cased slug; the LLM does not slug-by-hand
- **Step 10.5 content hash**: `sign-attestation.mjs --print-content-hash` is the oracle for "did content change?" — the LLM does not compare files

## Cross-References

### Relies On Assumptions
- The decision is enumerable in a deterministic ruleset
- LLM same-input variance is real and load-bearing for debuggability
- CLI binaries can be built once and trusted (the framework has hermetic tests for each)
- Externalisation is cheaper than LLM tokens for the LLM's would-be reasoning

### Protected By Interceptions
- Forbidden `pnpm exec` pattern (silent fail) is named in CLAUDE.md
- Fail-open semantics in the CLI ensure no silent skip on internal error
- The provenance line ("Tracker: backlog\nConfig root: …") makes cross-repo confusion visible to operators

### Composes With Patterns
- `ai-sdlc--cognitive--two-stage-deterministic-then-semantic` (CLI is the deterministic stage)
- `ai-sdlc--economic--llm-as-residue-only`
- `ai-sdlc--organizational--step-contracts-as-typed-functions`
- `ai-sdlc--behavioral--explicit-config-root-resolution`

### Instances Across Frameworks
- **OpenSpec** uses CLI-JSON contracts (`openspec status --json`) for the same purpose
- **PRD-Taskmaster** `prd-taskmaster--organizational--tool-routing-by-determinism.md` — every operation is deterministic-script-mediated OR judgment-AI-mediated
- **Spec Kit** runs hooks (deterministic) before slash commands (LLM) for similar reasons

### Theory Linkage
Serves **externalization-theory** (prosthetic-cognition end): the framework distributes "decision-making" across CLI binaries, leaving the LLM with rendering and routing duties only. Also serves **compliance-theory** (structure-based): the LLM cannot violate the determinism contract because the CLI does the actual computing.

## Economic Attributes
- **Cost Tier**: low (one CLI call per decision; no LLM token spend on the computation itself)
- **When to Skip**: never — the pattern is the framework's primary anti-hallucination defence
- **Tradeoff**: gains debuggability + determinism at the cost of having to author CLI binaries for every routinely-computed decision
