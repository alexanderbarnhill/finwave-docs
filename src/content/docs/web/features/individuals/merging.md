---
title: "Merging Individuals"
description: "Combine two duplicate individual records into one, with conflict resolution and a full audit trail"
sidebar:
  order: 3
quickRef:
  - "When to use it: two individual records turn out to be the same animal"
  - "Entry point: the profile of the individual to merge away → Manage → Merge into another individual"
  - "Permission: Administrator or Professional. One-to-one only; target must be in the same population; can't merge into itself"
  - "You pick the TARGET to keep; the current individual (source) is deleted after the merge"
  - "Sightings, annotations, images, profile photos, health concerns, catalog relationships and public artifacts all move to the target"
  - "Target's identifier wins; the source's identifier and alternate IDs are added to the target's alternate IDs"
  - "Conflicting sex, nickname, birth year or death year: you choose which to keep (default: target). Values only the source has are carried over"
  - "Notes are concatenated with a '--- Merged from {source} ---' separator"
  - "Continue → 'This cannot be undone' warning → Merge. There is no rollback"
  - "Every merge is audited (who, when, source, target, records moved); you get a notification when it completes or fails"
---

## What you'll learn

- When merging is the right move (and when it isn't)
- How to pick a target, resolve conflicts and confirm
- What happens to each kind of related record
- How merges are audited and reported

## When to merge

Merging is the right action when **two existing individual records turn out to be the same animal**. The classic case: a contributor catalogued a juvenile under one identifier, the population's primary catalog independently gave it a different code, and only later did a confirmed match link the two.

Merging is **not** the right action when:

- An individual's identifier needs to change → use [Edit details](/web/features/individuals/profiles/#editing-details) on its profile.
- Two records refer to similar-looking but distinct animals → keep both records. If your evidence doesn't support a confident match, don't merge.
- You want to record another catalog's ID for an existing record → add it to the record's alternate IDs.

## Entry point

Open the [profile](/web/features/individuals/profiles/) of the individual you want to merge **away** (the *source*). Click **Manage** in the top bar, then **Merge into another individual**.

The option only appears for **Administrators** and **Professionals** in the population.

![The Manage drawer on L22's profile with Missing status, Move to population and Merge into another individual.](/screenshots/web/features/feat-ind-merge-manage.png)

## The merge flow

1. **Pick the target.** The **Merge into** list contains the other individuals of the same population. Choose the one you want to keep.
2. **Resolve conflicts.** If both records have different values for **Sex**, **Nickname**, **Birth year** or **Death year**, each conflict appears under **Resolve conflicts** as a choice between the source's value and the target's. The target's value is selected by default.
3. **Review what's carried over.** Fields only the source has a value for are listed under **Carried over** — they fill the gap on the target without asking.
4. **Continue.** Click **Continue**. A warning appears: "This cannot be undone. This permanently moves all data from {source} to {target} and deletes {source}." Use **Back** to change your choices.
5. **Merge.** Click **Merge**. The drawer can't be closed while the merge runs. On success a message reports how many records moved and you land on the target's profile. On failure you stay on the source's profile with an error.

![Diagram: pick a target, resolve conflicts, review carried-over fields, confirm the irreversible warning and merge; on success you land on the target, on failure nothing changes and the source remains.](/diagrams/features/feat-ind-merge-flow.svg)

:::caution
Merging is one-way. Once you click **Merge** the source individual is deleted and there is no built-in undo. The audit trail tells you what moved where, but reversing a merge means manual cleanup.
:::

## What transfers

| Record type | What happens |
|---|---|
| **Sightings** (encounter links) | All moved. Duplicates on the same encounter and evidence tier are collapsed, so the target doesn't get two identical sightings. Different evidence tiers are kept side by side. |
| **Annotations** | All moved — every annotation that pointed at the source now points at the target. |
| **Images** | All moved. |
| **Profile photos** | The target keeps its photo for any side and body part it already has; the source's photos fill the empty slots. |
| **Health concerns** | All moved, with their evidence photos and history. |
| **Catalog relationships** | Re-pointed at the target and de-duplicated, so a partner shared by both records ends up with one edge. |
| **Public artifacts** and **pending notifications** | All moved. |

## How fields resolve

| Field | Behavior |
|---|---|
| **Identifier** | Target wins. The source's identifier is added to the target's alternate IDs so it stays searchable. |
| **Alternate IDs** | Union of both lists plus the source's identifier, without the target's own identifier. |
| **Sex, Nickname, Birth year, Death year** | Your choice when both differ; otherwise the value that exists is kept. |
| **Notes** | Concatenated: `{target notes}` then `--- Merged from {source identifier} ---` then `{source notes}`. |
| **Needs review** | Flagged if either record was flagged. |

![Diagram: merging J-JUV-07 into T137B keeps the target identifier, adds the source identifier to alternate IDs, moves sightings, annotations, images and health concerns, fills empty profile-photo slots, de-duplicates relationships, concatenates notes and deletes the source.](/diagrams/features/feat-ind-merge-result.svg)

## The audit trail

Every merge writes an audit record with:

- The **source** and **target** individuals
- The **user** who ran the merge
- A unique **merge ID**
- Its state: **Started**, then **Completed** or **Failed** (with the error)
- How many records of each type moved

All database changes run in one transaction. If the merge fails partway, nothing is changed and the source individual remains intact.

## Notifications

- **Merge completed** — sent to the user who ran the merge, with a link to the target individual.
- **Merge failed** — sent to the same user with a short error summary.

## Permissions

| Action | Required role |
|---|---|
| See **Merge into another individual** in the Manage drawer | Administrator or Professional |
| Merge across populations | Not possible |
| Merge an individual into itself | Not possible |

## Related

- [Individual Profiles](/web/features/individuals/profiles/) — where the Manage drawer lives
- [Browsing Individuals](/web/features/individuals/browsing/) — finding the records you want to merge
- [Catalog Builder](/web/workbench/catalog-builder/) — relationships that survive a merge
- [Roles & Permissions](/web/core-concepts/roles-permissions/) — full role matrix
