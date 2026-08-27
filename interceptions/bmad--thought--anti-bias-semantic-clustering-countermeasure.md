# Interception: Anti-Bias Semantic Clustering Countermeasure

## Metadata
- **Framework**: BMAD-METHOD
- **Type**: thought
- **Target Failure Mode**: LLM sequential bias / semantic clustering during ideation
- **Delivery Mechanism**: prompt-text
- **Date Cataloged**: 2026-03-31

## Source Evidence

- **File**: src/core-skills/bmad-brainstorming/workflow.md
- **Lines**: 13-14
- **Quote**:
> **Anti-Bias Protocol:** LLMs naturally drift toward semantic clustering (sequential bias). To combat this, you MUST consciously shift your creative domain every 10 ideas. If you've been focusing on technical aspects, pivot to user experience, then to business viability, then to edge cases or "black swan" events. Force yourself into orthogonal categories to maintain true divergence.

- **File**: src/core-skills/bmad-brainstorming/steps/step-03-technique-execution.md
- **Lines**: 13-14
- **Quote**:
> **ANTI-BIAS DOMAIN PIVOT:** Every 10 ideas, review existing themes and consciously pivot to an orthogonal domain (e.g., UX -> Business -> Physics -> Social Impact).

## The Interception

### Trigger
Every 10 ideas generated during brainstorming. The LLM is instructed to count and self-monitor its output for thematic clustering.

### Redirect
Instead of continuing to generate ideas in the same semantic neighborhood, the LLM must force a domain pivot to an orthogonal category (e.g., from UX to Business to Physics to Social Impact).

### Mechanism
A numeric threshold (every 10 ideas) combined with an explicit instruction to review existing themes and pivot. The framework names the specific cognitive bias ("sequential bias" / "semantic clustering") so the LLM can recognize it. The instruction includes concrete domain examples to make the pivot actionable rather than abstract.

## Failure Mode Analysis

### What Goes Wrong Without This
LLMs generate ideas that are semantically near-neighbors of each other. A brainstorming session about a product would produce 50 variations on the same theme (e.g., all technical features) rather than genuinely diverse ideas spanning business, social, experiential, and edge-case dimensions. The first few ideas anchor all subsequent ones.

### How Common Is This Failure
Very frequent. Semantic clustering is one of the most well-documented LLM generation biases -- models naturally produce tokens that are statistically related to prior output.

### Model Specificity
All LLMs. This is inherent to next-token prediction architectures, though larger models may exhibit slightly more diversity.

## Layering

### Layer Depth
First-order interception.

### Related Interceptions
- Simulated temperature instruction ("Act as if your creativity is set to 0.85") reinforces divergence
- Quantity goal of 100+ ideas prevents premature convergence
- "Thought Before Ink" CoT instruction forces explicit domain reasoning before each idea

### Guards Pattern
Guards the brainstorming pattern -- ensuring ideation produces genuinely diverse output rather than semantic clusters.

### Based On Assumption
LLMs will naturally drift toward semantic neighbors unless explicitly forced to pivot. The framework assumes this bias is strong enough to require mechanical intervention (a fixed 10-idea counter) rather than a vague instruction to "be creative."

## Effectiveness

### Evidence of Effectiveness
The framework provides detailed success/failure metrics in step-03, suggesting iterative refinement. The specific 10-idea threshold and named orthogonal domains provide concrete structure that is more actionable than vague diversity instructions.

### Potential Weaknesses
The LLM may lose count or apply superficial domain labels while maintaining semantic similarity underneath. "Physics" ideas about a software product may still cluster around technical aspects. The 10-idea counter requires accurate self-monitoring, which LLMs may not reliably maintain.

### Comparable Approaches
Superpowers uses a hard-gated brainstorming phase that blocks convergence. Get-Shit-Done does not include a brainstorming-specific anti-bias mechanism. BMAD's approach is notable for naming the exact cognitive bias and providing a mechanical counter-protocol.
