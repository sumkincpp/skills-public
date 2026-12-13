---
name: wtf-arch
description: "Detect surprising, unnecessary, or questionable code and architectural decisions."
disable-model-invocation: true
---

If no scope is provided, inspect unstaged changes and untracked
files. Otherwise, review the provided scope.

Look for WTF moments in both code and architecture:

Code:
- Unnecessary complexity, abstractions, and indirection.
- Redundant code, state, transformations, and dependencies.
- Hidden side effects and implicit assumptions.
- Workarounds instead of solving the underlying problem.
- Inconsistent patterns and violated invariants.
- Speculative functionality (YAGNI).

Architecture:
- Unjustified boundaries, layers, and components.
- Misplaced responsibilities and unclear ownership.
- Leaking abstractions and unnecessary coupling.
- Circular or inverted dependencies.
- Fragmented or duplicated domain logic.
- Multiple sources of truth.
- Components that must always change together.
- Excessive coordination between components.
- Architectural decisions without a concrete requirement.

Inspect surrounding code, dependencies, and relevant history
to understand the intent and how we got here.

For each finding:
- Where is the WTF?
- Why is it a problem?
- What consequences does it have?
- How did we get here, if evidence is available?
- What is the simplest correct alternative?

Challenge the necessity of code and architectural decisions.
Do not assume that more abstraction or modularity is better.
Prefer removing complexity over introducing new mechanisms.

Prioritize substantial findings. Do not invent problems.
Do not modify code.