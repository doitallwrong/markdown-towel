# Markdown Towel

<p align="center"><img src="assets/markdown-towel-badge.svg" alt="Markdown Towel badge: an astronaut with a towel reading a Markdown book" width="280"></p>

<p align="center">
  <img src="assets/badges/version.svg" alt="Version">
  <a href="https://github.com/doitwrong/AAOL"><img src="assets/badges/license.svg" alt="License AAOL"></a>
  <img src="assets/badges/size.svg" alt="Size of the single file">
  <img src="assets/badges/offline.svg" alt="No internet needed">
  <img src="assets/badges/browsers.svg" alt="Browsers: Chrome and Edge">
</p>

*Always know where your Markdown is.*

Markdown Towel is a Markdown reader that runs in your browser from one HTML file. It reads a folder of `.md` files on your computer, shows them in a clean layout, and never changes them.

It is for people who read and review documentation folders, MkDocs sites and notes. Your bookmarks, notes and checkboxes are saved apart from your files.

**Version**: 0.42.1 · [Quick guide](QUICKSTART.md) · [Reference](REFERENCE.md)

## Getting started

1. Open [Latest release](https://github.com/doitwrong/markdown-towel/releases/latest) and, under **Assets**, click `markdown-towel-<version>.html` to download it.
2. Move the file to a folder of yours, for example `C:\Tools\markdown-towel\` (Linux: `~/Tools/markdown-towel/`), and rename it `index.html`. A fixed name with no version keeps a desktop icon working when you replace the file with a newer version; the examples below use it.
3. Double click it: it opens in Chrome or Edge. No installation, no server and no internet connection are needed.
4. Click "Open folder" (or drop a folder on the window) and choose a folder with your Markdown files. The browser asks whether the page may see the files: allow it.

Result: the files of the folder are in the tree on the left. Next time, the last folder reopens by itself.

Each folder you open is a **workspace**: it keeps its own notes and bookmarks, and its name is in the menu at the top left.

## Download

Most people need only the file of step 1. Every file:

| Where | File | When to use it |
|---|---|---|
| The file list of this repository | `index.html` (about 6 MB) | The latest version: open it and use the download button of GitHub |
| [Releases](https://github.com/doitwrong/markdown-towel/releases), under **Assets** of a version | `markdown-towel-<version>.html` (about 6 MB) | The same file with the version in its name; every published version stays there |
| [Releases](https://github.com/doitwrong/markdown-towel/releases), under **Assets** | `markdown-towel-<version>-no-mermaid.html` (about 4 MB) | A smaller file: Mermaid diagrams are shown as their source text |
| [Releases](https://github.com/doitwrong/markdown-towel/releases), under **Assets** | `viewer-schema-<version>.json`, `theme-schema-<version>.json` | Only to check a `.mdviewer/viewer.yml` or `theme.yml` with a JSON Schema tool (see the [Reference](REFERENCE.md)) |

No GitHub account is needed. GitHub shows the sha256 of each file next to it, and a published version never goes away. More: [Reference, "Download details"](REFERENCE.md#download-details).

## Open it in a window of its own

You want Markdown Towel like a desktop program: its own window with no address bar and no tabs, and an icon to start it.

1. Open your `index.html` (step 2 above) in Chrome or Edge.
2. Click the app's **More** button (⋮ at the top right of the page, inside the app: not the browser's own menu; its tooltip says "More") > **Desktop icon**.
3. Check the system and the browser (they are chosen for you), then click **Copy the command**.
4. Paste the command and press Enter:
   - Windows: press the Start key, type `powershell`, press Enter, paste with `Ctrl+V`.
   - Linux: open a terminal (Ubuntu: `Ctrl+Alt+T`), paste with `Ctrl+Shift+V`.

Result: on Windows the **Markdown Towel** icon is on the desktop and in the Start menu; on Linux it is in the applications menu. It opens the app in a window with only a title bar, with your last folder.

- PowerShell blocked on your PC? The window also shows a line to make the icon by hand: see the Quick guide below.
- Tick **Always open this folder** before copying to make the icon open the folder you have open now.
- Move or rename the file later: make the icon again.
- Tried on Windows with Chrome and Edge, and on Linux (Ubuntu) with Chrome. On macOS the window gives a command too, but it was not tried yet.

By hand, and to open a given page or heading: [Quick guide, "Open it in a window of its own"](QUICKSTART.md#open-it-in-a-window-of-its-own).

## Link to a page

You want to come back to a heading later, or send it to a colleague who has the same folder.

1. Open the page and hover the heading.
2. Click the third button next to it, "Copy link to heading".
3. Copy the address from the address bar, or press `Ctrl+D` to keep it as a bookmark. It names the folder (`workspace=`), the page (`file=`) and ends with `#heading`.

Result: opening that address opens the same folder, page and heading. If a normal browser tab already has that folder open, the page opens there.

- The button also puts a Markdown link `[Heading](/path.md#heading)` in the clipboard: paste it into another `.md` file of the same folder.
- In an app window there is no address bar: see [Quick guide, "Link to a page"](QUICKSTART.md#link-to-a-page).

## What it can do

| Group | In one line | Where to read more |
|---|---|---|
| Reading | Markdown with tables, footnotes, alerts, formulas, code colours, Mermaid diagrams, a front matter card, dates coloured by age | [Quick guide](QUICKSTART.md), [Reference: Reading](REFERENCE.md#reading) |
| Getting around | File tree, tabs, back / forward, page index, minimap, `Ctrl+K` quick open | [Quick guide](QUICKSTART.md#open-a-folder-and-get-around), [Reference](REFERENCE.md#finding-your-way-in-a-folder) |
| Folder overview and MkDocs | A generated index of a folder, a table of front matter keys, the `nav` of a `mkdocs.yml` as the tree | [Quick guide](QUICKSTART.md#read-a-mkdocs-site-or-a-big-folder), [Reference](REFERENCE.md#folder-overview-property-index-and-site-menu) |
| Search | In the open file (`Ctrl+F`) or in every file (`Ctrl+Shift+F`), with "Did you mean" | [Quick guide](QUICKSTART.md#find-something), [Reference: Search](REFERENCE.md#search) |
| Notes and bookmarks | Bookmarks on headings, coloured notes on text and images, saved checkboxes | [Quick guide](QUICKSTART.md#add-notes-and-bookmarks), [Reference](REFERENCE.md#notes-and-bookmarks) |
| Export and print | Print / PDF, one self-contained HTML file, notes as Markdown or JSON | [Quick guide](QUICKSTART.md#print-or-export-a-page), [Reference](REFERENCE.md#export-and-print) |
| Your data | Saved in `.mdviewer/` inside the folder, with backups and live updates | [Quick guide](QUICKSTART.md#where-your-notes-are-kept), [Reference: Your data](REFERENCE.md#your-data) |
| Look | Light / dark, reading themes, width and line spacing, focus mode, Italian and English | [Quick guide](QUICKSTART.md#make-reading-comfortable), [Reference](REFERENCE.md#look-and-accessibility) |
| For projects and programs | Address parameters, `glossary.yml`, `viewer.yml`, `theme.yml`, notes as JSON | [Reference](REFERENCE.md#for-projects-and-programs) |
| Keyboard | Every shortcut, by place | [Reference: Keyboard shortcuts](REFERENCE.md#keyboard-shortcuts) |

## Browser Compatibility

| Browser | Support |
|---|---|
| Chrome 86+ | Supported |
| Edge 86+ | Supported |
| Firefox, Safari | Not supported: they cannot open a folder (no `showDirectoryPicker`) |

Change detection by `FileSystemObserver` needs Chrome 129+; older versions poll.

## Changelog

See [CHANGELOG.md](CHANGELOG.md).

## License

Licensed under the [Against All Odds License (AAOL)](LICENSE), a permissive, MIT-style license (<https://github.com/doitwrong/AAOL>).  
If anything can go wrong, it will. Simply: Don't Panic.

The libraries inside the app keep their own licenses (`licenses/`).
