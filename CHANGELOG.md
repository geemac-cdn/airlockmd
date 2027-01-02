# Changelog

All notable changes to AirlockMD. Versions follow [Semantic Versioning](https://semver.org/):
a change in the first number can change how existing documents look or behave, the second
adds features, and the third fixes problems.

## [1.2.0] - 2026-12-25

AirlockMD now follows the light or dark setting of your computer.

### Added
- **Windows installer** (added to this release on 2026-12-27). It contains the same 1.2.0 file, unchanged. See [AirlockMD for Windows](notes/windows.md). Also available through winget since 2027-01-01, as `GregMcLaughlin.AirlockMD`.
- **Linux packages**, a `.deb` and an AppImage (added to this release on 2026-12-27), with the same file. See [AirlockMD for Linux](notes/linux.md).
- **Dark appearance.** AirlockMD follows the system setting, also while it is open. There is no switch and nothing is stored.
- **Contrast themes.** With a Windows contrast theme, text, focus, check boxes, code and highlights stay readable in the colours of the theme.
- The divider between the panes shows an outline when you reach it with the keyboard.

### Changed
- The status bar says "Works offline" instead of "Offline — no network access", and the splash picture has a new line of text. AirlockMD still makes no network connection. The old words could be read as a statement about the browser as well.
- The status bar says "1 line" for one line.

### Unchanged
- The Markdown engine, and every component inside. Exported pages, saved files and prints are the same in every appearance.

## [1.1.0] - 2026-12-23

Not released on its own; everything here is part of 1.2.0.

Files and keys now work the way they do in an ordinary desktop program.

### Added
- **Save writes back to the file you opened** or last saved, without a "Save as" window, in Chrome and Edge. The browser may ask for your permission the first time.
- **Save as** button, for a new name or folder.
- Keys: Ctrl+S (Save), Ctrl+Shift+S (Save as), Ctrl+O (Open) and Ctrl+P (Print); Cmd on a Mac.
- Your browser asks before you close or reload a tab with unsaved changes.
- The browser tab shows the document's name.
- A clear message, instead of a blank page, when a browser is too old or has JavaScript turned off.
- A small, documented set of connections that lets a desktop package show AirlockMD in its own window. In a browser it changes nothing.

### Changed
- Save replaces the file without checking whether another program changed it since you opened it. Use Save as to keep the original.
- After you rename a document, the next Save asks where to save.
- If a file can't be written, a message says so and the next Save asks where to save.

### Unchanged
- The Markdown engine, the privacy promises and every component inside. Documents look the same as in 1.0.0.
- Firefox and Safari still save by download.

### Known limitations
- With the new button, Full screen moves to a second row in windows narrower than about 1,120 pixels.
- Typing slows down in documents with very large embedded pictures (several megabytes), most of all in Safari.
- The pane divider shows no focus outline when reached with the keyboard (repaired in 1.2.0).

## [1.0.0] - 2026-11-26

First public release.

### Writing
- Editor and live preview side by side; the two panes scroll together, and the divider between them can be dragged or moved with the keyboard.
- The editor colours headings, bold text, links and code while you type.
- Fourteen formatting buttons: bold, italic, strikethrough, code, three heading levels, bulleted, numbered and task lists, quote, link, indent and outdent.
- Smart lists: Enter starts the next item, Tab indents it.

### Markdown
- CommonMark 0.31.2 and GitHub Flavored Markdown: tables, task lists, strikethrough, and links made from bare web addresses.
- Footnotes, a table of contents, alerts, definition lists, highlighted text, emoji codes and smart quotes.
- Pictures (PNG, JPEG, GIF, WebP) stored inside the Markdown file, with optional shrinking of large pictures.
- Mermaid diagrams: flowcharts, sequence diagrams, pie charts and more.
- LaTeX math, drawn by the browser.
- Coloured code in 17 languages, in the preview, exports and print.

### Files
- Open and save plain `.md` files. Chrome and Edge show the "Save as" window; Firefox and Safari download the file.
- Export one self-contained web page with no scripts.
- Print, or save as PDF from the print window.

### Privacy and safety
- No network access: a Content Security Policy in the file blocks every connection.
- Nothing is written to browser storage.
- Web code inside a document is shown as text, never run. Pictures from web addresses are blocked.
- Links show their full address and open only when you confirm.

### Known limitations
- Typing slows down in documents with very large embedded pictures (several megabytes), most of all in Safari.
- The pane divider and the editor show no focus outline when reached with the keyboard: the divider turns pale green, and the editor shows its cursor.
- Because nothing is stored, closing the tab loses unsaved work. Watch the indicator in the status bar.

[1.1.0]: ../../releases/tag/v1.2.0
[1.0.0]: ../../releases/tag/v1.0.0
