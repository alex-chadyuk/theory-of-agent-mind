# Pattern: Telemetry-Driven Pattern Detection (Detect-Then-Propose-Automation)

## Metadata
- **Framework**: AI-SDLC (plugin v0.8.1)
- **Domain**: organizational
- **Pattern Type**: knowledge-accumulation
- **Rigidity**: emergent (operator-invoked)
- **Date Cataloged**: 2026-05-11

## Source Evidence

### Primary Source
- **File**: ai-sdlc-plugin/commands/detect-patterns.md
- **Lines**: 1-33
- **Quote**:
> ---
> name: detect-patterns
> description: Analyze tool call history to detect repetitive workflow patterns and propose automations
> argument-hint: [--since YYYY-MM-DD] [--min-confidence 0.6]
> ---
>
> Detect repetitive workflow patterns from Claude Code session history and propose automations.
>
> ## Steps
>
> 1. **Read telemetry data** from `~/.claude/usage-data/tool-sequences.jsonl`
> 2. **Also read** session metadata from `~/.claude/usage-data/session-meta/*.json` for historical data
> 3. **Run pattern detection** using the orchestrator's n-gram mining engine:
>    ```typescript
>    import { readToolSequenceJSONL, mineFrequentPatterns, classifyPattern } from '@ai-sdlc/orchestrator';
>    ```
> 4. **Classify each pattern** as command-sequence, copy-paste-cycle, or periodic-task
> 5. **Generate proposals** for each detected pattern with draft artifact content
> 6. **Present results** as a table:
>    | # | Pattern | Type | Confidence | Frequency | Sessions | Proposed Artifact |
> 7. **For each proposal**, show the draft artifact content and ask if the user wants to approve it
> 8. **If approved**, write the artifact file using the artifact writer

### Additional Occurrences

**Telemetry collection** (`hooks/collect-tool-sequence.js`, PostToolUse hook):
> Appends one JSONL line per tool call to `~/.claude/usage-data/tool-sequences.jsonl`; canonicalises Bash/Read/Edit/Write/Grep/Glob/Agent/Task* actions; feeds the pattern detection engine. Never fails.

**MCP surface** (`mcp__plugin_ai-sdlc_ai-sdlc__list_detected_patterns`): reads the same telemetry and surfaces detected patterns as a tool result.

**Approval discipline** (`commands/detect-patterns.md` lines 30-33):
> - Only create artifacts the user explicitly approves
> - Never overwrite existing files
> - Show the full draft content before writing

**Pattern types** classified by the engine:
- `command-sequence`: repeated identical bash command sequences
- `copy-paste-cycle`: text patterns copied verbatim across sessions
- `periodic-task`: scheduled-shape sequences (e.g., daily standup commands)

## Pattern Description

The framework continuously records **canonicalised tool call sequences** to a JSONL telemetry file. Operators can then invoke `/detect-patterns` to:

1. **Mine the corpus** for frequently-repeated patterns using an n-gram engine
2. **Classify** each pattern (command-sequence, copy-paste-cycle, periodic-task)
3. **Propose automation artefacts** — draft slash commands, draft hooks, draft skills — that would replace the repetitive pattern
4. **Present a confidence-scored table** with frequency + session count
5. **Ask the operator to approve** each proposal before writing the artefact

The pattern is **self-referential**: the framework is using the same operator activity that drives its workflow to *propose new framework features*. It's a meta-pattern — pattern-detection-of-patterns.

The PostToolUse hook (`collect-tool-sequence.js`) runs async on every tool call, so telemetry accrues without operator action. The detection step is operator-invoked (no automatic artefact creation) because the framework draws an explicit line: telemetry is automatic, automation proposals require human approval.

## Underlying Theory

The framework's belief: **the operator's repetitive workflow is itself a signal about what the framework should automate next.** Three convergent ideas:

1. **Data-driven feature roadmap**: rather than the framework's authors guessing what to automate, the n-gram engine surfaces what operators *actually* repeat. Higher-frequency patterns get higher-confidence proposals.

2. **Workflow asymmetry**: the cost of authoring a new slash command is high (RFC, design, testing); the cost of detecting a repetitive pattern from telemetry is low. The pattern-detection meta-pattern lowers the activation energy for new framework features.

