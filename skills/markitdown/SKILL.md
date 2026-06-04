---
name: markitdown
description: When the user shares or mentions a file with extension .pdf, .docx, .doc, .xlsx, .xls, .pptx, .ppt, .csv, .html, or .epub — always convert it first using markitdown before reading or analyzing. This saves tokens and preserves document structure (headings, tables, lists).
---

# MarkItDown File Processing

Always use markitdown to convert files before reading or analyzing them.

## Supported formats

`.pdf`, `.docx`, `.doc`, `.xlsx`, `.xls`, `.pptx`, `.ppt`, `.csv`, `.html`, `.epub`

## Workflow

1. User shares a file
2. Run `markitdown <file_path>` via Bash
3. Read the markdown output
4. Analyze and respond

## Commands

```bash
# Convert and read
markitdown /path/to/file.pdf

# Save to file
markitdown /path/to/file.pdf -o /tmp/output.md
```

## Installation (one time)

```bash
python3 -m pip install 'markitdown[all]'
```

Requires Python 3.10+. Download from [python.org](https://www.python.org/downloads/).
