---
name: wtf
description: "Review code for surprising, unnecessary, or questionable implementation decisions."
disable-model-invocation: true
---

If no scope is provided, inspect unstaged changes and untracked files.
Otherwise, review only the provided scope.

Look for WTF moments:
- Accidental complexity and unnecessary abstractions.
- Redundant code, state, transformations, or dependencies.
- Implicit assumptions and hidden side effects.
- Inconsistent patterns and violated invariants.
- Workarounds that hide the actual problem.
- Code that is difficult to understand or justify.
- Unnecessary functionality (YAGNI).

Do not just ask whether the code works. Ask whether the code needs to exist in its current form.

Inspect surrounding code to understand intent and trace how questionable decisions originated.

For each finding, explain:
- Where is the WTF?
- Why is it questionable?
- How did we get here, if evidence is available?
- What is the simplest correct alternative?

Prioritize substantial findings over stylistic nitpicks.
Do not invent problems. Do not modify code.