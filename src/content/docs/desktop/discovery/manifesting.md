---
title: "Manifesting"
description: "How finlaunch turns discovery results into encounters, and how manifest versions work"
sidebar:
  order: 2
quickRef:
  - "A manifest groups discovered photos into encounters and records where each field came from"
  - "New manifests use fusion: every source is read and ranked by a trust order when values disagree"
  - "Default trust order: Spreadsheet → Folder names → File names → IPTC → EXIF. Change it per manifest in Sources & rules"
  - "Photos group by date + location + photographer, or by encounter folder (YYYYMMDD_NNN) matched to a spreadsheet key column"
  - "To sync, an encounter needs a date, a location name with GPS, and a photographer mapped to a finwave user"
  - "Each encounter gets a confidence (High/Medium/Low); low-confidence ones are flagged for review"
  - "Duplicates, resized copies and system files (macOS ._ files, thumbnails) are left out automatically"
  - "Versions: Draft → Approved → Synced. Approving supersedes the scan's other versions; editing an approved version creates a new draft"
---

In this guide you will learn:

- What a manifest is
- How finlaunch groups photos into encounters and chooses field values
- What an encounter needs before it can sync
- How manifest versions work

## What a manifest is

A manifest is a versioned description of how your archive maps onto finwave encounters: which photos belong together, and where each encounter's date, location, photographer and individuals come from. It is generated from a scan's [discovery](/desktop/discovery/discovery/) results, then reviewed and approved on the [manifest page](/desktop/discovery/manifest-editing/). Only approved manifests can be synced.

## How encounters are built

New manifests use **fusion**. finlaunch reads every available source for every photo (spreadsheets, folder names, file names, IPTC and EXIF metadata) and combines them.

**Source trust order.** When sources disagree, the more trusted source wins. The default order, most trusted first:

1. Spreadsheet (human-curated tabular data)
2. Folder names (dates, sites and IDs parsed from the path)
3. File names
4. IPTC metadata (embedded creator, location and keywords)
5. EXIF metadata (camera date, GPS and artist)

You can reorder the sources for one manifest under **Sources & rules**; saving regenerates the preview.

![Fusion: spreadsheet, folder names, file names, IPTC and EXIF feed each encounter field, with the most trusted source winning, and each encounter gets a High, Medium or Low confidence.](/diagrams/desktop/desk-manifest-fusion.svg)

**Grouping.** Photos are grouped into encounters by date, location and photographer. If the archive uses one folder per encounter (folder names like `20240715_001`) and a spreadsheet has a matching encounter-key column, finlaunch groups by those folders and matches each one to its spreadsheet row instead.

**Spreadsheet matching.** Spreadsheet rows are matched to photos using the individuals in each photo, place names in file or folder names, the photographer, GPS and camera. When finlaunch can't tell which row applies, it leaves the value blank and gives the encounter a lower confidence instead of guessing.

**Confidence.** Each encounter gets a confidence of **High**, **Medium** or **Low** depending on how strongly its grouping and fields are supported. Low-confidence encounters are flagged on the approval checklist so you can check them.

**Left out automatically.** Duplicate photos, resized copies and system files (such as macOS `._` files and thumbnails) are not counted as encounter images. The manifest preview shows how many images the scan found, how many are valid, and how many were excluded or skipped.

Regenerating a manifest from the same scan produces the same encounters every time.

## What an encounter needs to sync

| Field | Needed for sync | Notes |
|-------|-----------------|-------|
| Date | Yes | |
| Location | Yes | A location name **and** GPS coordinates |
| Photographer | Yes | A name mapped to a finwave user, or a default photographer. See [Photographer Resolution](/desktop/discovery/photographer-resolution/) |
| Individuals | No | Identifiers must match the population catalog to be included. See [Individuals and the Catalog](/desktop/discovery/individual-resolution/) |
| License | Yes | Derived automatically for every encounter, so it never holds one back. See [Attribution and Licenses](/desktop/discovery/attribution-and-licenses/) |

Encounters missing a date, location or photographer are **held back** from sync, and so are encounters assigned to an organization their photographer is not a member of. The rest of the manifest can still be approved and synced. See [Why an encounter is held back](/desktop/discovery/manifest-editing/#why-an-encounter-is-held-back).

## Identifier parsing

Individual IDs are recognized using your population's identifier verification (the format of its ID codes) and its identifier alias rules (for example, `ML001` and `MR001` as left and right photos of `M001`). Both are shared with the web app's population settings and can be viewed in **Sources & rules**. See [Individuals and the Catalog](/desktop/discovery/individual-resolution/).

## Versions

| Status | Meaning |
|--------|---------|
| **Draft** | Editable. Edits change this version in place |
| **Approved** | Locked and ready to sync |
| **Synced** | Encounters from this version have been uploaded |
| **Superseded** | Any other version of the same scan, once a version is approved |

![Manifest versions: a draft is approved and then synced; editing an approved version creates a new draft; approving a version supersedes the others.](/diagrams/desktop/desk-manifest-version-states.svg)

Editing an approved or superseded version (for example, changing a location or an encounter) creates a new draft version and leaves the approved one as it is. **Revert to draft** makes an approved version editable again. Switch versions from the manifest page's **More actions** menu or from the version label in the sidebar.

Folder changes (skipping or moving folders) are locked once a manifest has been synced, to keep the uploaded data consistent.

## Older rule-based manifests

Manifests created by earlier versions of finlaunch may use rule-based grouping (by folder, by time proximity, or by spreadsheet). Their field sources and path patterns are edited on the **Field rules** tab. See [Manifest Editing](/desktop/discovery/manifest-editing/#field-rules).

## Related

- [Manifest Editing](/desktop/discovery/manifest-editing/) -- the manifest page, checklist and approval
- [Discovery](/desktop/discovery/discovery/) -- where the inputs come from
- [Photographer Resolution](/desktop/discovery/photographer-resolution/) -- mapping names to finwave users
- [Individuals and the Catalog](/desktop/discovery/individual-resolution/) -- matching identifiers
