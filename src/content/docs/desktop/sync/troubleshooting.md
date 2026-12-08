---
title: "Sync Troubleshooting"
description: "Fixing common sync errors, recovering from failures and re-syncing"
sidebar:
  order: 3
quickRef:
  - "Sync can't start: check the pre-flight checks. Sync key not valid → Settings; another sync running for the population → wait"
  - "'You don't have permission to sync encounters attributed to …': ask a population admin for the contributor proxy role; other encounters still upload"
  - "502 / 503 / 5xx: transient; retried automatically, then Retry N failed re-uploads only failures"
  - "403 CannotVerifyCopySource / AuthenticationFailed (cloud sources): SAS expired, lacks Read, or IP-restricted"
  - "Files moved or renamed since discovery: they are skipped; manifest page → See files → Re-run discovery to re-link them"
  - "Held back: missing photographer, date or location with GPS (Incomplete), or organization conflict; fix on the manifest page"
  - "Images missing on finwave after sync: check Pipeline first; then Reset to pending and sync again"
  - "Cloud scan shows failed on huge containers: the worker may still run; Resume cloud scan later"
  - "Legacy 'Conflict' encounters: just sync again; the existing encounter is reused"
---

In this guide you will learn:

- How to diagnose the most common sync errors
- How to recover from partial syncs and server errors
- When to use Retry, Resync individuals only and Reset to pending

![Map from sync symptoms to fixes: pre-flight checks, contributor proxy role, Retry, a new SAS token, re-running discovery, Resync individuals only, Reset to pending, Resume cloud scan.](/diagrams/desktop/desk-synctrouble-decision.svg)

## The sync won't start

Open **Preview sync** and read the pre-flight checks. **Start sync** is disabled (hover it for the reason) when:

- **The sync key isn't valid** -- open **Settings → Account**. If it says **Access denied**, finlaunch access isn't enabled for your account yet; see [Initial Setup](/desktop/getting-started/setup/#step-2-request-access-first-time-only). Otherwise click **Re-provision**.
- **Another sync is running for this population** -- only one sync per population runs at a time. Start this one when it finishes.
- **No approved encounters have a license, or everything is already on finwave** -- assign licenses in the pre-sync review, or there is nothing left to sync.

## "You don't have permission to sync encounters attributed to …"

Each encounter is submitted under its photographer's account. Before uploading, finlaunch asks finwave which photographers you may submit for. If you may not submit for some of them, the sync names them, skips their encounters, and uploads the rest.

**Fix:** ask a population administrator for the contributor proxy role in that population (or re-attribute those photos to yourself), then sync again.

## 502 / 503 / other server errors

These are transient: finwave was briefly overloaded or restarting.

**What happens:** finlaunch retries automatically (commits and server-side copies up to 3 times, waiting 2 and 4 seconds; file uploads up to 3 times, waiting about 5 and 10 seconds). If retries run out, the image or encounter is reported as failed and the run continues.

**Fix:** click **Retry N failed** on the sync card. Only what failed is uploaded again.

## 403 CannotVerifyCopySource or AuthenticationFailed

These happen when syncing images from Azure Blob Storage and finwave cannot read your storage account.

**Causes:**
- the SAS token has expired
- the SAS token lacks Read permission or the right resource types (`srt=sco`)
- the SAS token has IP restrictions (finwave's servers read from a different address than your computer)

**Fix:** in **Settings → Storage connections**, edit the connection with a new SAS (Read + List, `srt=sco`, no IP restrictions), or use a connection string. Then retry. See [Azure Blob Storage](/desktop/onboarding/azure-storage/).

## "Failed to save upload session"

An upload session could not be saved on the server.

**Fix:** click **Retry**. Uploads are keyed by encounter and file, so a retry continues the existing session rather than creating a duplicate.

## Files moved or renamed since discovery

If you renamed, moved or deleted files after discovery, the manifest page, the pre-sync review and the Sync page show how many. At sync those files are skipped (each shows as an error) and the rest of each encounter still uploads, so the encounter ends up partly synced.

**Fix:**
1. On the manifest page, click **See files** on the banner.
2. Click **Re-run discovery**. finlaunch searches the scan's folders for each file by name and size, or for a renamed file by size, EXIF capture time and camera, and re-links the ones it finds without creating a new version. Use **Look in another folder** for files moved elsewhere.
3. Sync again. Only the missing images are uploaded.

:::note
The count is of files, not encounters: one renamed file in an encounter of ten images counts as one. Cloud-stored images are not checked, because they are copied server side.
:::

## Encounters held back or incomplete

Encounters missing a photographer, a date, or a location with GPS coordinates are held back at approval and shown as **Incomplete** in the pre-sync review, with the reason. Encounters whose photographer is not a member of an assigned organization are also held back (left unticked), but are not Incomplete. The full list is in [Why an encounter is held back](/desktop/discovery/manifest-editing/#why-an-encounter-is-held-back).

| Reason | Fix |
|--------|-----|
| Unresolved photographer | Map the name on the manifest's Photographers tab, or pick a default photographer |
| No date | Edit the encounter |
| No location / no GPS | Set a location on the manifest's Locations tab, or edit the encounter |
| Photographer not in assigned organization | Remove the organization, or ask the organization to add the photographer |

After fixing, include the encounter in sync from its encounter editor or approve it in the pre-sync review.

## Images missing on finwave after a sync

1. Open **Pipeline** on the manifest's Sync page row. Images may still be **In storage** or **Saved to finwave** while finwave processes them, or listed as **Failed** with a reason.
2. If images are genuinely missing, use **⋮ → Reset to pending**, then preview and start the sync again. Images finwave already has are recognized and not uploaded again; missing ones are uploaded.

If only the individuals are wrong, use **⋮ → Resync individuals only**; it updates the encounters without re-uploading images.

## Encounters marked "Conflict"

Older versions of finlaunch marked an encounter **Conflict** when a matching encounter already existed on finwave. The current version reuses the existing encounter and uploads any missing images.

**Fix:** sync again.

## Cloud scan stuck or failed

Cloud scans of large Azure containers (100,000+ images) can take several hours. If finlaunch stops waiting first, the scan shows as failed while the cloud worker carries on.

**Fix:** open the scan and click **Resume cloud scan** later to collect the results. If the scan fails with "not permitted for cloud scans", the storage account isn't enabled for cloud scans; contact finwave.

## Related

- [How Sync Works](/desktop/sync/how-sync-works/) -- the sync pipeline
- [Sync Configuration](/desktop/sync/configuration/) -- the sync key and reset
- [Azure Blob Storage](/desktop/onboarding/azure-storage/) -- storage connection setup
- [Getting Help](/desktop/getting-started/getting-help/) -- sending logs to finwave
