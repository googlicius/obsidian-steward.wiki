Skills give Steward domain-specific knowledge for specialized tasks. Each skill is a markdown file that provides instructions and context to the AI, enabling it to handle tasks like creating Obsidian Bases, Canvas files, or your own custom workflows.

Skills are compatible with the [Agent Skills specification](https://agentskills.io/specification).

## How it works

Skills are markdown files in the `Steward/Skills` folder. Each skill has:

- **Frontmatter** with `name` and `description` fields
- **Body content** with instructions and knowledge about a specific topic

When activated in a conversation, the skill's content is injected into the AI's context so it can handle tasks more effectively.

## Using skills

Skills are activated **automatically** when the AI detects a relevant task. You can also ask Steward to use a specific skill explicitly:

```
/ Use the obsidian-bases skill to create a table view of my project notes.
```

Once activated, skills persist for the **entire conversation**. They remain available even after reopening the app.

## Disabling a skill

To temporarily disable a skill without removing the file, add `disabled: true` to its frontmatter:

```yaml
---
name: my-skill
description: My skill description
disabled: true
---
```

The skill will be ignored until you remove the `disabled` field or set it to `false`.

## Community skills

You can find ready-to-use skills for Obsidian from the community:

- [Steward Skills](https://github.com/googlicius/obsidian-steward/tree/main/skills) — Skills included in the Steward repo (e.g., User-defined command)
- [Obsidian Skills](https://github.com/kepano/obsidian-skills) — Official Obsidian skills for Bases, Canvas, and Markdown

Download the skill files and place them in your `Steward/Skills` folder to start using them.
