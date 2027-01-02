# AirlockMD for Windows

The Windows installer puts AirlockMD on your computer as an ordinary program, with its own window and an entry in the Start menu. Inside is the same `airlockmd-core-1.2.0.html` as in the zip, unchanged. If you don't want to install anything, use that file in your browser: it does the same job.

| | Windows program | HTML file in your browser |
|---|---|---|
| Installation | Yes, for your user only, without administrator rights | None |
| Opens a `.md` file from Explorer | Yes: right-click, **Open with**, **AirlockMD** | No: use **Open** inside AirlockMD |
| Save | Back to the file you opened | Chrome and Edge the same; Firefox and Safari as a download |
| Systems | Windows 11, 64-bit | Any computer with a current browser |

It's for Windows 11. It passed 57 automated tests, and I tested it by hand on my own Windows 11 computer.

## Install

There are two ways, and both install the same program.

### With winget (recommended)

winget is part of Windows 11. In a terminal:

```powershell
winget install --id GregMcLaughlin.AirlockMD --exact --source winget
```

winget takes the installer from the release page, compares its SHA-256 value and starts it. On my Windows 11, no warning appeared this way.

### With the download

1. Download `AirlockMD_1.2.0_x64-setup.exe` from the [v1.2.0 release](../../../releases/tag/v1.2.0).
2. Check that you have the original file, if you like. In PowerShell, in the folder of the download:

   ```powershell
   (Get-FileHash .\AirlockMD_1.2.0_x64-setup.exe).Hash
   ```

   The result must be the SHA-256 value on the release page (capital or small letters don't matter).
3. Start the installer.

**Windows warns you about the download.** The installer isn't digitally signed, because a certificate costs money every year and this is a free program. So Windows shows "Windows protected your PC" (it did on my Windows 11). If the SHA-256 value is right, choose **More info**, then **Run anyway**. On some computers **Smart App Control**, or your company's rules, block unsigned programs completely. Please don't switch such protection off for AirlockMD; use the HTML file instead.

AirlockMD uses Microsoft Edge WebView2 to show its window. It's part of Windows 11, so there's nothing else to install.

AirlockMD is offered in "Open with" for `.md` and `.markdown` files. It doesn't replace a program that you've already chosen for them. If none is set, Windows may open them with AirlockMD on a double-click. To change that, right-click such a file, choose **Open with**, then **Choose another app**, pick your program and select **Always**.

## Network

AirlockMD doesn't send your documents anywhere. In automated tests, and on a computer where Windows is signed in with a Microsoft account, neither AirlockMD nor the web view inside it opened a connection to another computer.

Two things you should know:

- **Windows itself may contact Microsoft's sign-in service** (`login.live.com`) when you start AirlockMD, or some seconds later. The request comes from Windows' own account service, not from AirlockMD, and AirlockMD can't switch it off.
- **The web view is Microsoft's**, and Windows updates it separately from AirlockMD. AirlockMD switches off the web view's own contacts with Microsoft, but a later version of the web view could behave differently.

If you need certainty, disconnect the computer from the network. AirlockMD works the same without it.

## What stays on your computer

- The web view keeps working files in `%LOCALAPPDATA%\io.github.geemaccdn.airlockmd`. The tests search them for text that was typed into a document, and find none.
- If the page inside AirlockMD crashes, the web view writes a crash file that can contain text of your document. It isn't sent to Microsoft. AirlockMD deletes it when it closes, or the next time it starts.

## Update and remove

To update, install the new version over the old one. AirlockMD never looks for updates by itself. To remove it: **Settings**, **Apps**, **Installed apps**, **AirlockMD**, **Uninstall**. The folder above goes with it; your documents stay.
