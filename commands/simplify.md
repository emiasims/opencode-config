---
description: Simplify and clean up recently written or modified code without changing behavior. Use after implementing a feature, fixing a bug, or when code feels overbuilt.
---

Simplify code in recently modified files (or at specification in additional context). Prioritize readable, maintainable code over compact or clever code.

Read the `writing-code` skill before making changes.

## Constraints

- Preserve exact functionality — all features, outputs, and edge cases unchanged.
- Remove obvious comments, redundant abstractions, and unnecessary nesting.
- Don't sacrifice clarity for brevity — no dense one-liners, no combining unrelated concerns.
- Scope to recently modified code unless told otherwise.

## After simplifying

- [ ] Refactored code compiles/type-checks.
- [ ] Only structural changes documented — skip cosmetic tweaks.

## Additional context

$ARGUMENTS
