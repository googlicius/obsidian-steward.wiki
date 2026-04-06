Skills give Steward domain-specific knowledge for specialized tasks. Each skill is a markdown file that provides instructions and context to the AI, enabling it to handle tasks like creating Obsidian Bases, Canvas files, or your own custom workflows.

Skills are compatible with the [Agent Skills specification](https://agentskills.io/specification).

## How it works

Skills are markdown files in the `Steward/Skills` folder. Each skill has:

- **Frontmatter** with `name` and `description` fields
- **Body content** with instructions and knowledge about a specific topic

When the AI needs domain-specific knowledge, it reads the skill file using the read_content tool so it can handle tasks more effectively.

## Using skills

Skills are read **on demand** when the AI detects a relevant task. You can also ask Steward to use a specific skill explicitly:

```
/ Use the obsidian-bases skill to create a table view of my project notes.
```

The AI will read the skill file when needed. The read content is stored in the conversation, so it remains available for the rest of the conversation.

## Disabling a skill

To temporarily disable a skill without removing the file, set `enabled` to `false` in its frontmatter (same idea as Steward guardrails rules):

```yaml
---
name: my-skill
description: My skill description
enabled: false
---
```

The skill is active when `enabled` is omitted or `true`. Older skills that still use `disabled: true` are treated as disabled when `enabled` is not set.

## Community skills

You can find ready-to-use skills for Obsidian from the community:

- [Steward Skills](https://github.com/googlicius/obsidian-steward/tree/main/skills) — Skills included in the Steward repo (e.g., User-defined command)
- [Obsidian Skills](https://github.com/kepano/obsidian-skills) — Official Obsidian skills for Bases, Canvas, and Markdown

Download the skill files and place them in your `Steward/Skills` folder to start using them.
