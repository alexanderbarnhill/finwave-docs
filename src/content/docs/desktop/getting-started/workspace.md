---
title: "The Workspace"
description: "Find your way around finlaunch: sidebar, workspace board, task center and menus"
sidebar:
  order: 5
quickRef:
  - "Sidebar: one section per population, listing its scans (a scan with a manifest shows as the manifest, with its version)"
  - "Row dots: running, failed, ready for discovery, ready for manifest, draft, approved (ready to sync), synced with errors, synced"
  - "Sidebar footer: Sync, Activity log, Settings. 'New scan' sits at the bottom of each population"
  - "Workspace board: Needs your attention, Running now, Recent activity; right column shows per-population progress and connection"
  - "Task center (top bar): scans, discovery, manifest previews and syncs while they run, plus recent results"
  - "Avatar menu: Profile, Light/Dark mode, Documentation (opens the page for the current screen), Log out"
---

In this guide you will learn:

- How the sidebar is organized
- What the workspace board shows
- Where running work and recent results appear
- What is in the top bar menus

## The sidebar

The sidebar has one section per population. Click a population's name to expand or collapse it. Under each population:

- Each **scan** is a row. Once a scan has a manifest, the row opens the manifest instead and shows its version (for example `v3`) and encounter count. When a scan has several manifest versions, click the version to switch between them.
- A coloured **dot** shows the row's state: scan running, discovery running, failed, scanned (ready for discovery), discovered (ready for a manifest), draft manifest, approved (ready to sync), synced with errors, or synced.
- **New scan** at the bottom starts a scan for that population.

![Lifecycle of a sidebar row: scan running, scanned, discovery running, discovered, draft manifest, approved, synced, with failed and synced-with-errors branches.](/diagrams/desktop/desk-workspace-row-states.svg)

The population header shows a count when items need attention, and a **SYNC** badge while a sync runs for it.

The sidebar footer links to **Sync**, the **Activity log** and **Settings**. You can collapse the sidebar with the menu button in the top bar, and drag its edge to resize it.

## The workspace board

**Workspace** is the start page. Its header has **New scan** (with a population picker when you have several) and **How it works**, which opens these docs.

- **Needs your attention** -- failed scans, discovery or syncs, syncs that finished with errors, draft manifests waiting for approval, and scans ready for the next step. Click an item to open it.
- **Running now** -- work in progress, with progress bars.
- **Recent activity** -- the latest entries from the [activity log](/desktop/it-security/audit-log/).
- **Populations** -- for each population, how many encounters are synced, approved and ready to sync, or still in a draft manifest.
- **Connection** -- the finwave server, the sync key status (labelled **API key**, e.g. **Ready**), the number of parallel uploads and the number of watched directories.

![The finlaunch workspace: populations and scans in the sidebar, Needs your attention, Running now and Recent activity on the board, and population and connection panels on the right.](/screenshots/desktop/getting-started/desk-workspace-board.png)

## The top bar

- **Task center** -- the icon (or progress pill, while something runs) on the right lists running scans, discovery, manifest previews and syncs, and recently finished tasks with their duration and any failure message.
- **Avatar menu** -- **Profile**, **Light mode** / **Dark mode**, **Documentation** (opens the help page for the screen you are on) and **Log out**.
- **Update banner** -- appears when a new version is available or installed. See [Installation](/desktop/getting-started/installation/#updates).

## Related

- [Discovery](/desktop/discovery/discovery/) -- start a scan
- [Manifest Editing](/desktop/discovery/manifest-editing/) -- the manifest page
- [How Sync Works](/desktop/sync/how-sync-works/) -- the Sync page
- [Activity Log](/desktop/it-security/audit-log/) -- everything the app did
