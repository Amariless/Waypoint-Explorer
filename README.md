<p align="center">
  <img src="docs/banner.png" alt="Waypoint Explorer" width="100%">
</p>

<p align="center">
  <a href="https://github.com/Amariless/Waypoint-Explorer/releases/latest/download/Waypoint-Explorer-x86_64.AppImage"><img src="https://img.shields.io/badge/Linux-AppImage-17161c?style=for-the-badge&labelColor=1f8ad2&logo=linux&logoColor=white" alt="Download the AppImage"></a>
  <a href="https://github.com/Amariless/Waypoint-Explorer/releases/latest"><img src="https://img.shields.io/badge/Packages-.deb_·_.rpm_·_.tar.gz-17161c?style=for-the-badge&labelColor=1f8ad2" alt="Other packages"></a>
  <a href="https://github.com/Amariless/Waypoint-Explorer-source"><img src="https://img.shields.io/badge/Source_code-1f8ad2?style=for-the-badge&labelColor=17161c" alt="Source code"></a>
</p>

<p align="center">
  <a href="https://github.com/Amariless/Waypoint-Explorer/releases/latest"><img src="https://img.shields.io/github/v/release/Amariless/Waypoint-Explorer?label=version&color=1f8ad2" alt="Latest version"></a>
  <a href="https://github.com/Amariless/Waypoint-Explorer/releases"><img src="https://img.shields.io/endpoint?url=https://raw.githubusercontent.com/Amariless/apps/stats/Waypoint-Explorer.json" alt="Installer downloads"></a>
  <img src="https://img.shields.io/badge/license-MIT-3d444d" alt="MIT license">
  <img src="https://img.shields.io/badge/platform-Linux-3d444d" alt="Linux">
</p>

<p align="center">
  <img src="docs/01-photos-large-icons.png" alt="Waypoint Explorer in the dark theme showing a folder of wallpapers with large thumbnails" width="100%">
</p>

## What it is

Waypoint Explorer is a file manager for Linux, written in Rust with GTK 4. It is made for KDE Plasma and works on any desktop. Beyond tabs, split view and search, it does a few things other file managers leave to you: it keeps related files together, lets you rename any installed app, and lists your apps and games next to your downloads.

## What makes it different

<table>
<tr>
<td width="50%"><img src="docs/03-grid-grouped-files.png" alt="A textures folder where stone.png and wood.png each carry a small counter for their related maps"></td>
<td width="50%" valign="top">
<h3>Files that belong together stay together</h3>
<p>A <code>.blend</code> file and its backups, or a texture and its normal, roughness and metallic maps, show as one item with a small counter. Open it to see the rest.</p>
<p>Moving or deleting the main file can take its companions along, and you can write your own rules for any kind of file.</p>
</td>
</tr>
<tr>
<td valign="top">
<h3>Rename any app on your system</h3>
<p>Right-click an installed app and give it a name you will recognize. The new name shows in the app menu, search and <i>Open with</i>, not only inside Waypoint. The original app is not touched.</p>
<h3>Your apps and games, right in Downloads</h3>
<p>Below your downloads, Waypoint lists what you have installed: Steam and Heroic games with their own icons, Flatpaks, AppImages and regular apps. Open them, jump to their folder, rename or uninstall them from the same place.</p>
</td>
<td><img src="docs/06-welcome-icons.png" alt="The welcome guide inside the main window, on the step for choosing folder and file icons"></td>
</tr>
</table>

**Also in Waypoint:** notes on any file or folder, hiding files without renaming them, and your own icon for any folder.

## Looks like your desktop

<table>
<tr>
<td width="50%"><img src="docs/02-dark-list.png" alt="Waypoint Explorer in the dark theme, list view"></td>
<td width="50%"><img src="docs/04-view-menu.png" alt="The View menu with list, small, medium, large and extra large icons"></td>
</tr>
<tr>
<td><b>Light, dark, system or <i>System colors</i>,</b> which takes the palette and accent from your desktop and follows it live.</td>
<td><b>List or four icon sizes,</b> hidden files, compact mode and the panels you want, all from one menu.</td>
</tr>
</table>

