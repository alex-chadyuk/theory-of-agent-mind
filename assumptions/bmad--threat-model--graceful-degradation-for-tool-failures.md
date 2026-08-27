# Assumption: The Environment Is Adversarial and Tool Failures Require Graceful Degradation

## Metadata
- **Framework**: BMAD-METHOD
- **Category**: threat-model
- **Explicitness**: explicit
- **Strength**: strong-default
- **Date Extracted**: 2026-03-31

## Source Evidence

### Primary Source
- **File**: src/bmm-skills/4-implementation/bmad-code-review/steps/step-02-review.md
- **Lines**: 16-17
- **Quote**:
> 2. Launch parallel subagents without conversation context. If subagents are not available, generate prompt files in `{implementation_artifacts}` -- one per reviewer role below -- and HALT. Ask the user to run each in a separate session (ideally a different LLM) and paste back the findings.

### Supporting Evidence

**Subagent failure handling -- proceed with remaining layers:**
- **File**: src/bmm-skills/4-implementation/bmad-code-review/steps/step-02-review.md, Lines 27-28
> 3. **Subagent failure handling**: If any subagent fails, times out, or returns empty results, append the layer name to `{failed_layers}` (comma-separated) and proceed with findings from the remaining layers.

**Version control unavailability -- skip rather than fail:**
- **File**: src/bmm-skills/4-implementation/bmad-quick-dev/step-01-clarify-and-route.md, Line 46
> 3. Version control sanity check. Is the working tree clean? Does the current branch make sense for this intent -- considering its name and recent history? If the tree is dirty or the branch is an obvious mismatch, HALT and ask the human before proceeding. If version control is unavailable, skip this check.

**NO_VCS baseline capture -- degrade to best-effort diff:**
- **File**: src/bmm-skills/4-implementation/bmad-quick-dev/step-03-implement.md, Lines 19-21
> Capture `baseline_commit` (current HEAD, or `NO_VCS` if version control is unavailable) into `{spec_file}` frontmatter before making any changes.

- **File**: src/bmm-skills/4-implementation/bmad-quick-dev/step-04-review.md, Lines 18-19
> Read `{baseline_commit}` from `{spec_file}` frontmatter. If `{baseline_commit}` is missing or `NO_VCS`, use best effort to determine what changed.

**One-shot VCS-conditional commit:**
- **File**: src/bmm-skills/4-implementation/bmad-quick-dev/step-oneshot.md, Lines 44-45
> If version control is available and the tree is dirty, create a local commit with a conventional message derived from the intent. If VCS is unavailable, skip.

**Missing configuration HALT:**
- **File**: src/bmm-skills/4-implementation/bmad-dev-story/workflow.md, Line 286
> <action if="required configuration is missing">HALT: "Cannot proceed without necessary configuration files"</action>

**Sprint status file conditional operations:**
- **File**: src/bmm-skills/4-implementation/bmad-dev-story/workflow.md, Lines 257-259
> <check if="{{sprint_status}} file does NOT exist">
>   <output>No sprint status file exists - story progress will be tracked in story file only</output>
>   <action>Set {{current_sprint_status}} = "no-sprint-tracking"</action>

**Subagent fallback to prompt files in quick-dev review:**
- **File**: src/bmm-skills/4-implementation/bmad-quick-dev/step-04-review.md, Lines 25-26
> Launch three subagents without conversation context. If no sub-agents are available, generate three review prompt files in `{implementation_artifacts}` -- one per reviewer role below -- and HALT. Ask the human to run each in a separate session (ideally a different LLM) and paste back the findings.

**One-shot review subagent fallback:**
- **File**: src/bmm-skills/4-implementation/bmad-quick-dev/step-oneshot.md, Lines 21
> If no sub-agents are available, write the changed files to a review prompt file in `{implementation_artifacts}` and HALT. Ask the human to run the review in a separate session and paste back the findings.

**Editor command fallback:**
- **File**: src/bmm-skills/4-implementation/bmad-quick-dev/step-oneshot.md, Lines 51
> If `code` is not available (command fails), skip gracefully and tell the user the spec file path instead.

## The Assumption

