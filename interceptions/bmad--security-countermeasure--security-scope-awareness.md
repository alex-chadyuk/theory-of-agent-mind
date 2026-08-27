# Interception: Security Scope Awareness and Vulnerability Taxonomy

## Metadata
- **Framework**: BMAD-METHOD
- **Type**: security-countermeasure
- **Target Failure Mode**: Unrecognized attack surfaces in AI-driven development workflows
- **Delivery Mechanism**: prompt-text
- **Date Cataloged**: 2026-03-31

## Source Evidence

- **File**: SECURITY.md
- **Lines**: 53-60
- **Quote**:
> ### In Scope
> - Vulnerabilities in BMad Method core framework code
> - Security issues in agent definitions or workflows that could lead to unintended behavior
> - Path traversal or file system access issues
> - Prompt injection vulnerabilities that bypass intended agent behavior
> - Supply chain vulnerabilities in dependencies

- **File**: SECURITY.md
- **Lines**: 69-77
- **Quote**:
> ## Security Best Practices for Users
> When using BMad Method:
> 1. **Review Agent Outputs**: Always review AI-generated code before executing it
> 2. **Limit File Access**: Configure your AI IDE to limit file system access where possible
> 3. **Keep Updated**: Regularly update to the latest version
> 4. **Validate Dependencies**: Review any dependencies added by generated code
> 5. **Environment Isolation**: Consider running AI-assisted development in isolated environments

## The Interception

### Trigger
The SECURITY.md file is present in the repository root, providing a reference framework for security-aware behavior. The security scope is available to anyone reviewing or contributing to the framework.

### Redirect
The taxonomy directs attention to four specific attack categories: (1) agent definition vulnerabilities that cause "unintended behavior," (2) path traversal via file system access, (3) prompt injection that bypasses agent constraints, (4) supply chain attacks through dependencies. The user best practices direct human attention to reviewing AI-generated code and isolating execution environments.

### Mechanism
A documented security scope taxonomy combined with user-facing best practices. Unlike active interceptions in other categories, this operates as a reference document that shapes human behavior around the framework rather than directly constraining LLM behavior. The taxonomy is notable for explicitly recognizing prompt injection and agent definition security as in-scope threats.

## Failure Mode Analysis

### What Goes Wrong Without This
Without explicit security taxonomy: (1) prompt injection vulnerabilities in agent definitions go unreported because contributors don't know they're in scope, (2) users blindly execute AI-generated code without review, (3) dependencies added by generated code go unvalidated, (4) the development environment is not isolated, allowing LLM-generated code to affect production systems.

### How Common Is This Failure
Moderate. Security awareness in AI-driven development is still nascent. Most frameworks do not explicitly address prompt injection or agent definition security.

### Model Specificity
Framework-level concern rather than model-specific.

## Layering

### Layer Depth
Meta-level interception -- it operates on human contributors and users rather than directly on LLMs.

### Related Interceptions
- "NEVER auto-push" prevents unreviewed code from reaching shared repositories
- Frozen-after-approval content lock prevents unauthorized spec modification
- HALT conditions force human review at critical decision points
- "Review Agent Outputs" best practice creates a human checkpoint

### Guards Pattern
Guards the supply chain integrity pattern -- ensuring the framework itself is not a vector for attacks on projects that use it.

### Based On Assumption
AI-driven development introduces novel attack surfaces (prompt injection, agent behavior manipulation) that traditional security frameworks don't cover. The framework assumes these must be explicitly named to be recognized and defended against.

## Effectiveness

### Evidence of Effectiveness
The explicit naming of "prompt injection vulnerabilities that bypass intended agent behavior" as in-scope shows sophisticated security awareness. The user best practices address the most likely real-world risks (executing unreviewed code, unvalidated dependencies).

### Potential Weaknesses
This is a passive document rather than an active countermeasure. It relies on humans reading and following the guidelines. There are no automated prompt injection defenses or path traversal prevention mechanisms in the framework code itself.

### Comparable Approaches
Get-Shit-Done includes prompt injection scanning as an active countermeasure. Superpowers does not have explicit security documentation. BMAD's approach is awareness-focused (documenting the threat model) rather than enforcement-focused (implementing defenses).