Waypoint uses your desktop font, window buttons and icon theme by default (KDE, GNOME, Cinnamon, MATE and XFCE). You can pick folder and file icons separately: the system's, Waypoint's own, Papirus with one click, or your own set.

<details>
<summary><b>Getting around</b></summary>
<br>

- Tabs you can drag out into their own window, and a split view with two panes.
- A path bar where you can type or paste any address.
- Search by name or content, ignoring case and accents, with wildcards like `*.png`. If a typo finds nothing, it shows the names that are close.
- Quick preview with the space bar, and keyboard shortcuts you can change.
- In Git projects, marks for modified, new, staged, conflicted and ignored files, plus the branch. It only reads: nothing in the project is changed.
- A command palette (<kbd>Ctrl</kbd>+<kbd>Shift</kbd>+<kbd>P</kbd>) and *Go to folder* (<kbd>Ctrl</kbd>+<kbd>P</kbd>) with your most used folders first.
- Set it as your default file manager. In KDE Plasma it also takes <kbd>Meta</kbd>+<kbd>E</kbd>, and *Show in folder* from your browser, Discord or Steam opens a tab in Waypoint.

</details>

<details>
<summary><b>Working with files</b></summary>
<br>

<img src="docs/05-list-view.png" alt="List view of a Documents folder with name, modified, type and size columns" width="100%">

- Copy, move and drag with a progress bar and a cancel button.
- A real trash with restore, batch renaming and undo.
- Paste a copied image or text into a folder as a new file.
- Put the selected files into a new folder in one step.
- Open archives (zip, 7z, tar and more) as if they were folders.
- Thumbnails for photos, videos, album covers and Blender files, including AVIF, HEIC and camera RAW.

</details>

<details>
<summary><b>Built-in tools</b></summary>
<br>

- A duplicate file finder.
- A disk usage analyzer.
- Properties with permissions, checksums and details for each type of file.

</details>

## Speed

<div align="center">

| Files in the folder | 1,000 | 10,000 | 50,000 |
|:---|---:|---:|---:|
| **Open the folder**, until the list is ready | 74 ms | 137 ms | 246 ms |
| **Find a file by name** | 7.5 ms | 13 ms | 33 ms |
| **Memory in use** with the folder open | 106 MB | 130 MB | 229 MB |

</div>

With an empty folder open, Waypoint uses 82 MB.

<details>
<summary><b>How this was measured</b></summary>
<br>

- **Version:** 1.0.1, on December 24, 2026.
- **Computer:** Ryzen 7 8700F, 64 GB of RAM, an NVMe drive (btrfs) and CachyOS, in a virtual session without graphics acceleration.
- **Opening:** median of 7 runs, each in a newly started app. It covers reading, grouping, sorting and filling the list, but not the last frame drawn on screen.
- **Finding:** median of 11 runs of the search engine on its own, without the window.
- **Memory:** resident memory (RSS), 2 seconds after the list appears.
- The folders had been read before, so the system had them in cache. A first read from disk was not measured, and there is no comparison with other file managers.

