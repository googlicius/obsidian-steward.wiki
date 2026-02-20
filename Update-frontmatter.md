The update frontmatter tool lets you add, update, or delete YAML frontmatter properties across one or more notes. It supports multiple ways to select which files to update.

## Usage

```
/ Add tag #project to My Note
/ Set status to "published" for all notes in the Blog folder
/ Remove the draft property from all notes with tag #done
```

## File sources

You can target files for frontmatter updates using four different sources. At least one must be provided.

### Artifact ID

Reference files from a previous command result — such as search results, a list of created notes, or read content.

```
/ Search notes with tag #draft
/ Set status to "review" for all of them
```

The artifact can come from any of these:

- **Search results** — notes returned by a search command
- **Listed notes** — notes from a vault list command
- **Created notes** — notes that were just created
- **Read results** — notes from a read command

### Files

Specify a direct list of file paths to update:

```
/ Add tag #archived to Projects/Alpha.md and Projects/Beta.md
```

### Folders

Update all markdown files within specified folders:

```
/ Set status to "active" for all notes in the Projects folder
```

By default, only files directly inside the folder are updated. Steward will process subfolders recursively only when you **explicitly** ask for it:

```
/ Set status to "active" for all notes in the Projects folder and its subfolders
```

### File patterns

Use RegExp patterns to match files by name. This is useful for large file sets where listing individual files would be impractical:

```
/ Add tag #meeting to all notes starting with "Meeting"
```

You can optionally scope patterns to a specific folder.

## Property operations

Each update specifies one or more properties to modify:

- **Add or update**: Provide a property name and value to set it
- **Delete**: Omit the value (or set it to `null`) to remove the property

Supported value types: `string`, `number`, `boolean`, `string[]` (list of strings), and `null` (to delete).

### Examples

```
/ Add tags ["project", "active"] and set priority to "high" in My Note
/ Remove the draft property from all notes in the Blog folder
/ Set published to true for all search results
```

## How it works

1. Steward resolves which files to update based on the source you provide (artifact, files, folders, or patterns).
2. Duplicates are removed if multiple sources overlap.
3. Each file's frontmatter is updated atomically — properties are added, modified, or deleted as specified.
4. A summary is displayed showing how many files were updated and any failures.
5. The results are stored as an artifact that can be referenced by subsequent commands.
