The `read` command lets you read content from notes in your vault. It supports several read modes, can target specific files by name, and can even read images.

## Usage

```
/ Read the content above
/ Read the table below
/ Read the entire content of My Note
/ Read the frontmatter of Project Notes
/ Read the image diagram.png
```

## Read modes

| Mode          | Description                                                                                                                                 |
| ------------- | ------------------------------------------------------------------------------------------------------------------------------------------- |
| `above`       | Read content above the current cursor position                                                                                              |
| `below`       | Read content below the current cursor position                                                                                              |
| `entire`      | Read the entire content of a file                                                                                                           |
| `frontmatter` | Read only the YAML frontmatter (properties) of a file — useful for collecting metadata from multiple notes without reading the full content |
| `pattern`     | Search for content matching a RegExp pattern                                                                                                |

When you don't specify a direction, Steward defaults to reading **above** the current position.

## Reading from specific files

You can read content from one or more files by mentioning their names:

```
/ Read the entire content of Meeting Notes
/ Read the frontmatter of Project Alpha and Project Beta
```

Steward resolves file names to actual files in your vault. References like "current note", "this note", or "current" are treated as the active note.

## Reading specific elements

You can target specific element types within a note:

| Element type | Example                     |
| ------------ | --------------------------- |
| `paragraph`  | "Read the paragraph above"  |
| `table`      | "Read the table below"      |
| `code`       | "Read the code block above" |
| `list`       | "Read the list below"       |
| `blockquote` | "Read the blockquote above" |
| `image`      | "Read the image above"      |
| `heading`    | "Read the heading above"    |

If the mentioned element is not one of these types, Steward reads the closest element to the current position.

## Reading multiple blocks

By default, Steward reads **1 block** (a consecutive sequence of lines containing an element). You can request more:

```
/ Read 3 paragraphs above
/ Read all content above
```

Set the number of blocks explicitly, or use "all" to read everything from the current position in the specified direction.

## Reading images

Steward can read images in your vault. Simply mention the image name or use an embedded link:

```
/ Read the image diagram.png
/ Read ![[screenshot.png]]
```

This extracts visual information from the image and provides it as context for follow-up commands.

## Pattern-based reading

Use a pattern to search for specific content within a note:

```
/ Read lines matching "TODO" in My Note
```

This uses a RegExp pattern to find matching content across the note.
