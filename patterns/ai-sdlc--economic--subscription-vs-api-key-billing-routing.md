# Pattern: Subscription-vs-API-Key Billing Routing

## Metadata
- **Framework**: AI-SDLC
- **Domain**: economic
- **Pattern Type**: cost-quality-tradeoff
- **Rigidity**: strongly-recommended
- **Date Cataloged**: 2026-05-11

## Source Evidence

### Primary Source
- **File**: `CLAUDE.md` (Backlog Workflow → Canonical execution paths)
- **Lines**: section "Canonical execution paths"
- **Quote**:
> ### Canonical execution paths
>
> | Use case | Command | Billing |
> |---|---|---|
> | Internal dogfood (backlog tasks) | `/ai-sdlc execute <task-id>` | Subscription (Claude Code Max) |
> | Manual cleanup | `/ai-sdlc cleanup [<task-id>]` | n/a |
> | GitHub issue / unattended / CI | `pnpm --filter @ai-sdlc/dogfood watch --issue <id>` | API key |
>
> `/ai-sdlc execute` is the default for internal work. Worktree-isolated, auto-creates sibling-repo PRs from `permittedExternalPaths`, marks Done + moves task file in the same PR.
>
> The Step 0-13 pipeline lives in `pipeline-cli/` (`@ai-sdlc/pipeline-cli`). Tier 1 = slash command body (subscription). Tier 2 = `executePipeline()` library + `SubagentSpawner` injection (API-key, MockSpawner, etc.).

### Additional Occurrences

**`pipeline-cli/docs/spawner.md` lines 12-23** — TL;DR matrix:
> | Context | Use | Notes |
> | **`/ai-sdlc execute` slash command body (Tier 1)** | None — slash command body uses the main session's `Agent` tool directly | ... |
> | **`pnpm --filter @ai-sdlc/dogfood watch` (Tier 2, subscription)** | `defaultSpawner()` → resolves to `ShellClaudePSpawner` when `claude` CLI is on PATH | Reuses the operator's logged-in Claude Code Max session. No tokens spent. |
> | **CI runner / webhook server / Forge tenant (Tier 2, API key)** | `defaultSpawner()` → resolves to `ClaudeCodeSDKSpawner` when `ANTHROPIC_API_KEY` is set | Also: install `@anthropic-ai/claude-code` (lazy peer — see below). |

**`pipeline-cli/docs/spawner.md` lines 223-242** — `defaultSpawner()` resolution order:
> 1. **`claude` CLI on PATH?** → `ShellClaudePSpawner` (subscription billing, preferred by default per RFC §2.4 — no tokens spent).
> 2. **`ANTHROPIC_API_KEY` in env?** → `ClaudeCodeSDKSpawner` (API-key billing for environments without a logged-in Claude Code session).
> 3. **Neither?** → throws

**`pipeline-cli/docs/spawner.md` lines 145-167** — lazy import rationale:
> `@anthropic-ai/claude-code` is **NOT a hard dependency** of `@ai-sdlc/pipeline-cli`. Bundling it would force every Tier 1 (subscription) consumer to install ~50MB of SDK code they will never use. Instead the SDK is **lazy-imported** via dynamic `import()` at first `spawn()` call, which makes it an OPTIONAL runtime requirement — only the API-key-billed path needs it on disk.

## Pattern Description

AI-SDLC routes pipeline dispatch to two structurally distinct billing surfaces based on the calling context. The same `executePipeline()` library function backs both — the difference is which `SubagentSpawner` implementation it receives via dependency injection.

