---
title: "Directory Management"
description: "Scan sources, watched directories, unreachable drives and moved files"
sidebar:
  order: 7
quickRef:
  - "Folders are chosen per scan: New scan → Add local directory (or Add Azure blob source)"
  - "Approving a manifest registers its scan's local folders as watched directories (count shown on the Workspace)"
  - "finlaunch does not monitor folders for new files. To pick up new photos, run the scan again (Run again on the scan page)"
  - "Scan page Sources list shows each source as reachable, not found, or Azure (connection missing if the storage connection was removed)"
  - "Unplugged drive: reconnect it or fix the path, then Run again. Nothing is uploaded by a scan"
  - "Files moved after discovery: manifest page banner → See files → Re-run discovery re-links them by name, size, capture time and camera"
  - "Deleting a scan removes it and its discovery results from finlaunch only; files on disk are never touched"
---

In this guide you will learn:

- Where you choose the folders finlaunch reads
- What watched directories are
- How to handle unreachable drives and moved files
- What removing or deleting does (and doesn't) do

## Choosing folders

Folders are chosen per scan. In the **New scan** drawer, click **Add local directory** to pick one or more folders, or **Add Azure blob source** for cloud storage. A folder nested inside another selected folder is already covered by its parent. See [Discovery](/desktop/discovery/discovery/#creating-a-scan).

## Scan sources

Each scan page lists its **Sources** with their state:

| State | Meaning |
|-------|---------|
| **reachable** | The folder exists and can be read |
| **not found** | The folder is missing, for example an unplugged external drive |
| **Azure** | An Azure Blob Storage source |
| **connection missing** | The Azure storage connection this source used was removed in Settings |

If a scan fails because a source is not reachable, reconnect the drive or fix the path, then click **Run again**. A scan never uploads anything.

On macOS, finlaunch reports a permission error if it isn't allowed to read a folder, instead of returning an empty scan. Grant access in System Settings and run the scan again.

## Watched directories

When you approve a manifest, finlaunch registers its scan's local folders as **watched directories**. The workspace's **Connection** panel shows how many there are (and how many are paused). Each one records its path, status (watching, paused), file and image counts, last scan date, and the scan and manifest it came from.

finlaunch does not monitor these folders for new files and does not sync automatically. To bring in photos added since the last scan, open the scan and click **Run again** in the Scan stage, run discovery again, and generate a new manifest version.

![To add new photos: run the scan again, run discovery, generate a new manifest version, then approve and sync; finlaunch does not watch folders automatically.](/diagrams/desktop/desk-dirmgmt-new-photos-cycle.svg)

## Files moved or renamed after discovery

If you rename, move or delete files after discovery, the manifest page shows a banner with the number of files moved or missing. Click **See files**, then:

- **Re-run discovery** searches the scan's folders for each file by name and size (or, for renamed files, by size, EXIF capture time and camera) and re-links the ones it finds, without creating a new manifest version.
- **Look in another folder** searches somewhere outside the scan's folders.

![Recovering moved files: the banner opens the file list, re-run discovery or look in another folder re-links them, and files still missing are skipped at sync.](/diagrams/desktop/desk-dirmgmt-relink-moved-files.svg)

Files that are still missing are skipped at sync; the rest of each encounter still uploads. See [Sync Troubleshooting](/desktop/sync/troubleshooting/#files-moved-or-renamed-since-discovery).

## Removing and deleting

- **Delete** on a scan page removes the scan and its discovery results from finlaunch. Files on disk are not touched.
- **Delete manifest** (manifest page, **More actions**) removes that manifest version. If it was the approved version, the previous version becomes current again.

finlaunch never modifies, renames or deletes files in your folders.

## Related

- [Discovery](/desktop/discovery/discovery/) -- creating and running scans
- [Manifest Editing](/desktop/discovery/manifest-editing/#moved-or-missing-files) -- the moved files drawer
- [Azure Blob Storage](/desktop/onboarding/azure-storage/) -- cloud sources
