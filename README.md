# LiteMarkdown · LiteMD

[Русский](README.ru.md) · [Releases](https://github.com/alexandr20818/LiteMarkdown/releases) · [Changelog](CHANGELOG.md)

Read a note instantly in a native Windows view, switch to a formatted page or edit the source beside a live preview. The interface and sample document are in Russian.

**0.1.0 has not been published yet.** This repository contains documentation and notices. GitHub’s automatic source archives contain no application.

## Get started

1. Use Windows x64 with .NET Framework 4.8. Reader, live preview and PDF require Microsoft Edge WebView2 Runtime. Chrome handles external links. Local reading and editing work offline.
2. Once published, choose `LiteMarkdown-v0.1.0-win-x64.zip` under **Assets** on the Releases page. Compare `Get-FileHash .\LiteMarkdown-v0.1.0-win-x64.zip -Algorithm SHA256` with SHA256SUMS.txt.
3. Extract the entire ZIP to a writable folder. Keep the DLLs, assets and sample together. Run `bin\LiteMD.exe` or the compatibility launcher `bin\Markdown.exe`, which forwards arguments to LiteMD.
4. Open the sample, press **F2**, tick a task in the preview and press **Ctrl+Shift+S** to save a copy.

## Three views of one tab

**Quick · Ctrl+1** uses native WPF. Click blue labels to reveal source for tables, code, images, math and diagrams. Search covers visible text. Expand a block before searching it.

![Quick with collapsed blocks](images/quick.png)

**Reader · Ctrl+2** renders tables, syntax highlighting, local images, footnotes, math and diagrams. Tasks are read-only. Search works on rendered text.

![Reader preview of the same keyboard guide](images/reader.png)

**Editor · Ctrl+3** puts the source beside a resizable preview. Continuous typing updates the preview every second. A space triggers an immediate update. Scrolling follows relative position, so lines can drift. Click a preview checkbox to update the source and undo with Ctrl+Z. Mismatched task counts disable this feature. Search and replace operate on source.

## Keyboard guide

| Keys | Action |
| --- | --- |
| F2 | Enter Editor or return to Quick |
| Ctrl+O / Ctrl+N | Open a file or create a tab. Dropping a file also works |
| Ctrl+Tab / Ctrl+Shift+Tab | Next / previous tab |
| Ctrl+W / Ctrl+Shift+T | Close / reopen the last tab this session. Discarded file edits stay discarded |
| Ctrl+Shift+O / F5 | Open clipboard text in Quick / reload the current file or clipboard |
| Ctrl+C | Copy selection, or all Markdown when nothing is selected in the document |
| Ctrl+F / Ctrl+H | Toggle search / replace in Editor |
| F3 / Shift+F3 | Next / previous match |
| Ctrl+S / Ctrl+Shift+S | Save / Save As |
| Ctrl+Z / Ctrl+Y | Undo / redo |
| Ctrl+T / Ctrl+Shift+P | Contents / always on top |
| Ctrl+wheel or Ctrl+plus/minus / Ctrl+0 | Zoom 70–240% / reset |
| Ctrl+SC013 | Toggle path bar (physical QWERTY R, Colemak P, Russian К) |
| F8 / F11 | Focus / full screen |
| Esc | Exit search, focus, full screen in order, then close in Quick |
| Ctrl+P | Export PDF in Editor. Use the toolbar on Colemak, where SC013 takes priority |

## Files and privacy

Open .md, .markdown, .mdown or .mkd files up to 16 MiB. UTF-8 with or without BOM and UTF-16 with BOM are supported. Saving preserves encoding. New files use UTF-8 without BOM. The active file reloads after external changes if clean. Save a copy if edits conflict. A dot marks unsaved work. **There is no crash recovery for unsaved drafts.**

Each tab retains its mode, zoom and scroll position. Closing the last window writes file paths and tab state to `tabs.tsv` and window geometry to `window.txt` under `%LOCALAPPDATA%\LiteMarkdown`. The last process to exit wins. Missing settings can fall back to `%LOCALAPPDATA%\LecooMarkdown`. Clipboard tabs stay in memory until saved and are omitted from the session. Windows clipboard history is separate. WebView2 uses Preview-N folders.

To reset, close all instances, back up any settings you need and remove the LiteMarkdown data folder. Move legacy tabs.tsv and window.txt aside too if you want to prevent migration. To uninstall, also remove the extracted folder after saving any documents stored there.

## Rendering and export

Use `$x$` or `\(x\)` inline and `$$x$$` or `\[x\]` for blocks. Put multiline delimiters on separate lines. Escape literal dollars with `\$`. Use fenced `mermaid` blocks. Interactive directives are blocked and invalid diagrams may remain code. PlantUML, Graphviz and wiki links are unsupported.

Raw HTML is escaped. The preview uses CSP, DOMPurify and request filtering. Remote images are blocked. Relative PNG, JPEG, GIF, WebP and BMP files must stay within the document folder tree (8 MiB each, 16 MiB total). Network paths and external SVG files are blocked. Relative Markdown links open in tabs. Clicking HTTP(S) links opens Chrome.

Use the Editor toolbar to export standalone HTML with embedded styles and images or print to PDF through WebView2. Expand details first and check wide tables for page breaks.

## Command line

From the extracted folder, use one of these commands.

```powershell
.\bin\LiteMD.exe --quick ".\bin\Старт.md"
.\bin\LiteMD.exe --reader ".\README.md"
.\bin\Markdown.exe --editor ".\bin\Старт.md"
.\bin\LiteMD.exe --clipboard
.\bin\LiteMD.exe --reader --clipboard
.\bin\LiteMD.exe --editor --clipboard
```

No arguments restores file tabs. An explicit path or clipboard takes priority. Quick is the default for new paths. `--preview` means `--quick`. Both `--edit` and `--full` mean `--editor`. Editor without a path creates a new tab. Each launch starts a separate process.

AutoHotkey v2 example for a script next to the bin folder.

```ahk
#Requires AutoHotkey v2.0
exe := A_ScriptDir "\bin\LiteMD.exe"
if FileExist(exe)
    Run('"' exe '" --quick --clipboard')
```

## Local check

One Windows test run with the sample recorded 694 ms to show and lay out Quick, with a 100 MiB working set. This includes test setup and varies by machine. WebView2 and AvalonEdit were still unloaded at that point.

[Freeware license](LICENSE) · [Third-party notices](THIRD-PARTY-NOTICES.md)
