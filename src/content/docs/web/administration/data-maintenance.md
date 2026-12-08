---
title: "Data Maintenance"
description: "Review provisional individuals, fix caption inconsistencies, and restore or purge deleted encounters"
sidebar:
  order: 15
quickRef:
  - "Review Animals (Catalog): provisional individuals; Approve… as new, or Reject… as an existing individual (merged) or Unknown (review task)"
  - "Review Animals decisions notify the suggester in-app; an optional comment goes with it"
  - "Caption Integrity (Maintenance): photos whose IPTC caption names one individual, checked against boxes and encounter records. Recomputed nightly"
  - "Caption fixes: Queue for identification, Add attestations, Remove attestations — per encounter or for the whole population"
  - "Deleted Encounters (Maintenance): deleted encounters wait for the retention window, then are purged automatically"
  - "Retention: Settings › General settings › 'Keep deleted encounters for', default 30 days, 1–365. Applies to new deletions only"
  - "Restore needs a reason and notifies stakeholders; Purge now is permanent"
  - "Overview → Needs attention links to all three when something is waiting"
---

## What you'll learn

- How to approve or reject individuals that members suggested
- How caption integrity finds disagreements between captions and identifications
- How deleted encounters are kept, restored and purged

These tools sit in the population administration rail. When something is waiting in one of them, the population's **Overview** lists it under **Needs attention**.

## Review Animals

**Catalog › Review Animals** (with a badge counting pending individuals) lists **provisional individuals**: individuals created by community members, imports or attestations that named an animal not yet in the catalog, and new individuals from a [catalog onboarding](/web/administration/catalog-onboarding/) roster. Only population administrators review them.

The table shows Identifier, Status ("Awaiting review" or "In review task"), Suggested by, Sightings, First sighting and Created. Click a row to open its drawer: identifier, nickname, sex, who suggested it, its boxes, its sightings with their evidence tier, and earlier decisions.

### Approve

Click **Approve…**, optionally add a **Comment**, and click **Approve as new individual**. The individual becomes a regular member of the catalog.

### Reject

Click **Reject…** and answer "Who is it?":

- **An existing individual** -- type the identifier, alternate ID or nickname of the individual it really is. finwave tells you what it resolves to; the **Reject, it is …** button is enabled only when exactly one individual matches. The provisional individual is merged into that one: its photos, boxes and sightings move over and the provisional record is removed. The suggested identifier does not become an alternate ID.
- **Unknown, find out** -- **Reject and create review task** creates a review task "Identify …" with the individual's photos. The individual stays in the list as "In review task" until someone identifies it.

The suggester is notified of your decision in the app (not by e-mail), together with your comment if you wrote one.

![Provisional individuals from suggestions, imports, attestations and rosters wait in Review Animals; an administrator approves them, merges them into an existing individual, or sends them to a review task, and the suggester is notified.](/diagrams/administration/adm-maint-review-animals.svg)

:::caution
**Accept All** in the top bar approves every pending individual at once. Use it only when you trust the whole list.
:::

## Caption Integrity

Many photographers write an individual's identifier into a photo's IPTC caption. **Maintenance › Caption Integrity** checks those captions against what finwave has recorded and lists the encounters where they disagree. Only captions that name a single individual are counted.

:::note
Caption Integrity currently loads only for platform administrators. Population administrators see the entry, but its data does not load for them.
:::

The page shows totals for captioned photos and the three kinds of issue, and when the check last ran ("nightly, or Recompute" -- use the refresh icon to recompute now):

| Issue | Meaning | Fix |
|---|---|---|
| **Unannotated photos** | A captioned photo has no box for any animal | **Queue for identification** sends the photo through detection and identification like a new upload. Results arrive as suggestions; nothing is confirmed directly |
| **Missing attestations** | A caption names an individual the encounter does not list | **Add attestations** records the individual as reported for the encounter (with a note that it came from a caption). Individuals whose attestation was removed earlier are skipped |
| **Unsupported attestations** | The encounter lists an individual that no caption or box supports | **Remove attestations** removes it from the encounter (kept in its history as removed) |

![Caption Integrity's three issue types: a captioned photo without boxes, a captioned individual missing from the encounter, and an encounter individual no caption or box supports, each with its fix.](/diagrams/administration/adm-maint-caption-issues.svg)

Search by date, place, photographer or ID, or filter by issue. Click an encounter to see each animal with its captioned photos, how they are boxed, and its encounter record, plus each captioned photo and whether it is boxed as the captioned animal. Fix one row at a time with the icon buttons, or use the buttons in the drawer footer for the whole encounter. **Fix the whole population** applies a fix to every affected encounter. Every fix asks you to confirm first.

## Deleted Encounters

Deleting an encounter (from the encounter page's **Manage** drawer) requires a reason and does not remove it at once. The encounter is hidden and scheduled for permanent removal after the population's retention window. Population administrators can still open it; it carries a "Being deleted" marker.

### The retention window

Set it in **Settings › General settings**, under **Deleted encounters**: **Keep deleted encounters for** N days. The default is 30 days, the minimum 1 and the maximum 365. A change applies only to encounters deleted afterwards; encounters already deleted keep the purge date they were given.

![A deleted encounter is hidden and kept for the retention window; it can be restored with a reason until its purge date, purged now, or removed automatically when the date passes.](/diagrams/administration/adm-maint-deleted-lifecycle.svg)

### The Deleted Encounters page

**Maintenance › Deleted Encounters** lists encounters waiting to be purged, with the reason, who deleted them and when, and the **Purges on** date. Click one for its details and **View encounter**.

- **Restore** -- choose a **Reason for restoring** (Deleted in error, Contributor requested, Still in use, Other), optionally add a note, and click **Restore encounter**. The encounter and its data become visible again and stakeholders are notified. Restoring is no longer possible once the purge date has passed.
- **Purge now** -- removes the encounter permanently, right away. This cannot be undone.

Encounters whose purge date has passed are removed automatically within the hour.

When an encounter is deleted or restored, its owner and the population's administrators and professionals get a notification and an e-mail with the reason.

## Related

- [Population Settings](/web/administration/population-settings/) -- the retention window and other general settings
- [Catalog Onboarding](/web/administration/catalog-onboarding/) -- a source of provisional individuals
- [Evidence Tiers](/web/core-concepts/evidence-tiers/) -- what attestations are
- [Editing Encounters](/web/features/encounters/editing/) -- deleting an encounter
