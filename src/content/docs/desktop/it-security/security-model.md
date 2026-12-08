---
title: "Security Model"
description: "Tauri permissions, filesystem access, local encryption, credentials and authentication"
sidebar:
  order: 1
quickRef:
  - "Tauri v2 capabilities: core, file read/write, dialogs, notifications, open links, HTTP, OS info, autostart, updater, restart"
  - "Not declared: clipboard, running other programs (shell execute), global shortcuts"
  - "Source files are read only: finlaunch never changes, renames or deletes them"
  - "SQLCipher database: random 256-bit key per install, stored in .db_keys/ next to it (dir 0700, file 0600 on macOS/Linux)"
  - "Database opened after sign-in, closed on sign-out; a legacy unencrypted database is migrated and the plaintext copy removed"
  - "Session: per-device refresh token in webview storage; device ID in the OS keychain; sync key (sync:write scope) in webview storage"
  - "Azure credentials live in the encrypted database. Connection-string account keys never leave the machine"
  - "Updates are signature-checked; macOS builds are signed and notarized"
---

In this guide you will learn:

- How the Tauri capability model restricts finlaunch
- What finlaunch can do with your files
- How local data and credentials are protected
- How sign-in and the sync key work

## Overview

finlaunch is built on Tauri v2. Its interface runs in the system webview, and everything it can ask the operating system to do is declared up front as capabilities, which Tauri enforces at the boundary between the webview and the Rust backend.

![finlaunch security layers: the webview interface reaches the Rust backend only through declared Tauri capabilities; the backend reads chosen folders and keeps data in an encrypted database with its key file.](/diagrams/desktop/desk-sec-boundaries.svg)

## Declared capabilities

| Permission | Purpose |
|---|---|
| `core:default`, `core:window:allow-set-title`, `core:event:default` | Window and event handling |
| `fs:allow-read-file`, `fs:allow-read-dir` | Read images and spreadsheets, list folders for scanning |
| `fs:allow-write-file` | Write files |
| `dialog:allow-open`, `dialog:default` | Native file, folder and save dialogs |
| `notification:default` | Desktop notifications (declared; not currently used) |
| `shell:allow-open` | Open links (such as these docs) in the default browser |
| `http:default` | HTTPS requests |
| `os:default` | Operating-system information for diagnostics |
| `autostart:default` | Launch at login (declared; not currently offered in the app) |
| `updater:default`, `process:allow-restart` | Install updates and restart to apply them |

The filesystem scope is not limited to particular folders, because scans can cover any folder or drive you choose. finlaunch only reads the folders you add to a scan.

Not declared, so not available to the interface:

- **Clipboard plugin** -- the "copy" buttons in finlaunch use the webview's own clipboard support when you click them.
- **Shell execute** -- finlaunch cannot launch programs, scripts or shell commands.
- **Global shortcuts** -- no system-wide keyboard shortcuts.

## Filesystem access

finlaunch reads the folders you add to a scan, to index files and extract metadata. It does not modify, rename or delete anything in them. It writes its own data (database, key file, activity logs) to its application data folder, and writes exports (activity log, manifest file) only where you choose in a save dialog.

## Local database encryption

Scans, manifests, encounters, sync state and Azure storage connections are stored in a local SQLite database encrypted with SQLCipher:

- A random 256-bit key is generated when the database is first created.
- The key is stored in a key file in the `.db_keys/` folder of the application data folder. On macOS and Linux the folder is restricted to the user (`0700`) and the file to `0600`.
- The database is opened after you sign in and closed (key dropped from memory) when you sign out.
- If finlaunch finds an unencrypted database from an older version, it migrates it to the encrypted format, verifies the copy and deletes the plaintext file.

Because the key file sits next to the database, the encryption protects the database file if it is copied on its own; it does not protect against someone who can read the whole user profile. Use operating-system disk encryption and account controls for that.

## Credentials

| Credential | Stored in |
|---|---|
| Session (access and per-device refresh token) | The app's webview storage |
| Device ID (keeps the per-device session) | The operating-system keychain |
| Sync key | The app's webview storage |
| Azure SAS tokens and connection strings | The encrypted local database |

With a connection string, finlaunch signs one-hour, read-only links for individual images and only those links are sent to finwave; the account key stays on the machine. With a SAS token, the token itself is included in the image URLs sent to finwave at sync. See [Azure Blob Storage](/desktop/onboarding/azure-storage/).

## Authentication and the sync key

1. You sign in with your finwave email and password. finlaunch keeps an independent, long-lived session for this device and renews it in the background, so signing in elsewhere doesn't sign it out.
2. finwave checks that finlaunch access is enabled for your account. If not, you can request it; a finwave administrator approves or declines.
3. Once access is granted, finwave issues a sync key for your account, scoped to syncing (`sync:write`). finlaunch uses it for sync, cloud scans, catalog lookups and support uploads.
4. If finwave revokes the key, finlaunch discards it and requests a new one.
5. Signing out closes the database and ends the session.

![Sign-in sequence: finlaunch signs in, checks access, receives a sync-scoped key, replaces it if revoked, and closes the database on sign-out.](/diagrams/desktop/desk-sec-auth-sequence.svg)

On the server, syncs are limited to populations you are a member of, and submitting encounters for other photographers needs the contributor proxy role.

## What the client does not do

- **No automatic uploads** -- photos are uploaded only when you start a sync.
- **No background telemetry by default** -- diagnostics are opt-in, and are linked to your account when on. See [Diagnostics and Support Data](/desktop/it-security/diagnostics/).
- **No inbound connections** -- finlaunch does not listen on any port.
- **No arbitrary code execution** -- the shell execute capability is not declared.

## Updates

Update packages are signed, and finlaunch verifies the signature before installing. macOS builds are signed with a Developer ID and notarized by Apple. The Linux APT and RPM repositories have signed metadata.

## Related

- [Activity Log](/desktop/it-security/audit-log/) -- what the client logs
- [Network Requirements](/desktop/it-security/network/) -- hosts and firewall rules
- [Diagnostics and Support Data](/desktop/it-security/diagnostics/) -- what can be sent to finwave
- [Deployment](/desktop/it-security/deployment/) -- installing across an organization
