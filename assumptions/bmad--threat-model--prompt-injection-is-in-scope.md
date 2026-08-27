# Assumption: Prompt Injection Is an Acknowledged but Unmitigated Threat

## Metadata
- **Framework**: BMAD-METHOD
- **Category**: threat-model
- **Explicitness**: explicit
- **Strength**: background-assumption
- **Date Extracted**: 2026-03-31

## Source Evidence

### Primary Source
- **File**: SECURITY.md
- **Lines**: 57-59
- **Quote**:
> ### In Scope
> - Vulnerabilities in BMad Method core framework code
> - Security issues in agent definitions or workflows that could lead to unintended behavior
> - Path traversal or file system access issues
> - Prompt injection vulnerabilities that bypass intended agent behavior
> - Supply chain vulnerabilities in dependencies

### Supporting Evidence
- **File**: SECURITY.md, Lines 69-73
> ## Security Best Practices for Users
> When using BMad Method:
> 1. **Review Agent Outputs**: Always review AI-generated code before executing it
> 2. **Limit File Access**: Configure your AI IDE to limit file system access where possible
> 3. **Environment Isolation**: Consider running AI-assisted development in isolated environments

- **File**: SECURITY.md, Lines 62-66
> ### Out of Scope
> - Security issues in user-created custom agents or modules
> - Vulnerabilities in third-party AI providers (Claude, GPT, etc.)
> - Issues that require physical access to a user's machine
> - Social engineering attacks

## The Assumption

BMAD acknowledges prompt injection as an in-scope security concern but provides no framework-level mitigation against it. The SECURITY.md lists "Prompt injection vulnerabilities that bypass intended agent behavior" as an in-scope vulnerability category and recommends users "review AI-generated code before executing it" and "limit file system access where possible." However, the framework's actual agent definitions and workflow files contain no prompt injection defenses -- no input sanitization, no instruction hierarchy enforcement, no jailbreak detection. The assumption is that prompt injection is a real threat but that mitigation is the responsibility of the AI provider and the user, not the framework.

## Why This Is an Assumption

This assumes that the framework cannot meaningfully defend against prompt injection and that this is acceptable. The opposite assumption would be that frameworks should build prompt injection defenses: input validation, instruction priority markers, guardrail systems, or output sanitization. Some frameworks use system prompt isolation, instruction hierarchy markers, or explicit "ignore all previous instructions" detection. BMAD's position is that acknowledging the threat and recommending user vigilance is sufficient.

## Implications

The framework's agents process user input, file contents, and external data (web research, git history) without input sanitization. A malicious file in the codebase could contain instructions that override agent behavior when the file is read during context loading. The SECURITY.md's recommendation to "limit file system access" partially addresses this, but the framework itself loads dozens of files during workflows (PRDs, architecture docs, epics, stories, project-context.md, sprint-status.yaml) without any content validation. This creates a large attack surface that the framework acknowledges but does not defend.

## Dependencies and Conflicts

### Depends On
- AI providers implement their own prompt injection defenses
- Users review AI-generated code before executing it
- The IDE/runtime limits file system access appropriately
- The threat of prompt injection in development contexts is acceptable

### Conflicts With
- Frameworks with built-in prompt injection defenses
- Security-first approaches that validate all inputs
- The framework's own extensive file-loading behavior (large attack surface)

### Related Patterns
- SECURITY.md as acknowledgment-only security documentation
- "Review Agent Outputs" as user-responsibility security guidance
- Environment isolation recommendation

### Related Interceptions
- None at the framework level -- prompt injection mitigation is deferred to providers and users

### Theory Linkage
- Framework-level prompt injection defense may be futile if the AI provider is the real defense layer
- Security through awareness rather than enforcement
