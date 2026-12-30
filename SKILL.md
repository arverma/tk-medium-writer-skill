---
name: tk-medium-writer
description: Draft Medium articles inside tk.xyz (TK), Medium's notes app for planning, writing and drafting stories. Use when asked to write, format or draft a blog or Medium article in tk.xyz, including cover thumbnails, Mermaid diagrams, code blocks and callouts. Pairs with any writing-voice skill.
---

# TK Medium Writer

TK (tk.xyz) is a notes app made by Medium. You write a private note, then export it to Medium as a draft. This skill tells an agent how to drive the TK editor in a browser so the draft comes out clean on the first pass.

## Ground rules

- Draft only. Never click Share, set "Anyone with the link", add the note to a library, or Export to Medium unless the user asks in chat. Sharing settings are for the user to change.
- Do not put secrets, tokens or internal hostnames in a note.
- If the user names a voice guide, read it first and follow it. This skill covers tooling, not tone.
- If the UI looks different from this guide, read https://tk.xyz/help once. Useful articles: "TK Tips and Tricks", "TK at a glance", "Publish a note to Medium".

## Editor map

- Left sidebar: pencil icon for a new note, My notes, Daily notes, Libraries, Search.
- Top of a note: library button, tag button, Zen mode, bookmark, the ... menu (Export to Medium, Version history, Listen, Delete) and Share.
- Autosave: "Last saved" and a word count sit at the top right. There is no save button.
- Assistant: sparkle button at the bottom right, or cmd+J.

## Block cheat sheet

Markdown shortcuts work at the start of a line:

- `# `, `## `, `### ` make Heading 1, 2 and 3.
- `> ` makes a callout.
- Three backticks and Enter make a code block.
- `1. ` starts a numbered list. The editor continues the numbering by itself, so do not type later numbers.
- `- ` starts a bullet list. Do not type extra dashes on later items.
- `->` then a space makes an arrow. `^^` makes a footnote.
- cmd+B is bold and cmd+I is italic.
- `@TK` plus a prompt calls the inline AI. Never leave unresolved @TK prompts in a draft. Export warns about them.

Type `/` for the block menu: Heading 1/2/3, Kicker, Bullet List, Numbered List, Code Block, Mermaid Diagram, Quote, Pull quote, Divider, Table, Footnote, Equation, Link, Image, PDF, Embed.

## Workflow

1. Open https://tk.xyz and click the pencil icon. Type the title first, with `# ` in front.
2. Subtitle: one plain line right under the title. It appears as preview text in the notes list, so write it as a one-sentence summary.
3. Type the intro, then the cover image (see Thumbnail), then the sections.
4. Use one Heading 2 per section and keep paragraphs short. Use callouts (`> `) for caveats and warnings, dividers between big parts, and code blocks for configs, logs and SQL. Use tables for comparisons, timelines and lookups (see Tables and scannable layout).
5. Add a diagram wherever a reader would otherwise need a paragraph to picture the flow (see Diagrams). Put a source line under each one, such as "Source: Author Name".
6. Close in the user's voice.
7. Verify with get_page_text and a screenshot of each section. Fix anything that was dropped.
8. Stop and tell the user the note is ready to review. Export only on request.

## Typing reliably

The editor re-renders while you type, and long strings can drop characters.

- Type one paragraph per call. After each batch, read the page text to confirm.
- Press Enter to start a new block. Do not rely on newline characters inside a long string.
- Avoid Escape in the editor, and avoid chains of cmd+Z. They can wipe the content. If that happens, one cmd+shift+Z restores it.
- Code blocks: open with three backticks and Enter, then pick the language from the dropdown. Auto-detect often misses YAML. Leave the block with the arrow keys.
- Slash commands: type the command, check that the menu appeared, then press Enter. If "/mermaid" stays as literal text, delete it and retry.
- Tables: move between cells with ArrowRight, not Tab. See Tables and scannable layout.

## Diagrams (Mermaid)

- Insert with `/mermaid` and Enter. The block renders live.
- Long text typed into a Mermaid block loses characters. Switch the block language to plaintext, type in chunks of about 100 characters, check the text, then switch back to mermaid.
- Keep labels short. Avoid cylinder shapes like `[( )]` and special characters in labels. Prefer `flowchart TD`, `flowchart LR`, `gantt` and `sequenceDiagram`.
- An error like "Expecting PIPE" means a line was truncated. Repair that line, not the whole diagram.
- Good picks: a failure flow, a timeline of overlapping timeouts, and a recovery runbook with a decision diamond.

## Tables and scannable layout

Never fake a table with a code block of aligned plain text. It does not wrap, it scrolls sideways, and it is hard to scan. Use a real table.

