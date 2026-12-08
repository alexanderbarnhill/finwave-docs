---
title: "Photographer Resolution"
description: "Map photographer names from your data to finwave user accounts"
sidebar:
  order: 4
quickRef:
  - "Photographers tab on the manifest page: every name found in EXIF, IPTC, spreadsheets or folder names, with its encounter count"
  - "Statuses: Mapped (existing user), New on sync (account created at sync), Not a photographer (skipped), Not mapped"
  - "Unmapped names hold their encounters back from sync; the rest of the manifest can still sync"
  - "Mapping to a user who isn't in the population adds them to it as a novice"
  - "Create on sync needs first name, last name and an email; a provisional email can be changed later by the user"
  - "Default photographer covers encounters with no name anywhere; 'None' means those encounters won't sync"
  - "Mappings are stored per population on this machine: 'BW' in one population doesn't carry over to another"
---

In this guide you will learn:

- Why photographer names need mapping
- How to map, create or skip a name
- How the default photographer works
- How mappings are stored

## What it does

Discovery collects photographer names from EXIF and IPTC metadata, spreadsheets and folder names. They come in many forms: initials like "BW", full names, or names with typos. finwave submits each encounter under its photographer's account, so every name must be mapped to a finwave user before its encounters can sync.

## The Photographers tab

Open the manifest page and choose the **Photographers** tab. It appears once the preview is ready and lists every name found in the whole manifest, with where it came from and how many encounters use it. The tab's badge shows how many names are still unmapped.

Names that are not mapped hold back their encounters from sync. The approval checklist item **Every photographer maps to a finwave user** shows how many remain.

## Mapping a name

Click **Search users…** on a name to open its options:

- **Map to an existing finwave user** -- search by name or email and pick the user. Users who are not yet members of the population are marked **Added to the population**; mapping one adds them as a novice.
- **Or the same person as a photographer being created** -- reuse a new account you already set up for another spelling of the same name.
- **Or create a new finwave user on sync** -- enter first name, last name and email, then click **Create on sync**. The account is created when the manifest syncs. When finlaunch fills in a provisional email, the user can change it later in their settings.

Use **Not a photographer** for names that are not people (for example a location picked up from a folder name). Encounters that only have that name are not synced.

## Statuses

| Status | Meaning |
|--------|---------|
| **Mapped** | Linked to an existing finwave user |
| **New on sync** | A new finwave account is created for this name at sync |
| **Not a photographer, skipped** | Excluded; encounters with only this name don't sync |
| **Not mapped** | Not handled yet; its encounters are held back |

**Change** and **Unmap** let you revise a decision while the manifest is a draft.

## Default photographer

If some encounters have no photographer name at all, pick a **Default photographer** at the bottom of the tab. It applies to every encounter without a name. Choosing **None** leaves those encounters without a photographer, so they don't sync.

## Mappings are per population

Mappings are stored per population on this machine and reused by later manifests for the same population. Mapping "BW" in one population does not affect another, because the same initials can mean different people in different groups.

## Submitting for other people

Encounters are submitted under the mapped photographer's account. If the photographers are not you, you need the contributor proxy role in the population. Before uploading, sync checks who you may submit for and skips encounters for photographers you can't submit for, telling you which ones. See [How Sync Works](/desktop/sync/how-sync-works/).

## Related

- [Manifest Editing](/desktop/discovery/manifest-editing/) -- the manifest page and checklist
- [Attribution and Licenses](/desktop/discovery/attribution-and-licenses/) -- organizations and licenses follow the photographer
- [Pre-Sync Review](/desktop/onboarding/pre-sync-review/) -- per-encounter review after approval
