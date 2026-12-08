---
title: "Pre-Sync Review"
description: "Review, approve and adjust prepared encounters one by one before uploading"
sidebar:
  order: 3
quickRef:
  - "Optional per-encounter review of an approved manifest. Open it from Sync → ⋮ → Open pre-sync review, or from the Attribution tab"
  - "Approving a manifest already prepares the encounters and marks the ticked ones Approved; use this page to fine-tune"
  - "Statuses: Pending, Approved (will sync), Denied (counted as excluded), Incomplete (missing data, can't be approved; the row shows why)"
  - "Needed to sync: date, location name, GPS, resolved photographer, license"
  - "Edit date, photographer, location name and coordinates, and known individuals (chips: Enter to add, × to remove)"
  - "License row: Apply to selected, Use derived licence, Re-derive all. A warning shows when a pick is less restrictive than derived"
  - "Adding an organization to one encounter also applies it to that photographer's other encounters"
  - "List or map view; filter All / Pending / Approved / Denied. Re-materialize regenerates encounters from the manifest"
  - "Amber banner = files moved or renamed since the scan; sync skips them until discovery runs again"
---

In this guide you will learn:

- When to use the pre-sync review
- What an encounter needs before it can sync
- How to approve, deny and edit encounters
- How to set licenses and organizations

## When to use it

When you approve a manifest, finlaunch prepares (materializes) its encounters for sync and marks the ones you ticked as **Approved**. Most of the time you can go straight to the Sync page.

The pre-sync review is for adjusting prepared encounters one by one: approving or denying individual encounters, editing fields, and setting licenses and organizations. Open it from the Sync page (**⋮ → Open pre-sync review** on a manifest row), from the Attribution tab, or from a pre-flight check that needs it.

The header shows the manifest version, the encounter and image counts, and a **Sync N Encounters** button that takes you to the Sync page.

If a manifest has not been prepared yet, the page offers **Materialize Encounters**. Preparing runs four steps: build encounters from the manifest, resolve photographer aliases, clear previous data, and save the encounters to the local database.

## Encounter completeness

| Field | Needed to sync | How to fix if missing |
|-------|----------------|----------------------|
| Date | Yes | Edit the encounter |
| Location name | Yes | Edit the encounter, or set a location on the manifest's Locations tab |
| GPS coordinates | Yes | Edit the encounter, or set a location on the manifest's Locations tab |
| Photographer | Yes | Pick a user when editing, or map the name on the manifest's Photographers tab |
| License | Yes | Set automatically; adjust with the License row |

Encounters missing a date, location or photographer are **Incomplete** and show the reason. They can't be approved until fixed; fixing the missing data promotes them to **Pending**.

## Review statuses

- **Pending** -- complete, not yet approved.
- **Approved** -- included in the next sync.
- **Denied** -- excluded from sync, along with its images.
- **Incomplete** -- missing required data.

![Pre-sync review statuses: incomplete encounters become pending when fixed, then approved for the next sync or denied; Reset All returns them to pending.](/diagrams/desktop/desk-presync-status-machine.svg)

The stats bar shows the total and the **approved**, **pending** and **excluded** (denied) counts with their image totals, plus how many encounters are already synced or partly synced. Incomplete encounters have no count of their own: each incomplete row shows its status and the reason.

## Approving and denying

Select encounters with the checkboxes, then use the **Review** row:

- **Approve (N)** / **Deny (N)** -- the selected encounters
- **Approve All** -- every pending encounter
- **Reset All** -- every encounter back to pending

![The pre-sync review: status counts, review, license and tools actions, and encounter rows with approve and deny buttons.](/screenshots/desktop/onboarding/desk-presync-review-page.png)

Each row also has approve and deny buttons. The **Tools** row has **Re-materialize** (regenerate the encounters from the manifest) and **Copy JSON** (copy to clipboard or **Send to finwave**).

## Licenses

Each encounter's license is derived automatically: the most restrictive default of its photographer and its organizations, or Public open access if none is set. See [Attribution and Licenses](/desktop/discovery/attribution-and-licenses/).

The **License** row works on the selected encounters:

- pick a license and click **Apply to selected (N)**
- **Use derived licence** clears hand-picked licenses on the selected encounters
- **Re-derive all** applies the license rule to every encounter, keeping hand-picked ones

If a chosen license is less restrictive than the derived one, a warning explains that the photographer or an organization asked for more protection, with a **Use derived licence** link. Each encounter's license can also be changed from its row.

## Organizations

Each encounter can be assigned to one or more organizations. Click **Org** on a row to add or remove organizations; the photographer's organizations are offered. Adding an organization to one encounter also applies it to that photographer's other encounters; a notice says how many.

## Editing encounters

Click the edit button on a row to change:

- Date and time
- Photographer (search users; names marked **will be created on sync** are new accounts from photographer resolution)
- Location name (search or type) and latitude/longitude
- **Known individuals** (see below)

Saving re-checks completeness. If the edit fills in missing data, the encounter moves from Incomplete to Pending. Use the image button to view an encounter's photos.

### Editing known individuals

Known individuals are the animals the contributor reports in the encounter. Discovery fills them from folder names, file names and metadata; you can correct them per encounter:

- **Add** -- type a name or ID and press <kbd>Enter</kbd>. It becomes a chip.
- **Remove** -- click the × on a chip.

Chips for animals not in the population catalog are marked **not in population**. At sync, individuals that are not on finwave yet are created with the encounter, or you can create them first with [Ensure Individuals](/desktop/onboarding/pre-training/). Known individuals are recorded as attested identifications (the contributor's claim, not a model prediction).

:::tip
If a whole manifest is missing or misreading individuals, fix it on the manifest's Individuals tab instead. See [Individuals and the Catalog](/desktop/discovery/individual-resolution/).
:::

## Files moved or renamed since the scan

If source files were renamed, moved or deleted after discovery, an amber banner shows how many and where. Sync skips those files until discovery runs again. Click **Re-run discovery** to go to the scan, or use the manifest page's moved-files drawer to re-link them. See [Directory Management](/desktop/discovery/directory-management/#files-moved-or-renamed-after-discovery).

## Filtering and views

Filter by **All**, **Pending**, **Approved** or **Denied** (there is no Incomplete filter; incomplete rows appear under **All**), and switch between the list view and a map view of encounter locations.

## Related

- [Manifest Editing](/desktop/discovery/manifest-editing/) -- approving a manifest
- [Attribution and Licenses](/desktop/discovery/attribution-and-licenses/) -- how licenses are derived
- [How Sync Works](/desktop/sync/how-sync-works/) -- what happens next
- [Ensure Individuals](/desktop/onboarding/pre-training/) -- creating missing animals before sync
