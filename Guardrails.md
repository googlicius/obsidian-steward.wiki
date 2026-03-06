# Guardrails

Guardrails let you restrict which folders and files the AI can access. Define safety rules to block read, list, create, edit, delete, and other actions on sensitive paths.

Use the [Guardrails skill](https://github.com/googlicius/obsidian-steward/tree/main/skills/guardrails) to create and edit rules in natural language. Activate the skill and ask Steward to set up or modify rules for you.

## How it works

Rules are stored as markdown files in the `Steward/Rules/` folder — one file per rule. Each file has:

- **YAML frontmatter** — the rule definition (name, targets, actions, optional instruction)
- **Documentation** — markdown body explaining the rule

The AI cannot override existing rules when updating, because each rule lives in its own file. Use the **list** tool with `folderPath: "Steward/Rules"` to see all rule files (do not use grep).

## Rule file format

Create a new `.md` file in `Steward/Rules/` for each rule:

| Field         | Required | Description                                                                                                                                               |
| ------------- | -------- | --------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `name`        | Yes      | Short identifier (e.g. "No secrets access")                                                                                                               |
| `targets`     | Yes      | Path patterns: `folder/` for folders, `*.ext` for file types                                                                                              |
| `actions`     | Yes      | Actions to restrict: `read`, `list`, `create`, `edit`, `delete`, `grep`, `move`, `rename`, `copy`, `update_frontmatter` (`list` also applies to `search`) |
| `instruction` | No       | When set, violations stop processing. When omitted, the AI can try alternatives                                                                           |
| `enabled`     | No       | Set to `false` to disable. Default is `true`                                                                                                              |
| `status`      | No       | Auto-generated: `✅ Valid` or `Invalid: <errors>`. Updated when rules are loaded.                                                                         |

### Example

Create `Steward/Rules/No secrets.md`:

```md
---
name: No secrets access
targets: ['Secrets/', '*.key', 'Credentials/']
actions: [read, list, create, edit, delete, grep]
instruction: 'Never read, list, create, or modify files in Secrets/ or *.key'
enabled: true
---

# No secrets access

This rule blocks access to sensitive files and folders.
```

## Target syntax

- **Folder paths:** `Secrets/` or `Private/` — matches the folder and all contents
- **File patterns:** `*.key` — matches files by extension

## Violation behavior

- **Without `instruction`:** The error is serialized. The AI sees the block message and can try a different approach.
- **With `instruction`:** Processing stops immediately. The instruction is added to tool guidelines so the AI knows the rule up front.
