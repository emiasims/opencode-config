---
name: writing-instructions
description: Use when writing or editing any instructional document for AI agents -- AGENTS.md, commands, skills, agent definitions, or system prompts. Provides the house writing style.
---

# Writing Instructions

Style guide for all AI-facing instructional documents. Load this skill first, then load the domain-specific skill for the format you're writing.

## Voice

Imperative, direct, no hedging. Second-person implied. Treat tokens like money — cut anything discoverable from code, configs, or READMEs.

```markdown
# do
Treat tokens like money.
Never duplicate discoverable information.

# don't
You should try to keep token usage low.
It's generally a good idea to avoid duplicating information.
```

## Principles

These override everything. Domain-specific skills can extend but not weaken them.

1. **Token austerity.** Set explicit line/word budgets. Cut anything discoverable from code, configs, or READMEs.
2. **No redundancy.** Never restate what a reader can find by reading source. Pointers over copies.
3. **Show, don't tell.** One code example beats three sentences of prose.
4. **Every prohibition needs an alternative.** Never say "don't X" without "do Y instead."
5. **Commands must be copy-pasteable.** Backticks, exact flags, no paraphrasing.
6. **Descriptions state triggers, not workflow.** Third person. If a description summarizes internal behavior, the agent may follow the summary and skip loading the full content.
7. **Match freedom to fragility.** Decide how much latitude to give. Fragile/critical operations need exact steps. Flexible/context-dependent tasks need heuristics and general direction.

## Structure

Every instructional document follows this skeleton. Omit sections with nothing non-obvious to say.

1. **Purpose** -- one line, what this document does
2. **Hard constraints** -- numbered, bolded keyword anchor + concise rule, one sentence each
3. **Domain section** -- what to analyze, what counts, what to include
4. **Procedure** -- numbered steps, short
5. **Verification** -- `- [ ]` items, each a single falsifiable clause; every item is a negative, falsifiable test ("no X", "every Y has Z") that a reviewer can check in isolation

```markdown
# do
- [ ] No restated linter/formatter rules
- [ ] Every command is copy-pasteable
- [ ] Every "never" has an alternative

# don't
- [ ] Document is clear and well-written
- [ ] Good structure
```

## Formatting & Style

- `##` for sections, `###` sparingly
- Bullets and numbered lists for content
- `- [ ]` checklists for verification (never inline prose)
- Tables for quick-reference comparisons
- **Bold on the scannable keyword anchor only**, not full sentences. No italics for emphasis. No all-caps. No exclamation marks.

```markdown
# do
1. **Token austerity.** Set explicit line/word budgets.

# don't
1. **Set explicit line/word budgets to save tokens!**
1. *Try to be concise when possible.*
```
