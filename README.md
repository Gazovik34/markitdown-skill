# markitdown-skill

A skill for Claude Code and other AI agents that automatically converts PDF, Word, Excel, and PowerPoint files to Markdown before analysis — saving tokens and preserving document structure.

## What it does

When you share a `.pdf`, `.docx`, `.xlsx`, `.pptx`, or other document, Claude will automatically run [markitdown](https://github.com/microsoft/markitdown) to convert it to clean Markdown before reading it.

**Benefits:**
- Saves tokens — Markdown is much lighter than raw file content
- Preserves structure — headings, tables, lists stay intact
- Works with all major document formats

## Installation

### Step 1 — Install Python 3.10+
Download from [python.org](https://www.python.org/downloads/)

### Step 2 — Install markitdown
```bash
python3 -m pip install 'markitdown[all]'
```

### Step 3 — Install this skill
```bash
npx skills add Gazovik34/markitdown-skill
```

That's it. Now share any PDF, Word, or Excel file with Claude and it will process it automatically.

## Supported formats

| Format | Extensions |
|--------|-----------|
| PDF | `.pdf` |
| Word | `.docx`, `.doc` |
| Excel | `.xlsx`, `.xls` |
| PowerPoint | `.pptx`, `.ppt` |
| Other | `.csv`, `.html`, `.epub` |

## Credits

Built on [Microsoft MarkItDown](https://github.com/microsoft/markitdown).
