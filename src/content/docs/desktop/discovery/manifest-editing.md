---
title: "Manifest Editing"
description: "The manifest page: approval checklist, tabs, encounter editor and approving"
sidebar:
  order: 3
quickRef:
  - "Header: Tree view, Approve (draft) or Go to Sync (approved), Sources & rules, and More actions (⋮)"
  - "Held back from sync: no date, no location name or GPS, unmapped or missing photographer, organization conflict"
  - "Checklist: organizations, photographers, locations (required); identifiers, low confidence (optional). Approve is only blocked when every encounter is held back"
  - "Tabs: Encounters, Photographers, Individuals, Locations, Attribution, Field rules"
  - "Click an encounter to edit date, location (search, type coordinates or click the map), photographer, individuals, organizations, license"
  - "Tree view: Skip a folder (keep, don't sync), Exclude it, or move it to another or a new encounter"
  - "Approve opens 'Review before approving': tick which encounters sync, then Approve vN with N encounters"
  - "More actions: switch version, Regenerate preview / Revert to draft, copy or send rules and preview, export, delete"
---

In this guide you will learn:

- How the manifest page is laid out
- How to use the approval checklist
- How to fix encounters, locations and folders
- How to approve a manifest

## The manifest page

Open a manifest from the sidebar, or with **Generate manifest** / **Open manifest** on a scan page. The header shows the population, the scan name, the version (for example `v2`) and its status: **Draft**, **Approved**, **Synced** or **Superseded**.

Header actions:

