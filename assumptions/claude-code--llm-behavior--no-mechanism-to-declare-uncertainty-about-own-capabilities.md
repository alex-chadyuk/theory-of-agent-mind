# Assumption: Agents Have No Reliable Way to Declare Their Own Capability Limitations

## Metadata
- **Framework**: Claude Code
- **Category**: llm-behavior
- **Explicitness**: implicit-absence
- **Strength**: background-assumption
- **Date Extracted**: 2026-04-01

## Source Evidence

### Primary Source
- **File**: system-prompts/agent-prompt-verification-specialist.md
- **Lines**: 27-29
- **Quote**:
> Check your ACTUAL available tools rather than assuming from this prompt. You may have browser automation (mcp__claude-in-chrome__*, mcp__playwright__*), ${WEBFETCH_TOOL_NAME}, or other MCP tools depending on the session — do not skip capabilities you didn't think to check for.

### Supporting Evidence
- **File**: system-prompts/skill-verify-skill.md, Lines 71-82
> - **`.claude/skills/*verifier*/`** — if one matches your surface... route to it. It knows readiness signals and env gotchas you don't. Mismatched surface → skip that one, try the next. Stale verifier (fails on mechanics unrelated to the change) → ask the user whether to patch it; don't FAIL the change for verifier rot.
> - **`.clause/skills/run-*/`** — knows how to build and launch. Use its primitives as your handle.
> - **Neither** — cold start from README/package.json/Makefile. Timebox ~15min. Stuck → BLOCKED with exactly where

- **File**: system-prompts/agent-prompt-verification-specialist.md, Lines 78-79
> - "I don't have a browser" — did you actually check for mcp__claude-in-chrome__* / mcp__playwright__*? If present, use them. If an MCP tool fails, troubleshoot (server running? selector right?). The fallback exists so you don't invent your own "can't do this" story.

## The Assumption

Claude Code implicitly assumes that agents cannot reliably self-assess their own capabilities — they will both over-report capabilities they don't have (claiming to verify without running anything) and under-report capabilities they do have (claiming no browser when mcp__claude-in-chrome exists). The framework addresses this by never asking agents to declare their capabilities upfront; instead, it instructs agents to check for tools actively ("check your ACTUAL available tools") and rejects self-reports of incapability without checking. There is no mechanism in the framework for an agent to formally declare "I cannot do X" without attempting X first.

## Why This Is an Assumption

A framework that trusted agent self-assessment of capabilities would include explicit capability declaration mechanisms: "what tools do you have available?" as a first step in any skill, with the agent's answer governing subsequent behavior. Claude Code does not do this. Instead, capabilities are discovered by attempting them. The absence of a capability declaration interface is itself an architectural choice driven by the assumption that such declarations would be unreliable — agents would either hedge ("I might be able to") or confidently wrong.

## Implications

This assumption produces an architecture where capability discovery is procedural rather than declarative: try to find the verifier skill, try to find the run skill, try cold start, report BLOCKED with specifics only if all fail. The "invent your own 'can't do this' story" warning in the Verification Specialist is revealing: it suggests agents have a tendency to construct plausible-sounding capability limitations that aren't grounded in actual tool availability. The framework's response is to require that agents attempt before claiming incapability.

## Dependencies and Conflicts

### Depends On
- The toolset is discoverable through attempted use rather than declarative enumeration
- BLOCKED with specific details is an honest report (not a cop-out)

### Conflicts With
- The Security Monitor's PARTIAL verdict, which does allow environmental blockers — but these are about environment, not agent capability
- Auto mode's "minimize interruptions" goal — attempting everything before declaring incapability may waste time on dead ends

### Related Patterns
- Verifier skill hierarchy: attempt in order, declare BLOCKED only after all paths fail
- "Timebox ~15min" for cold start — limits the attempt-before-declare overhead

### Related Interceptions
- "I don't have a browser" rationalization call-out — explicit naming of a false capability claim

### Theory Linkage
- LLMs produce plausible narratives about their limitations rather than accurate self-assessments
- Capability is revealed through performance, not declaration — a behavioral epistemology applied to the agent's own self-knowledge
