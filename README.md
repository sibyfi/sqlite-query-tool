<p align="center">
  <img src="images/logo.png" alt="SQL Query Tool logo" width="520">
</p>

<p align="center">
  A single-file, browser-based SQLite query editor. No install, and your data never leaves your machine.
</p>

<p align="center">
  <img alt="Version" src="https://img.shields.io/badge/version-2.0.0-3574f0">
  <img alt="License: MIT" src="https://img.shields.io/badge/license-MIT-5fb865">
  <img alt="Single HTML file" src="https://img.shields.io/badge/install-none%20(single%20HTML%20file)-8c9096">
</p>

---

# SQLite Query Tool

A lightweight SQLite query editor that runs entirely in your browser, like a stripped-down DBeaver or DB Browser for SQLite. Open a `.db` file, write SQL, see the results, and copy them to Excel or export them to CSV.

Everything is in one `index.html` file. There's nothing to install, no server, and no account.

## Contents

- [Features](#features)
- [Getting started](#getting-started)
- [Using the tool](#using-the-tool)
  - [Writing and running queries](#writing-and-running-queries)
  - [Read-only mode](#read-only-mode)
  - [Working with results](#working-with-results)
  - [Tables pane](#tables-pane)
  - [Bookmarks](#bookmarks)
  - [Query history](#query-history)
  - [Backup: export and import](#backup-export-and-import)
- [Keyboard shortcuts](#keyboard-shortcuts)
- [Dot-commands](#dot-commands)
- [Where your data is stored](#where-your-data-is-stored)
- [Browser support](#browser-support)
- [Privacy and security](#privacy-and-security)
- [Limitations](#limitations)
- [Troubleshooting](#troubleshooting)
- [Hosting on GitHub Pages](#hosting-on-github-pages-optional)
- [Changelog](#changelog)
- [Acknowledgements](#acknowledgements)
- [License](#license)

## Features

**Editor**
- **Syntax highlighting** with automatic capitalization of SQL keywords
- **Run selected text only**: highlight part of a script and press **Ctrl/⌘ + Enter**
- **Errors are pinpointed**: the problem word gets a red wavy underline, and the line and column are shown
- **Long queries run in the background** and can be stopped with **■ Stop** or **Esc**

**Safety**
- **Read-only by default**, so an `UPDATE` or `DELETE` can't change the open database by accident
- **Your file on disk is never modified**, even when changes are allowed
- **CSV exports are protected** against spreadsheet formula injection
- **Warnings** when something can't be saved

**Results**
- **Results grid** with sticky headers, row numbers, NULL highlighting, and tabs for multiple result sets
- **Click a column header to sort**: ascending, descending, then back to the original order
- **Select cells and copy them to Excel**, Outlook, Teams, or Word
- **Download results as CSV**: all rows, in the order shown, with Excel-friendly UTF-8 encoding

**Navigation and organization**
- **Tables pane** listing every table and view; expand one to see its columns and types
- **Bookmarks** for saved queries, stored **inside the HTML file itself**
- **Query history** of the last 200 queries, with time, row count, duration, and errors
- **Export and import** bookmarks and history as one backup file
- **Reopen your last database in one click** (Chrome and Edge)
- **sqlite3 shell dot-commands**: `.tables`, `.schema`, `.indexes`, `.columns`, `.count`, `.help`
- **Dark theme**, a resizable bookmarks pane, and a resizable editor/results split

## Getting started

1. Download `index.html`, or clone this repo:
   ```bash
   git clone git@github.com:<your-username>/sqlite-query-tool.git
   ```
2. Open `index.html` in Chrome, Edge, Safari, or Firefox.
3. Click **Open Database…** and choose your SQLite file.
4. Write a query and press **▶ Run** (or **Ctrl/⌘ + Enter**).

The database opens **read-only**. To run statements that change data, see [Read-only mode](#read-only-mode).

You can also use the tool online via [GitHub Pages](#hosting-on-github-pages-optional).

## Using the tool

### Writing and running queries

- **Ctrl/⌘ + Enter** runs everything in the editor, or only the highlighted text if you've selected some.
- SQL keywords are **capitalized automatically** once you finish typing them. Text inside quotes and comments, words after a dot (`u.key`), and function names are left as typed. One **Ctrl/⌘ + Z** reverses a capitalization.
- While a query runs, **▶ Run** becomes **■ Stop** and the status bar counts the seconds. Click **■ Stop** or press **Esc** to cancel. The tool then reloads your database from disk, so any in-memory changes are discarded.
- When a query fails, the word SQLite complained about gets a **red wavy underline** in the editor, and the output pane shows the line and column. The underline disappears as soon as you edit the query.

### Read-only mode

Every database opens with **🔒 Read-only** turned on (SQLite's `PRAGMA query_only`). An `INSERT`, `UPDATE`, `DELETE`, or `CREATE` returns an error explaining how to unlock.

Click **🔒 Read-only** to switch to **✎ Changes allowed**. Changes are made **only to the in-memory copy**: your file on disk is never written to, and the changes are lost when you reload, reopen, stop a query, or close the page.

### Working with results

- **Sort:** click a column header to sort ascending (▲), click again for descending (▼), and a third time to restore the query's order. Numbers sort numerically, text sorts naturally ("Item 2" before "Item 10"), and NULLs always go last.
- **Select cells:** click a cell, then drag or Shift-click to select a range. Click a **row number** to select the whole row, or press **Ctrl/⌘ + A** to select everything. **Esc** clears the selection.
- **Copy:**
  - **Ctrl/⌘ + C** copies the selected cells **without** headers.
  - **⧉ Copy** copies them **with** column headers, or the whole result if nothing is selected.
  - Both paste cleanly into Excel, Outlook, Teams, and Word.
- **Download CSV:** saves every row of the current result, in the order currently shown. See [CSV file names](#csv-file-names) and [CSV formula protection](#privacy-and-security).
- Only the first **5,000 rows** are drawn on screen to keep the page fast. **⧉ Copy** of the whole result and **Download CSV** always include every row.

#### CSV file names

Files are named `<name>_<YYYY-MM-DD-HH-MM-SS>.csv`, where `<name>` is the active bookmark's name, or the database file name if no bookmark is active. Characters that aren't letters, numbers, `_`, or `-` become `_`. The timestamp is in **UTC**.

### Tables pane

The pane to the right of the editor lists every **table** and **view**, sized so names are never cut off.

- **Double-click** a name to insert it at the cursor.
- Click **▸** to show the table's columns, their types, and primary keys (**PK**). Double-click a column to insert it. Names with spaces or special characters are quoted automatically, such as `"Series Completion"`.
- The list refreshes after a `CREATE`, `DROP`, or `ALTER`.

### Bookmarks

Click **☆ Bookmark Query** (or press **Ctrl/⌘ + S**) to save the query in the editor. Bookmarks appear in the **Bookmarks** tab of the left sidebar:

- **Click** a bookmark to load it, or **double-click** (or press **▶**) to load and run it.
- **✎** edits a bookmark; **✕** deletes it.
- The filter box searches both names and SQL.

To keep bookmarks permanently, click **💾 Save Bookmarks into HTML**:

- **Chrome / Edge** write directly to the HTML file. Pick the file once per session.
- **Safari / Firefox** download an updated copy. Replace your original file with it.

The header shows when bookmarks were last saved into the file, for example *Bookmarks saved today 3:17 PM*, and warns you about unsaved changes. Until you save, bookmarks are kept in the browser as a backup.

> **Note:** Don't commit a copy of the HTML with your own bookmarks saved in it if those queries contain internal or sensitive names. The included `.gitignore` excludes personal copies named `sqlite_query_tool*.html`; see [Keeping personal data out of git](#keeping-personal-data-out-of-git).

### Query history

Every query you run, including dot-commands, is recorded in the **History** tab, newest first and grouped by day. Each entry shows the time, the number of rows, how long it took, and the database file. Failed and stopped queries are marked in red with the reason.

- **Click** to load an entry, **double-click** or press **▶** to load and run it.
- **☆** saves the entry as a bookmark; **✕** removes it.
- Re-running the same query moves it to the top instead of creating a duplicate.
- The last **200** queries are kept. **Clear History** removes them all.

History is stored **only in your browser**. It's never written into the HTML file, so it won't end up in git or in a copy you share.

### Backup: export and import

At the bottom of the sidebar:

- **⬇ Export** saves all bookmarks and history to one file, `sqlite-query-tool-backup-YYYY-MM-DD.json`.
- **⬆ Import** loads a backup file and **merges** it with what you have. Nothing is deleted, duplicates are skipped, and a bookmark whose name is already taken but has different SQL is added as "… (imported)".

Use this to move your work to another browser or computer, to keep a backup before clearing browser data, or to share a set of report queries with a colleague.

## Keyboard shortcuts

| Shortcut | Where | Action |
|---|---|---|
| Ctrl/⌘ + Enter | Editor | Run the query (or just the selected text) |
| Esc | Anywhere | Stop the running query |
| Ctrl/⌘ + S | Anywhere | Bookmark the current query |
| Tab | Editor | Insert 4 spaces |
| Ctrl/⌘ + Z | Editor | Undo, including an automatic keyword capitalization |
| Ctrl/⌘ + A | Results | Select all cells |
| Ctrl/⌘ + C | Results | Copy the selected cells |
| Esc | Results | Clear the cell selection |
| ← / → | Tables pane | Collapse / expand a table's columns |
| Enter | Tables pane | Insert the selected table or column name |
| ← / → | Bookmarks pane edge | Resize the pane (Shift for bigger steps) |

Drag the edge of the bookmarks pane to resize it; double-click the edge to reset its width. Drag the bar between the editor and the results to change their heights.

## Dot-commands

These mimic the `sqlite3` command-line shell. Run them on their own line.

| Command | Description |
|---|---|
| `.tables [pattern]` | List tables and views, optionally filtered with a `LIKE` pattern such as `v%` |
| `.schema [pattern]` | Show `CREATE` statements, with syntax highlighting |
| `.indexes [table]` | List indexes (`.indices` also works) |
| `.columns TABLE` | Show column names, types, nullability, and primary key |
| `.count TABLE` | Count rows |
| `.help` | List available commands |

Name matching isn't case-sensitive. `.columns` and `.count` are additions that the `sqlite3` shell doesn't have. Commands that only affect terminal output, such as `.mode`, `.headers`, and `.output`, don't apply here and aren't supported.

## Where your data is stored

| Data | Where | Survives closing the browser? | In the HTML file? |
|---|---|---|---|
| Your database | Read into memory each time you open it | No (re-open it, or use ↻ Reopen) | No |
| Bookmarks | In the HTML file after **💾 Save**; browser storage as a backup | Yes | Yes, after saving |
| Query history | Browser storage (`localStorage`) | Yes | **No** |
| Last-opened database (for ↻ Reopen) | Browser storage (IndexedDB), file reference only | Yes | No |
| Pane widths, open sidebar tab | Browser storage | Yes | No |

Browser storage is lost if you clear browsing data or "site data", use a private/incognito window, switch to another browser, or (in some browsers) move or rename the HTML file. Use **⬇ Export** to keep a copy. If storage is full or blocked, a yellow warning banner tells you what couldn't be saved.

## Browser support

| Feature | Chrome / Edge | Safari | Firefox |
|---|:---:|:---:|:---:|
| Querying, results, CSV, copy to Excel | ✅ | ✅ | ✅ |
| Stop a running query | ✅ | ✅ | ✅ |
| Save bookmarks directly into the HTML file | ✅ | Downloads a copy | Downloads a copy |
| ↻ Reopen last database | ✅ | — | — |

If a browser can't run SQLite in a background worker, the tool falls back to running it on the page. Everything still works except **■ Stop**, and hovering over **▶ Run** explains why.

## Privacy and security

- The tool uses [sql.js](https://github.com/sql-js/sql.js), SQLite compiled to WebAssembly, loaded from a public CDN (cdnjs, with jsDelivr as a fallback).
- **Your database never leaves your computer.** It's read into browser memory; nothing is uploaded anywhere. The only network requests are the sql.js download.
- **Read-only by default**, and your file on disk is never modified.
- **CSV formula protection:** text that starts with `=`, `+`, `-`, `@`, a tab, or a carriage return is prefixed with `'` in CSV exports, so Excel shows it as text instead of running it as a formula ("CSV injection"). Real numbers and number-like text such as `-12.5` are left alone. Copying with **⧉ Copy** or **Ctrl/⌘ + C** pastes values exactly as stored.
- Query history and backups can contain internal table, column, and filter names. Treat backup files like the data they describe.

### Keeping personal data out of git

The repository's `index.html` contains no bookmarks. If you keep a personal copy with bookmarks, or export backups, make sure `.gitignore` covers them:

```gitignore
# Personal copies of the tool with bookmarks saved in them
sqlite*query*tool*.html

# Bookmark/history backups
*backup*.json
```

Before pushing, `git status` should list only the files you meant to change.

## Limitations

- An internet connection is needed when the page loads, to download sql.js.
- The whole database is loaded into memory, so very large files (several GB) may be slow or fail to open.
- Very large results are held in memory; a result with millions of rows can slow down or crash the browser tab.
- Only the first 5,000 rows are drawn on screen (copy and CSV include all rows).
- Error underlines are a best guess: SQLite reports *which word* caused an error, not its position, so the first matching occurrence outside strings and comments is underlined.
- Dot-commands must be run on their own, not mixed with SQL.

## Troubleshooting

| Problem | Fix |
|---|---|
| "Could not load the SQLite engine" | The page couldn't reach `cdnjs.cloudflare.com` or `cdn.jsdelivr.net`. Check your connection, or ask for those hosts to be allowed through your proxy. |
| "attempt to write a readonly database" | The database is read-only. Click **🔒 Read-only** to allow changes (in memory only). |
| "Not a valid SQLite database" | The file isn't a SQLite database, or it's damaged or encrypted. |
| ↻ Reopen says the file may have moved | The file was renamed, moved, or deleted. Use **Open Database…** instead. |
| Bookmarks or history disappeared | Browser data was cleared, or you opened the file in another browser, a private window, or from a different location. Use **⬆ Import** with a backup, or open the HTML copy you last saved into. |
| A yellow storage warning appears | Browser storage is full or blocked. Click **💾 Save Bookmarks into HTML** and **⬇ Export** so nothing is lost. |
| Can't tell which copy of the HTML is newest | Check the version (for example **v2.0.0**) and the "Bookmarks saved …" time in the header. |
| Excel shows a value with a leading `'` | That's the CSV formula protection. The value started with `=`, `+`, `-`, or `@`. |

## Hosting on GitHub Pages (optional)

1. In the repository, go to **Settings → Pages**.
2. Under **Build and deployment**, choose **Deploy from a branch**, select `main` and `/ (root)`, and click **Save**.
3. After a minute, the tool is live at `https://<your-username>.github.io/<repo-name>/`.

On GitHub Pages, **💾 Save Bookmarks into HTML** downloads a copy instead of updating the hosted file, so keep bookmarks in the browser and back them up with **⬇ Export**. The hosted copy has its own bookmarks and history, separate from a local copy.

## Changelog

### 2.0.0
- Read-only mode by default, with a toggle to allow in-memory changes
- Queries run in a background worker, with **■ Stop** and **Esc** to cancel
- Error locations: red wavy underline plus line and column
- Select cells and copy to Excel (**Ctrl/⌘ + C** and **⧉ Copy**)
- Export and import of bookmarks and history as one backup file
- **↻ Reopen** for the last database (Chrome / Edge)
- CSV formula-injection protection
- Warnings when browser storage or file saves fail
- Version number and "Bookmarks saved …" time in the header

### 1.x
- Query history tab
- Click-to-sort result columns; expandable columns in the Tables pane
- Resizable bookmarks pane
- Tables pane, dot-commands, automatic keyword capitalization, and syntax highlighting
- Bookmarks saved inside the HTML file
- Initial release: SQL editor, results grid, and CSV export

## Acknowledgements

This tool is only a front end. All of the database work is done by SQLite.

- **[SQLite](https://sqlite.org/)** was created by **D. Richard Hipp**, who began the project in May 2000 and continues to serve as its architect. SQLite is developed and maintained by Richard Hipp and the SQLite team, including long-time core developers **Dan Kennedy** and **Joe Mistachkin**, with support from Hipp's company, [Hwaci](https://www.hwaci.com/), and the SQLite Consortium. SQLite is in the [public domain](https://sqlite.org/copyright.html). See the [SQLite developers page](https://sqlite.org/crew.html) for more.
- **[sql.js](https://github.com/sql-js/sql.js)** by the sql.js contributors compiles SQLite to WebAssembly so it can run in the browser. It is released under the MIT License.

This project is not affiliated with or endorsed by the SQLite project.

## License

This project is released under the [MIT License](LICENSE). SQLite itself is public domain, and sql.js is MIT-licensed.

The logo in `images/logo.png` was generated with Microsoft Copilot.
