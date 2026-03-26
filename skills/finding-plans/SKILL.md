---
name: finding-plans
description: Use when the user references an existing plan by topic, wants to resume work on a plan, or asks what plans exist -- "let's work on X", "let's plan X", "what plans do I have"
---

# Finding Plans

Locate and present existing plan documents so the user can resume work without remembering filenames or codenames.

## Plan Locations

Search these directories in order. Skip any that don't exist.

1. `.opencode/plans/`
2. `~/.local/share/opencode/plans/`

## Finding the Right Plan

Dispatch an `explore` subagent with the user's topic/keywords. The agent should:

1. **List plan files sorted by modification time** (newest first) using glob
2. **Read plans starting from most recent**, checking title and scope against what the user asked for
3. **Stop when a match is found.** If the user's request is vague, the agent can read 3-5 recent plans and return the best candidates.
4. If the user gave specific keywords, **grep first** to narrow before reading.

Don't build an index. Don't try to read every file. Work newest-first and stop early.

Codenames (e.g. `shiny-lagoon`) are auto-generated noise. Match on **title, scope, and content** -- never expect the user to know or use codenames.

## Presenting the Match

Once found, present to the user:

- **Title** (the `# heading` from the plan)
- **File path**
- **Deliverables** with their types: each `### N. [type] title` entry
- **Status** of each deliverable if discernible (done, in progress, not started)

Ask the user to confirm: "Is this the plan you mean?"

If multiple candidates, present them as a numbered list with title + first-line scope. Let the user pick.

## After Confirmation

Route based on what the user wants to do and what the deliverables are:

| User intent | Deliverable type | Action |
|---|---|---|
| "let's work on" / "let's build" | `[build]` | Load the plan execution skill |
| "let's plan" / "let's flesh out" | `[plan]` | Suggest switching to Plan agent |
| "what's the status" | any | Summarize deliverable status, ask what's next |

If a plan has mixed deliverable types, present all of them and let the user pick which to work on.

## Listing Mode

When the user asks "what plans do I have" or similar, dispatch the explore agent to read titles and types from all plans (newest first). Present as a table:

| Plan | Deliverables | Modified |
|---|---|---|
| Title from heading | `[build]` x2, `[plan]` x1 | relative date |

## Common Mistakes

- **Reading every plan file.** Work newest-first, stop when matched. Most users want recent plans.
- **Matching on codenames.** Users don't know them. Match on content.
- **Skipping confirmation.** Always confirm before routing to execution or planning.
- **Loading the execution skill prematurely.** Find and confirm first, then route.
