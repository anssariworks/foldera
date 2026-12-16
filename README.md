<p align="center"><img src="images/foldera.png" width="76" alt=""></p>
<h1 align="center">Foldera</h1>
<p align="center"><strong>A Windows 11 file manager that keeps your folders side by side.</strong></p>

<p align="center">
  <a href="https://github.com/anssariworks/foldera/releases/latest/download/Foldera-win-x64.zip"><strong>Download for Intel &amp; AMD</strong></a> &nbsp; · &nbsp;
  <a href="https://github.com/anssariworks/foldera/releases/latest/download/Foldera-win-arm64.zip"><strong>Download for ARM64</strong></a>
</p>
<p align="center"><sub>Portable ZIP &nbsp; · &nbsp; No installer &nbsp; · &nbsp; <a href="https://github.com/anssariworks/foldera/releases/latest">Release notes and checksums</a></sub></p>

![Foldera in light mode. Three columns show an artist, their albums and the tracks on Glass Skies. A note sits below the selected track.](images/music-light.png)

## Keep your place

Open a folder and its contents appear one column to the right. In the example above, you can switch albums by clicking **Echo Park** in the middle column. Or drag a track straight into **Remixes**, two levels back. The rest of the library stays in view.

Want to keep both albums open? **Ctrl-click** a folder to open it in a background tab. You can drop files onto the tab without switching to it.

<table>
<tr>
<td width="50%" valign="top">

### More room on a small screen

Fold the parent folders into narrow strips. Hover over one to expand it, or press <kbd>Ctrl</kbd> + <kbd>←</kbd> to move back a column.

<img src="images/folded.png" alt="Three parent folders folded into vertical strips beside an open track list.">

</td>
<td width="50%" valign="top">

### Find a file by the part you remember

Search for <strong>light</strong> to find an album and two tracks across several folders. Choose <strong>Show in folder</strong> to see the files around a match.

<img src="images/search.png" alt="Searching the Midnight Atlas library for light finds Last Light, First Light and Northern Lights.">

</td>
</tr>
</table>

## Pick up where you left off

- **Home** keeps pinned files, recent folders, frequently opened files and notes together. Select a file to jot down a reminder without changing the file itself.
- **Each folder remembers its own sort order.** Keep an album alphabetical and Downloads newest first. Image folders can open as a wide thumbnail gallery.
- **Quick Picker** brings your tabs to an Open or Upload dialog. Enable it in **Preferences → Windows integration**, keep Foldera running and press **Ctrl + Alt + P** in a compatible dialog. Choose files in Foldera, then confirm in the original window.
- **OneDrive** status sits beside the date. Hover for details, or use **Share** to open OneDrive sharing when its Windows extension is available.

## Get started

1. Download **x64** for Intel or AMD, or **ARM64** for Snapdragon and other Windows on Arm PCs. If unsure, check **Settings → System → About → System type**.
2. Right-click the ZIP, choose **Extract All** and open **Foldera.exe**. Keep the extracted files together. The runtime is included. Foldera is unsigned, so Windows may show a publisher warning.
3. Choose a folder in the sidebar. Double-click a folder or press **→** to open the next column. To try the narrow strips above, open **Preferences → Layout** and enable **Collapse inactive columns into vertical tabs**.

<details>
<summary><strong>Shortcuts worth knowing</strong></summary>

| To do this | Use |
| --- | --- |
| Filter the current folder or search all levels | Ctrl + F |
| Enter a path | Ctrl + L |
| Move between columns | Ctrl + ← or → |
| Go up one folder | Backspace |
| Open a folder in a background tab | Ctrl-click or middle-click the folder |
| Close a tab / reopen the last closed tab | Middle-click the tab / Ctrl + Shift + T |
| Copy instead of moving while dragging | Hold Ctrl |
| Undo a supported Foldera file operation | Ctrl + Z |

</details>

<details>
<summary><strong>Updates, Windows integration and local data</strong></summary>

Close Foldera and extract the latest ZIP into a new folder. If you enabled folder-opening or Win + E integration, disable it in the old copy first and re-enable it from the new location. Win + E uses PowerToys Keyboard Manager.

Foldera stores preferences and browsing history in `%LOCALAPPDATA%\Foldera\workspace.json` and file notes in `notes.json` alongside it. Both are plain text. Back up your notes before changing PCs. Moving a file outside Foldera can break its link to a note.

</details>

---

[Report a bug or suggest a feature](https://github.com/anssariworks/foldera/issues/new/choose) · Please remove private paths and notes from screenshots.

This repository hosts downloads and feedback. Foldera’s source is private. For the app, use the **Foldera-win** ZIPs above. GitHub’s source archives contain this page and its images.