Building a table:

1. Click the end of the intro paragraph, press Enter, type `/table` and check that the menu appeared. Then press Enter. This gives a 3x3 table.
2. Delete the third column with the table toolbar if you only need two. Use "add row below" in the toolbar to reach the row count you need.
3. Click the first cell, then type. Move between cells with ArrowRight. Tab does not move between cells. If focus is lost after typing, click the next cell.
4. Resize columns by dragging the divider. Keep the short label column narrow and give the width to the long text column.
5. Delete the old code block with its trash icon, but only after the new table is verified.

Table quirks:

- Typing `--` turns into an em dash. For flags like `--soft-deleted`, type one hyphen, then the next, and backspace the dash if it converted. Check the text afterwards.
- A backtick typed in a cell can leave junk text. Backspace it and retype, or skip inline code in cells.
- Insert a table only from an empty paragraph under the heading. Inserting while the cursor is inside another table nests the new table in a cell. If that happens, delete it with the toolbar trash icon and insert again.
- If `/table` stays as literal text, delete it and retry from a clean empty paragraph. Inserting into a paragraph that merged with the next one can split a heading. Merge it back with Backspace and do not chain cmd+Z.
- Check for a stray empty paragraph after the table. Click into the next paragraph, press Home, then Backspace.
- Keep tables to 2 or 3 columns, with short cells, one fact per row and a header row first.

Which layout to use:

- Comparisons such as before and after, or healthy and broken: a table with Metric, A and B columns.
- Timelines: a two-column table with Time and What Happened.
- Error-to-fix lookups and cheat sheets: a table with What Failed and What To Check First.
- Steps that happen in order: a numbered list, not a table.

Tightening an existing draft:

- You may trim and tighten, but keep every fact, number, command and caveat. Compare against the original text before and after.
- End with one short closing paragraph, not a long recap.

## Thumbnail

The first image in a note becomes its thumbnail in the notes list. A text-only card wastes that space. A good thumbnail shows the idea: a small architecture diagram on the left and a dark navy panel on the right holding the title in a serif face and a short subtitle.

Recipe with no design tool, using the QuickChart Graphviz endpoint:

1. Build a DOT graph with `rankdir=LR`, rounded filled nodes and colors that carry meaning (green healthy, red broken, amber warning). Add one node `p` on the right, filled navy, with an HTML label holding the title (Georgia, 32 to 38 pt) and subtitle (22 pt). Link the last node to `p` with `style=invis`.
2. Open `https://quickchart.io/graphviz?format=png&graph=` followed by the DOT in a tab. Encode `#` as `%23`, label line breaks as `%5Cn`, and left-aligned breaks as `%5Cl`.
3. Add `ratio=0.604` to the graph so the image has about the same 1.62 aspect as the browser screenshot. If the screenshot shows black bars, change the ratio by 0.01 and reload.
4. Take a screenshot of that tab. In the note, type `/image`, press Enter, find the file input with the find tool, and call upload_image with the screenshot id.
5. Check the notes list. The thumbnail is a square crop, so keep the key shapes near the middle.

DOT skeleton:

```
digraph G{rankdir=LR;bgcolor=white;ratio=0.604;pad=0.4;nodesep=0.7;ranksep=0.4;node[fontname=Helvetica,fontsize=18,shape=box,style="rounded,filled",fillcolor="#e8eef7",color="#34495e",penwidth=2.5];a[label="Healthy input"];b[label="Broken output",fillcolor="#fde2e2",color="#c62828"];a->b;p[style=filled,fillcolor="#14284b",color="#14284b",height=9.5,margin="0.6,0.4",label=<<table border="0" cellborder="0"><tr><td align="left"><font color="white" point-size="38" face="Georgia">TITLE<br align="left"/>GOES HERE<br align="left"/></font></td></tr></table>>];b->p[style=invis];}
```

## Pre-flight checklist

- The title is Heading 1 and the subtitle is one line.
- The cover is informative, not just text.
- Every diagram renders and has a source line.
- Code blocks have the right language. No stray "- " in bullets and no literal "/command" text.
- No tables faked with code blocks. Every table has a header row, 2 or 3 columns and no stray empty paragraph after it.
- Re-read the final text with get_page_text and check that no facts were lost or changed in any cleanup.
- No unresolved @TK prompts.
- The word count fits what the voice guide expects.
- Nothing was shared or exported without a request.

## Known quirks

- The subtitle may render as a bold line. Leave it as is.
- Export to Medium creates a new draft every time and can shift formatting. Review the draft on Medium before publishing.
- Only the author can export a note.
  
