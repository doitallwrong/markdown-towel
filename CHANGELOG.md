# Changelog

Markdown Towel. Only the published versions are listed. Each one sums up everything since the previous published version.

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