Repeat it with the scripts in [`scripts/benchmark`](https://github.com/Amariless/Waypoint-Explorer-source/tree/main/scripts/benchmark).

</details>

<details>
<summary><b>What's new in 1.1</b></summary>
<br>

**Much lighter (1.1.1)**

- A folder with 600 photos uses 340 MB of memory at peak when you open it, down from 3.2 GB. Scrolling through them: 0.5 GB, down from 21 GB.
- A folder with 100,000 files opens in 0.35 s instead of 0.75 s.
- When you are not using it, the app stays asleep.
- Phone photos show the right way up.

**Your files are safer**

- Moving, pasting or deleting inside a compressed file can no longer delete or overwrite other files by mistake.
- When moving between drives, the original is removed only if the copy arrived complete.
- If something fails or you cancel it halfway, you can undo what was already done.
- Removing duplicates can no longer leave you without any copy.
- Folders with tens of thousands of files can now be compressed, extracted and deleted.

**It looks better**

- Menus and lists highlight a single row: the one you are about to choose.
- Text that was unreadable or cut off is fixed, also on small or scaled screens.
- *Open with* lists apps in order, without repeats, with a star on the default one.

</details>

## Download

<div align="center">

| Your system | File to download | How to install |
|:---|:---|:---|
| **Any Linux** with glibc 2.35 or newer (Ubuntu 22.04, Debian 12, Mint 21, Fedora, openSUSE, Arch and newer) | [`Waypoint-Explorer-x86_64.AppImage`](https://github.com/Amariless/Waypoint-Explorer/releases/latest/download/Waypoint-Explorer-x86_64.AppImage) | Make it executable (`chmod +x`) and open it. GTK comes inside. It updates itself. |
| **Debian 13, Ubuntu 24.04, Mint 22** or newer | `waypoint-explorer_1.1.1_amd64.deb` from the [latest release](https://github.com/Amariless/Waypoint-Explorer/releases/latest) | `sudo apt install ./waypoint-explorer_1.1.1_amd64.deb` |
| **Fedora 40, openSUSE Tumbleweed** or newer | `waypoint-explorer-1.1.1-1.x86_64.rpm` from the [latest release](https://github.com/Amariless/Waypoint-Explorer/releases/latest) | `sudo dnf install ./waypoint-explorer-1.1.1-1.x86_64.rpm` or `sudo zypper install --allow-unsigned-rpm ./waypoint-explorer-1.1.1-1.x86_64.rpm` |
| **Install for your user only**, no password (needs GTK 4.12) | [`waypoint-explorer-linux-x86_64.tar.gz`](https://github.com/Amariless/Waypoint-Explorer/releases/latest/download/waypoint-explorer-linux-x86_64.tar.gz) | Extract it and run `./instalar.sh`. `./desinstalar.sh` removes it. |

</div>

Not sure? Take the **AppImage**.

**Tested:** version 1.1.1 was installed and opened on Ubuntu 24.04 and Debian 13 (`.deb`), Fedora 44 and openSUSE Tumbleweed (`.rpm`), and Ubuntu 22.04, Debian 13, Fedora 44 and openSUSE Tumbleweed (AppImage). Version 1.0.0 was also tested on Linux Mint 22.3, Ubuntu 26.04, Fedora 45 and Manjaro.

**Updates:** when there is a new version, Waypoint shows a notice with an *Install and restart* button. Turn the check off in *Preferences → System*, look by hand from the same place, or run `waypoint-explorer --update`.

There is no Windows or macOS version.

<details>
<summary><b>Optional programs for extra features</b></summary>
<br>

Some features use other programs. If one is missing, that feature does not show up.

| Program | Used for |
|---|---|
| `p7zip` | Opening and editing archives |
| `ffmpeg`, `ffmpegthumbnailer` | Video thumbnails and unusual formats |
| `imagemagick`, `librsvg`, `libavif` | Thumbnails for PSD, RAW, SVG and AVIF |
| `exiv2`, `poppler` | Photo and PDF details |

</details>

## Languages

<div align="center">
<table>
<tr>
<td align="center"><img src="docs/languages/en.png" width="40" alt="American English"><br><sub>English</sub></td>
<td align="center"><img src="docs/languages/es.png" width="40" alt="Spanish"><br><sub>Español</sub></td>
<td align="center"><img src="docs/languages/pt.png" width="40" alt="Brazilian Portuguese"><br><sub>Português</sub></td>
<td align="center"><img src="docs/languages/fr.png" width="40" alt="French"><br><sub>Français</sub></td>
<td align="center"><img src="docs/languages/de.png" width="40" alt="German"><br><sub>Deutsch</sub></td>
</tr>
</table>
</div>

## Feedback

Found a bug, have an idea or want to say something? Each button opens a short form.

<p align="center">
  <a href="https://github.com/Amariless/Waypoint-Explorer/issues/new?template=bug.yml"><img src="https://img.shields.io/badge/Report_a_bug-1f8ad2?style=for-the-badge" alt="Report a bug"></a>
  <a href="https://github.com/Amariless/Waypoint-Explorer/issues/new?template=idea.yml"><img src="https://img.shields.io/badge/Suggest_an_idea-1f8ad2?style=for-the-badge" alt="Suggest an idea"></a>
  <a href="https://github.com/Amariless/Waypoint-Explorer/issues/new?template=comment.yml"><img src="https://img.shields.io/badge/Leave_a_comment-1f8ad2?style=for-the-badge" alt="Leave a comment"></a>
</p>

## Open source

The code is in **[Amariless/Waypoint-Explorer-source](https://github.com/Amariless/Waypoint-Explorer-source)**, under the MIT license: you can use it, change it and share it. If you fork it or reuse part of it, keep the copyright notice and give visible credit to *Waypoint Explorer by Amariless*, with a link to this page. Third-party parts (GTK and other libraries, the Archivo font, the fallback icons, and Papirus, which is downloaded separately under GPL-3.0) are listed in [`CREDITOS.md`](https://github.com/Amariless/Waypoint-Explorer-source/blob/main/CREDITOS.md).

## More apps

<div align="center">
<table>
<tr>
<td align="center" width="20%"><a href="https://github.com/Amariless/Sonora"><img src="docs/apps/sonora.png" width="56" alt=""><br><b>Sonora</b></a><br><sub>Music player</sub></td>
<td align="center" width="20%"><a href="https://github.com/Amariless/Atelier"><img src="docs/apps/atelier.png" width="56" alt=""><br><b>Atelier</b></a><br><sub>Creative toolbox</sub></td>
<td align="center" width="20%"><a href="https://github.com/Amariless/atelier-mobile-releases"><img src="docs/apps/atelier-mobile.png" width="56" alt=""><br><b>Atelier Mobile</b></a><br><sub>Toolbox for Android</sub></td>
<td align="center" width="20%"><a href="https://github.com/Amariless/Socialite"><img src="docs/apps/socialite.png" width="56" alt=""><br><b>Socialite</b></a><br><sub>All your chats</sub></td>
<td align="center" width="20%"><a href="https://github.com/Amariless/Onyx"><img src="docs/apps/onyx.png" width="56" alt=""><br><b>Onyx</b></a><br><sub>Notes in Markdown</sub></td>
</tr>
<tr>
<td align="center" width="20%"><a href="https://github.com/Amariless/Emojify"><img src="docs/apps/emojify.png" width="56" alt=""><br><b>Emojify</b></a><br><sub>Emoji picker</sub></td>
<td align="center" width="20%"><a href="https://github.com/Amariless/Linux-Store"><img src="docs/apps/linux-store.png" width="56" alt=""><br><b>Linux Store</b></a><br><sub>App store for Linux</sub></td>
<td align="center" width="20%"><a href="https://github.com/Amariless/Inkling"><img src="docs/apps/inkling.png" width="56" alt=""><br><b>Inkling</b></a><br><sub>Tabbed notepad</sub></td>
<td align="center" width="20%"><a href="https://github.com/Amariless/Kalky"><img src="docs/apps/kalky.png" width="56" alt=""><br><b>Kalky</b></a><br><sub>Calculator</sub></td>
<td align="center" width="20%"><a href="https://github.com/Amariless/Dial-Settings"><img src="docs/apps/dial-settings.png" width="56" alt=""><br><b>Dial Settings</b></a><br><sub>Settings for KDE Plasma</sub></td>
</tr>
</table>
</div>
