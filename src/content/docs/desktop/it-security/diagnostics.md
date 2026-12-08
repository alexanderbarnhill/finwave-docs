---
title: "Diagnostics and Support Data"
description: "Diagnostics, sending logs, and what finlaunch reports to finwave"
sidebar:
  order: 5
quickRef:
  - "Diagnostics (linked to your account): opt-in, off by default (Settings → Privacy and diagnostics). Sent once at startup"
  - "Diagnostics contain error/warning counts per category for the last two days, app version, build, platform, an install ID and population IDs. No paths, names, locations or messages"
  - "Send logs: manual; last hour, 24 hours or 7 days of full activity-log entries plus an optional note and build info"
  - "Activity log → Export → Send to finwave sends the entries matching the current filters"
  - "Manifest page ⋮ → Send rules / Send preview to finwave; pre-sync review Copy JSON → Send to finwave"
  - "All sends go to finwave with your sync key, so they are linked to your account; platform administrators can read them"
  - "Sync itself reports each run's encounters (name, status, image counts, individuals, errors) and registers approved manifests"
---

In this guide you will learn:

- What diagnostics send, and when
- How to send logs and other support data to finwave
- What finlaunch reports to finwave as part of normal work
- Who at finwave can see it

![Data finlaunch can send: opt-in diagnostics linked to your account, manually sent logs and manifest details, and automatic manifest and sync reports, with who can see each.](/diagrams/desktop/desk-diag-what-leaves.svg)

## Diagnostics (linked to your account)

**Settings → Privacy and diagnostics → Diagnostics (linked to your account)** is off by default. When you turn it on, finlaunch sends a small report to finwave each time it starts. The report contains:

- the number of errors and warnings in the activity log over the last two days, per category (for example "2 scan errors, 1 sync warning")
- the app version, build (commit and build time) and platform
- an ID for this installation and the IDs of the populations in the app

It never includes the text of log entries, so no file paths, folder names, locations, photographer or individual names, or error messages. The report is not anonymous: it is sent with your sync key, so finwave can link it to your account.

## Sending logs

When something goes wrong, you can send part of your activity log to the finwave team:

- **Settings → Privacy and diagnostics → Send logs** -- choose **Last hour**, **Last 24 hours** or **Last 7 days**, optionally describe what you were doing, and click **Send logs**. finlaunch sends the full activity-log entries for that period, the build information shown under **Version and updates**, your platform, and the IDs and names of your populations.
- **Activity log → Export → Send to finwave** -- sends the entries matching the current filters.

Activity-log entries can contain file paths, folder and scan names and error messages; see [Activity Log](/desktop/it-security/audit-log/). Use **Export → Save as file** to review entries before sending if that matters to you.

## Sending manifest details

On the manifest page, **More actions** (⋮) offers:

- **Send rules to finwave** -- the manifest's grouping and field rules
- **Send preview to finwave** -- the encounter list from the preview

The pre-sync review's **Copy JSON → Send to finwave** sends the prepared encounters. These can include file names, dates, locations, photographer names and individual IDs. **Copy** variants put the same data on your clipboard instead.

All of these need a valid sync key.

## What finlaunch reports during normal work

Apart from the encounters and images you sync, finlaunch reports some information so syncs can be audited:

- **Manifest registration** -- when a manifest is approved and when it is synced: its version, scan name, grouping strategy and rules, and encounter and image counts.
- **Sync runs** -- each sync's start and end, and for each encounter its name, status, image counts, known individuals and any skip reason or error message.
- **Cloud scans** -- the storage account, container and folder scanned, and the results.

The individual derived from a per-individual folder (for example `Catalogued/WA009`) is sent with an image upload; the local folder path is not.

## Who can see it

- Diagnostics, log submissions and manifest/preview submissions are visible to finwave platform administrators, together with which account sent them and the app version it last reported.
- Registered manifests and sync history for a population appear in the finlaunch section of that population's administration in the web app.

## Related

- [Activity Log](/desktop/it-security/audit-log/) -- what the log contains
- [Network Requirements](/desktop/it-security/network/) -- where data is sent
- [Getting Help](/desktop/getting-started/getting-help/) -- when to send logs
