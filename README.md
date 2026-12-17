<p align="center"><img src="images/foldera.png" width="80" alt=""></p>
<h1 align="center">Foldera</h1>
<p align="center"><strong>A Windows file explorer for people who move fast.</strong></p>

You're six folders deep, one file you need is right in front of you, while the other is three levels back.

In Foldera, that's **one click**. Its **automatically resizing, full visibility cascading columns** keep the nested folders you came from open side by side. You can switch branches, copy a file or search every subfolder without retracing your steps.

<p align="center"><strong>Lightweight and responsive</strong> &nbsp; · &nbsp; Native Windows 11 &nbsp; · &nbsp; Keyboard and hover navigation</p>

<p align="center">
  <a href="https://github.com/anssariworks/foldera/releases/latest/download/Foldera-win-x64.zip"><strong>Download for Intel &amp; AMD · x64</strong></a> &nbsp; &nbsp; &nbsp;
  <a href="https://github.com/anssariworks/foldera/releases/latest/download/Foldera-win-arm64.zip"><strong>Download for Windows on Arm · ARM64</strong></a>
</p>
<p align="center"><sub>Portable ZIP &nbsp; · &nbsp; No installer &nbsp; · &nbsp; <a href="https://github.com/anssariworks/foldera/releases/latest">Release notes and checksums</a></sub></p>

![Foldera in light mode with a blue accent. Midnight Atlas, Studio albums and Glass Skies sit side by side. Northern Lights is selected, with a note below the track list.](images/music-light.png)

Hold <kbd>Ctrl</kbd> and drag *Northern Lights* from the right column onto *Remixes* on the left. You've copied a track two levels back and you're still in *Glass Skies*. Want to browse *Echo Park* next? It's right there in the middle.

## Why cascading columns?

Every folder you open adds a column on the right. The folders on the left stay interactive. Sort one by **Newest** and another by **A–Z**. Foldera remembers both. Open a folder full of images and it can expand into a wide thumbnail gallery.

<table>
<tr>
<td width="50%" valign="top">

### Collapsible columns

On a small screen, collapse inactive columns into vertical tabs. Hover to expand one instantly. You can also turn on **Open folders on hover** and give it a separate delay.

[![Three collapsed parent columns beside the expanded Glass Skies track list.](images/folded.png)](images/folded.png)

</td>
<td width="50%" valign="top">

### Search as a column

Remember one word? Press <kbd>Ctrl</kbd> + <kbd>F</kbd> and search **All levels**. Here, *light* finds an album and four tracks across three folders. Press <kbd>Esc</kbd> to return to your selection.

[![Recursive search for light shows five results alongside the original list of albums.](images/search.png)](images/search.png)

</td>
</tr>
</table>

### Lightweight and responsive

Foldera only builds the rows it needs around the visible part of a long list. In a folder with **10,000 files**, it had **13 rows** ready to display after scrolling to file 7,001. Switching between two loaded columns took **under 6 ms** at the median in two runs on a Surface Laptop.

<details>
<summary>How we measured that</summary>

We tested the 2.9.1 ARM64 download on a Surface Laptop 7th Edition with a Snapdragon X Elite, using a 1280 × 760 window. The row count measures Windows UI controls. Foldera still reads the directory listing.

For the column test, we opened ten nested folders with 60 local files each. After 12 warm-up switches, we alternated between the last two columns 64 times per run with column animations off. Median activation and layout times were 5.19 ms and 5.67 ms. These timings exclude loading a new directory, the hover delay and drawing the frame on screen.

</details>

## Tomorrow, pick up at the same file

Open **Continue working** on the **Bento Home** dashboard and choose *Glass Skies*. Foldera restores your columns, scroll positions and selection. The note about the guitar at 1:42 is still attached to *Northern Lights*.

![Bento Home shows three saved work sessions, pinned files, most visited files, recent folders, two file notes and activity from the last seven days.](images/home.png)

Pin individual files to Home and folders to the sidebar. Use **Arrange** to move tiles or give one more room. Prefer a different layout? **Sections** and **Split** are in Preferences, along with colour themes, custom accents and column outlines.

## Take your tabs into an upload dialog

You just found the file. Then you click *Upload* and Windows opens Downloads.

With **Quick Picker**, press <kbd>Ctrl</kbd> + <kbd>Alt</kbd> + <kbd>P</kbd> in a compatible Open or Upload dialog. Choose a file from your Foldera tabs, then confirm in the original dialog. Enable it under **Preferences → Windows integration** and keep Foldera running.

That same panel lets you add **Open in Foldera** to the Windows context menu, set Foldera as the default for folders or map **Win + E** through PowerToys. For OneDrive files, hover over the sync icon beside the date or click **Share** to use OneDrive's sharing window when its Windows extension is available.

## Get started

1. Download **x64** for Intel or AMD, or **ARM64** for Snapdragon and other Windows on Arm PCs. Check **Settings → System → About → System type** if you're unsure.
2. Right-click the ZIP, choose **Extract All** and run **Foldera.exe**. Keep the extracted files together. The runtime is included. Foldera is unsigned, so Windows may show a publisher warning.
3. Choose a folder in the sidebar and press <kbd>→</kbd> on a subfolder. For instant expansion, go to **Preferences → Layout**, enable **Collapse inactive columns into vertical tabs**, set **Hover delay** to **Instant** and leave column animation off.

<details>
<summary><strong>Shortcuts for fast navigation</strong></summary>

| Action | Shortcut |
| --- | --- |
| Enter a folder or return to its parent | → or ← |
| Move between open columns | Ctrl + → or Ctrl + ← |
| Go up one folder | Backspace |
| Filter this folder or search all levels | Ctrl + F |
| Enter a path | Ctrl + L |
| Open a folder in a background tab | Ctrl-click or middle-click the folder |
| Close a tab or reopen the last one | Middle-click the tab or Ctrl + Shift + T |
| Copy while dragging | Hold Ctrl |
| Undo a supported file operation in this session | Ctrl + Z |
| Scroll across columns | Shift + mouse wheel |

</details>

<details>
<summary><strong>Updates and local data</strong></summary>

Foldera automatically checks GitHub for new releases. **Update available** opens the release page. You decide when to download and install. Change this under **Preferences → Updates**.

Before moving the app, disable any folder-opening, context menu or Win + E integration in the old copy. Close Foldera, extract the new ZIP into a fresh folder and re-enable your integrations there.

Preferences and browsing history live in `%LOCALAPPDATA%\Foldera\workspace.json`. File notes live in `notes.json` alongside it. Both are plain text. Back up your notes before changing PCs. Moving a file outside Foldera can break its link to a note.

</details>

---

[Report a bug or suggest a feature](https://github.com/anssariworks/foldera/issues/new/choose) · Please remove private paths and notes from screenshots.

This repository hosts downloads and feedback. Foldera's source is private. Use the **Foldera-win** ZIPs for the app. GitHub's automatic source archives contain the public page and its images.
