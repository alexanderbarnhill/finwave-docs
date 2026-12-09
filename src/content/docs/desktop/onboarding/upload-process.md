---
title: "Upload Process"
description: "How images are uploaded, committed and processed during sync"
sidebar:
  order: 5
quickRef:
  - "Two paths: direct upload to finwave's storage via a short-lived upload link (local files), or server-side copy (Azure sources)"
  - "Local flow: request upload sessions (50 files per request) → upload each file → commit → finwave ingests and analyzes"
  - "Azure flow: finlaunch sends read URLs → finwave copies the blobs → commit → ingest. Image bytes never touch your computer"
  - "Idempotency: encounters are keyed by manifest + grouping key, uploads by encounter + source file path, so re-syncs never duplicate"
  - "Parallel uploads per encounter: 1–4 (default 2), set in the sync preview"
  - "Retries: upload-session requests 1×, file uploads 3 attempts (5s, 10s with jitter), commits and copies 3 attempts (2s, 4s)"
  - "Upload timeout scales with file size: 60 s + about 10 s per MB, up to 10 minutes"
  - "An expired upload link is refreshed automatically; an image the server could not accept stays pending and is retried next sync"
  - "Server statuses: Pending → (Copied) → Committed → Processing → Complete, or Failed"
---

In this guide you will learn:

- The two upload paths: direct upload and server-side copy
- How upload sessions, commits and ingestion work
- How finlaunch avoids duplicates and handles interruptions

## Overview

When you start a sync, finlaunch creates each approved encounter on finwave and then uploads its images. How images travel depends on where they are stored.

![Local images: finlaunch gets upload links, uploads each file to finwave storage and commits. Azure images: finlaunch sends read URLs and finwave copies them server side before committing.](/diagrams/desktop/desk-upload-two-paths.svg)

## Local images: direct upload

For images on a local or external drive:

1. **Create upload sessions** -- finlaunch asks finwave for an upload session for each image (file name and size), up to 50 files per request. finwave returns a short-lived upload link to its cloud storage for each one.
2. **Upload** -- finlaunch uploads each file directly to finwave's storage with that link. The timeout scales with file size (60 seconds plus about 10 seconds per MB, up to 10 minutes).
3. **Commit** -- finlaunch commits the uploaded files. finwave verifies them, saves them to the encounter exactly as uploaded, creates resized versions and queues analysis. See [How your photos are stored](/web/features/encounters/creating/#how-your-photos-are-stored).

Before each upload, finlaunch checks that the file is still where discovery found it. A moved or renamed file is skipped and reported; the rest of the encounter still uploads.

:::tip
Parallel uploads (1–4 per encounter, default 2) are set in the sync preview. Higher is faster on a good connection; lower it if uploads fail with timeouts.
:::

## Azure images: server-side copy

For images found by a cloud scan:

1. **Build read URLs** -- finlaunch builds a read URL for each source image from your storage connection (your SAS token, or a one-hour read-only link signed with your connection string).
2. **Server-side copy** -- finlaunch sends the URLs to finwave in batches, and finwave copies each blob directly from your storage account to its own.
3. **Commit and ingest** -- as for local uploads.

Images move between Azure data centers without touching your network, which is much faster for large archives.

:::caution
finwave's servers read from your storage account, so a SAS token with IP restrictions fails with a 403 error. See [Azure Blob Storage](/desktop/onboarding/azure-storage/).
:::

## Avoiding duplicates

- **Encounters** carry an idempotency key built from the manifest and the encounter's grouping key, so a re-run after an interruption finds the encounter it already created instead of creating another. finlaunch also checks finwave for an existing encounter with the same day, location and photographer, and reuses it.
- **Images** carry an idempotency key built from the encounter and the source file's path. If finwave already has the image, it is not uploaded again.

Different encounters on the same day (different photographers or locations) are kept separate.

## Retries and interruptions

- **Upload-session requests** are retried once on a server error.
- **File uploads** get 3 attempts, waiting about 5 and then 10 seconds, with random jitter so parallel uploads don't retry in lockstep.
- **Commits and server-side copies** get 3 attempts on server errors, waiting 2 and then 4 seconds.
- **Expired upload links** are refreshed automatically.
- **Images the server could not accept** are not marked as synced; they stay pending and are retried on the next sync.
- **Pause and resume** -- Pause stops new uploads and lets the ones in progress finish; Resume continues with what isn't on finwave yet.
- **Partial encounters** -- if some images fail, the encounter is marked partially synced. **Retry** re-uploads only the failures.

## Server-side status

finwave tracks each upload session through these statuses:

| Status | Meaning |
|--------|---------|
| Pending | Session created; the file is being uploaded |
| Copied | Bytes copied server side (Azure sources), not yet committed |
| Committed | Upload confirmed; ingestion queued |
| Processing | Ingestion running |
| Complete | Saved to the encounter |
| Failed | Upload or ingestion failed |

![Upload session statuses: pending, copied (Azure only), committed, processing, complete, or failed.](/diagrams/desktop/desk-upload-session-status.svg)

The Sync page's **Pipeline** view summarizes where each image is: waiting to upload, in storage, saved to finwave, analyzed, or failed. See [How Sync Works](/desktop/sync/how-sync-works/#pipeline).

## Related

- [How Sync Works](/desktop/sync/how-sync-works/) -- the full sync pipeline
- [Azure Blob Storage](/desktop/onboarding/azure-storage/) -- storage connections
- [Sync Troubleshooting](/desktop/sync/troubleshooting/) -- fixing upload errors
