All actions performed by Steward can be reverted. Each action creates an **artifact** that stores both the original state and the new state, allowing you to undo changes at any time.

## Usage

Type:

```text
/ Undo
```

Steward will revert the previous query block, including operations performed by spawned subagents.

## Scope

Revert includes operations from the latest query, such as:

- create
- delete
- move
- rename
- update frontmatter
- edit

## How revert is selected

- Artifacts are collected from the latest query context in the parent conversation.
- Subagent conversation links embedded in the parent conversation are also scanned, and their artifacts are included.
- Artifacts are reverted in reverse chronological order.
- Revert is best-effort: if one artifact fails, Steward continues reverting the rest and reports failures.
