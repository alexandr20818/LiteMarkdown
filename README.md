# LiteMarkdown · LiteMD

[Русский](README.ru.md) · [Releases](https://github.com/alexandr20818/LiteMarkdown/releases) · [Changelog](CHANGELOG.md)

Read and edit Markdown in two native Windows views, then switch to a full web preview for tables, math and diagrams. The interface and sample are in English.

**The four-mode build has not been published yet.** This repository contains documentation and notices. GitHub’s automatic source archives contain no application.

## Get started

1. Use Windows x64 with .NET Framework 4.8. Reader, Editor and export require Microsoft Edge WebView2 Runtime. Chrome handles external links. Local reading and editing work offline.
2. Once published, choose `LiteMarkdown-v<version>-win-x64.zip` under **Assets** on the Releases page. Compare `Get-FileHash .\LiteMarkdown-v*-win-x64.zip -Algorithm SHA256` with SHA256SUMS.txt.
3. Extract the entire ZIP to a writable folder. Keep the DLLs, assets and sample together. Run `bin\LiteMD.exe` or the compatibility launcher `bin\Markdown.exe`, which forwards arguments to LiteMD.
4. Open the sample, press **F2**, tick a task in the preview and press **Ctrl+Shift+S** to save a copy.

## Four views of one tab

| Shortcut | Mode | What you see |
| --- | --- | --- |
| Ctrl+1 | LRead | Native WPF reading with headings, links, lists and read-only tasks |
| Ctrl+2 | LEdit | Markdown source and a native preview, without WebView2 |
| Ctrl+3 | Reader | Full-page WebView2 preview with tables, highlighted code, images, footnotes, KaTeX and Mermaid |
| Ctrl+4 | Editor | Source beside the same full preview |

![LRead with the built-in guide](images/LRead.png)

In LRead and LEdit, click a blue label to inspect the source of a table, formula, image, diagram or code block. Click again to collapse it. Reading modes search visible text. Expand a block before searching it.

Use the arrows beside headings and callouts to fold sections. Contents follows the preview and reveals hidden parents when you jump to a heading.

![LEdit with editable source and a native preview](images/LEdit.png)

Both editors support search and replace in source, undo, a draggable divider and approximate two-way scroll sync. Click a preview checkbox to update the task marker, then use Ctrl+Z to undo. If markers cannot be matched reliably, edit the source directly.

LEdit requests a refresh after a short typing pause (250 ms, or 450 ms above 50,000 UTF-16 units), with a one-second limit before requesting an update. A space speeds up shorter documents. Editor refreshes every second during typing or immediately on a space. Rendering adds time.

## Keyboard guide

| Keys | Action |
| --- | --- |
| F2 | Toggle LRead ↔ LEdit or Reader ↔ Editor |
| Ctrl+O / Ctrl+N | Open a file or create a tab in LEdit if already there, otherwise Editor. Dropping a file also works |
| Ctrl+Tab / Ctrl+Shift+Tab | Next / previous tab |
| Ctrl+W / Ctrl+Shift+T | Close / reopen the last tab this session. Discarded file edits stay discarded |
| Ctrl+Shift+O / F5 | Open clipboard text in LRead / reload the current file or clipboard |
| Ctrl+C | Copy selection, or all Markdown when nothing is selected in the document |
| Ctrl+F / Ctrl+H | Toggle search / replace in either editor |
| F3 / Shift+F3 | Next / previous match |
| Ctrl+S / Ctrl+Shift+S | Save / Save As |
| Ctrl+Z / Ctrl+Y | Undo / redo |
| Ctrl+T / Ctrl+Shift+P | Contents / always on top |
| Ctrl+wheel or Ctrl+plus/minus / Ctrl+0 | Zoom 70–240% / reset |
| Ctrl+SC013 | Toggle path bar (physical QWERTY R, Colemak P, Russian К) |
| F8 / F11 | Focus / full screen |
| Esc | Exit search, focus, full screen in order, then return from editing to reading. In LRead, Esc then closes the window |
| Ctrl+P | Export PDF while editing. Use the toolbar on Colemak, where SC013 takes priority |

## Files and privacy

Open .md, .markdown, .mdown or .mkd files up to 16 MiB. UTF-8 with or without BOM and UTF-16 with BOM are supported. Saving preserves encoding. New files use UTF-8 without BOM. The active file reloads after external changes if clean. Save a copy if edits conflict. A dot marks unsaved work. **There is no crash recovery for unsaved drafts.**

Each tab retains its mode, zoom, folded sections and scroll position. Closing the last window writes file paths and tab state to `tabs.tsv` and window geometry to `window.txt` under `%LOCALAPPDATA%\LiteMarkdown`. The last process to exit wins. Missing settings can fall back to `%LOCALAPPDATA%\LecooMarkdown`. Clipboard tabs stay in memory until saved and are omitted from the session. Windows clipboard history is separate. WebView2 uses Preview-N folders.

To reset, close all instances, back up any settings you need and remove the LiteMarkdown data folder. Move legacy tabs.tsv and window.txt aside too if you want to prevent migration. To uninstall, also remove the extracted folder after saving any documents stored there.

## Rendering and export

Use `$x$` or `\(x\)` inline and `$$x$$` or `\[x\]` for blocks. Put multiline delimiters on separate lines. Escape literal dollars with `\$`. Use fenced `mermaid` blocks. Interactive directives are blocked and invalid diagrams may remain code. PlantUML, Graphviz and wiki links are unsupported.

Raw HTML is escaped. The preview uses CSP, DOMPurify and request filtering. Remote images are blocked. Relative PNG, JPEG, GIF, WebP and BMP files must stay within the document folder tree (8 MiB each, 16 MiB total). Images are limited to 8,388,608 pixels each, 16,777,216 per document and 8192 per side. Animated GIF, APNG and animated WebP are rejected. Network paths and external SVG files are blocked. Relative Markdown links open in tabs. Clicking HTTP(S) links opens Chrome.

In LEdit, confirming the export destination switches to Editor and starts WebView2. Use the editing toolbar to export standalone HTML with embedded styles and images or print to PDF through WebView2. Expand details first and check wide tables for page breaks.

## Command line

From the extracted folder, use one of these commands.

```powershell
.\bin\LiteMD.exe --lread ".\bin\Start.md"
.\bin\LiteMD.exe --ledit ".\bin\Start.md"
.\bin\LiteMD.exe --reader ".\README.md"
.\bin\Markdown.exe --editor ".\bin\Start.md"
.\bin\LiteMD.exe --clipboard
.\bin\LiteMD.exe --reader --clipboard
.\bin\LiteMD.exe --editor --clipboard
```

No arguments restores file tabs. An explicit path or clipboard takes priority. LRead is the default for new paths and clipboard text. `--quick` and `--preview` mean `--lread`. `--prompt` means `--ledit`. Both `--edit` and `--full` mean `--editor`. Either editor without a path creates a new tab. Each launch starts a separate process.

AutoHotkey v2 example for a script next to the bin folder.

```ahk
#Requires AutoHotkey v2.0
exe := A_ScriptDir "\bin\LiteMD.exe"
if FileExist(exe)
    Run('"' exe '" --lread --clipboard')
```

## Local check

Across three Windows x64 launches per mode with a small document, median time to ready was 554 ms for LRead (544–603 ms) and 742 ms for LEdit (706–788 ms). These figures describe one machine.

[Freeware license](LICENSE) · [Third-party notices](THIRD-PARTY-NOTICES.md)
