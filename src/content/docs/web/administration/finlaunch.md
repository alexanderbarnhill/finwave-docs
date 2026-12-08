---
title: "finlaunch (Population Sync)"
description: "Monitor finlaunch sync sessions and manifests for a population"
sidebar:
  order: 16
quickRef:
  - "Where: population administration → Data Sources → finlaunch. Sections: Sessions, Manifests"
  - "Sessions: every sync from the desktop app — encounters synced/total, images, failures; open one for per-encounter entries"
  - "Session detail: Synced, Failed, Skipped, Total Encounters, Images; failed entries show the error, skipped ones the reason"
  - "View Constrained Matching Results: per-photo model predictions vs attested individuals (confirmed / suggestions / pending)"
  - "Manifests: each manifest approved or synced from finlaunch, with version, grouping strategy, encounter and image counts"
  - "Grouping strategies: Fusion, Folder structure, Spreadsheet, Time proximity, Hybrid"
  - "Matching and auto-confirm settings moved to Settings → Automatic identification"
---

## What you'll learn

- What the population's finlaunch section shows
- How to read a sync session and its matching results
- Where finlaunch's settings went

## Overview

**finlaunch** is finwave's desktop app for onboarding and syncing large photo collections. The population's **finlaunch** section (population administration → **Data Sources** → **finlaunch**) shows what finlaunch has sent to this population. It has two sections in its rail, **Sessions** and **Manifests**, each with a **Refresh** button.

![finlaunch turns a photo collection into a manifest; approved or synced manifests and every sync session are recorded in the population's finlaunch section, where matching results are split into confirmed, suggestions and pending by the automatic identification thresholds.](/diagrams/administration/adm-finlaunch-flow.svg)

:::note
The matching and auto-confirm settings that used to sit here are now in **Settings › Automatic identification** and apply to every upload. See [Automatic Identification](/web/administration/sync-settings/).
:::

For how finlaunch itself works, see the desktop documentation: [How sync works](/desktop/sync/how-sync-works/) and [Manifesting](/desktop/discovery/manifesting/).

## Sessions

Every time encounters are synced from the desktop app, a **sync session** is recorded. The list shows each session's manifest name, start time, encounters synced out of the total, images synced out of the total, and how many encounters failed. The status icon shows whether the session completed, is in progress, or failed.

Click a session to open it:

- **Synced**, **Failed**, **Skipped** and **Total Encounters**, and **Images** synced out of the total.
- **Encounter Entries** -- each encounter in the session with its images synced. A warning icon shows the error for a failed entry; skipped entries show why they were skipped.
- **View Constrained Matching Results** -- for each photo, the individual the model predicted and its confidence, and whether it ended up confirmed, as a suggestion, or pending. The heading counts confirmed, suggestions and pending. See [Automatic Identification](/web/administration/sync-settings/#model-matches-against-attested-individuals) for the thresholds that decide this.

Use **Back to Sessions** to return to the list.

## Manifests

A **manifest** is finlaunch's plan of which photos become which encounters. Every manifest approved or synced from finlaunch is registered here, showing its name and version, grouping strategy, last sync (or approval) date, encounter and image counts, and status.

Grouping strategies are **Fusion**, **Folder structure**, **Spreadsheet**, **Time proximity** and **Hybrid** -- see [Manifesting](/desktop/discovery/manifesting/).

Click a manifest to see its encounters and images, when it was approved and last synced, and the **Sync Sessions** that ran against it. A manifest that has been registered but not synced yet shows "Not yet synced".

## Related

- [Automatic Identification](/web/administration/sync-settings/) -- auto-tagging and model matching settings
- [How sync works](/desktop/sync/how-sync-works/) -- the desktop side of syncing
- [Sync troubleshooting](/desktop/sync/troubleshooting/) -- when a sync fails