BMAD assumes that the execution environment is unreliable and that every external dependency -- subagent spawning, version control, sprint status files, configuration files, IDE commands -- may be unavailable at runtime. Rather than treating tool availability as a precondition, the framework builds explicit degradation paths for every capability it depends on. This creates a three-tier response hierarchy: (1) **use the capability** if available, (2) **degrade gracefully** to an alternative if not (prompt files instead of subagents, NO_VCS instead of git, story-file-only tracking instead of sprint status), or (3) **HALT and escalate** to the human when no degradation is possible (missing configuration, ambiguous requirements).

This is a distinct assumption from the "agent is the primary adversary" threat model. That assumption addresses the agent's own behavioral failures (lying, skipping steps, premature completion). This assumption addresses the environment's failures -- tools that do not exist, services that time out, infrastructure that is not configured. BMAD treats both the agent and the environment as adversarial, building defenses against each.

## Why This Is an Assumption

The alternative assumption is that the environment is reliable and that tool availability can be treated as a precondition. A framework making this assumption would not include subagent fallback paths, would not handle NO_VCS scenarios, and would fail fast rather than degrade gracefully. Many frameworks do exactly this -- they assume git is available, assume subagents work, assume the IDE is present, and provide no fallback when these assumptions are violated.

BMAD's approach implies that it expects to be run in heterogeneous environments where any combination of tools may be present. This is architecturally expensive -- every capability interaction requires both a happy path and a degradation path -- but it makes the framework portable across platforms, IDEs, and LLM providers with different tool support.

Another alternative would be to verify all prerequisites at startup and fail early. BMAD partially does this (configuration loading checks) but generally prefers late degradation over early failure, only encountering the missing capability when it is actually needed.

## Implications

1. **Subagent spawning as optional capability**: BMAD's most architecturally significant fallback is the subagent-to-prompt-file degradation. When subagents are unavailable, the framework generates prompt files and asks the human to run each in a separate session. This transforms a multi-agent architecture into a human-orchestrated multi-session workflow -- the review still happens, just with the human as the dispatcher. This reveals that BMAD considers multi-agent review essential but subagent spawning optional.

2. **NO_VCS as first-class state**: By encoding "NO_VCS" as a valid baseline_commit value, BMAD treats projects without version control as a supported configuration rather than an error. The diff construction degrades to "best effort" and the commit step is skipped entirely. This is significant because many agentic frameworks assume git as a hard requirement.

3. **Sprint tracking as optional layer**: The sprint-status.yaml file is treated as an optimization layer. When absent, story progress is tracked only in the story file itself. This allows BMAD to work for single-story development without the sprint planning overhead.

4. **HALT as the ultimate degradation**: When no graceful degradation is possible, BMAD HALTs and escalates to the human. This is the bottom of the degradation hierarchy -- the human is the fallback of last resort. The framework never silently continues past a missing critical dependency.

## Dependencies and Conflicts

### Depends On
- The degraded workflows produce acceptable quality (e.g., human-run reviews are as good as subagent reviews)
- Users are willing and able to act as fallback orchestrators (running reviews in separate sessions, providing missing configuration)
- Late degradation is preferable to early failure

### Conflicts With
- Frameworks that assume reliable environments and fail fast on missing tools
- The efficiency cost of maintaining two paths (capability + fallback) for every external dependency
- The assumption that human-mediated fallbacks are practical (they require significant user effort)

### Related Patterns
- Parallel review layers (the primary consumer of subagent fallback paths)
- HALT-condition escalation (the terminal degradation strategy)
- Config-driven context injection (the initialization-time dependency check)
- Deferred work tracking (the sprint-optional degradation path)

### Related Interceptions
- NO_VCS baseline capture as environment-detection interception
- Sprint status file existence check as conditional-feature interception
- Subagent availability check as capability-probe interception
- "If version control is unavailable, skip this check" as graceful-skip interception

### Theory Linkage
- Defensive programming applied to agentic framework design
- Environment unreliability as a design constraint rather than an error condition
- Human-as-fallback-orchestrator: the user is the universal degradation path
- Contrasts with Spec-Kit's no-error-recovery-guidance assumption -- BMAD anticipates failures and designs around them; Spec-Kit does not
- Contrasts with Superpowers' no-error-recovery-for-tool-failures assumption -- Superpowers documents the absence; BMAD fills it comprehensively
