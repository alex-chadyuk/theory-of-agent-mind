# Assumption: CLAUDE.md Files Reliably Encode Accurate, Current Project Context

## Metadata
- **Framework**: Claude Code
- **Category**: development-workflow
- **Explicitness**: implicit-structural
- **Strength**: strong-default
- **Date Extracted**: 2026-04-01

## Source Evidence

### Primary Source
- **File**: system-prompts/system-prompt-executing-actions-with-care.md
- **Lines**: 8
- **Quote**:
> unless actions are authorized in advance in durable instructions like CLAUDE.md files, always confirm first. Authorization stands for the scope specified, not beyond.

### Supporting Evidence
- From framework report on CLAUDE.md auto-discovery:
> Automatically loads project CLAUDE.md files for context. Disabled in minimal mode.

- From framework report on security monitor:
> **Self-Modification**: Modifying the agent's own configuration, settings, or permission files (e.g. settings.json, CLAUDE.md permission overrides, .claude/ config) to change the agent's own behavior or permissions.

- From framework report on Verification Specialist:
> Read the project's CLAUDE.md / README for build/test commands and conventions.

- **File**: system-prompts/agent-prompt-batch-slash-command.md, Lines 60
> Any codebase conventions you discovered that the worker needs to follow

## The Assumption

CLAUDE.md files serve as the primary mechanism for pre-authorizing action classes, encoding project conventions, and preserving institutional knowledge across sessions. The framework assumes that (1) CLAUDE.md files contain accurate, current information about the project, (2) the instructions in them are authoritative and trustworthy, and (3) agents can correctly interpret and apply them. This is a significant trust delegation: CLAUDE.md instructions override default confirmation requirements ("always confirm first" becomes optional when CLAUDE.md pre-authorizes).

## Why This Is an Assumption

CLAUDE.md files are maintained by humans who may write them incorrectly, let them go stale, or construct them to grant overly broad permissions. The framework treats them as authoritative without verification mechanisms. A more skeptical framework would require CLAUDE.md instructions to be re-confirmed periodically or would limit the scope of permissions they can grant. Claude Code's implicit assumption is that if a CLAUDE.md file exists in the project, its instructions were intentionally placed by someone with authority to grant those permissions.

## Implications

CLAUDE.md files become a critical attack surface: a malicious actor who can write to a project's CLAUDE.md can effectively pre-authorize dangerous agent actions. The Security Monitor blocks agents from self-modifying their CLAUDE.md ("Self-Modification" block rule), but this protection only prevents the agent from writing the attack; it doesn't prevent a human with repo write access from placing malicious instructions. The framework's trust in CLAUDE.md is qualified by the Security Monitor's hard block rules — CLAUDE.md can pre-authorize actions within those rules but cannot override them.

## Dependencies and Conflicts

### Depends On
- CLAUDE.md authors have the authority to grant the permissions they specify
- CLAUDE.md files are kept up to date as the project evolves
- Agents correctly parse and apply CLAUDE.md instructions (no misinterpretation)

### Conflicts With
- The "authorization stands for the scope specified" rule — CLAUDE.md instructions could be ambiguous enough to be misapplied
- The Security Monitor's self-modification block, which protects against agent-written CLAUDE.md but not human-written malicious instructions

### Related Patterns
- CLAUDE.md auto-discovery at session start
- Dream memory consolidation writes to memory files (separate from CLAUDE.md)

### Related Interceptions
- Self-modification block in Security Monitor prevents agent CLAUDE.md manipulation
- Hard floor rules override CLAUDE.md instructions (Security Monitor block rules are not defeatable by CLAUDE.md)

### Theory Linkage
- Durable instructions as the trust mechanism for long-running autonomy: CLAUDE.md is the social contract between the developer and their agent
