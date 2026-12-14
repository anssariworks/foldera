<p align="center"><img src="images/foldera.png" width="84" alt=""></p>
<h1 align="center">Foldera</h1>
<p align="center">A column view file manager for Windows 11</p>
<p align="center">
  <a href="https://github.com/anssariworks/foldera/releases/latest/download/Foldera-win-x64.zip"><strong>Download for Intel or AMD</strong></a> &nbsp; · &nbsp;
  <a href="https://github.com/anssariworks/foldera/releases/latest/download/Foldera-win-arm64.zip"><strong>Download for Snapdragon or ARM64</strong></a>
</p>

Open a folder and its contents appear in the next column. Your path stays on screen, so you can jump from one album to another, move a file up two levels, or open a different branch with a click.

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="images/music-dark.png">
  <img src="images/music-light.png" alt="Foldera showing an artist, their albums and the tracks on Glass Skies in three adjacent columns. A note sits beneath the selected track.">
</picture>

## Get started

1. Choose the ZIP for your PC. If you're unsure, check **Settings → System → About → System type**.
2. Right-click the ZIP, select **Extract All** and open **Foldera.exe** inside the extracted folder. Keep the other files alongside it. The Windows desktop runtime is included.
3. Pick a location in the sidebar. Double-click a folder or press **Right** to open the next column. Press **Backspace** to go up one level.

Foldera is unsigned, so Windows may show a publisher warning. [View the release notes and SHA-256 checksums](https://github.com/anssariworks/foldera/releases/latest). Choose one of the two Foldera ZIPs in the release assets. GitHub’s automatically generated source archives contain the download page only.

## What you can do

- **Keep a trail open.** Browse several levels at once, duplicate a trail in a new tab, and reopen recently closed tabs.
- **Sort each folder independently.** File-heavy folders open newest first. The rest open alphabetically. Foldera remembers changes across restarts.
- **Find your way back.** Home brings together pinned files, recent folders, frequently opened files and file notes.
- **Browse photos.** Folders full of pictures open in a wide thumbnail gallery. Some online-only files may show an icon until a preview is available.
- **Work with Windows.** Open the current folder in File Explorer, use the classic context menu, or share through OneDrive when its Windows extension is available.
- **Adjust the layout.** Choose rounded or straight columns, automatic or manual widths, a main colour and an accent.

| Shortcut | Action |
| --- | --- |
| Ctrl + L | Enter a path |
| Ctrl + Left / Right | Focus the previous or next column |
| Ctrl + T | Duplicate the current trail |
| Ctrl + Shift + T | Reopen a closed tab |
| Ctrl + Shift + C | Copy the selected paths |
| Alt + Left / Right | Go back or forward in history |

## Updates and privacy

Close Foldera and extract the next release into a new folder. Foldera stores preferences, session history and file paths in `%LOCALAPPDATA%\Foldera\workspace.json`. Notes are stored locally in `notes.json` in the same directory. These files are plain text. Back up your notes before changing PCs. A file moved outside Foldera may lose its connection to a note.

This repository hosts downloads and feedback. Foldera’s application source is private. To [report a bug or suggest a feature](https://github.com/anssariworks/foldera/issues/new/choose), use example names and remove private paths, recent files and notes from screenshots.
