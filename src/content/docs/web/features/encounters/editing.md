---
title: "Editing Encounters"
description: "Edit an encounter's details, change its status and coverage, and split it in two"
sidebar:
  order: 3
quickRef:
  - "Open with Edit details in the encounter's top bar — a right-side drawer, not a separate page"
  - "The drawer opens on a read view; each section has its own Edit and nothing saves until you confirm that step"
  - "Sections: When & where (date, status, location), Coverage, Behaviours, Predation, Notes, Ownership (admins/professionals only)"
  - "Who can edit: the encounter's submitter, or the population's professionals and administrators"
  - "Analyst notes are internal and only shown to professionals and administrators; notes allow 10,000 characters"
  - "Status and coverage can also be changed in place from the encounter's left panel"
  - "Setting status to Finished clears leftover unconfirmed model predictions; metadata edits never re-run ML"
  - "Licence, merging, moving to another population and deleting live in the Manage drawer, not here"
  - "Split: in the gallery's Manage mode select photos → Split; the move is queued and you're notified when it's done"
---

## What you'll learn

- Where encounter editing lives and how the drawer works
- Which sections are editable and who can edit them
- How edits interact with ML and annotations
- How to split one encounter into two

## Where editing happens

Click **Edit details** in the encounter's top bar. A drawer slides in from the right and opens on a **read view** of the encounter's details, with an **Edit** button on each section. Editing a section opens a focused step with **Back** and **Save**; nothing is saved until you confirm there, and you return to the read view afterwards.

If you close the drawer, or leave the page, with unsaved changes, finwave asks whether to **Keep editing** or **Discard**.

![The Edit encounter drawer in its read view: When & where, Coverage, Behaviours, Predation, Notes and Ownership sections, each with its own Edit (or Reassign) button.](/screenshots/web/features/feat-enc-edit-drawer.png)

Other encounter tasks live elsewhere:

- **Photos** — adding, deleting, rotating, setting side or quality, finding duplicates: see [Gallery Management](/web/features/encounters/gallery-management/).
- **Licence, merging, archival status, moving to another population, maintenance jobs, deleting**: see [Managing Encounters](/web/features/encounters/managing/).

## Sections

### When & where

- **Encounter date** — the calendar date of the encounter.
- **Status** — the analysis status (**New**, **In progress**, **Finished**). Shown to population professionals and administrators.
- **Location** — the location name plus a map: click the map to move the point, or type coordinates directly. Renaming the location or moving the point updates the encounter's site.

If your population uses location privacy and you are shown generalized coordinates, saving other changes does not move the encounter.

### Coverage

**Are all individuals present represented in the photos?** — **Complete**, **Incomplete**, or **Unknown**.

:::tip
Coverage stays editable after submission for a reason. Experts who later recognise the social context of an encounter (e.g. that a known matriline must have been present) should revise it and add a comment explaining why. See [Encounters](/web/core-concepts/encounters/) for why this matters for mark-recapture analyses.
:::

### Behaviours

Pick from the population's behavior list. The list comes from the population's settings; ask an administrator if one is missing.

### Predation

One row per prey item: count, prey, and an optional kill site, which opens under its row. Items without a kill site are treated as taken at the encounter location. Adding a prey item always marks the encounter as a predation event.

### Notes

- **Encounter notes** — context visible to the submitter and owners: conditions, group size, anything useful.
- **Analyst notes (internal)** — notes for reviewers, not shown to the submitter. Only population professionals and administrators see and edit this field.

Both use the same rich-text editor as the Notes tab on the encounter page, and each allows up to 10,000 characters.

### Ownership

Population professionals and administrators also see an **Ownership** section with a **Reassign** button:

- **Submitted by** — hand the encounter to another contributor. Search for an existing contributor, or create a new one; when creating a contributor you can choose to send them an activation e-mail.
- **Organizations** — the organizations the encounter is associated with.

Reassigning hands ownership and attribution to someone else and can change who can see and edit the encounter, so only do it when you are certain.

## Changing status and coverage in place

You don't need the drawer for the two most common changes. In the encounter page's left panel, click the **Status** value (population professionals and administrators) or the **Coverage** value (anyone who can edit the encounter) to change it from a menu.

## Permissions

| Capability | Who |
|---|---|
| Edit date, location, coverage, behaviors, predation, encounter notes | The encounter's submitter, or population professionals and administrators |
| Set analysis status | Population professionals and administrators |
| See and edit analyst notes | Population professionals and administrators |
| Reassign submitter, change organizations | Population professionals and administrators |
| Split an encounter | The encounter's submitter, or population professionals and administrators |

Permission is checked on the server, so it works the same however you reached the encounter (including from an e-mail link). The drawer hides sections you can't edit.

## How edits interact with ML and annotations

Editing details does **not** re-run the ML pipeline: changing the date or location leaves existing annotations alone.

Setting the status to **Finished** clears any leftover unconfirmed model predictions from the encounter. Re-running the pipeline is a separate maintenance action in the **Manage** drawer.

## Splitting an encounter

Use a split when one submission bundled two distinct observations (e.g. two non-interacting groups photographed on the same day).

1. In the gallery, click **Manage** to enter selection mode.
2. Select the photos that belong in the new encounter, then click **Split**. (Split is unavailable if nothing, or everything, is selected.)
3. The edit drawer opens in split mode, showing the photos that will move. Date and location start as copies of this encounter; change the date, rename the site, or move the point if the moved photos belong to a different sighting. Behaviors, prey, and notes are not copied.
4. Click **Queue split**.

![Diagram: selected photos are split from the original encounter via the Split drawer, which copies date and location but not behaviors, prey or notes; a background job creates the new encounter and notifies you, or leaves the photos in place if it fails.](/diagrams/features/feat-enc-edit-split-flow.svg)

The split runs in the background. A banner on the encounter shows its progress, and you can leave the page while it runs; you are notified when it's done, and the banner links to the new encounter. If a split fails, no data is lost and the photos stay in the original encounter.

Archived encounters, and encounters that have been deleted, cannot be split.

## Related

- [Creating Encounters](/web/features/encounters/creating/) — the original submission form
- [Gallery Management](/web/features/encounters/gallery-management/) — photo actions
- [Managing Encounters](/web/features/encounters/managing/) — licence, merge, move, delete, maintenance
- [Encounters](/web/core-concepts/encounters/) — what encounters represent
- [Roles & Permissions](/web/core-concepts/roles-permissions/) — who can edit what
