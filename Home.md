# Steward Wiki

Steward is an autonomous AI agent for Obsidian, powered by Large Language Models (LLMs). Equipped with tools and skills, it can search, manage your vault, and handle specialized tasks like creating Bases or Canvas files. Designed with simplicity and an immersive AI experience in mind, Steward lets you create your own commands, skills, and workflows to automate your boring and repetitive tasks.

## Pages

- [Get started](https://github.com/googlicius/obsidian-steward/wiki/Get-started) — How to start a new conversation in the editor or in the chat
- [Read content](https://github.com/googlicius/obsidian-steward/wiki/Read-content) — Read notes, images, and specific content blocks
- [Edit](https://github.com/googlicius/obsidian-steward/wiki/Edit) — Edit notes with various modes (replace, insert, table operations, pattern-based)
- [Update frontmatter](https://github.com/googlicius/obsidian-steward/wiki/Update-frontmatter) — Update YAML frontmatter properties of notes
- [Search](https://github.com/googlicius/obsidian-steward/wiki/Search) — Fast BM25-based search with AI-powered natural language queries
- [Skills](https://github.com/googlicius/obsidian-steward/wiki/Skills) — Extend Steward with domain-specific knowledge for specialized tasks
- [Guardrails](https://github.com/googlicius/obsidian-steward/wiki/Guardrails) — Restrict AI access to specific folders and files
- [MCP](https://github.com/googlicius/obsidian-steward/wiki/MCP) — Connect Model Context Protocol servers and use their tools in conversations
- [CLI](https://github.com/googlicius/obsidian-steward/wiki/CLI) — Local shell: transcript (`/>`) vs interactive (node-pty), installers, and interactive program list
- [User-defined commands](https://github.com/googlicius/obsidian-steward/wiki/User-defined-commands) — Create custom commands to automate workflows
- [Revert](https://github.com/googlicius/obsidian-steward/wiki/Revert) — Undo any action performed by Steward
- [Settings](https://github.com/googlicius/obsidian-steward/wiki/Settings) — Plugin settings and configuration

## Quick start

### Installation

**From Obsidian Community Plugins:**

1. Download the plugin from the Obsidian Community Plugins browser
2. Enable the plugin in your Obsidian settings
3. Configure your API keys in the plugin settings

**Manual installation:**

1. Download the latest release from the [releases page](https://github.com/googlicius/obsidian-steward/releases)
2. Extract the zip file into your vault's `.obsidian/plugins` folder
3. Enable the plugin in your Obsidian settings
4. Configure your API keys in the plugin settings

### First steps

1. Click the **"Open chat"** icon in the ribbon to open the chat interface
2. Type after the `/ ` (slash + space) to interact with Steward
3. Type `/ ?` to see available commands

### Folder structure

Steward creates the following folder structure in your vault:

```
Steward/
├── Commands/       # Stores user-defined command definitions
├── Conversations/  # Archives past conversations
├── MCP/            # MCP server definitions (one markdown note per server)
├── Docs/           # Fetched documents from the repo
├── Release notes/  # Release notes of Steward
├── Rules/          # Guardrails rules (one file per rule)
├── Skills/         # Agent skills for domain-specific knowledge
├── Trash/          # Stores deleted files
├── install-node-pty-runtime.sh   # Downloads node-pty prebuilt (macOS, Linux, Git Bash)
├── install-node-pty-runtime.ps1  # Downloads node-pty prebuilt (Windows PowerShell)
└── Chat.md                       # Current active conversation
```

### Key features

- **Built-in search engine** — BM25-based search with relevant scoring and typo tolerance, significantly faster than native Obsidian search
- **Agent Skills** — Extend Steward with domain-specific knowledge, compatible with the [Agent Skills specification](https://agentskills.io/specification)
- **Interactive chat UI** — Chat interfaces using the slash `/` that leverage Obsidian's editor and reading view
- **Privacy-focused** — Most actions run locally using Obsidian API, keeping your data safe
- **Model flexibility** — Use OpenAI, Gemini, DeepSeek, Ollama, and more
- **Model fallback** — Automatic failover to alternative models when errors occur
- **Intent caching** — Embeddings-based caching to reduce token usage for similar queries
- **Multi-language support** — Use Steward in your preferred language
