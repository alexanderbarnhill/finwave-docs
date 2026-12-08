---
title: "Managing Encounters"
description: "Merge, archive, relicense, move, maintain, and delete encounters from the Manage drawer"
sidebar:
  order: 5
quickRef:
  - "Open with Manage in the encounter's top bar — administration and maintenance; editing details is in Edit details"
  - "Merge, archival status and maintenance jobs: population professionals and administrators"
  - "Visibility & licence: the encounter's submitter or population professionals and administrators"
  - "Merges stay within one population; merging another photographer's encounter needs a population administrator and an extra confirmation"
  - "Switch population moves photos in storage and clears the old population's model suggestions — it can't be undone without admin help"
  - "Delete needs a reason and a typed key; the encounter is hidden, not purged, until the retention window ends (default 30 days)"
  - "Population administrators restore or purge deleted encounters from the Deleted encounters panel in population administration"
  - "Maintenance: Ensure annotation association, Try persist missing images, Requeue unfinished, Requeue all images, Remove model predictions"
---

## What you'll learn

- What the Manage drawer contains and who can use each action
- How merging and moving encounters work
- How deletion, restoring, and purging work
- What each maintenance job does

## The Manage drawer

Click **Manage** in the encounter's top bar (on phones, the floating tune button) to open **Manage encounter** on the right. It holds administration and maintenance; changing the encounter's details happens in [Edit details](/web/features/encounters/editing/).

The drawer has three sections: **Administration**, **Maintenance**, and a **Danger zone**. Actions you aren't allowed to run are disabled. While a job runs, the drawer's footer says what is in progress.

![The Manage encounter drawer: Administration (Merge into another encounter, Archival status, Visibility & licence, Switch population), Maintenance actions with Run buttons, and the Danger zone with Delete encounter.](/screenshots/web/features/feat-enc-manage-drawer.png)

## Administration

### Merge into another encounter

Merging moves one encounter's photos into another and merges their details. Use it when the same sighting was submitted twice, for example by two people on the same boat.

The merge drawer has two modes:

- **Current → one target** — move this encounter into another one you pick.
- **Many sources → current** — pick several encounters to merge into this one.

![Diagram: merge either moves this encounter into one target, or merges several source encounters into this one; merges stay in one population, need an administrator across photographers, keep each photo's credit, and e-mail you when done.](/diagrams/features/feat-enc-manage-merge-modes.svg)

Rules:

- Both encounters must be in the same population.
- Merging encounters that belong to different photographers is limited to population administrators, and asks you to confirm first, because it can lose data fidelity.
- Each photo keeps credit to the person who uploaded it.

Merges run in the background; you receive an e-mail when each one completes.

### Archival status

Flags the encounter as already exported and archived by another system, to prevent duplicates there. Tick **Mark As Archived** and confirm. The encounter page then shows who archived it and when, and population professionals and administrators see an archived marker on its card.

### Visibility & licence

Shows the current licence and lets you change who can see the encounter. You choose the same options as when [creating an encounter](/web/features/encounters/creating/#rights-and-licensing). An organization-only licence needs at least one organization on the encounter. The encounter's submitter and population professionals and administrators can change it.

### Switch population

Moves the encounter to a different population. Expand the row, pick a destination from the alphabetical list of populations you have access to, and click **Switch**. A confirmation shows the source and destination by name before the move runs.

The move migrates the photos in storage and updates many records, so it can't be reversed without an administrator's help. Model ID suggestions from the old population don't apply to the new one and are cleared as part of the move. Moving requires manage-encounter rights (professionals and administrators by default) in the encounter's current population.

## Maintenance

Each maintenance job runs immediately against this encounter and reports when it finishes.

| Job | What it does |
|---|---|
| **Ensure annotation association** | Re-links confirmed annotations so every identified animal is attached to the encounter. Useful after a merge or split. |
| **Try persist missing images** | Retries saving cropped images that failed to save. |
| **Requeue unfinished** | Re-runs the ML pipeline for images that never finished processing. |
| **Requeue all images** | Re-runs the full ML pipeline over every image in the encounter. |
| **Remove model predictions** | Clears all model-suggested identifications from the encounter's images. Confirmed annotations are kept. |

All maintenance jobs except **Try persist missing images** need population professional or administrator rights.

## Deleting and restoring

### Deleting an encounter

**Delete encounter** sits in the drawer's danger zone. The encounter's submitter and population professionals and administrators can delete it.

The delete dialog asks for:

- **A reason** (required) — Duplicate encounter, Wrong population, Poor quality / off-topic, Contributor requested, Test / accidental submission, or Other. The reason is included in the notification e-mail and recorded in the deletion log.
- **A message** (optional) — a note to the encounter's owner explaining the deletion.
- **A verification key** — type the key shown exactly (pasting is disabled) to unlock the delete button.

Deleting doesn't remove the encounter straight away. It is hidden and scheduled for permanent removal after the population's retention window (30 days by default). Stakeholders are e-mailed straight away, including the reason, so they have the whole window to react.

### Restoring or purging

Population administrators still see deleted encounters, with a red **Being deleted** ribbon and removal date on the encounters page, and a banner on the encounter itself that links to the deleted-encounters review.

![Diagram: deleting hides an encounter in a Being deleted state; a population administrator can restore it or purge it now, and otherwise it is purged when the retention window (30 days by default) ends.](/diagrams/features/feat-enc-manage-delete-lifecycle.svg)

In population administration, the **Deleted encounters** panel lists encounters waiting for removal. Open one to see its details, the deletion reason and note, and choose:

- **Restore** — brings the encounter back; a restore reason is required, and everyone involved is notified.
- **Purge now** — permanently removes it before the window ends. No notification is sent.

## Permissions at a glance

| Action | Who |
|---|---|
| Merge (same photographer) | Population professionals and administrators |
| Merge (different photographers) | Population administrators |
| Archival status | Population professionals and administrators |
| Visibility & licence | The encounter's submitter, or population professionals and administrators |
| Switch population | Professionals and administrators of the current population |
| Maintenance jobs | Population professionals and administrators (Try persist missing images: anyone who can open the drawer) |
| Delete | The encounter's submitter, or population professionals and administrators |
| Restore or purge | Population administrators |

## Related

- [Editing Encounters](/web/features/encounters/editing/) — encounter details and splitting
- [Gallery Management](/web/features/encounters/gallery-management/) — photo actions
- [Browsing Encounters](/web/features/encounters/browsing/) — the encounters page
- [Roles & Permissions](/web/core-concepts/roles-permissions/) — population roles
