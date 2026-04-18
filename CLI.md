# CLI (local shell)

Steward can run commands on your machine from a conversation. There are two modes: **Transcript** and **Interactive**.

## How to use

Use **`/>`** (slash + greater-than) in the command input to start **shell mode**, then type your command. Steward chooses **transcript** or **interactive** routing from what you run: most shell commands use transcript (streamed stdout/stderr). Supported programs such as `vim` use an interactive **pseudo-terminal (PTY)** when the **node-pty** native bundle is installed—for example **`/>vim`**.

## Transcript mode

- **What you get:** stdout/stderr are streamed into the conversation as plain text. This is **not** a full terminal UI (no curses-style TUI).
- **Setup:** works on **Obsidian desktop** with the CLI bridge enabled. You do **not** need **node-pty** or the prebuilt native bundle for transcript mode.

## Interactive mode

- **What you get:** a terminal-style experience (TTY) in the conversation.
- **When it applies:** the command starts with a supported **interactive program** (for example `vim`, `nvim`, or supported AI CLIs), and the **node-pty** native runtime is available. If something is missing, Steward shows an error in the conversation with a link to this page.
- **Setup:** requires the **node-pty** native runtime (prebuilt binaries) and a **local folder vault** so Steward can resolve the bundle path.

## What is node-pty, and why is it needed?

**node-pty** is a library that allocates a **pseudo-terminal** and runs a process attached to it. Many programs (editors, TUIs, REPLs) assume a TTY: they need cursor control, raw input, and window size updates. A normal pipe (transcript mode) cannot provide that.

Steward therefore uses:

- **Transcript mode** — regular child processes and pipes (no PTY).
- **Interactive mode** — **node-pty** plus a small companion that bridges the PTY to the Obsidian UI.

The **JavaScript** part of node-pty ships with the plugin; **native** `.node` binaries are platform-specific and must be installed separately. Steward writes two installer scripts into your **Steward folder** in the vault:

- `install-node-pty-runtime-latest.sh` — macOS, Linux, or Git Bash on Windows
- `install-node-pty-runtime-latest.ps1` — Windows PowerShell

Run the one that matches your environment. They download the pinned **node-pty-prebuilt-multiarch** release and extract it (by default next to the script, under `node-pty-prebuilt`). After a successful run, the script prints a short success message and reminders about CLI settings.

If a wikilink like `[[CLI]]` in a Steward message does not open a note, create a note titled **CLI** in your vault (you can paste this page) or read the same content on GitHub: [CLI](https://github.com/googlicius/obsidian-steward/wiki/CLI).

## Built-in interactive programs

These names are recognized out of the box (matching is case-insensitive, and the line is trimmed): `vim`, `vi`, `nvim`, `nano`, `gemini`, `claude`, `qwen`, `hermes`.

## Custom interactive programs

In **Steward → Settings → CLI**, use **Interactive programs** (textarea) to list additional executables, separated by commas or new lines (for example `htop, btop`). Those names are treated like the built-ins for PTY routing.

## Related settings

In the same **CLI** settings section you can also set the **shell executable**, **working directory**, and optional **node-pty native bundle folder** if you did not use the default `Steward/node-pty-prebuilt` layout.