- **Subscription billing** (Tier 1: `/ai-sdlc execute` slash command body; Tier 2: `ShellClaudePSpawner` shelling out to operator's `claude` CLI) — reuses the operator's logged-in Claude Code Max-20x plan. No tokens spent on a per-call basis; the cost is already amortised in the operator's flat-rate subscription.
- **API-key billing** (Tier 2: `ClaudeCodeSDKSpawner`) — authenticates via `ANTHROPIC_API_KEY` against the Anthropic API. Each spawn consumes prepaid tokens. Used for environments without an interactive operator: CI runners, webhook servers, customer tenants on their own keys, scheduled "watch" runs that pick up GitHub issues unattended.

The `defaultSpawner()` resolver makes the routing automatic: if `claude` CLI is on PATH (operator's machine), prefer subscription; if only `ANTHROPIC_API_KEY` is set (CI / server), use API-key billing; if neither, throw with a clear instructional error.

## Underlying Theory

The framework's implicit claim: **the cheapest token is the one already paid for**. An operator running `/ai-sdlc execute` on their dev machine has already paid the flat-rate subscription cost; routing through `claude --print` reuses that capacity at zero marginal cost. An operator running the same pipeline unattended in CI has no subscription session to reuse — the only available billing surface is the metered API.

The architectural consequence: the same pipeline logic (`executePipeline()`) must work identically across both surfaces, which forces the framework to abstract the spawn-a-subagent step behind the `SubagentSpawner` interface. The interface has exactly two methods (`spawn`, `spawnParallel`) and a strict contract about never throwing — this is the minimum API surface needed to keep dispatch-time billing-surface-agnostic.

The cost being spent: integration complexity (two spawner implementations, plus a `defaultSpawner()` resolver, plus a lazy-import dance for the optional SDK peer dependency, plus per-spawner test coverage). The cost being saved: every Tier 1 invocation runs on already-paid-for subscription capacity rather than burning per-token API spend; every Tier 2 invocation runs unattended in CI where subscription auth is not available. The risk being taken: an operator may accidentally route Tier 2 work through subscription (consuming their dev session's rate limits) or Tier 1 work through API (paying per-token for what could have been subscription-covered). The resolver's CLI-before-env preference makes the first mistake more likely than the second; the framework documents this and offers a manual override.

## Mechanism

### Structure
1. Caller invokes `executePipeline({ taskId, workDir, spawner })`
2. If `spawner` is omitted, `defaultSpawner()` resolves it:
   - Probe `which claude` (POSIX) / `where claude` (Windows) → if found, return `ShellClaudePSpawner`
   - Otherwise probe `process.env.ANTHROPIC_API_KEY` → if truthy, return `ClaudeCodeSDKSpawner` (lazy-imports the SDK on first `spawn`)
   - Otherwise throw with the instructional error
3. Tier 1 slash command body never calls `executePipeline()` — it spawns via the in-session `Agent` tool, which is implicitly subscription-billed by being inside Claude Code

### Enforcement
- `defaultSpawner()` is the gatekeeper — it picks the right spawner automatically
- The lazy import means subscription-only consumers never pay the ~50MB SDK install cost
- Both spawners share the same `SubagentResult` envelope so the pipeline doesn't care which billing surface produced it

### Variations
- **`MockSpawner`** for tests — no billing at all; deterministic fixtures or callback-based responses
- **Custom spawner** for tenants with bespoke auth (the docs show a custom `fetch()`-based spawner pattern with `x-tenant-id` headers)
- **`ClaudeCliInlineSpawner`** (AISDLC-225) — the inline path that runs Claude CLI as a child process in autonomous-orchestrator contexts

## Cross-References

### Relies On Assumptions
- Claude Code Max-20x subscription pricing makes amortised per-call cost near-zero for high-volume operators
- API-key billing is the only available surface in unattended contexts
- The two billing surfaces produce *functionally equivalent* output (the framework treats this as a soft assumption; the `MockSpawner` test harness uses fixed fixtures rather than running both surfaces in CI to confirm)

### Protected By Interceptions
- `defaultSpawner()` throws clearly when neither billing surface is available — no silent fallback to a broken path
- The lazy-import error message is explicitly instructional: "Install it with `pnpm add @anthropic-ai/claude-code` or pass a custom `invoker` ..."
- `--permission-mode bypassPermissions` is paired with the plugin's PreToolUse hook so subscription-billed unattended runs don't bypass governance (`docs/spawner.md` line 287-290 explicitly notes this)

### Composes With Patterns
- `ai-sdlc--economic--inline-orchestration-recovers-agent-tool` (Tier 1's inline-in-slash-command structure exists specifically to keep the `Agent` tool accessible — which is the subscription-billing path)
- `ai-sdlc--economic--mockspawner-test-injection-efficiency` (the test-time billing surface)

### Instances Across Frameworks
- **PRD-Taskmaster**: no analogous routing — it assumes API-key billing throughout.
- **Spec Kit**: uniform-model-allocation — no billing-surface distinction.
- **Claude Code (Anthropic's own)**: subscription is the only surface; no equivalent split.
- AI-SDLC is distinctive in formalising this routing as a *first-class* architectural concern with a dedicated abstraction.

### Theory Linkage
This pattern serves the framework's **autonomy-theory** (graduated-autonomy via different execution contexts). The subscription surface assumes an operator-in-the-loop (their dev machine, their session, their attention). The API-key surface assumes unattended execution (CI, webhook, customer tenant). The billing-surface routing is therefore not *only* about cost — it's also about which autonomy context the framework should expect.

## Economic Attributes
- **Cost Tier**: low (subscription path — zero marginal cost per call); medium-to-high (API-key path — metered per-token spend)
- **When to Skip**: Cannot skip — the routing is the architecture. Operators can force a specific spawner (e.g., always API-key for cost-attribution reasons) by instantiating it directly instead of using `defaultSpawner()`.
- **Tradeoff**: Gained — the same pipeline runs on whatever billing surface is available; subscription-equipped operators pay zero marginal cost; unattended contexts have a working path. Sacrificed — operators must understand which surface they're on (the README documents this clearly but it's still a cognitive load); the spawner interface adds a level of indirection in every test that exercises dispatch. Risked — a Tier 1 operator with their `claude` CLI logged in could exhaust their session's rate limits faster than they realise; a Tier 2 deployment without `ANTHROPIC_API_KEY` set throws at the first spawn, not at startup.
