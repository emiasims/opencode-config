---
name: writing-skills
description: Use when creating or editing OpenCode skill definitions — the SKILL.md files in skills/ that provide reusable agent behavior
---

# Writing Skills

**Load the instructions style guide skill first** for voice, emphasis, and formatting rules.

## What Skills Are

A skill is a reusable behavioral guide loaded on-demand by the `skill` tool. Agents see a list of available skill names + descriptions, then load full content only when relevant.

**Default assumption:** the agent is already smart. Only add context it doesn't already have. SKILL.md body should stay under 500 lines — split into reference files when approaching this limit.

## Directory Structure

```
skills/<name>/
  SKILL.md              # required, main content
  supporting-file.*     # optional, flat or in subdirectories
  reference/            # subdirectories for organization only
    A.md
    B.md
```

Place skills in:
- Global: `~/.config/opencode/skills/<name>/SKILL.md`
- Project: `.opencode/skills/<name>/SKILL.md`

## Frontmatter

```yaml
---
name: writing-skills
description: Use when [specific triggering conditions and symptoms]
---
```

| Field | Required | Rules |
|---|---|---|
| `name` | yes | 1-64 chars, lowercase alphanumeric + single hyphens, must match directory name. Regex: `^[a-z0-9]+(-[a-z0-9]+)*$` |
| `description` | yes | 1-1024 chars, third person, starts with "Use when..." |
| `license` | no | |
| `compatibility` | no | |
| `metadata` | no | String-to-string map |

## Description Rules

The description controls whether the agent loads the skill. It must describe **triggers only** — never workflow.

If the description summarizes what the skill does internally, the agent may follow that summary and skip loading the full content.

```yaml
# don't — summarizes workflow, agent may shortcut
description: Use when executing plans - dispatches subagent per task with code review between tasks

# do — triggers only
description: Use when executing implementation plans with independent tasks in the current session
```

**Third person only.** Descriptions are injected into the system prompt.

```yaml
# don't
description: I can help you with async tests when they're flaky

# do
description: Use when tests have race conditions, timing dependencies, or pass/fail inconsistently
```

**Include key terms for discovery.** The agent picks from potentially many skills based on description alone. Include the specific words a user or agent would associate with the task.

```yaml
# don't — too vague for discovery
description: Use when working with documents

# do — key terms present
description: Use when creating or editing OpenCode custom command files -- the markdown files in commands/ that define slash commands
```

## Body Structure

```markdown
# Skill Name

## Overview
What is this? Core principle in 1-2 sentences.

## Quick Reference
Table or bullets for scanning.

## [Domain-specific sections]
Core content. Inline code for simple patterns.

## Workflow (if applicable)
Numbered steps for multi-step procedures.
Include validation/feedback loops for quality-critical tasks.

## Common Mistakes
What goes wrong + the correct alternative.

## Verification
Checklist of falsifiable clauses.
```

Omit sections with nothing non-obvious to say. Not every skill needs a workflow — simple reference skills may only need domain sections.

## SKILL.md vs. Reference Files

`SKILL.md` contains **behavior** — instructions, rules, procedures, workflows. The agent loads it and follows it.

Reference files contain **examples, scripts, templates, and other non-critical material**. The agent reads them on demand when a task needs them.

```markdown
# SKILL.md (behavior)
"Validate after every edit. Use pdfplumber for extraction."

# reference/examples.md (reference)
Three worked examples showing extraction from different PDF types.
```

Size is a secondary signal. A 30-line template belongs in a reference file. A 200-line workflow belongs in SKILL.md (or split into a procedure file linked from SKILL.md).

### Progressive Disclosure

SKILL.md is a table of contents that points to reference files. The agent loads references only when needed — no context cost until then.

**Keep references one level deep.** Link from SKILL.md to reference files directly. Never link from one reference file to another — the agent may partially read nested references and miss content.

```markdown
# do — flat references from SKILL.md
**Form filling**: See reference/forms.md
**API methods**: See reference/api.md

# don't — nested references
# SKILL.md → advanced.md → details.md
```

Three common patterns:

1. **Guide with references.** SKILL.md has the workflow; reference files have API docs, examples, syntax guides.
2. **Domain-specific organization.** SKILL.md has shared rules; `reference/finance.md`, `reference/sales.md` etc. each cover a domain.
3. **Conditional details.** SKILL.md covers the common case inline; reference files cover advanced/rare cases.

### Reference File Rules

**Limit:** up to 10 files (excluding `SKILL.md`). Subdirectories don't count toward the limit — use them freely for organization.

**Discovery:** when a skill loads, all sibling file paths are surfaced in `<skill_files>` tags automatically. The agent reads them on demand.

**Referencing:** use `See reference/A.md` in `SKILL.md` to guide the agent. Paths are relative to the skill directory.

**Table of contents.** Reference files over 100 lines should start with a TOC so the agent can see scope even with partial reads.

## Cross-Referencing Skills

Reference other skills by purpose, not by name. The agent matches from its available skills list.

```markdown
# do
**Load the instructions style guide skill first** for voice and formatting.

# don't
**Load the `writing-instructions` skill first** for voice and formatting.
```

Never force-load with `@` — it burns context whether or not the skill is needed.

## Naming

- **Verb-first, active voice.** `writing-skills` not `skill-writing`.
- **Gerunds work well.** `writing-`, `testing-`, `reviewing-`.
- **Name the action, not the category.**

## Verification

- [ ] Frontmatter present with `name` and `description`
- [ ] Description is third person and states triggers, not workflow
- [ ] Description includes key terms for discovery
- [ ] Name is verb-first and matches the directory name
- [ ] SKILL.md body is under 500 lines
- [ ] SKILL.md contains behavior only — examples, scripts, and templates are in reference files
- [ ] No section contains only obvious content
- [ ] No `@` force-loads
- [ ] All reference links are one level deep from SKILL.md
- [ ] Reference files over 100 lines have a TOC
- [ ] Separate files do not exceed 10 total (SKILL.md excluded)
- [ ] Every "never" has a concrete alternative
