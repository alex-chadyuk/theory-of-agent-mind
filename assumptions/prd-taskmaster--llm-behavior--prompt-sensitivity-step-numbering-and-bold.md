# Assumption: Bold-Italic Emphasis and Step Numbering Are Reliable Attention Markers

## Metadata
- **Framework**: PRD-Taskmaster
- **Category**: llm-behavior
- **Explicitness**: implicit-structural
- **Strength**: strong-default
- **Date Extracted**: 2026-05-07

## Source Evidence

### Primary Source
- **File**: prd-taskmaster/SKILL.md
- **Lines**: 24, 33-39, 50, 80-85
- **Quote**:
> **Script location**: `~/.claude/skills/prd-taskmaster/script.py`
> **All script commands output JSON.**
> ...
> ## Core Principles
> - **Quality Over Speed**: Planning is 95% of the work
> - **Taskmaster Required**: Blocks if not detected
> - **Engineer-Focused**: Technical depth, code examples, architecture
> - **Validation-Driven**: 13 automated checks via script
> - **User Testing Checkpoints**: Every 5 tasks
> ...
> **If `none`**: Block and show installation instructions
> ...
> **No proceeding without taskmaster detected.**

### Supporting Evidence
- **File**: prd-taskmaster/SKILL.md, Lines 159-162 — "**AI judgment**: If warnings exist, offer user three options" — the bold "AI judgment" tag is used as an explicit ATTENTION MARKER for steps where discretion is appropriate.
- **File**: prd-taskmaster/SKILL.md, Lines 217 — "**Pre-check**: Use Glob to check if `./CLAUDE.md` exists. If it exists, skip." — bold "Pre-check" tag.
- **File**: prd-taskmaster/SKILL.md.pre-codify — uses much heavier emphasis (capitalized "FIRST ACTION", "CRITICAL", "MANDATORY", "NO PROCEEDING WITHOUT TASKMASTER DETECTED"); the codified v3 dropped most of these but kept bolded inline tags ("**No proceeding without taskmaster detected.**" still all-bold).

## The Assumption

PRD-Taskmaster's prompt-engineering choices reflect a belief that markdown bold (`**word**`), inline labeled tags (`**AI judgment**:`, `**Pre-check**:`), and numbered headings (`### Step N:`) function as reliable attention markers — that the LLM treats bolded text and tagged sections with elevated salience compared to surrounding prose. The framework relies on bolding to signal: (a) where the user/agent must check state, (b) where discretion is allowed, (c) where a hard rule applies. The codification stripped MOST emphasis but RETAINED these specific bold tags — implying the authors view them as load-bearing.

## Why This Is an Assumption

This is a claim about LLM prompt-sensitivity. There is genuine evidence that LLMs do attend to formatting features, but how reliably / under what conditions is contested. A framework that didn't make this assumption would either (a) avoid emphasis entirely (treat the LLM as a uniform attention model), (b) use stronger devices (XML tags, system-role text), or (c) rely on positional encoding (start/end of prompt) rather than mid-prompt emphasis. PRD-Taskmaster picked a middle ground: minimal but consistent markdown emphasis at gate-relevant points.

## Implications

- The codification artifact (v2 used `🔍 Found existing PRD:` emoji + ALL-CAPS; v3 uses `**bold tag**:` only) shows the authors moved AWAY from emoji and ALL-CAPS toward markdown bold. This is a deliberate refinement of the emphasis vocabulary.
- The bold "**No proceeding without taskmaster detected.**" is the single most-emphasized line in the codified SKILL — the only one that's a full bolded sentence rather than a tag prefix. The authors treat this as the most-load-bearing rule.
- "**AI judgment**:" tag is reused multiple times to mark discretionary points (Steps 6, 7, 10.5, 11) — the absence of this tag implies "non-discretionary".
- A future LLM that becomes insensitive to markdown bold (or one that strips formatting before reasoning) would silently lose all these gate cues.
- The minimalism of the emphasis vocabulary (just bold + step numbering, no XML, no `<critical>`, no ALL-CAPS) makes the SKILL very readable for humans — a portability/maintainability win.

## Dependencies and Conflicts

### Depends On
- LLMs reliably attend to markdown bold and step-numbered headings.
- Bolded inline tags ("**AI judgment**:") function as semantic markers.
- A small consistent emphasis vocabulary outperforms a large diverse one.

### Conflicts With
- BMAD-style heavy-emphasis frameworks (`<critical>` XML tags + ALL-CAPS + repetition).
- Frameworks that distrust formatting and use prose alone.
- Plain-text agent platforms that strip markdown.

### Related Patterns
- Codification-as-compression event (v2 → v3) AS the empirical evidence of this assumption being chosen.
- "**AI judgment**:" labels as `attention-director` interceptions.

### Related Interceptions
- "**No proceeding without taskmaster detected.**" — the single highest-emphasis line, functioning as `priority-override`.
- "**AI judgment**:" prefix tags as discretion-marker interceptions.

### Theory Linkage
- **compliance-theory** (structure-based, lightweight emphasis): the framework picks a minimal emphasis vocabulary as part of its structure-based compliance bet.
- **prompt-sensitivity** (in subcategory): the framework's specific emphasis choices are themselves a position on what kinds of markup the LLM actually attends to.
