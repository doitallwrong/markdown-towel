# Markdown Towel: quick guide

Short answers to the things people do most, version 0.42.2. Each part is a situation, the steps, and what you get. Every option and detail is in the [Reference](REFERENCE.md); the front page is the [README](README.md).

## Contents

1. [Open a folder and get around](#open-a-folder-and-get-around)
2. [Find something](#find-something)
3. [Add notes and bookmarks](#add-notes-and-bookmarks)
4. [Open it in a window of its own](#open-it-in-a-window-of-its-own)
5. [Link to a page](#link-to-a-page)
6. [See what links here, share a page](#see-what-links-here-share-a-page)
7. [Print or export a page](#print-or-export-a-page)
8. [Make reading comfortable](#make-reading-comfortable)
9. [Where your notes are kept](#where-your-notes-are-kept)
10. [Read a MkDocs site or a big folder](#read-a-mkdocs-site-or-a-big-folder)

## Open a folder and get around

You have a folder of `.md` files and want to read it.

1. Open `index.html` in Chrome or Edge.
2. Click "Open folder", or drop the folder on the window. The browser asks for permission: allow it.
3. Click a file in the tree on the left. A click opens it in a preview tab, a double click keeps the tab.

Result: the page is shown; its headings are in the page index (the "Contents" view of the right column, or the "TOC" tab in a narrow window). The last folder reopens by itself next time.

| To… | Do this |
|---|---|
| Go back / forward | `Alt+Left` / `Alt+Right` |
| Move to the next / previous tab | `Alt+PageDown` / `Alt+PageUp` |
| Keep a tab open for good | `Ctrl+\`, or the pin icon |
| Filter the tree by name | Type in "Search files..." above the tree |
| See images, code and JSON too | "Show all files" in the tree toolbar |
| Have the files above the folders again | "Folders before files" in the tree toolbar (on by default: folders first) |

Why the permission: the app never changes your files; it writes only your notes, in `.mdviewer/` inside the folder.

## Find something

You know a file name, a heading or a word, but not where it is.

1. Press `Ctrl+K`.
2. Type part of a file name, or `#` and a word for a heading of the open page, or `>` for a command.
3. Choose with the arrows and press `Enter` (`Ctrl+Enter` opens a permanent tab).

Result: the file, heading or command opens.

To find a word in the text instead:

| Where | Keys | What you get |
|---|---|---|
| The open file | `Ctrl+F`, then `Enter` / `Shift+Enter` | Highlights and an X/Y counter |
| Every file of the folder | `Ctrl+Shift+F` | Results by file, with a preview and the section title |

Tips: several words find a paragraph with all of them; quotes find a phrase; accents and simple plurals do not matter.

## Add notes and bookmarks

You review a document and want to mark what matters. Your Markdown files are never changed.

1. **Bookmark**: hover a heading and click the bookmark button.
2. **Note**: select some text (at least 3 characters), click "Add note", type, choose a colour, then "Save" or `Ctrl+Enter`.
3. **Checkbox**: click a `- [ ]` box; its state is saved.

Result: the text stays highlighted, the block gets a mark, and the "Bookmarks", "Notes" and "Checkboxes" tabs list everything by file. A click there goes back to the place.

- A click on a highlight reopens the note to change or delete it.
- After a deletion, "Undo" is offered for 12 seconds.

## Open it in a window of its own

You want Markdown Towel like a desktop program: a window with only a title bar (no address bar, no tabs), started from an icon.

### With the Desktop icon window

1. Open the app in Chrome or Edge (on Linux Chromium works too; Firefox cannot make an app window), from the file you will keep. Give it a fixed name first, `index.html` as in the README: a name with the version in it makes an icon that always opens that version, and the window warns you about it.
2. Click the app's **More** button (⋮ at the top right of the page, inside the app: not the browser's own menu; its tooltip says "More") > **Desktop icon**. `Ctrl+K`, then `>` and "Desktop icon", opens it too.
3. Check **System** and **Browser**: they are chosen for you from the browser you are using.
4. Optional: tick **Always open this folder (name)** to make the icon open the folder you have open now.
5. Click **Copy the command** and follow the numbered steps the window shows for your system:

   | System | Where to paste | Result |
   |---|---|---|
   | Windows | PowerShell: Start key, type `powershell`, Enter, `Ctrl+V`, Enter | The **Markdown Towel** icon on the desktop and in the Start menu |
   | Linux | A terminal (Ubuntu: `Ctrl+Alt+T`), `Ctrl+Shift+V`, Enter | **Markdown Towel** in the applications menu |
   | macOS (not tried yet) | Terminal: `Cmd+Space`, type `Terminal`, Enter, `Cmd+V`, Enter | **Markdown Towel** in your Applications folder |

6. Double click the new icon.

Result: the app opens in a window of its own, with your last folder (or the folder you ticked). If you move or rename the file, make the icon again. Each double click opens a new window in front of the others; the app window that already had the same folder open saves and closes, so only one is left (it stays when it has a dialog or a note open).

Good to know:

- The command only writes the icon: on Windows a shortcut on the desktop and in the Start menu, on Linux one file in `~/.local/share/applications`, on macOS a small app in `~/Applications`. It changes nothing else.
- Tried on Windows 10 with Chrome and Edge (folders with spaces, accents, `'`, `&`, `%` in the name) and on Ubuntu with Chrome. On Ubuntu with Edge the icon is written right, but starting Edge from it was not tried.
- Linux with Chromium installed as a snap: the icon works only for a file inside your home folder, not in a hidden folder; the window tells you when it cannot.

### By hand on Windows

Use this when PowerShell is not allowed on your computer. Best: copy the line the Desktop icon window shows under "PowerShell does not work? Make the icon by hand": it has the real path of your browser and of your file, with spaces and other characters already written as `%XX`. The lines below are for the usual places; if your browser is elsewhere, right click its own shortcut > **Properties**: **Target** shows its path.

1. Right click on the desktop > **New** > **Shortcut**.
2. Paste one of these lines in "Type the location of the item":

   Chrome:

   ```text
   "C:\Program Files\Google\Chrome\Application\chrome.exe" --app="file:///C:/Tools/markdown-towel/index.html?window=app"
   ```

   Edge:

   ```text
   "C:\Program Files (x86)\Microsoft\Edge\Application\msedge.exe" --app="file:///C:/Tools/markdown-towel/index.html?window=app"
   ```

   Change only `C:/Tools/markdown-towel/index.html`: the folder and the name of your file, written with `/` (Explorer shows `\`). A space is written `%20`; with other special characters in the path, copy the line from the Desktop icon window instead.
3. Click **Next**, type a name (for example `Markdown Towel`), click **Finish**.
4. Double click the new icon.

Result: the app opens in a window of its own, with your last folder. With this line (no `workspace=`) each double click opens one more window.

### Open it straight in a folder or a page

Add parameters to the address inside the quotes. The first one follows `?`, the others are joined with `&`, and `#heading` is always last.

| You want… | Add to the address… |
|---|---|
| The app window | `window=app` |
| A given folder (workspace) | `workspace=handbook`: the folder name, or the name in the workspace menu at the top left |
| A given page | `file=docs/setup.md`: the path inside the folder |
| A given heading | `#install`: the part after `#` of a heading link (see "Link to a page") |
| Always a new window, even when one is open | `newtab=1` |

Example: the folder `handbook`, the page `docs/setup.md`, the heading `#install`. Change these three parts:

```text
"C:\Program Files\Google\Chrome\Application\chrome.exe" --app="file:///C:/Tools/markdown-towel/index.html?window=app&workspace=handbook&file=docs/setup.md#install"
```

Result: the app window opens that page at that heading. A second double click does not open another window: the app window that already has `handbook` open shows the page.

Good to know:

- The folder must have been opened once in this browser. If the name matches no folder, a start screen ("Folder not found in this browser", button "Open folder") keeps the request: choose the folder and the page opens.
- An app window takes only launches with `window=app`; a normal browser tab only launches without it. A launch is handed to a window that is already open only when it has `workspace=`.
- A shortcut typed by hand holds at most 259 characters (the limit of the Target field). The icon made by the Desktop icon window puts the address in the shortcut's arguments, which take up to 900 characters. If your hand-made line is longer, use the window, or keep only `window=app` and open the folder from the app.
- From a script or another program, start the browser itself with the address, or use a Windows shortcut: both keep `?`, `&` and `#`. A bare `start` and Python's `webbrowser` lose the `?` and `#` parts of a `file://` address.

## Link to a page

You want to come back to a heading later, or give it to someone who has the same folder.

1. Open the page and hover the heading.
2. Click the third button, "Copy link to heading".
3. Copy the address from the address bar, or press `Ctrl+D` to keep it as a bookmark.

Result: opening that address opens the same folder, page and heading. If a normal browser tab already has that folder open, the page opens in that tab (Back returns to the page it showed before).

Why step 2 first: the address always names the open page (`file=`), but only "Copy link to heading" adds the folder (`workspace=`) and the `#heading`. Without them the address opens the page in the last folder you used.

**From an app window** (no address bar):

1. Click "Copy link to heading" as above.
2. Right click on the title bar > **Open browser window** (`Ctrl+T`). The page opens in a normal browser window: copy the address there.
3. That address opens in a normal tab. To open it in the app window, add `&window=app` before the `#` and put it in a shortcut (see "Open it in a window of its own").

The button also puts a Markdown link like `[Install](/docs/setup.md#install)` in the clipboard. It is for another `.md` file of the same folder: a click on it in the app opens the page.

## See what links here, share a page

You want to know which pages point to the page you are reading, or to send the page to someone.

| You want… | Do this |
|---|---|
| The pages that link here | `Ctrl+K`, type `>linked`, `Enter`. The list shows each page with its number of links; `Enter` opens one, `Esc` closes. |
| The text of the page | `Ctrl+K`, `>copy page`, `Enter`: "Copy page as Markdown" (or "Copy page as Markdown without front matter"). |
| A link that works without the app | `Ctrl+K`, `>copy web`, `Enter`: "Copy web link". Listed only when the project set its site address in `viewer.yml` (`view`). |
| To report a mistake in the page | More menu (⋮) > "Report a problem", or `Ctrl+K`, `>report`. Shown only when the project set an issue address in `viewer.yml` (`issue`). |

Result: the list or the copied text is ready; a corner notice says what was copied. The first "Linked from" reads every page of the folder once (about 1 second for 3000 pages); later ones read only the pages that changed.

A small dot next to a page in the tree or in a folder overview means the page changed since you last opened it in this browser. Opening the page removes it. Pages you never opened have no dot. In the tree the dot can appear only after the app knows the date of the file (when you hover the row, or open the folder overview), unless the project lists its dates in `viewer.yml`.

## Print or export a page

You want a document on paper, as a PDF, or as a file to send.

1. Open the document.
2. Choose:

| You want… | Do this |
|---|---|
| Paper or PDF | `Ctrl+P` of the app; in the print window choose "Save as PDF" as the printer |
| One `.html` file anyone can open | More menu (three dots, top right) > "Export HTML" |
| Your notes in the print or the HTML | More menu > "Include my notes" (off by default, remembered) |
| Your notes as a file | Workspace menu > "Export notes...", format Markdown or JSON |

Result: the print is always on white paper; the HTML file holds images, diagrams and formulas, with no script.

Use the app's `Ctrl+P`, not the browser menu: only the app draws every diagram first.

## Make reading comfortable

You want other colours, a narrower text, or nothing around the document.

| You want… | Do this |
|---|---|
| Light or dark | The theme button at the top |
| Other page colours (Paper, Silk, Pearl, Ink, Night) | The palette button next to it, or `Ctrl+K` and `>` "Theme" |
| Width, line spacing, Sans / Serif, line breaks | The "Reading settings" button next to the "A" buttons |
| Larger / smaller text | `Ctrl+=` / `Ctrl+-` |
| Only the document | `Alt+Z` (focus mode); `Esc` leaves |
| Italian or English (it starts in English; the choice is kept for new folders too) | More menu > language |

Result: the choice is saved and applies at the next start.

## Where your notes are kept

You want to know where bookmarks and notes live, and how to take them to another computer.

1. When the browser may write in the folder, everything is saved in `.mdviewer/data.json` inside it. The last 5 copies are kept in `.mdviewer/backups/`.
2. To see where it is saved: More menu (three dots, top right) > "Saved data". It says "Storage: File" (in the folder) or "Storage: localStorage" (only in this browser).

To take your notes to another computer:

| Your data is… | Do this |
|---|---|
| In the folder ("Storage: File") | Copy the whole folder, the hidden `.mdviewer/` included, and open it on the other computer |
| Only in the browser, or you want one file | "Export this workspace" (the icon next to the workspace menu at the top left) writes a `.json` file. On the other computer open the same folder first, then "Import a workspace" next to the same menu |

Result: the notes and bookmarks are back on the same pages.

- "Export notes..." makes a report (Markdown or JSON) to read or to use in a script: it is not a backup and cannot be imported.
- A previous copy can be brought back with "Restore" in "Saved data".
- If the data is only in the browser, "Saved data" offers to save it in the folder.
- The `.gitignore` written in `.mdviewer/` keeps your data out of git.

## Read a MkDocs site or a big folder

You open a documentation folder with many pages and want an overview.

| You want… | Do this |
|---|---|
| A list of a folder's pages with title, status and date | The small button on a folder row, or `Shift+Enter` on the folder |
| A table of pages by front matter keys (tags, owner…) | "Property view" in the overview, or `Ctrl+K` `>` "Property index" |
| The menu of `mkdocs.yml` as the tree | The "Folders / Site menu" switch above the tree |
| Retired pages out of the way | The "Hide retired pages" switch in the tree toolbar |

Result: the overview opens in a tab, like a page; a click on an entry opens that page.

A project can also tell the viewer how to show its folder (`viewer.yml`), give it its colours (`theme.yml`) and a glossary (`glossary.yml`): see the [Reference](REFERENCE.md#for-projects-and-programs).
