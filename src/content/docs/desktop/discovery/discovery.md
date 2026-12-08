---
title: "Discovery"
description: "Scanning local folders and Azure blob storage, what discovery reads, and supported file types"
sidebar:
  order: 1
quickRef:
  - "A scan page has three stages: Scan (index files) → Discover (read metadata) → Manifest (group into encounters)"
  - "New scan: pick a population, name it, add local folders and/or Azure blob locations, optional file-type filter, recursive on/off"
  - "Scanning and discovery are local and upload nothing. Azure sources are scanned by a finwave cloud worker"
  - "File categories: Image (incl. RAW and HEIC), Spreadsheet, Document, Presentation, Database, Data, Other"
  - "Discovery reads image EXIF/IPTC, spreadsheet columns and sample rows, and folder-name patterns with confidence scores"
  - "Known spreadsheet formats (Wildbook / Flukebook, FinBase, finFindR, Darwin Core Archive) show a banner: Auto-map or Manual"
  - "Failed scan: reconnect the drive or fix the source, then Run again. Cloud scans can be resumed"
  - "Next step after discovery: Generate manifest (or Open manifest if one exists)"
---

In this guide you will learn:

- How to create and run a scan
- Which file types are recognized
- What discovery reads from your files
- What happens next

## What discovery does

Every scan has its own page with three stages:

1. **Scan** -- Indexes every file in the scan's sources and classifies it by type. Nothing is uploaded.
2. **Discover** -- Reads image EXIF, spreadsheets and folder names for dates, places, photographers and IDs.
3. **Manifest** -- Generates a manifest that groups the photos into encounters. See [Manifesting](/desktop/discovery/manifesting/).

![A scan's three stages: Scan indexes files, Discover reads EXIF, spreadsheets and folder names, and Manifest groups the photos into encounters.](/diagrams/desktop/desk-disc-scan-stages.svg)

Each stage shows its progress and the action for the next step. Scanning and discovery of local folders run entirely on your machine.

## Creating a scan

Click **New scan** on the workspace, or at the bottom of a population in the sidebar. In the drawer:

- **Population** -- the population the scan, its discovery and its manifests belong to (fixed when you start from a population's section).
- **Name** -- for example "2026 field season". The name can be changed later with **Rename**.
- **Sources** -- click **Add local directory** to pick one or more folders, or **Add Azure blob source** to browse a storage account and add a container or folder. Azure sources need a storage connection in Settings first; see [Azure Blob Storage](/desktop/onboarding/azure-storage/).
- **File types** (optional) -- type extensions such as `jpg` or `csv` and press Enter. Leave empty to include everything.
- **Scan subdirectories recursively** -- on by default. Turn it off to index only the top level of each source.

![The New scan drawer with a population, the name 2026 field season, one local folder as a source and the recursive option on.](/screenshots/desktop/discovery/desk-disc-new-scan-drawer.png)

Click **Create and run scan**. The scan runs in the background; you can keep working, and its progress shows on the scan page and in the task center.

## Supported file types

| Category | Extensions |
|----------|-----------|
| Image | `.jpg`, `.jpeg`, `.png`, `.tif`, `.tiff`, `.bmp`, `.gif`, `.webp`, `.heic`, `.heif`, and RAW `.cr2`, `.nef`, `.arw`, `.dng`, `.orf`, `.rw2` |
| Spreadsheet | `.xlsx`, `.xls`, `.csv`, `.tsv` |
| Document | `.pdf`, `.docx`, `.doc` |
| Presentation | `.pptx`, `.ppt` |
| Database | `.mdb`, `.accdb`, `.sqlite`, `.db` |
| Data | `.json`, `.xml`, `.yaml`, `.yml` |
| Other | Everything else (counted, not processed further) |

## Scan results

When the scan finishes, the **Scan** stage shows how many files were indexed from how many sources. The **Sources** list shows whether each source is reachable, and the **Files** tree shows every file and folder, with **Expand all**, **Collapse all** and category filter chips. Large trees scroll smoothly; only the rows on screen are drawn.

If a scan fails, a banner explains why. If a source is not reachable (for example an unplugged drive), reconnect it or fix the path, then click **Run again**. Nothing has been uploaded at that point.

## Running discovery

Click **Run discovery**. Discovery works through three steps and shows its progress:

- **Reading image EXIF** -- date and time (DateTimeOriginal or DateTimeDigitized), GPS coordinates, camera make and model, plus IPTC/XMP caption, keywords, creator and location.
- **Parsing spreadsheets** -- sheet names, column headers, sample rows, and **candidate columns** that look like dates, coordinates, individual IDs or photographer names.
- **Reading folder names** -- date, location, individual ID and photographer patterns in folder names, each with a confidence score.

## What discovery found

After discovery, **What discovery found** has three expandable sections:

- **Images** -- totals, how many have GPS and a date, the date range and cameras. Expand for a per-file table filtered by **All**, **Has GPS** or **No GPS**.
- **Spreadsheets** -- each spreadsheet's columns (candidate columns highlighted), sample rows and any read errors.
- **Folder patterns** -- each pattern's type, value, folder and confidence.

![A scan page after discovery: stage strip, image totals with GPS and dates, spreadsheet and folder pattern sections, and the Generate manifest action.](/screenshots/desktop/discovery/desk-disc-scan-page.png)

:::note
Large collections (100,000+ images) can take a while to discover. Progress shows the current step, a count and the file being read.
:::

## Known formats

If a spreadsheet matches a known data format (Wildbook / Flukebook, FinBase, finFindR or Darwin Core Archive), a **Known format detected** banner shows the confidence and how many columns matched. **Auto-map** generates the manifest using that format; **Manual** dismisses the banner so you map columns yourself.

## Next step

The right-hand rail shows the next step. When discovery is done, click **Generate manifest** (or **Open manifest** if the scan already has one). You can run discovery again, or generate the manifest again, from the stage strip at any time.

## Azure Blob Storage sources

A scan with Azure sources is submitted to a finwave cloud worker, which lists the blobs and reads image headers without downloading whole files. The scan page shows live progress. If the app stops waiting before the worker finishes (very large containers can take hours), the scan shows as failed; click **Resume cloud scan** to collect the results once the worker is done. See [Azure Blob Storage](/desktop/onboarding/azure-storage/).

## Related

- [Manifesting](/desktop/discovery/manifesting/) -- turn discovery results into encounters
- [Manifest Editing](/desktop/discovery/manifest-editing/) -- review and approve the manifest
- [Azure Blob Storage](/desktop/onboarding/azure-storage/) -- cloud sources
- [Directory Management](/desktop/discovery/directory-management/) -- scan sources and moved files
