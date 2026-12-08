---
title: "Activity Log"
description: "What finlaunch logs, how to browse and export it, and how long it is kept"
sidebar:
  order: 2
quickRef:
  - "Activity log (sidebar footer): everything this install did, newest first, grouped by day"
  - "Each entry: time, level (info, warning, error), category, action, detail; entries for a scan or manifest open it"
  - "Filter by All / Errors / Warnings, by category, and by text search. Older entries load as you scroll"
  - "Export → Save as file (JSON lines or CSV, current filters) or Send to finwave"
  - "Files: logs/audit.YYYY-MM-DD.log (JSON lines) in the app data folder; kept 30 days, then deleted at startup"
  - "Also logged: UI errors, crashes in background threads, and the outcome of every background task"
  - "Details can include file paths, folder names and error messages. File contents, passwords, tokens and keys are not written to it"
---

In this guide you will learn:

- What the activity log records
- How to filter and browse it
- How to export it or send it to finwave
- Where the log files are and how long they are kept

## What gets logged

finlaunch keeps a local activity log of what it does. Every entry has a timestamp, a level (**info**, **warning** or **error**), a category, an action and a detail. Some entries also record a path or a byte count.

Categories you will see include:

| Category | Examples |
|---|---|
| `scan`, `discovery` | Scans and discovery runs, including cloud scans |
| `manifest`, `encounter` | Generating, editing, approving and materializing manifests; encounter edits |
| `sync` | Sync runs and their results |
| `alias` | Photographer mappings |
| `directory`, `filesystem` | Watched directories; files written by the app |
| `database` | Opening, closing, migrating and resetting the local database |
| `auth` | Storing and deleting keychain entries (the entry name, not its value) |
| `config` | App start |
| `diagnostics`, `support` | Diagnostics and logs sent to finwave |
| `task` | Outcome of background tasks (completed or failed) |
| `frontend`, `panic` | Uncaught interface errors and crashes in background threads |

## Viewing the activity log

Click **Activity log** in the sidebar footer. Entries are listed newest first and grouped by day. Each shows its time, an icon for its category, the action and detail, the population (where relevant) and the category. Warnings and errors are marked. Entries that belong to a scan or manifest open it when clicked.

- **All**, **Errors**, **Warnings** -- filter by level, with counts.
- **Category** -- pick one category.
- **Search** -- match text in actions and details.

![The finlaunch activity log grouped by day, with level filters, a category filter, search and the Export button.](/screenshots/desktop/it-security/desk-audit-log-viewer.png)

Older entries load as you scroll. The footer shows how many entries are shown and that the log is kept for 30 days.

## Exporting

Click **Export**:

- **Save as file** -- saves the entries matching the current filters as JSON lines or CSV, to a location you choose.
- **Send to finwave** -- sends the entries matching the current filters to the finwave team. See [Diagnostics and Support Data](/desktop/it-security/diagnostics/).

## Log files and retention

The log is stored in the `logs/` folder of finlaunch's application data folder (see [Installation](/desktop/getting-started/installation/#where-finlaunch-keeps-its-data)). There is one file per day, named `audit.YYYY-MM-DD.log`, with one JSON object per line. finlaunch appends to these files and does not edit existing entries. At startup, files older than 30 days are deleted.

![Activity log entries are appended to one file per day, kept for 30 days, and leave the machine only when you export or send them.](/diagrams/desktop/desk-audit-log-lifecycle.svg)

## What is and isn't in the log

Entries can contain file paths, folder and scan names, population identifiers and error messages, because those are what make the log useful for diagnosing problems. finlaunch does not log file contents or pixel data, and does not write passwords, session tokens, the sync key or Azure credentials to the log. Uncaught interface errors are logged with their message, so review an export before sharing it outside your organization.

## Related

- [Diagnostics and Support Data](/desktop/it-security/diagnostics/) -- what leaves the machine, and when
- [Security Model](/desktop/it-security/security-model/) -- permissions and local encryption
- [Getting Help](/desktop/getting-started/getting-help/) -- using the log to diagnose problems
