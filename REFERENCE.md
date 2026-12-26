# Markdown Towel: reference

Every feature, shortcut and file format of Markdown Towel 0.42.2. For the most common tasks step by step see the [Quick guide](QUICKSTART.md); the front page is the [README](README.md).

## Contents

- [Download details](#download-details)
- [Features](#features)
  - [Reading](#reading)
  - [Finding your way in a folder](#finding-your-way-in-a-folder)
  - [Search](#search)
  - [Notes and bookmarks](#notes-and-bookmarks)
  - [Export and print](#export-and-print)
  - [Your data](#your-data)
  - [Look and accessibility](#look-and-accessibility)
- [Keyboard shortcuts](#keyboard-shortcuts)
- [For projects and programs](#for-projects-and-programs)
  - [Launching from another program (address parameters)](#launching-from-another-program-address-parameters)
  - [Contract (what other programs can rely on)](#contract-what-other-programs-can-rely-on)
  - [Glossary hints](#glossary-hints)
  - [viewer.yml (settings written by the project)](#vieweryml-settings-written-by-the-project)
  - [theme.yml (a theme written by the project)](#themeyml-a-theme-written-by-the-project)
  - [Notes as JSON (for scripts)](#notes-as-json-for-scripts)
  - [One file to give to other people](#one-file-to-give-to-other-people)

## Download details

The table of the files is in the [README](README.md#download).

- The files of a release are not in the file list of the repository: open [Releases](https://github.com/doitwrong/markdown-towel/releases) (on the right of the repository page), choose a version and open **Assets** at the bottom of it.
- The newest is always at [Latest release](https://github.com/doitwrong/markdown-towel/releases/latest). No GitHub account is needed. GitHub shows the sha256 of each file next to it.
- The branch `main` holds only the latest published version, as one commit. Each version keeps its own commit under its tag `vX.Y.Z` and its release with the files and the notes, so a version you pinned (and its sha256) never goes away.

## Features

Each group below says what it is for, lists the features in a table, and puts the longer details in blocks you can open.

### Reading

What a document looks like, and what the viewer adds to it.

| Feature | What it does | How |
|---|---|---|
| Markdown | Headings, tables, lists, images, links, footnotes and GitHub alerts | `[^1]`, `> [!NOTE]` |
| MkDocs attributes | `{ #id .class }` after a heading, link or image is not shown; the heading takes the id | Write it after the heading |
| Math (KaTeX) | Formulas; only clear ones (prices like 5$ and 10$ stay text) | `$...$` and `$$...$$` |
| Syntax highlighting | Colors code, with a copy button (highlight.js) | Copy button on the block |
| Mermaid diagrams | Drawn from `mermaid` code blocks, colored by the theme | See "Mermaid diagrams" below |
| Front matter card | The leading `---` block is shown as a card with the title, status, dates and keys | See "Front matter card" below |
| Date colors | ISO dates are colored by age (RAL traffic signal colors) | Hover a date for a "time ago" tooltip |
| Version numbers | Highlighted only when clearly a version | `v1.2.3`, "version 1.2.3", `pkg@1.2.3`, `1.2.3-beta` |
| Glossary hints | A definition hint on the first use of each term | A `glossary.yml` in the folder (see "Glossary hints") |
| Link preview | A small summary of the page a link leads to | Hover or focus a link to another page |
| Path links | A file path in the text opens that file or folder | Click, or `Enter`; see "Link preview and path links" below |
| Code and text files | Line numbers (not copied, not searched) and an HTML preview in a sandboxed frame | `file.js#L12` links; "Show all files" |
| Image viewer | Click to zoom or fit, "open original", previous / next image, SVG at full width | Click an image |
| Image labels | Internet images (blocked by the policy) and missing images become a grey label with the name | Automatic |
| Local images | Relative paths, spaces (`%20`) and lazy loading; no request before the path is resolved | Automatic |
| Wide tables | An "Enlarge" button opens a table full window, header fixed, scrolling both ways | Button next to the table, or `Ctrl+K` "Enlarge table" |
| Page index | Color-coded levels, current section highlighted, filter box, H1-H6 buttons | "Contents" view of the right column above 1400 px, else the TOC tab |
| Sticky heading | The current H1 > H2 > H3 trail stays above the text | Automatic |
| Heading buttons | Bookmark, copy section as Markdown, copy link | Buttons next to a heading |
| Progress bar | Shows the reading percentage | Click to jump |
| Minimap | A miniature of the document with a viewport box; a light canvas version for very long documents | Right column, "Map" view |
| Right column | A switch "Map" / "Contents" above the minimap; "Contents" is the page index (it moves there from the left TOC tab above 1400 px); the choice is saved | The arrow closes the whole column |
| Split view | Source on the left, document on the right, synchronized scroll | Toolbar button |
| Presentation mode | Full screen slides split by `---` lines (or by h2 headings) | Toolbar button |

<details>
<summary>Mermaid diagrams</summary>

- **Loading**: the library is loaded on first use. A diagram is drawn when it comes near the screen, so a long page opens at once. The others are drawn one at a time as you scroll. A diagram already drawn is reused when the page is opened again.
- **Print and export**: Print, Export HTML and the presentation draw all diagrams first. The browser's own print menu does not: use `Ctrl+P` of the app.
- **Colors**: diagrams are colored by the theme. A theme switch recolors them with no redraw. Only a diagram that sets its own `themeVariables` is drawn again. A diagram that chooses a `theme` is shown as its author made it.
- **Copy and export**: a "Copy MD" button, and export as SVG, PNG, WebP or JPG with the colors on screen.
- **Enlarge**: the "Enlarge" button (or a double click) opens the diagram full window. Zoom with the wheel, a pinch, or `+` `-` `0` `1`, and pan by dragging. The keys are in "Keyboard shortcuts".

</details>

<details>
<summary>Front matter card</summary>

- The leading `---` block is removed from the text and shown as a card.
- The card shows the title, a status pill (draft, review, approved, retired), the description, the dates with their age color, the "Last modified" date of the file, and the other keys.
- A retired page has a notice with a link to the page that replaces it (`replaced_by`).
- A project can choose which key is the status and which is the review date: see "viewer.yml (settings written by the project)".

</details>

<details>
<summary>Link preview and path links</summary>

- **Link preview**: hover a link to another Markdown page of the folder (after a short pause), or reach it with the keyboard. A small summary shows the title, the description, and the status and date with its age color, like the tooltips of MkDocs Material. `Esc` closes it.
- **Path links**: a file path written in a page as text or inline code opens that file or folder with a click or `Enter`, when it exists in the opened folder. Examples: `scripts/tool.py`, `../guide/x.md`, `docs/ai/`.
- A path link has a dotted underline. A bare file name is linked only inside code, and only when it is unique. `Ctrl`+click opens a permanent tab.

</details>

### Finding your way in a folder

Open a folder, move around it, and find the page you want.

#### Opening a folder

| Feature | What it does | How |
|---|---|---|
| Open folder | Reads a folder of Markdown files (File System Access API: Chrome, Edge) | "Open folder" button, drag and drop of a folder, or the "Open folder" quick-open command |
| Start page | Shows an "Open folder" button on first run; the last folder reopens by itself | Automatic |
| Reconnect banner | Asks for access again when the browser has dropped the permission | One click on the banner |
| Reading over HTTP | When the app is served by a web server, files are read with `fetch` instead of folder handles | Serve the app and the folder |
| "Back to" notice | After opening another folder, one click returns to the previous one for 12 seconds | Click the notice |

#### The file tree

| Feature | What it does | How |
|---|---|---|
| Colored tree | Folders are colored by depth; only folders with Markdown files are shown; `.git`, `node_modules`, `.svn`, `.hg`, `__pycache__` and `.mdviewer` are skipped | Automatic |
| Lazy tree | The rows of a closed folder are built when it is first opened, so a redraw stays fast with thousands of files | Automatic |
| Name filter | Fuzzy filter of file names | "Search files..." box above the tree |
| Sorting | By name or by date, ascending or descending | Tree toolbar |
| Folders first | You want the subfolders above the files: on (the default) every level shows its folders first, then its files; off shows the files first. Folders follow the sort direction (A-Z or Z-A, by name), and the folder overview lists its subfolders in the same order. The choice stays in this browser, for every tab | Tree toolbar, button next to the sort buttons, or `Ctrl+K`, then `>` "Tree: folders before files" (Folders view only, not in the Site menu view) |
| Expand / collapse all | Opens or closes every folder | First button of the tree bar |
| Show all files | Also lists JSON, HTML, CSS, images and code files (off by default) | Tree toolbar |
| Hidden files | Shows names that start with a dot | Tree toolbar toggle |
| Hover details | Modified date (colored by age) and size | Hover a file row |
| Per-file badges | Number of bookmarks, notes and checked boxes on the file row | Automatic |
| Copy path / view source | Copy the file path, or see its source | Buttons on the file row |
| Refresh | Scans the folder again. The app also checks by itself: with Chrome's folder watcher new files show at once; in a folder opened from disk without it, the top folder is still checked every minute, but a new file in a subfolder not looked at recently can take up to 10 minutes | Refresh button |
| Keyboard | Move in the tree and jump to a name | Arrows, `Home`, `End`, `Enter`, letters |
| Hide retired pages | Hides pages whose status says they are retired | Tree toolbar switch; see "Hide retired pages" below |

<details>
<summary>Hide retired pages</summary>

- A switch in the tree toolbar, or `Ctrl+K` then `>` "Hide retired pages". It is off by default.
- A page is retired when its front matter `status` is `deprecated`, `superseded`, `archived`, `obsolete` or `retired`.
- Retired pages leave the tree, the site menu, the search, quick open, the folder overview and the property index.
- A line "N retired pages hidden" with a "Show" button says how many are hidden.
- The open page stays open.
- The page heads are read only while the switch is on.
- The choice is remembered per workspace, in this browser only.

</details>

#### Tabs and navigation

| Feature | What it does | How |
|---|---|---|
| File tabs | VS Code style (preview, permanent, pinned), up to 10 | Drag to reorder |
| Tab overflow menu | Wheel scroll, a counter, "Close others", "Close all" | Tab bar |
| Pinned and recent files | A pin icon list, and a clock-icon dropdown with the last 10 opened files and the last updated pages (Markdown only) | Pin icon, clock icon |
| Navigation history | Back and forward, up to 20 entries | `Alt+Left` / `Alt+Right` |
| Breadcrumb | The file path with clickable folders, a file type badge and the version found in the text | Click a folder |
| File details | Lines, words, headings, links, images, tables, diagrams, checkboxes, image sizes and one reading time | Automatic |
| Quick open | Files by name, `#` headings of the open document, `>` commands (print, export, themes, panels, views, settings; some only when they apply) | `Ctrl+K` |
| Heading links | Copies a Markdown link to any heading; an address with `?file=path#heading` opens there; the address always names the open file | Link button on a heading |
| Anchor links | A link to an anchor inside the document scrolls to the heading | Click the link |
| Folder titles and edit link | A folder shows the title of its `index.md` / `README.md`; "Edit online" opens the edit page of the file when `viewer.yml` or `mkdocs.yml` gives an address | More menu, or `Ctrl+K` |
| Linked from (only from `Ctrl+K`) | The pages of the folder that link to the open page (Markdown links and paths written in the text), most links first; a row opens the page. The pages are read only when you ask, the first time about 1 second for 3000 pages | `Ctrl+K`, then `>` "Linked from…" |
| Copy page as Markdown | Copies the source of the open page, with or without its front matter | `Ctrl+K`, then `>` "Copy page as Markdown" or "Copy page as Markdown without front matter" |
| Copy web link | Copies the address of the page in the published site | `Ctrl+K`, then `>` "Copy web link" (only when `viewer.yml` has `view`) |
| Report a problem | Opens the project's issue form for the open page | More menu, or `Ctrl+K` (only when `viewer.yml` has `issue`) |
| Changed since your last visit | A small dot in the link colour on the tree row and the overview row of a page whose date (the date of the file, or of `dates.from` in `viewer.yml`; never a front matter date) is newer than the last time you opened it in this browser; opening the page takes it away. Pages you never opened get no dot. The tree shows it once the date of the page is known (`dates.from`, a hover, an overview) | Automatic |

#### Folder overview, property index and site menu

| Feature | What it does | How |
|---|---|---|
| Folder overview | A generated index of a folder, in a tab | Small button on a folder row, `Shift+Enter`, or `Ctrl+K` `>` "Folder overview" |
| Property index | A table of the pages of a folder by the keys of their front matter | "Property view" button in an overview, or `Ctrl+K` `>` "Property index" |
| Site menu | Shows the `nav` of a `mkdocs.yml` as the tree | Switch above the tree, when the folder has a `mkdocs.yml` |

<details>
<summary>Folder overview</summary>

- A small button on every folder row (or `Shift+Enter`, or `Ctrl+K` `>` "Folder overview") opens a generated index of the folder in a tab.
- The page shows a breadcrumb, the subfolders, and every page with its title, description, status, date (colored by age) and the number of notes and bookmarks.
- The title and the description come from the front matter, or from the page itself.
- A `README.md` or `index.md` of the folder is shown as its page.

</details>

<details>
<summary>Property index</summary>

- It is like the tags page of MkDocs Material, but for any front matter key.
- Open it with the "Property view" button in the header of a folder overview (that folder), or with `Ctrl+K` `>` "Property index" (the whole folder).
- Columns: the most frequent keys (lists like `tags: [a, b]` or `- a` lines are read), title, folder and date (colored by age). Column widths are fixed.
- Active notes and bookmarks show as small badges after the title.
- Headers are sortable. Filter chips work as OR inside a key and AND across keys, with "(none)" for pages without the key.
- "Group by" accepts any key. The search box ignores accents.
- Columns, group and sort are remembered per folder, in this browser only.

</details>

<details>
<summary>Site menu (mkdocs.yml)</summary>

- With a `mkdocs.yml` at the root of the folder, a switch above the tree shows either the folders or the site menu.
- The site menu is the `nav` with its titles and sections.
- Pages that are not in `nav` are in a closed group "Not in the menu".
- Pages left out by `exclude_docs` are dimmed in the folders view.
- Missing files and external links are marked.
- The choice is remembered per workspace, in this browser.

</details>

### Search

Find a word in the open file, or in every file of the folder.

| Feature | What it does | How |
|---|---|---|
| In-file search | Highlights, an X/Y counter, previous / next; also in code files | `Ctrl+F` |
| Global search | Results by file with previews; several words in the same paragraph, quotes for a phrase, accents and simple plurals ignored; code files too when "Show all files" is on (up to 2 MB) | `Ctrl+Shift+F` |
| Partial results | When no paragraph has every word, the best ones come first and the missing words are shown | Automatic |
| Did you mean | Suggests a fix for a typing mistake | Automatic |
| Word completion | Completes the word you type | `Right` at the end of the text |
| Recent searches | The last 10, this browser only | Search box |
| Section title | The section title is shown next to each result | Automatic |
| Heading filter | Filters the page index (no case, no accents); sections follow the reading; keyboard tree, h1-h6, bookmark and note marks, reading progress | Filter box of the page index (right column above 1400 px, TOC tab below) |

### Notes and bookmarks

Mark what matters while you read. Your files are never changed: notes are saved apart (see "Your data").

| Feature | What it does | How |
|---|---|---|
| Bookmarks | On headings, grouped by file, with a short note and 6 colors (slate, coral, amber, rose, lavender, sky) | Bookmark button on a heading |
| Text notes | Select text and add a note with one of 10 RAL colors, a quick phrase or free text; the text is highlighted and the block gets an icon | Select text, then "Add note" |
| Image notes | A note on an image | Image viewer |
| Presets and custom colors | Up to 20 quick phrases and 10 custom colors for notes | Gear of the Notes panel |
| Interactive checkboxes | `- [ ]` lists and tables with boxes, with saved state and a "Checkbox" tab per section; fast on documents with thousands of boxes | Click a box |
| Undo | After deleting notes or bookmarks, "Undo" for 12 seconds | Click "Undo" |
| Clipboard history | The last 50 copies; combine with a separator, copy all, export as `.txt` or `.md` | `Ctrl+Shift+H` |
| Copy selection | A bar to copy selected text | Select text |

### Export and print

Take a document, or your notes, out of the app.

| Feature | What it does | How |
|---|---|---|
| Print / Save as PDF | Only the open document, always on white paper | `Ctrl+P` |
| Export HTML | The open document as one self-contained `.html` file (images, diagrams and formulas inside, light theme, no script) | More menu |
| Include my notes | Adds your notes and bookmarks to the print and to the HTML export (off by default, remembered) | More menu choice |
| Export notes | Copies the notes of the open file to the clipboard as Markdown | Notes panel |
| Consolidated export | Bookmarks, notes and checkboxes as one `.md`, or as `.json` for scripts (see "Notes as JSON (for scripts)") | Workspace menu "Export notes...", format choice in the dialog; or `>` "Export notes (JSON)" |
| Workspace export / import | A `.json` with bookmarks, notes, checkboxes, pins, pinned tabs, colors and preferences; import keeps the newer item, "Overwrite" replaces | Workspace menu |
| Export all folders | A backup to keep; the app does not import it | Saved data panel |

### Your data

Your notes live in `.mdviewer/` inside the folder, never in your Markdown files.

| Feature | What it does | How |
|---|---|---|
| Saved in the folder | With write permission, annotations are saved in `.mdviewer/data.json` inside the opened folder (and in the browser) | Automatic |
| Workspaces | One per folder, with separate data | Workspace menu: save, rename (double click), switch, link, unlink, archive, delete |
| Moved or renamed files | Notes, bookmarks, checkboxes and pins follow the file (notice, dialog, link, undo; never automatic) | Notice, then dialog |
| Storage Inspector | Shows what is saved, and lets you clean or restore it | "Saved data", More menu |
| Live updates | The open document is redrawn when its file changes on disk | Automatic |
| Works offline | No internet needed: libraries and fonts are inside the file; a strict Content Security Policy allows no external site; the text is cleaned with DOMPurify | The release files hold everything in one HTML file to give to other people |

<details>
<summary>How your data is kept safe</summary>

- With write permission, annotations are saved in `.mdviewer/data.json` inside the opened folder (and in the browser).
- The Saved-data panel nudges you to enable file saving when data lives only in the browser.
- Changes made in other tabs or on other ports are merged, not overwritten.
- An unreadable `data.json` is copied aside before anything is written.
- The last 5 copies are kept in `.mdviewer/backups/`. Restore one from the Storage Inspector.
- Changes not yet written are kept and merged at the next opening.
- A message tells you when the browser storage is full.
- Ids and colors read from saved data or an import are checked.

</details>

<details>
<summary>Storage Inspector ("Saved data", More menu)</summary>

- A usage meter, and 9 categories with a per-file breakdown.
- Orphan detection, delete by key or by category, and "Clean orphans" (it offers to relink first).
- IndexedDB handles.
- A backend indicator ("Storage: File" or "Storage: localStorage"), Export / Import, and previous copies with "Restore".

</details>

<details>
<summary>Live updates</summary>

- The open document is redrawn when its file changes on disk, keeping the scroll position.
- New, removed and renamed files appear in the tree at once. A deleted open file closes at the second scan without it.
- Change detection uses the best method available: `FileSystemObserver` (Chrome 129+), SSE, polling of the open file (3 s), or HTTP HEAD polling (when served by a web server).

</details>

### Look and accessibility

Make the reading comfortable.

| Feature | What it does | How |
|---|---|---|
| Dark / light theme | Follows the system at first; WCAG contrast for small text | Theme button |
| Reading themes | Light and dark variants of the page colors | Menu next to the theme button, or `Ctrl+K` "Theme: ..."; see "Reading themes" below |
| Reading settings | Text width, line spacing, Sans / Serif, line breaks (Standard like GitHub and MkDocs, or "as written") | Format size button |
| Focus mode | Shows only the document | `Alt+Z` |
| Font size | 4 sizes (XS/S/M/L) | `Ctrl+=` / `Ctrl+-` |
| Languages | Italian and English, the whole interface including tooltips | More menu > language |
| Accessibility | ARIA roles and labels, focus kept inside dialogs, screen reader announcements, custom dialogs instead of `alert` / `confirm` | Automatic |
| Menus | They close by themselves | `Esc`, click outside, mouse leave |
| Narrow layout | Below 768 px: a menu button, a sidebar panel, swipe to change file | Automatic |
| Panels | Collapsible sidebar and minimap, resizable sidebar, back-to-top button | Drag the sidebar edge |
| Loading guard | A progress bar with a RAL gradient, a skeleton animation and a "Stop" button while a folder loads | Automatic |

<details>
<summary>Reading themes</summary>

- A menu next to the light/dark button (and the `Ctrl+K` command "Theme: ...") lists the themes grouped by base.
- Light: Standard, Paper, Silk, Pearl, Ink. Dark: Standard, Night.
- Standard is the plain light or dark theme, and what a new page starts with.
- Print and Export HTML stay on the standard light theme.
- A project can add its own theme with `.mdviewer/theme.yml` ("Project theme: <name>" in the same menu): see "theme.yml" under "For projects and programs".

</details>

## Keyboard shortcuts

### Global

| Shortcut | Action |
|---|---|
| `Ctrl+K` | Quick open: files, `#` headings, `>` commands |
| `Ctrl+F` | Search in the open file |
| `Ctrl+Shift+F` | Search in all files |
| `Esc` | Close one level at a time: reading popover, search or dialog, focus mode, menus, presentation, clipboard panel |
| `Alt+Left` / `Alt+Right` | Back / forward |
| `Alt+PageDown` / `Alt+PageUp` | Next / previous file tab (`Ctrl+Tab` where the browser allows) |
| `Ctrl+\` | Pin / unpin the active tab |
| `Ctrl+=` or `Ctrl++` / `Ctrl+-` | Larger / smaller text |
| `Ctrl+P` | Print / Save as PDF of the open document |
| `Alt+Z` | Focus mode |
| `Ctrl+Shift+H` | Clipboard history |
| `Tab` | Stays inside an open dialog |

### File tree

| Shortcut | Action |
|---|---|
| Arrows, `Home`, `End`, `Enter`, letters | Move in the tree, open a folder or file, jump to a name |
| `Shift+Enter` on a folder | Folder overview (`Ctrl+Shift+Enter`: permanent tab) |
| `Left` / `Right` | Folders / Site menu switch (with a `mkdocs.yml`) |

### Page index

| Shortcut | Action |
|---|---|
| `Up` / `Down`, `Home`, `End`, `Enter`, `Right`, `Left` | Contents: move, go to the heading, open / close a section |

### Quick open

| Shortcut | Action |
|---|---|
| `Up`, `Down`, `PageUp`, `PageDown`, `Enter`, `Ctrl+Enter` | Choose, open, open in a permanent tab |

### Search

| Shortcut | Action |
|---|---|
| `Enter` / `Shift+Enter` | Next / previous match (search box) |
| `Up` / `Down` / `Enter` | Choose and open a result (search in all files) |
| `Right` at the end of the text | Take the first word completion (search in all files) |

### Image viewer

| Shortcut | Action |
|---|---|
| `Left` / `Right` | Previous / next image |

### Diagram viewer

| Shortcut | Action |
|---|---|
| Double click on a diagram | Open the diagram full window |
| `+`, `-`, `0`, `1`, arrows, wheel | Full-window diagram: zoom, fit, 100%, pan (`Esc` closes) |

### Presentation

| Shortcut | Action |
|---|---|
| `Right`, `Space`, `Enter` / `Left` / `Esc` | Next / previous / exit |

## For projects and programs

For people who write the folders the viewer reads, and for programs that start it.

### Launching from another program (address parameters)

`index.html?workspace=<workspace>&file=<path>#<heading>`

The first parameter follows `?`, the others are joined with `&`, and `#<heading>` comes last. A desktop shortcut step by step is in the [Quick guide](QUICKSTART.md#open-it-in-a-window-of-its-own).

| Parameter | Value | What it does |
|---|---|---|
| `workspace` | The registry key, or the folder name, the display name or the `id` of `.mdviewer/config.json` of a linked workspace. Case does not matter; it must match exactly one workspace | Opens that workspace (see the next table when it does not match) |
| `file` | Path inside the folder | Opens that file. A file that is not there: a notice "File not found" |
| `#<heading>` | Slug of the heading or its `{#id}` | Opens the file at that heading |
| `newtab=1` | `1` | Always keeps the new tab, for example to compare two pages (see "Same tab" below). The parameter leaves the address once read |
| `window=app` | `app` | The page is an app window (see "App window" below). The window keeps its kind when reloaded; the parameter leaves the address once read |

When `workspace` does not match exactly one workspace:

| Case | What happens |
|---|---|
| No match, and a `file` is asked | Nothing else is opened. The page shows a start screen ("Folder not found in this browser", button "Open folder") and keeps the request; once any folder is chosen the page and the heading open in it (also a folder with another name). That name is then remembered for the chosen folder in this browser (up to 10 names per folder; a name already used by another workspace is never taken), so the next address with it opens that folder directly |
| Several matches (two folders with the same name), or no `file` | The last used workspace opens; `file` and the heading are kept when there are any, and a notice says so |
| No linked workspace (or one whose folder was never saved) and no `file` | Nothing can open: the notice says "Workspace X not found and no folder to open: choose a folder" |

**Same tab.**

- When another Markdown Towel tab of the same browser already has that workspace open, the new page hands the request to it (the most recently used one) and closes itself.
- That tab opens the file and heading like a link (Back returns to the page it showed), with a short notice "Opened by another program: <file>".
- A tab with a dialog, an open note, a folder loading or a presentation does not take it. Then, or when the browser does not let the page close itself, the new tab opens as before.
- Add `newtab=1` (`index.html?workspace=<workspace>&file=<path>&newtab=1`) to always keep the new tab.

**App window.**

- Add `window=app` when the page is opened as an app window, for example `chrome --app="file:///.../index.html?workspace=<workspace>&file=<path>&window=app"`.
- A new launch with `window=app` then opens its own window, in front; the app window that already had that workspace open saves and closes (it stays while it has a dialog, an open note, a folder loading or a presentation). A normal tab takes only launches without `window=app`.
- A normal tab takes only launches without it.
- An app window has only a title bar: no address bar, no tabs. A right click on the title bar has "Open browser window" (`Ctrl+T`), which shows the page in a normal browser window with its address.

**Starting the browser.**

- Launch the browser directly with the address (`chrome.exe "<address>"`), or from a Windows shortcut: both keep `?`, `&` and `#`. On Windows `start` and Python's `webbrowser` lose `?` and `#` of a `file://` address.
- A Windows shortcut typed by hand holds at most 259 characters. A longer line: use More > Desktop icon, or keep only `window=app` and open the folder from the app.

**Desktop icon (More menu > Desktop icon, or `Ctrl+K` > "Desktop icon").** The window builds a command for the system and browser chosen; steps are in the [Quick guide](QUICKSTART.md#open-it-in-a-window-of-its-own).

| System | What the command writes | Where it looks for the chosen browser |
|---|---|---|
| Windows (PowerShell 5.1 or later) | `Markdown Towel.lnk` on the desktop and in the Start menu, target the browser, arguments `--app="<address>"` | `Program Files`, `Program Files (x86)` and your `AppData\Local`, in the browser's own folder (`Google\Chrome\Application`, `Microsoft\Edge\Application`); then the path registered in Windows, only when it is in that same folder |
| Linux | `~/.local/share/applications/markdown-towel.desktop` (checked with `desktop-file-validate` when installed) | The commands of that browser (`google-chrome-stable` or `google-chrome`; `microsoft-edge-stable` or `microsoft-edge`; `chromium` or `chromium-browser`), then a Flatpak install |
| macOS (not tried yet) | `~/Applications/Markdown Towel.app` (a small script that runs `open -na "<browser>" --args --app=<address>`) | Google Chrome or Microsoft Edge |

- The address in the icon is the page address with `window=app`, plus `workspace=<key>` when "Always open this folder" is ticked (the key the browser gave the open folder; it opens that folder in this browser only). Every character outside letters, digits and `- . _ ~ / :` is written as `%XX`, so a folder name with `'`, `"`, `$`, `&`, `%` or spaces cannot break the command.
- At most 900 characters of address; a longer one is refused with a message. The Windows icon carries the address in the shortcut's arguments; a line typed by hand in **New** > **Shortcut** holds at most 259 characters (the Target field), so the window offers that line only when it fits.
- Only `file://`, `http://` and `https://` pages. A page served by a web server can also be installed from the browser menu.
- Running the command again replaces the icon. To remove it, delete the file listed above.

**Stability, release files, version.**

- This address contract (`workspace`, `file`, `#heading`, `newtab`, `window`) is stable: future versions keep it working. A change would be listed in `CHANGELOG.md` under a version with a higher major or minor number, and the old form would still be accepted next to the new one.
- Release files: every [GitHub release](https://github.com/doitwrong/markdown-towel/releases) has four files with fixed names, `markdown-towel-<version>.html`, `markdown-towel-<version>-no-mermaid.html`, `viewer-schema-<version>.json` and `theme-schema-<version>.json`. A program downloads them with no login from `https://github.com/doitwrong/markdown-towel/releases/download/v<version>/<file>` (example: `curl -LO https://github.com/doitwrong/markdown-towel/releases/download/v0.42.2/markdown-towel-0.42.2.html`), or with `gh release download v0.42.2 --repo doitwrong/markdown-towel --pattern "markdown-towel-0.42.2.html"`. A program can keep a hash (`sha256sum`) of the file it tested: the file of a release never changes.
- Reading the version without opening the page: the `<head>` has `<meta name="markdown-towel-version" content="X.Y.Z">`. Example: `grep -o 'markdown-towel-version" content="[^"]*"' markdown-towel-<version>.html`. Inside the page it is `APP_CONFIG.VERSION`.

### Contract (what other programs can rely on)

These interfaces are stable. A change that breaks one is listed in `CHANGELOG.md` under a version with a higher minor (before 1.0) or major number, and the old form stays accepted next to the new one for at least one minor version.

| Interface | Where it is described | Version mark |
|---|---|---|
| Address parameters `workspace`, `file`, `#heading`, `newtab`, `window` | "Launching from another program" | none: only additions |
| Version of a file without running it | `<meta name="markdown-towel-version" content="X.Y.Z">` in `<head>` | the app version |
| Release files and their names | "Launching from another program" | tag `vX.Y.Z` |
| `.mdviewer/viewer.yml` | "viewer.yml" | `version: 1` |
| JSON Schema of `viewer.yml` | release file `viewer-schema-<version>.json` | the app version |
| `.mdviewer/theme.yml` | "theme.yml" | none: new names are only additions |
| JSON Schema of `theme.yml` | release file `theme-schema-<version>.json` | the app version |
| Dates file of `dates.from` | "viewer.yml", `dates.from` | the `viewer.yml` version |
| Notes as JSON | "Notes as JSON (for scripts)" | `format` + `version` (2) |

- **Checking a `viewer.yml`**: download the schema of the version you use and validate the YAML read as JSON, for example `python -c "import json,sys,yaml,jsonschema; jsonschema.validate(yaml.safe_load(open(sys.argv[1])), json.load(open(sys.argv[2])))" .mdviewer/viewer.yml viewer-schema-0.42.2.json`. The schema refuses keys this version does not know (a typo); the viewer itself ignores them.
- **Checking a `theme.yml`**: the same, with `theme-schema-<version>.json`. The schema refuses names and values the viewer would leave out.
- **New keys** of `viewer.yml` are optional and change nothing until a project writes them; the "Project settings" switch turns all of them off.

### Glossary hints

A `glossary.yml` in the opened folder shows a definition on the first use of each term in the page you read: a dotted underline, and a small popover on mouse hover or keyboard focus (`Esc` closes it). Nothing to switch on: the file is found when the folder opens (and read again when it changes).

```yaml
terms:
  - term: ADR
    definition: Architecture decision record. A page that keeps one decision, in at most 40 words.
    aliases: [architecture decision record]   # optional: other names of the same thing
    page: guide/adr.md#how-to                 # optional: relative to the folder of the glossary file
```

- **Which file**: with a `mkdocs.yml` at the root, `<docs_dir>/glossary.yml` (default `docs/glossary.yml`); without one, `docs/glossary.yml`, then `glossary.yml` at the root.
- **Matching**: the term and each alias are matched exactly as written, plus the same with a capital first letter (`artifact` also matches `Artifact`). Whole words only (`ADR-x`, `xADR` do not match), the longest name first, any white space between the words of a name. Only the first use of each entry on a page is marked.
- **No plural rule** unless `viewer.yml` sets `glossary.plural_s: true` (see "viewer.yml"): by default a trailing `s` is NOT matched (`artifacts` is not marked when only `artifact` is in the glossary). Write the other forms (plurals, Italian or irregular ones) as `aliases`.
- **Not marked**: headings, links, code, formulas, diagrams, the front matter card, buttons. A term split by other markup (a word in bold in the middle of it) is not found.
- **`page`** opens the page like a link inside the folder (with its `#anchor`) from the "Open page" link of the popover or with `Enter` on the focused term; a scheme (`https:`), `//`, a leading `/` or `..` out of the folder is ignored.
- Export HTML, print, slides and the minimap show plain text: the hints stay in the app.

### viewer.yml (settings written by the project)

A project can tell the viewer how to show its folder in `.mdviewer/viewer.yml`, a YAML file it keeps in its own repository. The viewer only READS this file, it never writes or changes it (the `.gitignore` the viewer writes in `.mdviewer/` lists only `data.json`, `backups/` and `local.json`, so `viewer.yml` can be committed). Every key is optional.

```yaml
version: 1
folders:                        # titles and descriptions of folders, from a registry the project already has
  from: docs/categories.yml
  base: docs
  list: categories
  tree_titles: true             # the file tree shows folder titles instead of names
dates:
  reviewed: last_reviewed
  interval_by: type
  interval_months: {runbook: 6, howto: 12, adr: never}
  from: .mdviewer/dates.json                  # last modified date of each page, written by a project tool
  overdue_notice: true                        # a line at the top of a page whose review is overdue
status:
  key: status
  retired: [deprecated, superseded]
  notice: [wip, review]                       # a line at the top of draft pages and pages under review
edit_url: https://github.com/org/repo/edit/main/docs/{path}
edit:
  exclude: [generated/]                     # no "Edit online" for these pages
  map: {glossary.md: glossary.yml}            # the file to edit instead of the page
issue:                                        # "Report a problem" (More menu and Ctrl+K)
  url: https://github.com/org/repo/issues/new?template=outdated.yml&file_path={file}
  exclude: [generated/]                       # default: the pages of edit.exclude
feedback:                                     # "Was this page helpful?" under the page
  url: https://github.com/org/repo/issues/new?template=page-feedback.yml&answer={answer}&file_path={file}
view:                                         # Ctrl+K "Copy web link": the page in the published site
  url: https://org.github.io/repo/{page}
glossary:
  plural_s: true                              # a term also matches with a trailing s
properties:
  columns: [type, status, owner]
files:
  exclude: [archive/, site/, node_modules/]   # .gitignore syntax
  use_gitignore: true                         # also the patterns of the .gitignore at the root of the opened folder
nav:                                          # the Site menu when there is no mkdocs.yml (or nav: {from: .mdviewer/nav.yml})
  - Home: index.md
  - Guide:
    - guide/index.md
    - guide/start.md
  - Status: /status.local.md                  # leading /: from the opened folder
nav_base: docs                                # default: docs when that folder exists, else the opened folder
```

- **`version`**: the format version, `1` (default). A higher number shows a notice; the keys this viewer knows are still read.
- **`folders`**: a registry of folder titles and descriptions. `from` (required for a registry): a YAML file in the opened folder (relative path: no scheme, no leading `/`, no `..`). `list`: the key of the list in that file (default: the file itself is the list). Each item has an id (`key`, default `id`: a folder name or a relative path), a `title` and a `description` (the names of those two keys can be changed the same way, default `title` / `description`) and a list of subfolders (`children`, default `children`). `base`: the folder the ids are inside (default the opened folder). At most 5000 folders; a title is cut at 200 characters, a description at 500.
- **`folders.tree_titles`** (`true` or `false`, default `false`): with `true` the Folders view of the file tree shows each folder's title instead of its name: the registry title first, else the title of the folder's `index.md` (or `README.md`: front matter `title` or its first level-1 heading), the same title the overview and its path line show. It needs no registry (`folders:` with only `tree_titles: true` uses the index pages). A folder with no title keeps its name; the real name stays in the row tooltip ("Folder: name"), the tree name filter finds a folder by its title and by its name, and the order by name is still the folder NAME. Titles of index pages appear as soon as their first lines are read. The Site menu view is not affected (its sections already show titles).
- **`dates`**: `reviewed` is the front matter key of the review date (default none; `last_reviewed` when intervals are given). It comes first among the dates of the overview, the property index and the front matter card. `interval_months`: one number of months for every page, or a map from the value of the `interval_by` key (default `type`) to months (`never` = no review needed). A review date is then coloured by the share of its interval gone: under 25% green, under 50% yellow, under 100% orange, then red. Every other date keeps the fixed ages (7 days, 30 days, 6 months).
- **`status`**: `key` is the front matter key of the status (default `status`): the pill of the card, the retired notice, the overview and "Hide retired pages" read it. `wip`, `review`, `approved`, `retired`: lists of the project's own values for those colour groups (checked before the built-in values, which still apply).
- **`edit_url`**: an `http(s)` address of the page to edit a file online. `{path}` is the path under `docs_dir` of `mkdocs.yml` (the whole path when there is no `mkdocs.yml`; a page outside `docs_dir` then has no link), `{file}` the path from the opened folder; with neither, the path under `docs_dir` is added at the end. Without `edit_url`, `edit_uri` of `mkdocs.yml` is used (absolute, or relative to `repo_url`). The link shows as "Edit online" in the More menu and as a `Ctrl+K` command, only for a Markdown page that has an address; it opens a new browser tab.
- **`dates.from`**: the path of a JSON file in the opened folder (same rules as `folders.from`) with the last modified date of each page, for projects whose files are all rewritten by a checkout (the date on disk is then the day of the checkout): `{"docs/x.md": "2026-12-20", "docs/y.md": "2026-12-19T23:30:00Z"}`. The keys are paths from the opened folder (as in `file=`; a leading `./` or `/` and backslashes are tolerated, a path that leaves the folder is left out), the values an ISO date or date-time (a date alone is that day in the local time zone; it must exist in the calendar: `2026-02-31` is left out). A project tool writes the file (for example from `git log`); the viewer only reads it, again when it changes. It gives the "Last modified" date of the front matter card, the date of a page in the overview and the property index, the summary of a link, the date on hover in the file tree and the document statistics, and it is the date used by "sort by date" and by the recent files list. A page the file does not list keeps its date on disk, labelled "File date" instead of "Modified". A file that is not a JSON object, bigger than 5 MB, or missing is ignored (one notice); a value that is not a date is left out, and a file none of whose entries names a page of the opened folder gives the same notice. Default: none, the date on disk.
- **`properties.columns`**: the columns the property index shows first, in that order (only the keys the pages have; the others stay in the Columns menu).
- **`glossary.plural_s`** (`true` or `false`, default `false`): with `true` a glossary name (term or alias) that ends in a letter also matches with a trailing `s`: `artifact` finds `artifacts`, `Artifacts` at the start of a sentence too. Same rules as the glossary: first use of each entry only, whole words, no letter, digit, `_` or `-` before or after; a name written in the glossary (or an alias) always wins over the plural of another entry. Other plural forms are written as aliases.
- **`edit`**: `exclude`: a list of patterns (or one pattern) in `.gitignore` syntax, relative to the opened folder: a page that matches has no "Edit online" (menu item and `Ctrl+K`), whatever gives the address (`edit_url` or `mkdocs.yml`). `map`: page path -> the file to edit online instead, for pages that are generated from another file (`glossary.md: glossary.yml`). The key is the path of the page from the opened folder, or under `docs_dir` of `mkdocs.yml`; the value is relative to the same base as `{path}` in `edit_url` (under `docs_dir`, or from the opened folder without a `mkdocs.yml`), and `{file}` gets the same file. Default: every Markdown page has its link, from itself.
- **`dates.overdue_notice`** (`true` or `false`, default `false`): with `true` a page whose review date (`dates.reviewed`) plus its interval (`dates.interval_months`) is in the past shows a line at the top, in the front matter card: "Review overdue since 2026-07-15". The interval counts calendar months (15 January + 6 months = 15 July), and from that day the review date is red too. Pages whose interval is `never`, that have no review date, or that get no interval (no `interval_months`, or an `interval_by` value the map does not list and no single number) show nothing.
- **`status.notice`**: one status group or a list of them (`wip`, `review`, `approved`, `retired`, `other`): a page whose status is in a listed group shows a line at the top, in the front matter card: "Draft page." (`wip`), "Page under review." (`review`), "Approved page." (`approved`), "Page status: <value>" (`other`). A retired page already shows "Retired page." and gets no second line. Upper or lower case and repeats do not matter. The built-in values of each group (a project adds its own with the `status` keys above): `wip` draft, bozza, wip; `review` review, in-review, revisione; `approved` approved, published, stable, active, current, final; `retired` deprecated, superseded, archived, obsolete, retired; `other` any other value.
- **`issue`**: `url` is an `http(s)` address to report a problem with the open page, with the same `{path}` and `{file}` as `edit_url` (`{file}` is the path from the opened folder, so it is the path in the repository when you open the repository's root folder; every placeholder is percent-encoded, so a space or `&` in a path is safe); with neither, the address is used as written (so a query such as `?template=x.yml` stays as it is). It shows as "Report a problem" in the More menu and as the `Ctrl+K` command "Report a problem with the page", only for a Markdown page that has an address, and opens a new browser tab. `exclude`: pages with no such link, as `edit.exclude`; when `issue` has no `exclude`, the pages of `edit.exclude` have none either. `edit.map` applies too. Example: on GitHub, `.../issues/new?template=outdated.yml&file_path={file}` opens the issue form with its field `file_path` already filled in (the parameter name is the `id` of the field in the form).
- **`feedback`**: `url` is an `http(s)` address with the same placeholders as `issue` plus `{answer}` (`yes` or `no`). A line "Was this page helpful?" with Yes and No buttons shows under every Markdown page that has an address; it works with or without `issue`, and leaves out the same pages as `issue` (its `exclude`, else `edit.exclude`; it has no `exclude` of its own). A button opens the address in a new tab, with `{answer}` filled in. On GitHub, use a form template with fields whose `id` are the parameter names, as in the example (a `labels=` parameter is applied only for people who can triage the repository, and only to labels that exist). The line is not part of the page: it is not printed, exported or searched. Nothing is counted or sent by the viewer itself.
- **`view`**: `url` is the `http(s)` address of the page in the published site. `Ctrl+K` "Copy web link" copies it, so a link pasted in a chat works for people who do not have the viewer. Placeholders: `{page}` = the page in a site built by MkDocs with its default directory addresses (the path under `docs_dir` of `mkdocs.yml`, or from the opened folder without one: `guide/start.md` -> `guide/start/`, `guide/index.md` and `guide/README.md` -> `guide/`, the home page -> nothing; a site built with `use_directory_urls: false` is not covered), `{path}` / `{file}` as in `edit_url`; with none, the path under `docs_dir` is added at the end (an address that shows the `.md` file, for example `https://github.com/org/repo/blob/main/docs/`). Only for a Markdown page; `edit.exclude` and `edit.map` do not apply. Without `view` the command is not listed; "Copy page as Markdown" works without it.
- **`files`**: files and folders the viewer leaves out of the opened folder. By default nothing is left out. `exclude`: a list of patterns (or one pattern) in `.gitignore` syntax, relative to the opened folder: `name/` for a folder at any depth, `/name/` for the folder at the root, `"*.tmp"`, `docs/*.log`, `"**/old/**"`, `"!keep.md"` to take a name back (in YAML a pattern that starts with `*`, `!`, `&`, `[`, `{` or `#` must be in quotes); the last pattern that matches decides, and a folder that matches leaves out everything in it (at most 500 patterns). `use_gitignore` (`true` or `false`, default `false`): with `true` the lines of the `.gitignore` at the ROOT of the opened folder (that file only, up to 1 MB; `.gitignore` files in subfolders are not read) are applied too, before `exclude`, so `exclude` has the last word. An excluded folder is not even read, and an excluded file is as if it did not exist: it is not in the file tree, the counts, the search, `Ctrl+K`, the overview, the property index, the site menu or the links to a path, and an image in an excluded folder no longer shows in a page. The files the viewer reads as SOURCES are still read when excluded, so a project can hide them from readers: the glossary file (`glossary.yml`) and the `folders.from` registry. An excluded folder is never walked, so a glossary inside one is not found: exclude the file, not its folder. `.mdviewer/` is never affected. A change of `viewer.yml` or of the root `.gitignore` is seen at the next folder scan (the folder watcher, or within a minute). Turning the "Project settings" switch off shows the excluded files again.
- **`nav`**: the Site menu of the file tree for a folder with NO `mkdocs.yml` (a readable `mkdocs.yml` at the root of the opened folder always wins, and its `nav` is used as before). Inline, `nav` is a list in the format of the `nav` of `mkdocs.yml`: `- page.md`, `- Title: page.md`, `- Section: [ ... ]` (a section has no page of its own: put its index as the first entry, as in MkDocs), `- Title: https://...` for an external link. Or `nav: {from: .mdviewer/nav.yml}`: a YAML file in the opened folder (same rules as `folders.from`, up to 1 MB) that holds a `nav:` list in the same format, for a project script that writes the menu; it is read again when it changes. A page path is relative to `nav_base`; a path that starts with `/` is relative to the opened folder (`- Status: /status.local.md`), a normal page of the menu. A page that is not found shows as a missing entry, as with `mkdocs.yml`. With a `nav` the switch "Folders / Site menu" appears above the tree and everything works as with `mkdocs.yml`: sections, missing pages, external links, "Not in the menu" (the pages under `nav_base` the nav does not list), the name filter, page titles, keys, and the saved choice of the view. A `nav` that is not a list, a `from` that is missing or not a path inside the folder, or a file with no readable `nav:` list gives the notice and no menu.
- **`nav_base`**: the folder the page paths of `nav` are inside, like `docs_dir` of `mkdocs.yml` (`.` = the opened folder). Default: `docs` when the opened folder has a `docs` folder, else the opened folder.

Without the file the general rules apply:

- A folder shows the title of its `index.md` (else `README.md`), from the front matter `title` or its first level-1 heading. This is used in the folder overview, its path and the automatic site menu. A path line such as `[Home](../index.md) > AI` under the heading is not taken as the description.
- Dates are coloured by age.
- The built-in status groups and default columns apply.
- The edit link comes from `mkdocs.yml`.

A value that cannot be used (a wrong type, an address that is not `http(s)`, a path out of the folder, unreadable YAML) is left out and the rest of the file applies. One notice per version of the file names the keys. The file and its registry are read when the folder opens and again when they change. The front matter card also shows the date of the file ("Last modified") next to the dates the page writes.

**Project settings switch.** When the open folder has a `viewer.yml` or a `theme.yml`, the More menu shows "Project settings" (a check button, on by default) and `Ctrl+K` lists "Turn project settings off / on". Off, the folder is shown as if it had no `viewer.yml` and no `theme.yml` (your own theme shows again instead of the project theme): no registry titles (the titles of the `index.md` pages still apply), dates by the fixed ages, the built-in status key and groups, the edit link of `mkdocs.yml` or none, no "Report a problem", "Was this page helpful?", "Copy web link" or notice lines, the default property columns, no files left out (`files`), no Site menu from `nav`, and no notice about values not used. The file is still read, so turning it on again is instant. The choice is kept per workspace in this browser only (not in `data.json`, not in the workspace export); a corner notice says the new state.

### theme.yml (a theme written by the project)

A project can give the viewer its own colours in `.mdviewer/theme.yml`. Like `viewer.yml` it is only READ, never written or changed, and it can be committed (the `.gitignore` the viewer writes in `.mdviewer/` does not list it).

```yaml
name: Acme Docs            # shown in the theme menu as "Project theme: Acme Docs" (at most 40 characters)
base: light               # light | dark (default light): the standard theme the colours are put over
colors:                   # CSS variable name WITHOUT the leading --; quote the values (an unquoted # starts a YAML comment)
  bg-primary: "#f7f7f5"
  text-primary: "#1a1a1a"
  link-color: "#0b4151"
  accent-color: "#2f6f62"
```

- **Names**: only a closed list is taken: page and panel backgrounds (`bg-primary`, `bg-secondary`, `bg-sidebar`, `bg-hover`, ...), text (`text-primary`, `text-secondary`, `text-heading-h1` ... `text-heading-h6`, ...), borders (`border-color`, ...), `link-color`, `accent-color`, the primary button (`btn-primary-bg`, `btn-primary-text`, ...), alert and badge colours, code backgrounds, and the 34 structure colours of diagrams (`mm-node-bg`, `mm-line`, ... and `bg-mermaid`). The full list is the JSON Schema `theme-schema-<version>.json` (a release file). Any other name is left out.
- **Values**: only `#rgb`, `#rrggbb`, `#rrggbbaa`, `rgb(r, g, b)` and `rgba(r, g, b, a)`. A name such as `red`, `url(...)`, `var(...)` or any other text is left out: the file can never put other CSS in the page.
- **What you do not give keeps the standard value of the base theme**, with one help: when you give `bg-primary` and not the other surfaces, the viewer derives them from it, a few percent of the way toward the text colour (yours, else the standard one; on a dark base that is toward light): `bg-secondary` 3%, `bg-sidebar` 4%, `bg-hover` 6%, `bg-active` 10%, `bg-active-hover` 13%, `bg-dropdown` 4%, `popover-bg` 3%, `code-bg` 3%, `code-inline-bg` 6%, the borders (`border-color` 15%, `border-light`, `border-lighter`, `border-table`, `border-code`, `border-mermaid`, `frontmatter-border`), and the table, tab, blockquote and front matter backgrounds follow `bg-secondary`. A colour you give always wins and nothing derived is written to your file. Without `bg-primary` nothing is derived.
- **Contrast**: a text colour you give (`text-*`, headings, `link-color`) that reads under 4.5 on the page background (and on `bg-secondary` / `bg-sidebar` when you give them) is dropped, and so is a background on which the standard `text-primary` you did not replace would not read, and a `btn-primary-text` that does not read on the button fill. One notice per version of the file lists what was left out. Also checked, with no notice: a derived surface gets a smaller share until the text you give reads on it, and a standard text colour you did not give (`text-muted`, `text-tertiary`, headings, the TOC levels, alerts, `link-color`) that would read under 4.5 on a surface you give or the viewer derives is replaced by the same colour moved toward the text colour, as little as it takes; when `btn-primary-bg` (or `accent-color` on a light base) is a fill the standard button label would not read on, the viewer picks white or black for it.
- **At the start**: the colours of the last valid file are remembered for this workspace in this browser (`projectThemeCache_<workspace>`, never in `data.json` or the workspace export), so the project theme is on screen from the first paint, before the folder is scanned; the next read of the file confirms or removes it.
- **Screen only**: the colours are a reading theme over the base, like Paper or Night. Print and Export HTML stay on the standard light theme. Diagrams follow the `mm-*` colours you give, the others keep the base theme's.
- **In the app**: the theme menu has "Project theme: Acme Docs" in the group of its base, and `Ctrl+K` the command with the same text, only while the file is valid and "Project settings" is on.
- **Which theme is shown**: in a workspace where the user has not chosen a theme yet, the project theme is the default. Any theme the user chooses (menu, `Ctrl+K`, the light/dark button) wins and is remembered for this workspace in this browser; choosing the project theme is remembered too. The project theme never changes the user's global reading theme or the base they saved: turning "Project settings" off, or opening a folder without the file, shows the user's own theme again, and so does the light/dark button (with the user's saved palette of the new base, if any).
- The file is read when the folder opens and again when it changes (at most 256 KB).

### Notes as JSON (for scripts)

The saved bookmarks, notes and checkboxes of the open folder as one JSON file, for a script (a list of the pages with notes, the notes lost after an edit, ...). Two ways: the consolidated export dialog (workspace menu "Export notes...": choose **Format: JSON**, the same "Include" choices apply) and the quick open command `>` "Export notes (JSON)" (all three kinds; listed only when something is saved). The file is `<workspace-or-folder>-notes.json`: UTF-8, 2 spaces, one newline at the end. It is not read back by the app (use the workspace export for a backup).

```json
{
  "format": "markdown-towel-notes",
  "version": 2,
  "app_version": "0.29.2",
  "exported_at": "2026-12-20T10:15:30.123Z",
  "workspace": { "id": "ws_docs_1a2b3c", "name": "Docs", "folder": "docs" },
  "notes": [
    { "id": "5f0c...", "file": "guide/setup.md", "heading": null, "selected_text": "run the installer", "comment": "check the path",
      "color": "yellow", "color_name": "Traffic Yellow (RAL 1023)", "type": "text-selection",
      "created_at": "2026-12-01T09:00:00.000Z", "updated_at": "2026-12-02T09:00:00.000Z", "state": "active" }
  ],
  "bookmarks": [
    { "id": "a1b2...", "file": "guide/setup.md", "type": "heading", "heading": "Install", "anchor_id": "install", "text": "Install",
      "note": "", "color": "amber", "color_name": "amber", "created_at": "2026-12-01T09:00:00.000Z", "updated_at": "2026-12-01T09:00:00.000Z", "state": "lost" }
  ],
  "checkboxes": [
    { "id": "9d8e...", "file": "guide/todo.md", "kind": "task", "heading": "Before release", "text": "Run the tests", "checked": true, "state": "active" }
  ]
}
```

The names are English and never translated. `version` is 2; it changes only when a field is removed or changes meaning, or the format is renamed (a new field does not change it: ignore the ones you do not know).

- Top level: `format` (always `markdown-towel-notes`), `version`, `app_version` (`APP_CONFIG.VERSION` of the app that wrote the file), `exported_at` (ISO 8601, UTC), `workspace` with `id` (the workspace id of the app), `name` (display name) and `folder` (name of the opened folder); each is `null` when it does not exist (a page opened without a workspace has no `id`).
- `notes`, `bookmarks`, `checkboxes` are arrays. A kind the dialog excluded is **absent** (no key); a kind that was included and has no item is `[]`. The array order is stable for diffs: `file` (compared by code unit, upper case before lower case), then the position in the file (notes), the creation time (bookmarks), the table, row and cell (checkboxes), then `id`. Image notes come before the text notes of the same file.
- `file` is the path relative to the opened folder, as the app stores it (`/` separators). `id` is a string.
- `state`: `"active"`, or `"lost"` when the heading, text or checkbox is no longer in the file (the lost ones are exported too, unlike the counts of the app). An image note is never lost.
- Notes: `selected_text` and `comment` as saved, `color` (id) and `color_name` (name of the colour, the id when it has none), `type` (`"text-selection"` or `"image"`), `created_at` and `updated_at` (ISO 8601, `null` if the item was saved without them). `heading` is always `null` in version 1: a note does not store the section it is in, and the export does not read the files to find it.
- Bookmarks: `type` (`"heading"` or `"selection"`), `heading` (the text of the heading for a heading bookmark, else `null`), `anchor_id`, `text` (the bookmarked text); `heading` and `text` are the text **as saved**: at most 100 characters, and a bookmark saved by an older version may end with an attribute list such as `{#id}` (the export does not strip it), `note` (the comment of the bookmark), `color`, `color_name`, `created_at`, `updated_at`.
- Checkboxes: `kind` (`"task"` for a `- [ ]` item, `"table"` for a checkbox in a table cell), `heading` (the section title saved with it, or `null`), `text` (the text of the item), `checked`. No timestamps.
- Not exported on purpose: the text hashes, the offsets in the file and the surrounding text the app uses to find a note again.

### One file to give to other people

Give the file `index.html` of this repository, or `markdown-towel-<version>.html` from the [Releases](https://github.com/doitwrong/markdown-towel/releases)
(about 6 MB, everything inside; `-no-mermaid` about 4 MB, diagrams shown as their source text; see "Download" in the [README](README.md#download)). Libraries,
fonts and their licenses are inside: the file works alone, opened from disk or from any web server.

There is no need for a copy in each repository: one copy of the app opens any folder, and only `.mdviewer/` (your notes) is written there.
