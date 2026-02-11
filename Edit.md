The `edit` tool lets you modify content in existing notes. Steward provides several edit modes to handle different scenarios — from simple line replacements to bulk pattern-based edits across multiple files.

## Usage

Typically, you first **read** content, then ask Steward to **edit** it:

```
/ Read the table above and add a new row with today's date
```

Or edit directly:

```
/ Replace "draft" with "published" in My Note
/ Insert a summary at the top of Meeting Notes
```

## Edit modes

### Replace by lines

Replaces content within a specific line range. This is the most common edit mode.

**When to use:** You want to update a specific section of a note — a paragraph, a few lines, a list item, or a table row.

```
/ Change the second paragraph to focus on performance improvements
/ Update the status in row 3 to "Done"
```

If both `fromLine` and `toLine` are omitted, the entire file content is replaced.

### Insert

Inserts new content at a specific line without removing existing content.

**When to use:** You want to add content at a specific position — prepend a heading, add a new list item, or insert a section between existing content.

```
/ Add a "## Summary" heading at the top of this note
/ Insert a new task after line 10
```

### Add table column

Adds a new column to an existing table.

**When to use:** You need to extend a table with a new column of data. Especially useful for large tables (more than 20 rows) where replacing the entire table would be inefficient.

```
/ Add a "Status" column to the table below
/ Add a "Priority" column after the "Task" column
```

You can specify where to insert the column using "after [column name]" or "before [column name]". If neither is specified, the column is added at the end.

### Update table column

Updates the values in an existing table column.

**When to use:** You need to modify the values in a specific column without touching the rest of the table.

```
/ Update the "Status" column — mark all items as "Reviewed"
```

### Delete table column

Removes a column from an existing table.

**When to use:** You want to remove an entire column from a table.

```
/ Delete the "Notes" column from the table
```

### Replace by pattern

Replaces content matching a RegExp pattern across multiple notes from a search artifact.

**When to use:** You want to perform a bulk find-and-replace operation across multiple files. This mode requires a prior search to create an artifact that identifies which files to edit.

```
/ Search notes with tag #project
/ Replace "Q1" with "Q2" in all of them
```

This is particularly powerful for batch operations like renaming tags, updating statuses, or making consistent changes across your vault.

## How edits work

1. Steward computes the changes and shows you a **preview** of what will be modified.
2. You are prompted to **confirm** or **reject** the changes before they are applied.
3. If confirmed, the changes are applied atomically to each file.
4. You can **undo** the changes by typing `Undo` in the command input.

> **Note:** The confirmation step can be skipped in [User-defined commands](User-defined-commands.md) by setting `no_confirm: true` on the step.
