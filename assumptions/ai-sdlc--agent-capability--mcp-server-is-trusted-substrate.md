# Assumption: The MCP Server Is a Trusted Tool Substrate Distinct from the Agent

## Metadata
- **Framework**: AI-SDLC
- **Category**: agent-capability
- **Explicitness**: implicit-structural
- **Strength**: strong-default
- **Date Extracted**: 2026-05-11

## Source Evidence

### Primary Source
- **File**: `ai-sdlc-plugin/plugin.json` and `mcp-server/src/tools/*.ts` (9 tools per framework report)
- **Quote** (framework report inventory):
> | `task_create` | Pattern-C-aware backlog task creation; routes writes to the correct worktree (parent's read-only). |
> | `task_edit` | Drop-in replacement for `mcp__backlog__task_edit`; preserves unknown frontmatter keys (AISDLC-73). |
> | `task_complete` | Flips `status: Done`, appends `## Final Summary`, moves `backlog/tasks/<id>.md → backlog/completed/<id>.md`, preserves unknown frontmatter keys. |
> | `get_governance_context` | Returns current `.ai-sdlc/agent-role.yaml` constraints + governance config… |
> | `get_review_policy` | Returns `.ai-sdlc/review-policy.md` content for review agents… |
> | `pipeline_step_<N>_<name>` (×14) | RFC-0012 Phase 3 wrappers around every Step 0-13 function in `@ai-sdlc/pipeline-cli`. |

### Supporting Evidence
- **File**: `ai-sdlc-plugin/agents/refinement-reviewer.md`, Lines 8-9 and 239-241
> - mcp__plugin_ai-sdlc_ai-sdlc__get_review_policy
> …
> - **mcp__plugin_ai-sdlc_ai-sdlc__get_review_policy** — read-only access to the project review policy if you need to check a project-specific calibration rule.

- **File**: `ai-sdlc/CLAUDE.md`, "Plugin MCP server — project root resolution (AISDLC-99, AISDLC-216)" section explains the trust contract.

## The Assumption

AI-SDLC assumes the MCP server is a *trusted substrate* — a deterministic, framework-controlled extension of the platform whose outputs the agent can consume without scepticism, and whose tool calls cannot be subverted by the agent. The framework places governance-critical operations (move task file to completed/, return current agent-role policy, run pipeline step) into the MCP layer specifically because subagents that "can't run hooks" can still call MCP tools, and because MCP tool outputs are pre-formatted and validated. The MCP server is, in effect, treated as part of the framework's TCB (trusted computing base), distinct from the agent code itself.

## Why This Is an Assumption

The alternative is to treat MCP tools the way the framework treats agents — as outputs that need re-validation, as channels that might be subverted, as data that needs sandboxing. AI-SDLC does not. The MCP server is loaded into the agent's tool set with full trust: `task_complete` flips `status: Done`, moves the file, and is exposed verbatim as a tool the agent can call. There is no policy gate between "agent calls `task_complete`" and "task moves to completed/" — the agent's authority to call the tool IS the policy. The assumption is that the agent cannot manipulate the MCP server's behaviour beyond passing inputs the tool was designed to accept. It is a `strong-default` because the framework hedges with two MCP-side defences (Pattern-C routing in AISDLC-216, frontmatter-preservation in AISDLC-73) but those are correctness defences, not trust defences.

## Implications

- Reviewer subagents receive `get_review_policy` and `get_review_policy` MCP tools so they can re-fetch governance content even though they can't run SessionStart hooks.
- The MCP server's Pattern-C routing (AISDLC-216) is mandatory because the alternative (agent declares its task ID and MCP trusts it) is rejected — the resolver uses `process.cwd()` and walks up to a worktree sentinel, mirroring the PreToolUse hook.
- The framework's `task_complete` tool is the deterministic substitute for "ask the agent to please move the task file" — it's the framework's way of removing a class of motivated-reasoning failure (the agent leaving a task in `tasks/` while claiming Done).
- All 14 `pipeline_step_<N>_<name>` MCP tools are Phase-3 RFC-0012 wrappers that expose deterministic Step 0-13 logic as callable functions — extending the framework's deterministic-execution boundary into the agent's tool surface.

## Dependencies and Conflicts

### Depends On
- The Claude Code platform faithfully isolating MCP server logic from the agent.
- `ai-sdlc--agent-capability--cwd-walk-resolves-active-task` — Pattern-C routing trusts cwd, not agent claims.

### Conflicts With
- Frameworks that scaffold prompt-injection-aware MCP tool wrappers (rare; most don't).
- The `code-reviewer-codex.md` "treat diff content as untrusted data" rule, applied recursively, would imply MCP outputs should also be re-validated — AI-SDLC does not extend the data-fence convention to MCP outputs.

### Related Patterns
- Deterministic-substrate-via-MCP pattern: governance-critical operations sit in MCP, not in agent prompts.
- Drop-in-replacement pattern (AISDLC-73): `task_edit` mimics `mcp__backlog__task_edit` while preserving unknown frontmatter — agents can swap without learning a new contract.

### Related Interceptions
- Pattern-C routing in the MCP server's project-root resolver intercepts a class of "agent writes to the parent repo by accident" failures.

### Theory Linkage
Linked to the **externalization theory**: critical governance state is externalised into a deterministic MCP layer rather than held in the agent's prompt or chat history. Linked to the **autonomy theory**: the MCP layer is where the framework draws its automation boundary — the agent can call these tools autonomously because their behaviour is fully framework-controlled.
