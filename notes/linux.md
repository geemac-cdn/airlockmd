# AirlockMD for Linux

There are two Linux packages. Both contain the same `airlockmd-core-1.2.0.html` as the zip, unchanged, in a window of its own. If you don't want to install anything, use that file in your browser: it does the same job.

| | `.deb` | `.AppImage` |
|---|---|---|
| Use it when | You want AirlockMD in your menu. **Recommended** | You can't or don't want to install a package |
| For | Ubuntu 24.04, Debian 12 | Ubuntu 24.04, Debian 13 |
| Size | 4 MB | 83 MB |
| Web view that draws the window (WebKitGTK) | Your system's own, updated with your system | Inside the file. It gets security fixes only when you download a newer AppImage |
| In the menu and in "Open with" for `.md` files | Yes | No |

Both are for 64-bit PCs (amd64).

Automated tests press real keys and buttons in the real program on every system in the table. I also tested both packages by hand on an Ubuntu 24.04 desktop: opening, saving, printing, exporting, links, light and dark, and removing. If something looks wrong on yours, please [open an issue](../../../issues/new/choose).

## Install the .deb

Download `AirlockMD_1.2.0_amd64.deb` from the [v1.2.0 release](../../../releases/tag/v1.2.0). In a terminal, in the folder of the download:

```bash
sha256sum AirlockMD_1.2.0_amd64.deb
sudo apt install ./AirlockMD_1.2.0_amd64.deb
```

The first line shows the SHA-256 value, which must match the one on the release page.

If no other program is set for `.md` files, your desktop may use AirlockMD for them.

To update, install the newer `.deb` the same way; AirlockMD never looks for updates by itself. To remove it (note the hyphen):

```bash
sudo apt remove airlock-md
```

## Start the AppImage

Download `AirlockMD_1.2.0_amd64.AppImage` from the same page. Then:

```bash
sha256sum AirlockMD_1.2.0_amd64.AppImage
chmod +x AirlockMD_1.2.0_amd64.AppImage
./AirlockMD_1.2.0_amd64.AppImage
```

If it says that it can't be mounted, install FUSE with `sudo apt install fuse3`. The terminal may show "GStreamer element appsink not found". That's about sound and video, which AirlockMD doesn't use, so you can ignore it.

To update, replace the file. To remove it, delete the file.

## Network

AirlockMD doesn't send your documents anywhere. The tests record every connection that the program and its web view try to open during a session, and find none to another computer. Printing asks the print service on your own computer for its printers.

## What stays on your computer

The web view keeps working files in `~/.local/share/io.github.geemaccdn.airlockmd`. Removing AirlockMD leaves that folder; you can delete it. The tests search the home folder for text that was typed into a document, and find none. Your documents are saved only where you save them.
