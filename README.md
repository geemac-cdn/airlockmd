<p align="center">
  <img src="docs/assets/airlockmd-banner.jpg" alt="AirlockMD: Private Markdown, on your own computer." width="720">
</p>

# AirlockMD

**A private Markdown editor in a single HTML file.** No installer and no
account, and it works offline. Open the file in your browser and start writing.
If you prefer an ordinary program, there are packages for [Windows](notes/windows.md) and [Linux](notes/linux.md) too.

[![Latest release](https://img.shields.io/github/v/release/geemac-cdn/airlockmd?label=release&color=0F7A73)](../../releases/latest)
[![Licence: MIT](https://img.shields.io/badge/licence-MIT-0F7A73)](LICENSE)
[![Works offline](https://img.shields.io/badge/works-offline-0F7A73)](#private-by-design)

**[Try it in your browser](https://geemac-cdn.github.io/airlockmd/app/)** ·
**[Download the latest release](../../releases/latest)** ·
**[Read the User Guide](https://geemac-cdn.github.io/airlockmd/guide/)** ·
**[Project page](https://geemac-cdn.github.io/airlockmd/)**

![AirlockMD with Markdown on the left and the live preview on the right, showing a task list, a flowchart and a formula](docs/assets/screenshot-diagram-math.png)

## What you get

- **Live preview** that scrolls with the editor, plus a coloured editor while you type
- **Fourteen formatting buttons** and smart lists, so you don't need to remember the symbols
- **Tables, task lists, footnotes, a table of contents, alerts**, definition lists and emoji codes
- **Pictures inside the file:** PNG, JPEG, GIF or WebP are stored in the Markdown itself, so there's no second file to lose
- **Mermaid diagrams** and **LaTeX math**
- **Coloured code** in 17 languages
- **Save back** to the file you opened, with the keys you expect: Ctrl+S, Ctrl+O, Ctrl+P
- **Light and dark:** AirlockMD follows your computer's setting, and works with Windows contrast themes
- **Export** to one self-contained web page with no scripts, or **print to PDF**

## Private by design

AirlockMD keeps four promises, and automated tests check each one on every release:

- **No network.** The program never contacts another computer by itself. A security
  rule built into the file tells the browser to block any attempt. (The browser
  around it may use the network for its own purposes, such as updates. For the
  packages, see the network notes for [Windows](notes/windows.md#network) and
  [Linux](notes/linux.md#network).)
- **No storage.** Your document is held in memory only. Nothing is written to the
  browser's storage. *Save before you close the tab;* if you forget, your browser asks.
- **No surprises from a document.** Web code inside a Markdown file is shown as plain
  text, never run. Pictures from web addresses are blocked.
- **Links ask first.** A link opens only after you've seen the full address and chosen
  to open it.

## Use it

1. Download `AirlockMD-<version>.zip` from [Releases](../../releases/latest) and unzip it anywhere.
2. Double-click `airlockmd-core-<version>.html`.

There's nothing to install. To upgrade, replace the file. To uninstall, delete it.
The live copy at the link above is the same file, served by GitHub Pages.

| Browser | Status | Saving |
|---|---|---|
| Chrome, Edge | Supported | Save updates the file you opened; Save as asks where |
| Firefox, Safari | Works | Save, Save as and Export arrive as downloads |

### As a Windows program

winget, which is part of Windows 11, installs AirlockMD from a terminal:

```powershell
winget install --id GregMcLaughlin.AirlockMD --exact --source winget
```

You get the same file with its own window, a Start menu entry, and AirlockMD in
"Open with" for `.md` files. It installs for your user only and needs no administrator
password.

You can also download `AirlockMD_<version>_x64-setup.exe` from
[Releases](../../releases/latest). It isn't digitally signed, so Windows warns you before
it starts the download. **Read [AirlockMD for Windows](notes/windows.md) first:** it says
what to do about the warning, how to check the file, and what Windows itself does on the
network.

### As a Linux program

Two packages contain the same file with its own window: a `.deb` for Debian and Ubuntu
(recommended), and an `.AppImage` that starts without installation.
**[AirlockMD for Linux](notes/linux.md)** says which one to take and how it was tested.

### Check your download

Each release lists a SHA-256 checksum for its files, and the zip has `SHA256SUMS.txt`
for every file inside it, so you can check that your copy is the original.

## What's in this repository

| Path | What it is |
|---|---|
| [`docs/app/`](docs/app/) | The current program (served by GitHub Pages) |
| [`docs/guide/`](docs/guide/) | The current User Guide |
| [`docs/airlockmd-core.sbom.json`](docs/airlockmd-core.sbom.json) | Every component inside the program, with versions and licences (CycloneDX) |
| [`notes/`](notes/) | The Windows and Linux programs, and notes for each release |
| [`CHANGELOG.md`](CHANGELOG.md) | What changed in each version |

Every version is tagged (`v1.2.0`, `v1.0.0`). Its downloads are on the
[Releases](../../releases) page.

## Tested before release

Release 1.2.0 passed 4,720 automated tests across Chromium, Firefox and WebKit. Every
statement in the 1.0.0 User Guide was checked against the released program, and the
statements that changed were checked again for 1.2.0. The details are in the
[release notes](notes/releases/1.2.0.md).

## Feedback

Found a bug? [Open an issue](../../issues/new/choose). I use AirlockMD every day and
fix what I find.

## Licence

MIT, © 2026 Greg McLaughlin; see [LICENSE](LICENSE). The open-source components
inside AirlockMD keep their own licences; see
[THIRD-PARTY-NOTICES.txt](THIRD-PARTY-NOTICES.txt).
