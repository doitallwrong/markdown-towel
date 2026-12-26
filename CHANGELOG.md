# Changelog

Markdown Towel. Only the published versions are listed. Each one sums up everything since the previous published version.

## [0.42.2] - 2026-12-26

### Changed
- A folder with several big pinned pages opens much faster: only the page on screen is drawn, the other pinned pages the first time you open them (5 big pages: about 6 seconds instead of 17).
- Clicking the desktop icon again while its window is already open: the new window opens in front and the old window of the same folder saves and closes, so one window is left. Before, nothing seemed to happen. The old window stays open while it has a dialog or a note open.

## [0.42.1] - 2026-12-26

### Fixed
- Resizing the window, the minimap column opening and a change of the font size no longer lose your place in a long page: the text you were reading stays at the top.
- The note window opens and closes at once on big pages (it took about a second).
- Changing the language is lighter, and the tree buttons change language also when no folder is open.

## [0.42.0] - 2026-12-26

### Changed
- Search in all files is much faster on big folders: on a folder of 5900 pages, searching a rare word again takes about 1.3 seconds instead of about 9. The first 80 files of the results show at once and the rest as you scroll or move with the arrows, and a line says how many files are read.
- "Recently updated" opens at once: it shows the dates it already knows and completes the list while it reads the others. It now lists pages only (Markdown files), no images or other files.
- The check the app runs by itself costs much less: file dates are kept, and only the dates on screen are read again.
- With Chrome's folder watcher, a file or folder added, removed or renamed makes the app read again only the folders that changed, and the full safety check runs every 30 minutes.
- Without Chrome's folder watcher (a folder opened from disk), the check of each minute looks at the top folder, the folders in use (open documents, folders open in the tree) and a tenth of the others. A new file at the top level still shows within a minute; a new or changed file in a folder not looked at recently can take up to 10 minutes. The refresh button checks everything at once, and a folder served over HTTP is still checked whole every minute.
- Loading and reopening a very big folder repeats less work, with the same result.
- KaTeX (formulas) updated to 0.19.2.

## [0.41.0] - 2026-12-26

### Added
- "Folders before files" in the tree toolbar and in `Ctrl+K`: at every level the subfolders come first, then the files. On by default; the choice stays in this browser and the other tabs follow it.

### Changed
- Opening or refreshing a big folder is faster: subfolders are read in parallel (about 3 times faster with hidden files shown).
- Folders follow the sort direction (A-Z or Z-A), also with "Folders before files" off; the folder overview and the property index list the subfolders in the same order as the tree.

## [0.40.0] - 2026-12-23

### Added
- "Linked from…" (`Ctrl+K`): the pages of the folder that link to the page you read, with their number of links. The pages are read only when you ask: about 1 second for 3000 pages the first time, then only the pages that changed.
- `Ctrl+K` "Copy page as Markdown" (also without the front matter).
- "Changed since your last visit": a small dot on the tree and overview rows of a page that changed after you last opened it in this browser. Opening the page removes it. Nothing leaves your browser.
- For projects, new optional keys of `.mdviewer/viewer.yml` (see the Reference, "viewer.yml"):
  - `issue: {url, exclude}`: "Report a problem" in the More menu and `Ctrl+K`, for example a GitHub issue form with the page path already filled in.
  - `view: {url}`: `Ctrl+K` "Copy web link", the address of the page in the published site (`{page}` for a MkDocs site).
  - `feedback: {url}`: "Was this page helpful?" with Yes and No under the page.
  - `dates.overdue_notice: true`: "Review overdue since …" at the top of a page whose review is overdue.
  - `status.notice: [wip, review]`: "Draft page." or "Page under review." at the top of those pages.
  The "Project settings" switch turns all of them off.

### Changed
- A review date turns red on the same day the review falls due (calendar months).

## [0.39.0] - 2026-12-23

