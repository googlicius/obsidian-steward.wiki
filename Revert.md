All actions performed by Steward can be reverted. Each action creates an **artifact** that stores both the original state and the new state, allowing you to undo changes at any time.

## Usage

### Undo the latest action

Simply type:

```
/ Undo
```

This reverts the most recent action in the current conversation.

### Undo a specific action

If you want to revert a specific action rather than the latest one, provide the artifact ID:

```
/ Undo from this artifact ID <artifactId>
```

Artifact IDs are generated when Steward performs actions like editing notes, updating frontmatter, or managing vault files. You can find them in the conversation history.

## How it works

1. Every action Steward performs (edit, update frontmatter, vault operations, etc.) creates an artifact.
2. The artifact stores the **original state** and the **new state** of the affected files.
3. When you undo, Steward restores the files to their original state using the artifact data.
4. You can undo the latest action or target a specific one by its artifact ID.
