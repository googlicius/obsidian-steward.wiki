Skills give Steward domain-specific knowledge for specialized tasks. Each skill is a markdown file that provides instructions and context to the AI, enabling it to handle tasks like creating Obsidian Bases, Canvas files, or your own custom workflows.

Skills are compatible with the [Agent Skills specification](https://agentskills.io/specification).

## How it works

Skills are markdown files in the `Steward/Skills` folder. Each skill has:

- **Frontmatter** with `name` and `description` fields
- Optional **`tools`** — a list of tool names (e.g. `show_widget`, `edit`). Tool-specific skills appear in the skill catalog only while those tools are **active** in the conversation; general skills omit `tools` and are always listed when enabled.
- **Body content** with instructions and knowledge about a specific topic

When the AI needs domain-specific knowledge, it reads the skill file using the read_content tool so it can handle tasks more effectively.

## Standard skills

**Standard skills** are skills shipped with Steward. They cover specific plugin tasks, such as editing tables, building stateful widgets, turn-based widget play, updating conversation titles, and similar tasks.

Steward **creates and maintains** them under `Steward/Skills` automatically. You do not need to download or copy them yourself. When you install Steward or upgrade to a newer version, Steward may **update** a standard skill if its bundled version is newer than the copy in your vault (based on the `version` field in frontmatter).

Standard skills are often referenced in **tool instructions** so the model knows when to load extra domain knowledge.

The AI reads these skills on demand via `content_reading` when a task matches. You can also ask Steward to use a specific standard skill explicitly.

Standard skills are placed the repo under [`standard-skills/`](https://github.com/googlicius/obsidian-steward/tree/main/standard-skills); the plugin bundles them at build time.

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

Community skills are **optional** add-ons—you install them yourself. Standard skills (above) are included with Steward and live in the same `Steward/Skills` folder.

You can find ready-to-use skills for Obsidian from the community:

- [Steward Skills](https://github.com/googlicius/obsidian-steward/tree/main/skills) — Skills included in the Steward repo (e.g., User-defined command)
- [Obsidian Skills](https://github.com/kepano/obsidian-skills) — Official Obsidian skills for Bases, Canvas, and Markdown

Download the skill files and place them in your `Steward/Skills` folder to start using them.
