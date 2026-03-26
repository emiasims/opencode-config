---
name: writing-tools
description: Use when creating or editing OpenCode custom tool definitions -- the TypeScript/JavaScript files in tools/ that define functions the LLM can call
---

# Writing Tools

**Load the instructions style guide skill first** for voice, emphasis, and formatting rules. This skill covers the OpenCode custom tool format.

## What Custom Tools Are

A custom tool is a function the LLM can call during conversations, alongside built-in tools like `read`, `write`, `bash`. Defined as TypeScript/JavaScript files, but the tool can invoke scripts in any language.

## File Location

- Project: `.opencode/tools/<name>.ts`
- Global: `~/.config/opencode/tools/<name>.ts`

Filename becomes the tool name. `database.ts` with a default export creates a `database` tool.

## Structure

```typescript
import { tool } from "@opencode-ai/plugin"

export default tool({
  description: "Query the project database",
  args: {
    query: tool.schema.string().describe("SQL query to execute"),
  },
  async execute(args) {
    return `Executed query: ${args.query}`
  },
})
```

## Key Fields

| Field | Purpose |
|---|---|
| `description` | What the tool does. The LLM reads this to decide when to call it. Be specific. |
| `args` | Zod schema (`tool.schema` or import `z` from `"zod"`). Each arg needs `.describe()`. |
| `execute(args, context)` | The function body. Return a string or value. |

## Context Object

`execute` receives a second `context` argument:

| Field | Value |
|---|---|
| `context.agent` | Current agent name |
| `context.sessionID` | Session ID |
| `context.messageID` | Message ID |
| `context.directory` | Session working directory |
| `context.worktree` | Git worktree root |

Use `context.directory` for the CWD, `context.worktree` for the repo root.

## Multiple Tools Per File

Named exports create separate tools as `<filename>_<exportname>`:

```typescript
import { tool } from "@opencode-ai/plugin"

export const list = tool({
  description: "List items in the store",
  args: {},
  async execute() { /* ... */ },
})

export const add = tool({
  description: "Add an item to the store",
  args: {
    item: tool.schema.string().describe("Item to add"),
  },
  async execute(args) { /* ... */ },
})
```

`store.ts` with these exports creates `store_list` and `store_add`.

## Calling Other Languages

The definition is always TypeScript/JavaScript, but execution can shell out:

```typescript
import { tool } from "@opencode-ai/plugin"
import path from "path"

export default tool({
  description: "Run analysis script",
  args: {
    target: tool.schema.string().describe("File to analyze"),
  },
  async execute(args, context) {
    const script = path.join(context.worktree, ".opencode/tools/analyze.py")
    const result = await Bun.$`python3 ${script} ${args.target}`.text()
    return result.trim()
  },
})
```

## Guidelines

- **Description matters.** The LLM uses it to decide when to call the tool. Vague descriptions lead to wrong invocations.
- **Arg descriptions matter.** Each `.describe()` tells the LLM what to pass. Skip it and the LLM guesses.
- **Handle errors explicitly.** Return useful error messages instead of throwing bare exceptions.
- **Name collisions.** A custom tool with the same name as a built-in tool replaces it. Prefer unique names unless you intend to override. Use [permissions](https://opencode.ai/docs/permissions/) to disable built-ins instead.
- **Permissions.** Custom tools can be controlled via the same permission system as built-ins (`allow`, `deny`, `ask`).
