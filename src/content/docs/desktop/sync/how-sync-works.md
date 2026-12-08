---
title: "How Sync Works"
description: "Preview, start, pause and follow a sync of approved encounters to finwave"
sidebar:
  order: 1
quickRef:
  - "Sync page lists approved manifests: version, population, encounters/images, state (Ready to sync, Syncing, Partly synced, N failed, Synced)"
  - "Preview sync opens a drawer: figures, what happens, pre-flight checks, parallel uploads (1–4). Nothing uploads until Start sync"
  - "Blocking checks: sync key not valid, or another sync already running for the population (one per population at a time)"
  - "Steps: register manifest → check who you can submit for → create encounters oldest first → upload images → finwave processes them"
  - "Encounters for photographers you can't submit for are skipped (needs contributor proxy role); the rest continue"
  - "Pause lets in-progress uploads finish; Resume continues with what isn't on finwave yet. Retry re-uploads only failures"
  - "Pipeline (per manifest): where each image is on finwave: waiting, in storage, saved, analyzed, failed"
  - "Manifest ⋮ menu: Open pre-sync review, Ensure individuals, Resync individuals only, Reset to pending"
---

In this guide you will learn:

- How the Sync page is laid out
- What the sync preview checks before anything uploads
- What happens during a sync, and how to pause, resume and retry
- How to follow images on finwave after the upload

## The Sync page

Open **Sync** from the sidebar footer. The header shows the finwave server and the sync key status (**API key ready** when it is valid), and **How sync works** opens this page.

The table lists every approved manifest:

| Column | Shows |
|--------|-------|
| Manifest | Version and scan name; click to open the manifest |
| Population | The population it syncs to |
| Contents | Approved encounters and images, and how many images are local or in cloud storage |
| State | **Ready to sync**, **Syncing**, **Partly synced**, **N failed** or **Synced** |

Each row has **Preview sync** (when there is something to sync), **Pipeline** (after a sync) and a **⋮** menu:

- **Open pre-sync review** -- adjust encounters one by one. See [Pre-Sync Review](/desktop/onboarding/pre-sync-review/).
- **Ensure individuals** -- create missing animals on finwave first. See [Ensure Individuals](/desktop/onboarding/pre-training/).
- **Resync individuals only** (after a sync) -- add animals to encounters already on finwave, without re-uploading images.
- **Reset to pending** (after a sync) -- mark every encounter for a full re-sync. See [Sync Configuration](/desktop/sync/configuration/#reset-to-pending).

![The Sync page listing approved manifests with their state, Preview sync and Pipeline buttons, and the row menu.](/screenshots/desktop/sync/desk-sync-page.png)

If an approved manifest references files that have moved since discovery, a banner at the bottom of the page says how many, with a link to the manifest.

## Previewing a sync

Click **Preview sync**. The drawer shows the encounters, images, individuals and data size the sync will send, and **What happens**, step by step. Then come the **pre-flight checks**:

| Check | What it means |
|-------|---------------|
| API key valid | This device can upload. If not, the sync can't start; **Settings** fixes it |
| Another sync is running for this population | Only one sync per population at a time; this blocks until it finishes |
| Approved encounters have licenses | Encounters without a license are left out of the run; **Open review** assigns them |
| Files on disk | Every local image is still where discovery found it; moved files fail individually. Cloud images are copied server side |
| Individuals exist on finwave | How many individuals are already in the catalog; **Ensure** creates the rest first |
| Photographers resolved | How many photographers are linked and how many new accounts will be created. Encounters with an unmapped photographer are normally held back at approval (Incomplete). If a name is no longer mapped by the time you sync, this check warns: link or create it in the pre-sync review, otherwise its encounters are submitted under your account |

Under **Settings for this sync**, choose **Parallel uploads** (1–4). **Skip files that moved since discovery** is always on. Click **Start sync: N encounters**. Nothing uploads before this.

![The sync preview drawer with totals, pre-flight checks, the parallel uploads setting and the Start sync button.](/screenshots/desktop/sync/desk-sync-preview-drawer.png)

## What happens during a sync

1. **Register the manifest** -- finwave records which manifest the encounters came from, so even a partial run leaves a trace.
2. **Check who you can submit for** -- each encounter is attributed to its photographer. Encounters you may not submit on behalf of are skipped (you need the contributor proxy role in the population), and the rest continue.
3. **Create encounters, oldest first** -- one at a time, with date, location, photographer, license and individuals. An encounter that already exists on finwave, or that an earlier run created, is reused rather than duplicated. Population administrators are notified as encounters arrive, as for web uploads.
4. **Upload images** -- straight to finwave's cloud storage, or copied server side for cloud sources. A failed image is retried, then reported; it never stops the run.
5. **finwave processes them** -- ingestion and analysis run on the server afterwards.

![A sync registers the manifest, checks permissions, creates encounters oldest first, uploads images with retries, then finwave ingests and analyses them; it can be paused and resumed.](/diagrams/desktop/desk-sync-run-steps.svg)

See [Upload Process](/desktop/onboarding/upload-process/) for the technical details.

## Following a sync

While a sync runs, a card at the top of the page shows its progress, the encounter being processed (with its location and individuals) and, when expanded, each image's upload status. The sidebar shows a **SYNC** badge on the population, and the task center lists the sync.

- **Pause** stops sending more data. Uploads already in progress finish.
- **Resume** continues with the encounters and images that are not on finwave yet.
- When the sync finishes, the card shows **Sync complete**, **Sync finished with errors** or **Sync failed**, with a link to the last encounter on finwave.

## Errors and retries

Errors are grouped by encounter, with the message and the affected file names. Expected skips (for example encounters held back) are shown separately from real failures. Click **Retry N failed** to re-upload only what failed; images already on finwave are not duplicated. Transient server errors are retried automatically before they are reported.

## Pipeline

After a manifest has synced, **Pipeline** shows where each image is on finwave, from finwave's records rather than this computer's:

- **Waiting to upload**, **In storage**, **Saved to finwave**, **Analyzed** or **Failed**

Each encounter has a row with its counts and a link to view it on finwave. Expand it to see each image, with detection and identification counts once analyzed, or the reason it failed. Click refresh to update.

## Sync history

**Sync history** at the bottom of the page lists, per population, the totals of synced and pending encounters and images, and every recorded sync run with its status and counts (synced, partial, failed and skipped encounters, synced and failed images). Expand a run to see each encounter it synced, with a link to it on finwave.

## Related

- [Sync Configuration](/desktop/sync/configuration/) -- sync key, parallel uploads, reset
- [Upload Process](/desktop/onboarding/upload-process/) -- direct uploads and server-side copies
- [Sync Troubleshooting](/desktop/sync/troubleshooting/) -- fixing common sync errors
- [Pre-Sync Review](/desktop/onboarding/pre-sync-review/) -- adjusting encounters before sync
