---
title: "Submissions"
description: "Follow an upload through to analysis, and track the encounters you've submitted"
sidebar:
  order: 5
quickRef:
  - "Your submissions live on your profile (user menu → Profile) under the Encounters tab, newest first, grouped by year"
  - "Upload progress: Encounter saved → per-file bars (Files N of M) → Submission complete → View Encounter"
  - "Photos go straight to storage a few at a time; 'Submission complete' means received, not yet analysed"
  - "Empty/partial gallery right after upload is normal — thumbnails and ML results arrive over the next minutes"
  - "Failed files: retry one (↻), Retry Failed (all), or Skip & Continue; add missing photos later from the encounter"
  - "Cancel upload mid-way: keep what already uploaded as an encounter, or Discard all"
  - "Encounter save failure leaves the form intact; a population encounter cap is one cause"
  - "Analysis status on encounter cards: New → In Progress → Finished"
  - "E-mails: population admins/professionals hear about new encounters; you hear when analysis status changes and about comments"
---

## What you'll learn

- How to find the encounters you've submitted
- What you see while an upload is running, and how to recover from failures
- What each processing status means
- Which notifications a submission sends

## Finding your submissions

Every encounter you submit is listed on your profile. Open the user menu and choose **Profile**, then the **Encounters** tab. Encounters are shown as a timeline, newest first and grouped by year; scroll to load older ones. Each entry shows the date, location, photographer, the confirmed individuals (or "No confirmed individuals"), the image count and the organizations the encounter belongs to. A filter at the top narrows the list by organization.

![A profile on the Encounters tab: the organization filter, the timeline grouped by year with date, location, photographer, identified individuals, image count and organization for each encounter.](/screenshots/web/features/feat-sub-profile-encounters.png)

Click an entry to open the encounter. You can also find your encounters on the [Encounters page](/web/features/encounters/browsing/) by filtering on yourself as the photographer.

## While the upload runs

After you press submit on the [submission form](/web/features/encounters/creating/), a progress card appears below the form and the page scrolls to it:

1. **Encounter saved** — the encounter record is created first, with all its metadata.
2. **Files (N of M)** — an overall progress bar plus one row per photo with its own progress bar. Photos upload directly to storage a few at a time rather than all at once, so a large batch on a slow connection keeps moving.
3. **Submission complete!** — every photo has been received. Click **View Encounter** to open it.

![The progress card mid-upload: Encounter saved, Files (5 of 8), finished photos at 100%, two still uploading and one showing Upload failed with a retry icon, and Cancel upload.](/screenshots/web/features/feat-sub-progress-card.png)

While the upload is running, finwave keeps you on this page — links elsewhere in the app don't navigate away until the submission completes or you cancel it.

:::tip[Photos may take a moment to appear]
"Submission complete" means finwave has received the files. Thumbnails are generated, the gallery is built and the ML pipeline starts after that, so for larger encounters it can be a minute or two before everything shows. **An empty or partially loaded gallery immediately after upload is normal**, not a failed upload. If photos still haven't appeared after several minutes, see [Upload Errors](/web/troubleshooting/upload-errors/).
:::

### Cancelling an upload

While photos are uploading, **Cancel upload** stops the remaining transfers. A dialog shows how many photos have already arrived and offers:

- **Keep the N** — keep the photos that already uploaded as an encounter you can finish later
- **Discard all** — delete the encounter that was just created, including anything already uploaded
- **Never mind** — carry on uploading

## Handling failures

![Diagram: a submission saves the encounter, uploads files and completes; a failed save leaves you on the form, failed files can be retried or skipped, cancelling lets you keep, discard or continue, and processing then moves the encounter from New to In progress to Finished.](/diagrams/features/feat-sub-recovery.svg)

### Image upload failures

A photo that fails shows **Upload failed** with a retry button on its row. When the batch finishes with failures, the card shows how many failed and offers:

- **Retry Failed** — try every failed photo again. Network interruptions are usually fixed by a retry.
- **Skip & Continue** — finish the encounter with the photos that did upload. You can add the missing ones later from the encounter page with **Add images**.

Empty (0-byte) files are rejected as soon as you add them to the form, with a message naming how many were empty.

### Encounter save failure

If the encounter itself can't be saved, no photos are uploaded and you stay on the form with everything you entered. The error message explains what went wrong. Common causes:

- **Network error** — check your connection and submit again
- **Encounter limit reached** — the population has a cap on its number of encounters and has reached it. Contact a population administrator.

If saving the encounter worked but the final step fails, the card says **Finalization failed. You can still view your encounter.** — the encounter and its photos exist; open it to check.

## Processing stages

Once photos arrive, the ML pipeline runs on its own. The analysis-status ring on [encounter cards](/web/features/encounters/browsing/) shows where an encounter is:

| Status | Meaning |
|---|---|
| **New** | Photos received; analysis hasn't started yet |
| **In Progress** | Detection → classification → identification is running |
| **Finished** | Analysis is done; review the results in the [annotator](/web/features/annotator/overview/) |

Processing time depends on the number of photos and current load; a typical encounter of 10–50 photos finishes within a few minutes.

## Notifications a submission sends

Each of these respects the recipient's notification preferences (user menu → **Settings** → **Notifications**):

- **New encounter** — population administrators and professionals are told once when a new encounter arrives (not the submitter). The e-mail waits until the encounter's preview image is ready so it isn't sent with a blank picture.
- **Analysis status** — when the encounter's analysis status changes (for example to finished), the submitter and the population's administrators and professionals are told; the person who made the change is skipped.
- **Comments** — a new top-level comment on your encounter notifies you. See [Comments](/web/features/comments/).

## Viewing a submitted encounter

From the encounter page you can:

- Review ML results in the annotator
- Edit encounter details (if you have permission)
- Add more photos or manage the gallery
- Read and add comments

## Related

- [Creating Encounters](/web/features/encounters/creating/) — the submission form and what each field means
- [Browsing Encounters](/web/features/encounters/browsing/) — finding encounters across the population
- [Annotator Overview](/web/features/annotator/overview/) — reviewing ML predictions on your submission
- [Editing Encounters](/web/features/encounters/editing/) — changing encounter details after submission
- [Gallery Management](/web/features/encounters/gallery-management/) — adding, removing and organising photos
