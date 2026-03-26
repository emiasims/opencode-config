---
name: reviewing-plans
description: Use when reviewing a plan, design document, or site-plan for completeness, feasibility, and gaps
---

# Reviewing Plans

## Overview

Critical review of planning artifacts. The goal is finding what's wrong, missing, or unrealistic -- not validating what's there.

## What to Check

**Completeness**
- Does every component have a clear purpose?
- Are dependencies between components explicit?
- Is there a verification section? If not, how will "done" be confirmed?
- Are open questions captured, not hidden in prose?

**Feasibility**
- Are the assumptions realistic? What could invalidate them?
- Does the implementation order respect dependencies?
- Are there components that need to exist before others that aren't listed as such?

**Gaps**
- What's described but not specified enough to build from?
- What's missing entirely that will be needed?
- What implicit decisions are being made without being stated?

**Scope**
- Is the plan trying to do too much at once? Where should it be split?
- Is anything out of scope that will be needed anyway? Call it out.

## Output Format

For each issue found:
```
**[Category]** Brief description of the problem.
Fix: specific suggestion.
```

Categories: `Completeness`, `Feasibility`, `Gap`, `Scope`, `Assumption`.

End with a summary: what is the plan's biggest risk? What should be resolved before building?

## Common Mistakes

- **Summarizing the plan.** The reviewer already read it. Jump to findings.
- **Praising good parts.** The goal is finding problems, not balance. Noting positives is noise unless they're directly relevant to a finding.
- **Vague findings.** "This section is unclear" is not actionable. Say what specifically is unclear and why.
