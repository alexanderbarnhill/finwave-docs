---
title: "Azure Blob Storage"
description: "Connect Azure storage accounts for cloud scans and server-side copies at sync"
sidebar:
  order: 2
quickRef:
  - "Settings → Storage connections → Add storage connection: display name, storage account name, SAS token or connection string"
  - "A connection lets finlaunch browse containers in New scan and lets finwave copy images server side at sync"
  - "Cloud scans run on a finwave worker using finwave's own access; the storage account must be enabled for cloud scans by finwave"
  - "SAS token: Read + List, resource types srt=sco, no IP restrictions (finwave's servers read from it at sync)"
  - "With a SAS token, the token is sent to finwave with each image URL at sync. With a connection string, finlaunch signs 1-hour read-only links and the account key stays local"
  - "Credentials are stored only in finlaunch's encrypted local database"
  - "Cloud scans read the first 128 KB of each image for EXIF and process 10,000 files at a time; very large containers take hours"
  - "Errors: 'not permitted for cloud scans' = ask finwave; 403 CannotVerifyCopySource / AuthenticationFailed = SAS expired, missing Read, or IP-restricted"
---

In this guide you will learn:

- What Azure storage connections are used for
- How to add and test a connection
- The difference between SAS token and connection string authentication
- How cloud scans and server-side copies work
- How to fix common errors

## Why connect Azure storage

If your photos live in Azure Blob Storage rather than on a local drive, finlaunch can work with them without downloading the whole archive:

1. **Cloud scans** -- A finwave cloud worker lists the container and reads image headers, and the results come back into finlaunch like a local scan.
2. **Server-side copies at sync** -- Images are copied directly from your storage account to finwave's storage. They never pass through your computer.

![Cloud scans run on a finwave worker with finwave's own access; at sync, finlaunch sends read URLs and finwave copies images directly from your storage account.](/diagrams/desktop/desk-azure-cloud-scan-and-copy.svg)

## Adding a connection

Open **Settings** and find **Storage connections**. Click **Add storage connection** and fill in:

- **Display name** -- a label for the connection
- **Storage account name** -- the name before `.blob.core.windows.net`
- **Authentication** -- **SAS token** or **Connection string**, and the value

![Settings, Storage connections: the Add storage connection form with display name, storage account name and SAS token.](/screenshots/desktop/onboarding/desk-azure-add-connection.png)

Click **Add connection**. Use the test button on a connection to check it, and the menu to **Edit** or **Remove** it. When editing, re-enter the token or connection string to save changes.

Credentials are stored in finlaunch's encrypted local database on this machine. finlaunch uses them to browse your containers directly from your computer and, at sync, to give finwave read access to the images being copied (see below).

## SAS token authentication

A SAS (shared access signature) token gives scoped, time-limited access. Use an account-level SAS with:

- **Permissions:** Read and List (at least)
- **Resource types:** Service, Container and Object (`srt=sco`)
- **No IP restrictions** -- at sync, finwave's servers read from your storage, not your computer

At sync, finlaunch appends the SAS token to each image's URL and sends the URLs to finwave so it can copy them. Choose the token's expiry and permissions with that in mind.

Generate a SAS in the Azure Portal under the storage account's **Shared access signature** page.

## Connection string authentication

A connection string contains the storage account key, which grants full access. finlaunch keeps the key on your machine and uses it to sign a separate read-only link for each image, valid for one hour, which is what finwave receives at sync.

This avoids handing out a long-lived token, but the key itself gives full access to the account on this machine. Use a SAS token if your policy requires scoped credentials.

![With a SAS token the token is sent to finwave in image URLs; with a connection string the key stays local and only one-hour read-only links are sent.](/diagrams/desktop/desk-azure-sas-vs-connstring.svg)

## Cloud scans

Cloud scans run on a finwave worker that reads the container with finwave's own access, not with your SAS token or connection string. The storage account must therefore be enabled for cloud scans by finwave first; otherwise the scan fails with "Storage account '…' is not permitted for cloud scans". Contact finwave to set this up.

To run one:

1. Click **New scan** and choose **Add Azure blob source** (it is enabled once you have a storage connection).
2. Browse to the container, or a folder inside it, and click **Add as source**.
3. Click **Create and run scan**.

The worker lists all blobs, reads the first 128 KB of each image for EXIF, and analyzes spreadsheets, processing 10,000 files at a time. The scan page shows live progress, and the file-type counts and image totals appear when it finishes.

:::note
A container with 100,000+ images can take several hours. If finlaunch stops waiting before the worker is done, the scan shows as failed; click **Resume cloud scan** later to collect the results.
:::

## Server-side copies at sync

When you sync a manifest built from a cloud scan:

1. finlaunch builds a read URL for each source image using your storage connection.
2. It sends the URLs to finwave in batches.
3. finwave copies each image directly from your storage account to its own storage, then ingests it as normal.

No image data passes through your computer, which is much faster for large archives. The sync preview reports "All images are in cloud storage and are copied server side." The storage connection must still exist in Settings at sync time.

## Troubleshooting

| Error | Cause | Fix |
|-------|-------|-----|
| Storage account '…' is not permitted for cloud scans | The account is not enabled for finwave cloud scans | Contact finwave |
| 403 CannotVerifyCopySource | SAS expired, or lacks Read permission | Generate a new SAS with Read + List and `srt=sco`, and update the connection |
| 403 AuthenticationFailed | SAS has IP restrictions | Remove the IP restriction, or use a connection string |
| Cloud scan shows failed | Large container, worker still running | Wait, then **Resume cloud scan** |
| Source shows "connection missing" | The storage connection was removed | Add the connection again in Settings |

## Related

- [Discovery](/desktop/discovery/discovery/) -- local and cloud scans
- [Upload Process](/desktop/onboarding/upload-process/) -- direct uploads vs server-side copies
- [Sync Troubleshooting](/desktop/sync/troubleshooting/) -- fixing sync errors
- [Security Model](/desktop/it-security/security-model/) -- how credentials are stored
