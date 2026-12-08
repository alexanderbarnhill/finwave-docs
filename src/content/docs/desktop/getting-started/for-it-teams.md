---
title: "For IT Teams"
description: "Security, network, data handling and deployment at a glance"
sidebar:
  order: 6
quickRef:
  - "finlaunch reads the folders users pick; it never changes, renames or deletes source files"
  - "Scans and discovery are local. Photos upload only when a user confirms a sync"
  - "Outbound HTTPS only, no inbound ports: finwave server, Azure Blob Storage, update feed, map tiles, web font"
  - "Local SQLite database encrypted with SQLCipher (256-bit random key, key file 0600 on macOS/Linux)"
  - "Diagnostics (linked to the user's account) are opt-in and off by default; sending logs is always a manual action"
  - "Activity log: JSON lines per day, kept 30 days, exportable as JSON lines or CSV"
  - "Access is granted per account by a finwave admin; the app gets a sync-scoped API key on approval"
  - "Installers: Windows .exe/.msi, signed and notarized macOS .dmg, Linux .deb/.rpm/.AppImage plus signed APT/RPM repos"
---

In this guide you will learn:

- What finlaunch can access on a workstation
- What it sends over the network, and where
- How local data is protected
- How access is granted and how to deploy it

## Security posture at a glance

| Area | Behaviour |
|------|-----------|
| Source files | Read only. finlaunch never changes, renames or deletes the files it scans |
| Local data | Encrypted SQLite database in the user's application data folder |
| Uploads | Only approved encounters, only after the user confirms a sync |
| Network | Outbound HTTPS only; no listening ports |
| Telemetry | Opt-in diagnostics, linked to the user's account, off by default |
| Activity log | Always on, kept for 30 days, exportable |
| Updates | Signed update packages; Linux repositories with signed metadata |

![finlaunch on a workstation: UI and Rust backend, read-only access to chosen folders, encrypted local database, and outbound-only HTTPS to finwave, Azure storage, the update feed and map/font services.](/diagrams/desktop/desk-it-overview-architecture.svg)

## Permissions

finlaunch is built on Tauri v2, which restricts what the interface can do through declared capabilities: file read and write, the native file and folder dialogs, notifications, opening links in the default browser, HTTP requests, operating-system information, launch at login, the updater and restarting the app after an update. Clipboard access and running other programs are not declared. See [Security Model](/desktop/it-security/security-model/) for the full list and what each is used for.

## Network

All connections are outbound HTTPS. finlaunch connects to:

- the finwave server (sign-in, catalog and user lookups, sync, support uploads)
- Azure Blob Storage: finwave's storage for photo uploads, and any storage accounts a user adds as a source
- the public finwave release feed, for updates
- a map tile service and a web font service, when the app displays maps and text

See [Network Requirements](/desktop/it-security/network/) for host names and firewall rules.

## Local data

finlaunch keeps scans, manifests and sync state in a SQLite database encrypted with SQLCipher. A random 256-bit key is generated per install and stored in a key file next to the database (permissions `0600` on macOS and Linux). The database is opened after sign-in and closed on sign-out. Azure storage credentials a user adds are stored in this database. The session and the sync key are kept in the app's webview storage; a per-device identifier is kept in the operating-system keychain.

## Access control

- **Per-account access.** A user requests finlaunch access in the app; a finwave administrator approves or declines it. On approval, finwave issues a sync-scoped API key for that user.
- **Population membership.** Users can only scan for and sync to populations they belong to.
- **Submitting for others.** Encounters are submitted under each photographer's account; this needs the contributor proxy role in the population, otherwise those encounters are skipped.

## Diagnostics and logs

The [activity log](/desktop/it-security/audit-log/) records what the app did, on the machine, for 30 days. Nothing from it leaves the machine unless the user turns on diagnostics or sends logs manually. See [Diagnostics and Support Data](/desktop/it-security/diagnostics/) for exactly what each sends.

## Deployment

Installers are available for Windows (`.exe` and `.msi`), macOS (`.dmg`, signed and notarized) and Linux (`.deb`, `.rpm`, `.AppImage`, and APT/RPM repositories). See [Deployment](/desktop/it-security/deployment/).

## Related

- [Security Model](/desktop/it-security/security-model/) -- permissions, encryption and authentication
- [Activity Log](/desktop/it-security/audit-log/) -- what the client logs
- [Network Requirements](/desktop/it-security/network/) -- hosts and firewall rules
- [Diagnostics and Support Data](/desktop/it-security/diagnostics/) -- what can be sent to finwave
- [Deployment](/desktop/it-security/deployment/) -- installing across an organization
