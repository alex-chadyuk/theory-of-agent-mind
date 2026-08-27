# Interception: Session-Start EXTREMELY_IMPORTANT Context Injection

## Metadata
- **Framework**: superpowers (v5.0.6)
- **Type**: attention-director
- **Target Failure Mode**: Skill system ignorance -- LLM starts session without awareness of skill system, defaults to pretrained behavior
- **Delivery Mechanism**: hook (bash script executed on SessionStart event, injecting content via EXTREMELY_IMPORTANT wrapper)
- **Date Cataloged**: 2026-03-28

## Source Evidence

- **File**: hooks/session-start
- **Lines**: 35
- **Quote**:
> session_context="<EXTREMELY_IMPORTANT>\nYou have superpowers.\n\n**Below is the full content of your 'superpowers:using-superpowers' skill - your introduction to using skills. For all other skills, use the 'Skill' tool:**\n\n${using_superpowers_escaped}\n\n${warning_escaped}\n</EXTREMELY_IMPORTANT>"

- **File**: hooks/hooks.json
- **Lines**: 1-16
- **Quote**:
> {
>   "hooks": {
>     "SessionStart": [
>       {
>         "matcher": "startup|clear|compact",
>         "hooks": [
>           {
>             "type": "command",
>             "command": "\"${CLAUDE_PLUGIN_ROOT}/hooks/run-hook.cmd\" session-start",
>             "async": false
>           }
>         ]
>       }
>     ]
>   }
> }

- **File**: skills/using-superpowers/SKILL.md
- **Lines**: 10-16
- **Quote**:
> <EXTREMELY-IMPORTANT>
> If you think there is even a 1% chance a skill might apply to what you are doing, you ABSOLUTELY MUST invoke the skill.
>
> IF A SKILL APPLIES TO YOUR TASK, YOU DO NOT HAVE A CHOICE. YOU MUST USE IT.
>
> This is not negotiable. This is not optional. You cannot rationalize your way out of this.
> </EXTREMELY-IMPORTANT>

## The Interception

### Trigger
Always-on. Fires automatically on every session start (and on clear/compact events per the matcher regex). The hook runs synchronously (`"async": false`), ensuring the injection completes before the LLM processes any user message.

### Redirect
Injects the entire using-superpowers skill content into the session context, wrapped in `<EXTREMELY_IMPORTANT>` tags. This ensures the LLM knows: (1) that the skill system exists, (2) how to access skills (Skill tool), (3) the 1% threshold for skill invocation, (4) the instruction priority hierarchy, (5) the 12-row Red Flags table, and (6) the skill flow diagram. The redirect is from "default pretrained behavior" to "skill-aware behavior."

### Mechanism
Three-layer delivery mechanism:
1. **Hook system** (hooks.json): Registers a SessionStart event handler that triggers on startup, clear, and compact.
2. **Bash script** (session-start): Reads the using-superpowers SKILL.md content, escapes it for JSON embedding, and outputs it as additional context for the platform (Claude Code or Cursor).
3. **EXTREMELY_IMPORTANT tags**: The content is wrapped in `<EXTREMELY_IMPORTANT>` tags that signal high priority to Claude models. This is a Claude-specific attention mechanism -- the model treats content in these tags with elevated importance.

The hook also includes a legacy migration warning that alerts users if they have custom skills in the old directory location.

## Failure Mode Analysis

### What Goes Wrong Without This
Without session-start injection, the LLM has no awareness of the skill system at the beginning of a session. It defaults to pretrained behavior: respond directly to user queries, use built-in tools, and skip all skill-mediated workflows. The entire framework becomes inert -- skills exist on disk but are never invoked.

### How Common Is This Failure
Without the injection, this failure would be universal (100% of sessions). The hook mechanism is the bootstrap that activates the entire framework.

### Model Specificity
The `<EXTREMELY_IMPORTANT>` tag wrapper is Claude-specific. The hook script includes platform detection (lines 46-55) to output the correct JSON structure for Claude Code vs. Cursor vs. other platforms, but the attention-directing tag is designed for Claude's architecture.

## Layering

### Layer Depth
This is the foundation layer -- all other interceptions depend on this one functioning. Without session-start injection, the skill system is never activated, and none of the thought interceptions, behavioral guardrails, or priority overrides are loaded.

### Related Interceptions
- Skill-avoidance Red Flags table (injected as part of this content)
- 1% threshold rule (injected as part of this content)
- Three-tier instruction hierarchy (injected as part of this content)
- SUBAGENT-STOP tag (injected as part of this content, prevents subagents from processing it)

### Guards Pattern
Guards the entire skill activation mechanism. This is the entry point for the framework's interception system.

### Based On Assumption
LLMs do not retain awareness of installed skills between sessions. Each session starts with a blank slate (from the LLM's perspective), and the skill system must be re-injected every time. The framework also assumes that standard context injection is insufficient -- the EXTREMELY_IMPORTANT wrapper is needed to elevate the skill system above other context.

## Effectiveness

### Evidence of Effectiveness
The hook runs synchronously, ensuring injection completes before any user interaction. The EXTREMELY_IMPORTANT tags leverage a known Claude attention mechanism. The 1% threshold within the injected content creates an extremely low bar for skill invocation, making it harder for the LLM to justify skipping skills.

### Potential Weaknesses
1. The injected content consumes context window space from the first message, reducing available context for actual work.
2. In long sessions, the injected content may drift out of the LLM's active attention window despite the EXTREMELY_IMPORTANT tags.
3. The clear/compact matcher means the content is re-injected on context compaction, but the compacted context may reframe the content differently.
4. The EXTREMELY_IMPORTANT tag effectiveness may vary across model versions and could be deprecated.

### Comparable Approaches
Some frameworks use system prompt injection, but the multi-layer approach (hook system + bash script + JSON output + attention tags) and the full skill-content injection (not just a reference, but the entire using-superpowers skill) are distinctive. Most frameworks inject brief instructions; superpowers injects an entire skill document.
