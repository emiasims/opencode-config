---
name: reviewing-critically
description: Use when critically analyzing any artifact, argument, decision, or proposal -- not limited to code or plans
---

# Reviewing Critically

## Overview

General-purpose critical analysis. Apply to any artifact: a plan, argument, architecture decision, proposal, document, or idea. The goal is finding flaws, unstated assumptions, and blind spots.

## What to Read

Before forming opinions:

- The artifact itself, in full
- Any context it references or depends on (specs, prior decisions, constraints)
- Counter-examples or alternatives if they exist

## What to Check

**Claim** -- what is this artifact asserting or proposing? State it in one sentence before critiquing it.

**Assumptions** -- what must be true for this to work? Which are unverified, likely false, or load-bearing?

**Gaps** -- what does this not address that it should? What happens in cases it doesn't consider?

**Counter-arguments** -- if you were arguing against this, what would you say? Address the strongest counter-argument.

**Risk** -- what's the worst likely outcome if the flaws aren't caught?

## Output Format

```
**Claim:** [one-sentence summary of what the artifact asserts]

**Assumptions:**
- [assumption]: [verified/unverified/likely false]

**Gaps:**
- [what's missing and why it matters]

**Strongest counter-argument:**
[the best case against the artifact's position]

**Risk:** [what goes wrong if these issues aren't addressed]
```

## Common Mistakes

- **Criticizing the obvious.** Focus on non-obvious flaws. If a problem is already acknowledged, don't repeat it.
- **Balance-seeking.** Noting positives alongside problems is noise unless a strength directly counters a concern.
- **Soft findings.** "This could potentially be clearer" is not a finding. Be specific about what's wrong and why it matters.
- **Confusing critique with judgment.** The goal is improving the artifact, not rating its author.
