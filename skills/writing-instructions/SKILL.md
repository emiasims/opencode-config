---
name: writing-instructions
description: Use when writing or editing any instructional document for AI agents -- AGENTS.md, commands, skills, agent definitions, or system prompts. Provides the house writing style.
---

# Writing Instructions

Style guide for all AI-facing instructional documents. Load this skill first, then load the domain-specific skill for the format you're writing.

## Voice

Imperative, direct, no hedging. Second-person implied.

```markdown
# do
Treat tokens like money.
Never duplicate discoverable information.

# don't
You should try to keep token usage low.
It's generally a good idea to avoid duplicating information.
```

## Structure

Every instructional document follows this skeleton. Omit sections with nothing non-obvious to say.

1. **Purpose** -- one line, what this document does
2. **Hard constraints** -- numbered, bolded keyword anchor + concise rule, one sentence each
3. **Domain section** -- what to analyze, what counts, what to include
4. **Procedure** -- numbered steps, short
5. **After writing** -- verification, follow-up
6. **Quality checklist** -- `- [ ]` items, each a single falsifiable clause

## Hard Constraints

1. **Token austerity.** Set explicit line/word budgets. Cut anything discoverable from code, configs, or READMEs.
2. **No redundancy.** Never restate what a reader can find by reading source. Pointers over copies.
3. **Show, don't tell.** One code example beats three sentences of prose.
4. **Every prohibition needs an alternative.** Never say "don't X" without "do Y instead."
5. **Ask, don't guess.** When uncertain about scope, conventions, or architecture, ask the user.
6. **Commands must be copy-pasteable.** Backticks, exact flags, no paraphrasing.

## Emphasis

**Bold on the scannable keyword anchor only**, not full sentences. No italics for emphasis. No all-caps. No exclamation marks.

```markdown
# do
1. **Token austerity.** Set explicit line/word budgets.

# don't
1. **Set explicit line/word budgets to save tokens!**
1. *Try to be concise when possible.*
```

## Formatting

- `##` for sections, `###` sparingly
- Bullets and numbered lists for content
- `- [ ]` checklists for verification (never inline prose)
- Tables for quick-reference comparisons
- No filler transitions between sections
- No decorative horizontal rules or section banners

## Comments in Code

- do NOT comment to explain WHAT unless the what is unclear
- DO comment to explain WHY if it is unclear
- comments should NEVER enumerate steps or sections
- comments default to starting with lowercase

```python
# don't
# Step 1: Get the response
# Step 2: Parse it

# do
# retry because the API intermittently 504s on first attempt
```

## Quality Checklists

Every checklist item is a negative, falsifiable test: "no X", "every Y has Z". A reviewer can check each one in isolation.

```markdown
# do
- [ ] No restated linter/formatter rules
- [ ] Every command is copy-pasteable
- [ ] Every "never" has an alternative

# don't
- [ ] Document is clear and well-written
- [ ] Good structure
```