3. **Operator-in-the-loop**: the framework explicitly *does not* auto-create artefacts. The operator approves each proposal. This preserves the operator's role as decision steward — the framework can suggest, but the operator decides.

The PostToolUse hook is **fire-and-forget** ("Never fails") — telemetry collection must not interfere with operator workflow. The detection step is **operator-invoked** — automation proposals must not appear without consent.

## Mechanism

### Structure

```
Continuous (PostToolUse hook):
  collect-tool-sequence.js fires on every tool call
  Canonicalises tool name + args → JSONL line
  Appends to ~/.claude/usage-data/tool-sequences.jsonl
  Never fails (silent on error)

On-demand (/detect-patterns):
  Read ~/.claude/usage-data/tool-sequences.jsonl
  Read ~/.claude/usage-data/session-meta/*.json
  mineFrequentPatterns(jsonl, --min-confidence 0.6)
  For each pattern:
    classifyPattern → command-sequence | copy-paste-cycle | periodic-task
    Generate proposal artefact (draft slash command, hook, or skill)
  Present table:
    # | Pattern | Type | Confidence | Frequency | Sessions | Proposed Artifact
  For each proposal:
    Show full draft content
    Ask operator: "approve? (y/n)"
    If yes: write artefact file (never overwrite existing)
```

### Enforcement

- The PostToolUse hook is declared in `ai-sdlc-plugin/plugin.json`
- The hook's `never fails` policy is documented: collection errors do not interrupt operator workflow
- The detection slash command requires operator approval per proposal — no auto-write
- "Never overwrite existing files" is explicit in the prompt
- The MCP `list_detected_patterns` tool exposes the same data for programmatic consumption
- The n-gram engine is in `@ai-sdlc/orchestrator` so it's testable + versioned

### Variations

- **Manual invocation**: operator types `/detect-patterns` to scan their history
- **Project-side copy**: `.claude/commands/detect-patterns.md` is a duplicate so non-plugin users can run it
- **MCP tool surface**: programmatic consumption for dashboards (e.g., TUI's patterns view)
- **Filtering by `--since`** or `--min-confidence`: tune the detection threshold

## Cross-References

### Relies On Assumptions
- Operator workflow contains detectable repetitive patterns
- Canonicalised tool sequences capture enough signal to mine
- n-gram mining is a robust algorithm for command-sequence detection
- Operator approval is the right gating mechanism (not auto-write)

### Protected By Interceptions
- The PostToolUse hook's `never fails` policy prevents telemetry collection from interfering with workflow
- The approval step is mandatory — no auto-write
- "Never overwrite existing files" prevents proposal collisions
- The telemetry file is in `~/.claude/usage-data/` (operator home), not in the project — no cross-project leakage

### Composes With Patterns
- `ai-sdlc--organizational--autonomy-ledger-with-promotion-criteria` (both are knowledge-accumulation patterns)
- `ai-sdlc--organizational--calibration-corpus-feedback-loop`
- `ai-sdlc--cognitive--cli-does-math-llm-presents` (the detection is a CLI; the LLM presents)
- `ai-sdlc--behavioral--just-in-time-context-via-mcp` (MCP surface exposes the patterns)

### Instances Across Frameworks
- **No directly analogous pattern in the analyzed KB.** Spec Kit, BMAD, OpenSpec, Claude Code, PRD-Taskmaster all lack a telemetry-driven self-improvement loop at this level.
- **Claude Code** has tool-use telemetry but does not feed it into a detection engine
- This is one of AI-SDLC's distinctive contributions — the framework *uses* its own substrate (Claude Code hooks + JSONL telemetry) to grow itself

### Theory Linkage
Serves **externalization-theory** (prosthetic-cognition end at the framework-engineering level): the framework's roadmap is partially externalised to telemetry mining rather than fully residing in the maintainers' heads. Also serves **novelty-theory** (adaptive-treatment): new patterns get detected and surfaced, enabling adaptive framework growth.

## Economic Attributes
- **Cost Tier**: low (async PostToolUse hook + on-demand mining)
- **When to Skip**: telemetry can be disabled (the hook tolerates absence); operator skips invocation when not curious about patterns
- **Tradeoff**: gains data-driven framework growth at the cost of telemetry collection overhead + operator approval discipline