### Added
- Desktop icon: More menu (the app's ⋮ button) > "Desktop icon", or `Ctrl+K` > "Desktop icon". The window gives you one command to paste in PowerShell (Windows) or a terminal (Linux): it makes a **Markdown Towel** icon that opens the app in a window of its own, with no address bar. Tick "Always open this folder" to make the icon open the folder you have open. On Windows the window also shows the line to make the icon by hand. Tried on Windows with Chrome and Edge and on Linux with Chrome; macOS has a command too, not tried yet. See the README, "Open it in a window of its own".

### Changed
- README, Quick guide and Reference explain the Desktop icon first; the shortcut made by hand stays as the alternative.

## [0.38.7] - 2026-12-22

### Changed
- The app starts in English. Once you choose a language (More menu > language), new folders and the start page open in that language too. Folders that already have a language keep it.

### Fixed
- GitHub alert titles (`> [!IMPORTANT]`, `> [!NOTE]` and the others) stay as on GitHub (Important, Note, Tip, Warning, Caution) in every language: in Italian they were translated.

## [0.38.6] - 2026-12-22

### Changed
- The README is short: getting started, download, how to open the app in a window of its own (a desktop icon), how to make a link to a page.
- New `QUICKSTART.md`: the most common tasks, step by step.
- New `REFERENCE.md`: every feature, all keyboard shortcuts, and what projects and programs can rely on (address parameters, `viewer.yml`, `theme.yml`, notes as JSON).
- The app is unchanged.

## [0.38.5] - 2026-12-22

### Changed
- The repository moved to `github.com/doitwrong/markdown-towel`. Tags, releases and their files did not change (same sha256), and the old `doitallwrong/markdown-towel` addresses redirect here. The `$id` of the two JSON Schemas uses the new address. The app itself is unchanged.

## [0.38.4] - 2026-12-22

### Changed
- README: the Download section says where each file is (the `index.html` of this repository, or Assets of a release) and which one to choose, with a link to the latest release; no GitHub account is needed. The app itself is unchanged.

## [0.38.3] - 2026-12-22

### Added
- Launch address: `window=app` marks a page opened as an app window (for example `chrome --app=<address>`). A new launch then reuses an app window that has the workspace open, or opens its own window, and never goes to a normal tab; a normal launch never goes to an app window. The parameter leaves the address once read.

## [0.38.2] - 2026-12-22

- Opening a big document is faster (a 1 MB page: about a sixth less time on the first opening, a quarter less when
  opened again); the page shown is the same.
- A language change with a folder open also changes the tooltips of the file tree toolbar.

## [0.38.1] - 2026-12-22

- Launch address: a `?workspace=` name that showed the start screen ("Folder not found in this browser") is
  remembered for the folder then chosen, so the next address with that name opens it directly.
- The name field shown after opening a new folder is no longer covered by the file row and the sidebar tabs.
- The language saved in `.mdviewer/data.json` is shown as soon as the folder opens (before, the page could switch
  language by itself at the next reload).
- Site menu built from `viewer.yml`: its tooltips and announcement name `viewer.yml` (or the `nav.from` file)
  instead of `mkdocs.yml`.

## [0.38.0] - 2026-12-22

- Site menu without MkDocs: `.mdviewer/viewer.yml` can give the menu itself, with `nav:` in the MkDocs format or
  `nav: {from: .mdviewer/nav.yml}`, a file a script of the project writes again whenever it wants (read again when
  it changes). `nav_base` sets the folder the paths start from (default `docs`); a path that starts with `/` starts
  from the opened folder. A `mkdocs.yml` at the root still wins.
- `folders.tree_titles: true` in `viewer.yml`: the Folders view of the file tree shows folder titles (registry, else
  the title of the folder's `index.md` / `README.md`) instead of names; the real name is in the tooltip, and the
  tree filter finds a folder by title or name.
- A `glossary.yml` hidden with `files.exclude` still works as the glossary.
- Text fields and drop-down lists have a border that can be seen in every theme.
- Minimap: the copy is laid out at the page width, so the box of the visible part keeps one height and a click or
  a drag lands where expected.
- A jump to a heading on a busy page, or right after entering focus mode, no longer lands past the heading.

## [0.37.0] - 2026-12-22

- Same tab: an address with `?workspace=` (opened by another program) no longer opens a new tab each time. When
  another Markdown Towel tab of this browser has that workspace open, that tab opens the file and heading itself
  (with a history entry and a notice "Opened by another program: <file>") and the new tab closes. A busy tab (a
  dialog, a note being written, a folder loading, a presentation) is left alone and the new tab opens as before.
  Add `&newtab=1` to always keep the new tab, for example to compare two pages.
- The search field of the file tree and the filter of the table of contents follow the chosen language; the
  separator options of the clipboard history are translated.
- The README says that every published version keeps its release and files.

## [0.36.1] - 2026-12-21

- Project theme (`theme.yml`): with only `bg-primary` given, the other surfaces and borders are derived from it, so
  the whole page follows; a colour the file gives always wins. The theme is no longer dropped by a change of
  language or by another tab, and no longer shows the wrong theme for a moment at start. Every release has the
  JSON Schema of `theme.yml` as `theme-schema-<version>.json`.
- A heading reached by an address `#heading`, a link, the table of contents or a bookmark now lands just under the
  toolbar and the sticky heading bar, and the bar names it.
- Front matter card: easier to read (small upper-case labels, values in the primary colour, unknown keys shown as
  words), sizes follow the reading font size.
- Layout: the top rows of the three columns line up; file tabs are folder tabs like the sidebar tabs; the
  open-tabs button is boxed like the toolbar; scroll bars are thin and show only on hover or while scrolling;
  the coloured strip at the left of the table of contents is gone; a heading shows a thin grey bar on hover.

## [0.36.0] - 2026-12-21

- New optional keys of `.mdviewer/viewer.yml`: `files.exclude` and `files.use_gitignore` (folders and files the
  viewer leaves out), `dates.from` (last modified date of each page from a JSON file written by the project, for
  folders whose files are all rewritten by a checkout), `glossary.plural_s` (a term also matches with a trailing `s`),
  `edit.exclude` and `edit.map` (no "Edit online" for some pages, or another file to edit).
- Every release has the JSON Schema of `viewer.yml` as `viewer-schema-<version>.json`, to check a project's file;
  the README lists the interfaces other programs can rely on ("Contract").
- An address `?workspace=X&file=...` for a folder this browser does not know shows a start screen with "Open folder"
  instead of opening another folder; the page asked opens in the folder chosen.
- An address or link with `#heading` lands on the heading on long pages too.
- Icons an author writes in a document (`<span class="material-icons">...</span>`) are drawn.
- Side panel tabs of equal width with the icon only; the document scroll bar starts under the file tab row.
- A new folder is registered at once with its name, with a callout to rename it.

## [0.35.0] - 2026-12-21

First public version.

- Open a folder of Markdown files in Chrome or Edge, from `index.html` or from one HTML file; no server, no internet.
- Reading: file tabs, page index and minimap in a right column, sticky heading bar, folder overview, property index
  of the front matter, MkDocs site menu (`mkdocs.yml`), glossary hints, path links, link previews, table and diagram
  viewers, five reading themes plus light and dark, reading width, line spacing and typeface, focus mode.
- Markdown: GitHub flavour, footnotes, alerts, KaTeX formulas, highlighted code, Mermaid diagrams (copy, download as
  SVG / PNG / WebP / JPG), MkDocs attribute lists, front matter card.
- Notes: bookmarks, text and image notes with colours, task and table checkboxes; saved in `.mdviewer/` of the folder
  and in the browser; export as Markdown or JSON, notes in print and in Export HTML.
- Project settings read from `.mdviewer/viewer.yml` (folder titles, review dates, status, edit link), with a switch to
  turn them off.
- Italian and English interface; user guide in Italian (`docs/GUIDA.md`) and English (`docs/GUIDE.md`).
- Released under the Against All Odds License (AAOL), a permissive MIT-style license.
