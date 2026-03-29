# PPTX Notes Editor - Claude Code Skill

A [Claude Code](https://claude.ai/code) skill for editing PowerPoint speaker notes directly in PPTX XML.

## Features

- **Unpack/Pack PPTX** - Decompress PPTX to XML, edit, and repack
- **Slide-Notes Mapping** - Automatically detect slide-to-notesSlide correspondence (numbers may not match!)
- **Narrative Style Rewrite** - Rewrite dry bullet points into engaging storytelling
- **Export to Markdown** - Batch export all notes with slide titles
- **XML-Safe Editing** - Handle XML escaping (`& < > "`) correctly

## Install

### One-line install (Recommended)

```bash
mkdir -p ~/.claude/skills/pptx-notes-editor && curl -fsSL https://raw.githubusercontent.com/cm8421/pptx-notes-editor/main/SKILL.md -o ~/.claude/skills/pptx-notes-editor/SKILL.md
```

### Manual install

```bash
git clone https://github.com/cm8421/pptx-notes-editor.git
cp pptx-notes-editor/SKILL.md ~/.claude/skills/pptx-notes-editor/SKILL.md
```

### Via skills CLI

```bash
npx skills add cm8421/pptx-notes-editor
```

## Usage

In Claude Code, simply describe what you want to do with your PPTX notes:

```
> Help me edit the speaker notes in my-presentation.pptx
> Rewrite the notes in my-presentation.pptx to be more conversational
> Export the notes from my-presentation.pptx to markdown
```

Claude Code will automatically load this skill and guide the process.

## Workflow

```
1. Unpack PPTX → 2. Confirm Mappings → 3. Read Content → 4. Rewrite Notes → 5. Pack PPTX → 6. Verify → 7. Export MD
```

### Key Insight: Slide numbers ≠ Notes numbers

`notesSlide3.xml` may NOT correspond to slide 3! The mapping is stored in `_rels/slide3.xml.rels`.

### Interactive Rewriting

For each slide, the skill shows both the **slide content** and **current notes** before discussing changes:

```
--- Slide 5 ---
[Slide Content]
Title: AI Market Overview
Points: Market size, Growth rate, Key players

[Current Notes]
(none)
```

This helps you design notes that reference what's actually on the slide.

## Requirements

- Claude Code CLI
- `unzip` / `zip` (standard on macOS/Linux)

## License

MIT
