# Assumption: The User Is Technical and Reads Code/Diffs

## Metadata
- **Framework**: Ponytail
- **Category**: user-interaction
- **Explicitness**: implicit-structural
- **Strength**: strong-default
- **Date Extracted**: 2026-06-15

## Source Evidence

### Primary Source
- **File**: skills/ponytail/SKILL.md
- **Lines**: 53-61
- **Quote**:
> Code first. Then at most three short lines: what was skipped, when to add it. No essays, no feature tours, no design notes. [...]
> Pattern: `[code] → skipped: [X], add when [Y].`

### Supporting Evidence
- **File**: skills/ponytail-review/SKILL.md, Lines 33-42 — findings are terse code-location tags: `L12-38: stdlib: 27-line validator class. "@" in email, 1 line...` — only legible to someone who reads diffs.
- **File**: skills/ponytail/SKILL.md, Lines 50 — `ponytail:` comments naming ceilings like "global lock, O(n²) scan, naive heuristic" assume the reader understands these terms.
- **File**: skills/ponytail-debt/SKILL.md, Lines 29 — ledger rows are `<file>:<line> — <what>. ceiling: ... upgrade: ...`, addressed to a code-literate reader.
- **File**: README.md, Lines 28 — the persona is a senior dev addressing peers; the whole voice presumes a developer audience.

## The Assumption

The framework assumes its user is a technical developer who reads code and diffs directly, and who can interpret terse, jargon-laden signals (a `ponytail:` ceiling comment, a `stdlib:`/`yagni:` review tag, a `net: -N lines` score). Because the user reads the code, the *explanation* of the code can be radically minimized — "code first, then at most three short lines." The output cap is only safe if the code itself communicates to the reader.

## Why This Is an Assumption

A framework serving a non-technical or code-averse user would have to *over*-explain — narrate what the code does, justify choices in prose — precisely the behavior ponytail forbids. The output cap, the terse review format, and the in-code marker convention all presuppose that the artifact (code) is the primary communication channel and that the user is fluent in it. The opposite assumption (user wants narrative, doesn't read code) would invert the framework's entire output discipline. The bet is that suppressing prose loses nothing for this audience because the code already says it.

## Implications

- The output cap is justified by the audience: explanation is redundant when the user reads the code.
- All review/debt/audit output is optimized for a code-reading reviewer (locations, tags, line counts), not a narrative summary.
- The framework's terse, in-joke marketing voice ("He says nothing. He writes one line.") targets the same developer audience.
- A non-technical user would be under-served: they'd get minimal code and a three-line note, with no narrative scaffolding.

## Dependencies and Conflicts

### Depends On
- The code-first deliverable model (the code is the primary artifact)
- The user can and does review what the agent ships (the override loop)

### Conflicts With
- Frameworks that produce process artifacts and prose for non-technical stakeholders
- The smuggles-complexity-as-prose cap would be unsafe for a user who needs the prose

### Related Patterns
- Output-cap pattern
- Terse tagged-finding format

### Related Interceptions
- The anti-prose output cap is only safe under this assumption

### Theory Linkage
- Supports the success theory's output discipline: minimal explanation is correct *because* the reader reads code — the artifact carries the meaning.