- **Tree view** -- the folder tree and the encounters built from it. See [Folders and the tree view](#folders-and-the-tree-view).
- **Approve** (drafts) -- opens [Review before approving](#approving). Hover it for the reason if it is disabled.
- **Go to Sync** (approved versions) -- opens the Sync page.
- **Sources & rules** -- the data sources, the source trust order, identifier verification and identifier alias rules. See [Sources and rules](#sources-and-rules).
- **More actions** (⋮) -- switch between versions; **Regenerate preview** (drafts) or **Revert to draft** (approved); **Copy rules as JSON**, **Send rules to finwave**, **Copy preview as JSON**, **Send preview to finwave**; **Export manifest file**; **Delete manifest**.

![The manifest page with header actions, the Before you approve checklist, the manifest summary and the Encounters tab.](/screenshots/desktop/discovery/desk-manedit-manifest-page.png)

When a manifest is first opened, finlaunch builds a **preview** of its encounters. Progress shows on the Encounters tab and in the task center.

## The approval checklist

**Before you approve** (titled **Approval checklist** on approved versions) lists what still needs attention. Click an item to jump to the tab that fixes it.

| Check | Required | When it fails |
|-------|----------|---------------|
| Organizations match their photographers | Yes | Encounters assigned to an organization their photographer is not a member of |
| Every photographer maps to a finwave user | Yes | Names not mapped yet, or encounters with no photographer and no default |
| Every encounter has a location with coordinates | Yes | Encounters missing a location name or GPS point |
| Individual identifiers match the catalog | Optional | Identifiers not in the population catalog are left off on sync |
| Low-confidence encounters reviewed | Optional | Low-confidence encounters nobody has opened and saved or marked reviewed |

Encounters that fail a required check are **held back**: they are left out of the sync while the rest of the manifest can still be approved. **Approve** is only disabled while checks are still running, or when every encounter is held back. Passed checks collapse into a **Passed** row.

### Why an encounter is held back

This is the complete list. An encounter is held back if it has:

| Reason | Shown in | After approval |
|--------|----------|----------------|
| No date | Encounters tab (**No date** icon). There is no checklist item for it | **Incomplete**: can't sync until the date is filled in |
| No location name, or no GPS point | Checklist: location item; Locations tab | **Incomplete** until both are set |
| A photographer name that is not mapped, or no photographer and no default photographer | Checklist: photographer item; Photographers tab | **Incomplete** until mapped or a default is set |
| An organization its photographer is not a member of | Checklist: organization item; Attribution tab | Left unticked, but you can include it; finwave keeps only the organizations the photographer belongs to |

Held-back encounters start unticked in [Review before approving](#approving). Ticking one that is missing a date, location or photographer doesn't make it sync: it stays **Incomplete** in the [pre-sync review](/desktop/onboarding/pre-sync-review/) until the data is fixed. Identifiers not in the catalog and low confidence never hold an encounter back. Licenses don't either: every encounter gets a derived license when it is prepared (see [Attribution and Licenses](/desktop/discovery/attribution-and-licenses/)). If an approved encounter has no license anyway (for example one prepared by an older finlaunch), the sync leaves it out until it has one.

![Required for sync (organization, photographer, location, date) hold an encounter back when they fail; optional checks (identifiers, low confidence) do not block approval.](/diagrams/desktop/desk-manedit-holdback-logic.svg)

Next to the checklist, **This manifest** shows the encounter, image, photographer and individual counts, the date range, the source scan and, once approved, who approved it.

## Tabs

### Encounters

Every encounter with its date, location, photographer, image count, individuals, license and confidence. An icon at the start of each row shows its most important problem (for example unresolved photographer, no date, no location, or an identifier not in the catalog).

Filter chips narrow the list: **All**, **Needs review**, **Unresolved photographer**, **No location**, **Unknown individual**, **Outside organization**, **Low confidence, not reviewed**, **Reviewed**, and (once approved) **Skipped on sync**. With the low-confidence filter on, **Mark N reviewed** clears that checklist item for the encounters shown. Search matches date, location and photographer. Click a row to open the encounter editor.

### Photographers

Maps every photographer name found in the data to a finwave user. See [Photographer Resolution](/desktop/discovery/photographer-resolution/).

### Individuals

Matches identifiers found in folder names, file names and spreadsheets against the population catalog. See [Individuals and the Catalog](/desktop/discovery/individual-resolution/).

### Locations

Groups encounters by location, showing where each location came from, how many encounters use it and its coordinates. Every encounter needs a location name **and** GPS coordinates to sync.

- **Set coordinates** on a named location that has no GPS point, or **Change** one that does.
- **Set one location for** **All encounters**, **Missing location**, or **Selected** encounters you choose, then **Select location**. Setting a location for all encounters replaces existing ones; encounters you edited one by one keep their own. **Undo** reverses the last batch.

Pick a location by searching locations already on finwave or typing a new name, then click the map to place the point or type the latitude and longitude.

### Attribution

Which organizations the encounters are submitted under and which license they carry. See [Attribution and Licenses](/desktop/discovery/attribution-and-licenses/).

### Field rules

How each field (date, location name, GPS coordinates, photographer, individuals and encounter grouping) is derived, in priority order, and the share of encounters it filled. For fusion manifests the order is changed in **Sources & rules**. For older rule-based manifests, **Edit rules** opens the field rule editor, where each field's source can be EXIF, IPTC, folder name, file name, spreadsheet columns, manual or none. Folder and file name sources use a path pattern and a date format such as `YYYY-MM-DD`, `YYYYMMDD`, `DD-MM-YYYY` or `MM-DD-YYYY`. Change a rule and regenerate to apply it.

## Editing an encounter

Click an encounter to open the editor. You can change:

- **Date** (required)
- **Photographer** (required)
- **Location** (required) -- search, type coordinates, or click the map
- **Individuals** -- add animals from the population catalog; catalog matches show in green. Add missing animals on the Individuals tab first
- **Organizations** -- organizations you belong to; the photographer must also be a member of each one
- **License** -- or **Use derived licence** to go back to the automatic license

**Where each value came from** shows the source of each field. Saving a low-confidence encounter marks it reviewed. On approved manifests, **Include in sync** / **Skip on sync** controls whether the encounter syncs.

Editing an approved version creates a new draft version; the approved version stays as it is.

## Folders and the tree view

**Tree view** shows the scanned folders next to the encounters built from them. On a draft, each folder's menu offers:

- **Skip (keep, don't sync)** -- the folder stays in its encounter but its images are not synced.
- **Exclude (wrong or irrelevant)** -- detaches the folder from its encounter.
- **Move to an encounter…** -- then click the encounter to move it into.
- **Move to a new encounter**.
- **Undo skip** / **Undo exclude**.

Skipped folders stay on disk and are not onboarded. Excluded folders leave this and future versions. An image belongs to only one encounter. Folder changes regenerate the preview, and are locked once the manifest has been synced.

## Moved or missing files

If files were moved, renamed or deleted after the scan, a banner shows how many. Click **See files** to list them by folder. In that drawer:

- **Re-run discovery** searches the scan's folders for each file by name and size, or for a renamed file by size, EXIF capture time and camera, and re-links the ones it finds without creating a new version.
- **Look in another folder** searches a folder outside the scan.
- **Check again** and **Copy file list** are also available.

Files still missing are skipped on sync.

## Sources and rules

The **Sources & rules** drawer shows:

- **Data sources** -- how many images and spreadsheets feed the manifest, and how each spreadsheet is used.
- **Source trust order** (fusion manifests) -- drag sources or use the arrows to reorder, then **Save order and regenerate**. Applies to this manifest only; locked on approved versions.
- **Identifier verification** -- the population's ID format. Shared by every manifest in the population.
- **Identifier alias rules** -- collapse identifier variants (for example `ML001` / `MR001` to `M001`, recording the side) with a live tester. Shared with the web app's population settings; saving needs a population administrator or professional role.

## Approving

When the checklist is ready, click **Approve**. **Review before approving** lists every encounter:

- Encounters that are [held back](#why-an-encounter-is-held-back) (missing a date or location, with no photographer or an unmapped photographer name, or with an organization conflict) start unticked; ready encounters are ticked.
- **Select all**, **Only ready** and **Include flagged** change the selection; filter by **All**, **Ready** or **Flagged**.
- Select an encounter to see thumbnails, its fields and their sources, and **Include in sync** or **Hold back from sync**. **Fix fields in the encounter editor** opens the editor.

![Review before approving: ready encounters ticked, flagged ones held back, details of the selected encounter, and the Approve button with the encounter count.](/screenshots/desktop/discovery/desk-manedit-review-before-approving.png)

The footer shows how many encounters will sync and how many are held back. Click **Approve vN with N encounters**. finlaunch approves the version, prepares the encounters for sync and marks the ticked ones to sync. Nothing is uploaded at this point. When it finishes you are back on the manifest page, with a shortcut to **Go to Sync**.

Approving registers a summary of the manifest (version, grouping rules, and encounter and image counts) with finwave, where population administrators can see it. To fine-tune individual encounters after approval, use the [pre-sync review](/desktop/onboarding/pre-sync-review/).

## Related

- [Manifesting](/desktop/discovery/manifesting/) -- how encounters are built and versions work
- [Photographer Resolution](/desktop/discovery/photographer-resolution/) -- the Photographers tab
- [Individuals and the Catalog](/desktop/discovery/individual-resolution/) -- the Individuals tab
- [Attribution and Licenses](/desktop/discovery/attribution-and-licenses/) -- the Attribution tab
- [How Sync Works](/desktop/sync/how-sync-works/) -- what happens after approval
