---
title: "Upload Errors"
description: "What can go wrong during encounter photo upload, and what each recovery control does"
sidebar:
  order: 2
quickRef:
  - "Accepted: JPG, PNG, GIF, TIFF (any image/* file, or .jpg .jpeg .png .gif .tif .tiff)"
  - "Rejected at selection: unsupported type, duplicates (same name + size: 'already added'), and empty 0-byte files"
  - "0-byte files usually come from dragging out of Photos/Mail or from cloud files not downloaded yet — copy them to a local folder first"
  - "Photos go straight to storage in groups of up to 10 at a time; each group gets fresh upload links, so large batches on slow connections can finish"
  - "Each failed file has its own retry button in the progress list"
  - "After the pass: Retry Failed (only the failed files) or Skip & Continue (finish the encounter with what uploaded)"
  - "Cancel upload: Keep the N already uploaded (encounter you can finish later), Discard all, or Never mind"
  - "'Failed to prepare uploads' = the server couldn't start the upload; Retry Failed"
  - "'Finalization failed. You can still view your encounter.' = photos and encounter are saved; only the processing kick-off failed"
  - "Photos can take a few moments to appear after upload — that is normal"
---

## What you'll learn

- Which files the upload accepts and why some are rejected before uploading
- How uploads work, and what the per-file retry, Retry Failed, Skip & Continue and Cancel upload controls do
- What "Failed to prepare uploads" and "Finalization failed" mean

## File selection

Before any bytes leave your machine, the image area on **Submit Data** checks each file you add:

- **Type** — accepts any file the browser reports as an image, or whose name ends in `.jpg`, `.jpeg`, `.png`, `.gif`, `.tif` or `.tiff`. Anything else is rejected with `"name" is not a supported image type.`
- **Duplicates** — a file with the same name *and* size as one already selected is rejected with `"name" already added.` (Same name with a different size counts as a new file.)
- **Empty files** — files of 0 bytes are rejected with a message telling you to copy them to a folder on your computer first. Empty files typically come from dragging photos straight out of the Photos or Mail app, or from cloud-storage files that haven't been downloaded to your computer yet.

Only the first problem is shown, so fix it and add the files again to see whether anything else was rejected.

## How the upload works

When you click **Submit Encounter**, finwave first saves the encounter, then uploads the photos **directly to storage**:

1. Photos are sent in **groups** (10 at a time by default). Each file has its own progress bar, and the header shows *Files (done of total)*.
2. Just before each group starts, finwave requests fresh upload links for it. A link is valid for 30 minutes, and because links are issued group by group, a large batch of big photos on a slow connection can still finish — you don't need to split it up by hand.
3. When the uploads are done, finwave registers the photos with the encounter and starts processing.

![The upload pipeline: save the encounter, request links and upload in groups of 10, register, finalize; with each failure point and its recovery: per-file retry, Retry Failed, Skip & Continue, View Encounter or Cancel upload.](/diagrams/troubleshooting/ts-upload-flow.svg)

:::tip[Very slow connections]
Each group must finish within the 30 minutes its links are valid. On a very slow connection with very large files, files at the end of a group may fail; **Retry Failed** requests new links for them.
:::

## Per-file retry

Every failed file in the progress list shows **Upload failed** and a refresh icon. Click it to retry just that file — it gets a new upload link and is registered with the encounter as soon as it lands. Use this for a single transient blip.

## When the upload pass finishes with failures

If any file is still failed at the end of the pass, the upload pauses and shows how many failed, with two buttons:

- **Retry Failed** — re-uploads only the failed files, with fresh upload links. If some still fail, you'll see *"Some uploads still failed."* and the same choice again.
- **Skip & Continue** — finishes the encounter with only the files that uploaded. The failed files are not retried later automatically.

![The progress card after an upload pass with two failed photos: each failed row shows Upload failed and a retry icon, and below it "2 uploads failed" with Retry Failed and Skip & Continue.](/screenshots/web/troubleshooting/ts-upload-retry-skip.png)

If you chose Skip & Continue and need those photos, add them to the encounter afterwards with **Add images** on the encounter page — see [Gallery Management](/web/features/encounters/gallery-management/). The Add images drawer keeps uploading even if you close it, and tells you next to each file if the server could not add it (for example an unreadable image).

## Cancelling a stuck upload

While photos are uploading, **Cancel upload** stops the submission. finwave asks what to do:

- **Keep the N** — keeps the photos that already uploaded as an encounter you can finish later, and opens it.
- **Discard all** — deletes the encounter that was just created.
- **Never mind** — carries on uploading.

## "Failed to prepare uploads"

This appears when finwave could not get upload links for any group — the server didn't answer the request, so no file was sent. Every file is marked failed and the page offers **Retry Failed** / **Skip & Continue**.

This is usually a network blip or a brief server problem. **Retry Failed** is the right action. If it keeps happening, check [Platform status](/status/).

## Registration failure

If the photos uploaded but finwave could not register them with the encounter, every file that had been marked done is flipped back to failed. The bytes are in storage, but the encounter doesn't know about them yet, so **Retry Failed** is the safe next step.

## Finalization failure

After all files upload, one last step starts processing for the encounter. If that step fails you'll see:

> Finalization failed. You can still view your encounter.

The encounter and its photos were already saved, so nothing is lost. Open it with **View Encounter**. If its photos are never analysed, [report a problem](/web/getting-started/getting-help/#reporting-a-problem) with the encounter's address.

## A note on processing time

A successful submission ends with:

> Images may take a few moments to finish processing after you view the encounter.

That is expected. Thumbnails, detection and identification run in the background after upload. A recently uploaded encounter also shows a notice that images may still be processing and new ones may appear shortly.

## Related

- [Common Issues](/web/troubleshooting/common-issues/) — generic error messages, including failures before uploads start
- [Creating Encounters](/web/features/encounters/creating/) — the full submission flow these errors interrupt
- [Getting Help](/web/getting-started/getting-help/) — reporting a problem
