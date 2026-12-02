# Changelog

All notable changes to AirlockMD. Versions follow [Semantic Versioning](https://semver.org/):
a change in the first number can change how existing documents look or behave, the second
adds features, and the third fixes problems.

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

[1.0.0]: ../../releases/tag/v1.0.0
