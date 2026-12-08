---
title: "Individual Profiles"
description: "The per-individual profile page — photos, sighting timeline and map, health, co-occurrence, and management actions"
sidebar:
  order: 2
quickRef:
  - "URL: /individuals/{id}. Tabs and filters are in the URL (?view=, ?panel=, ?year=), so links open the same view"
  - "Layout: record rail (left), Photos / Timeline / Map tabs (centre), inspector panels Health and Co-occurrence, plus External when there are external sightings (right)"
  - "Opens on Photos: one row per body part, a tile per side; '+N' means more photos of that view"
  - "One year filter in the top bar drives the timeline, map and co-occurrence; clicking a bar in the Sightings chart sets it too"
  - "Previous / next buttons in the top bar step through the population's individuals"
  - "Edit details: identifier, nickname, alternate IDs, sex, birth/death year, notes — Administrator or Professional"
  - "Manage drawer: Mark as reviewed (admin), Missing status, Move to population, Merge into another individual"
  - "Missing requires a reason and records who set it and when; everyone sees the Missing tag"
  - "Remove a profile photo from the photo viewer (Administrator or Professional) — also removes that identification on the encounter photo"
  - "Co-occurrence is hidden for roles the population doesn't allow to see it; External appears only when external sightings exist"
---

## What you'll learn

- What appears on an individual's profile page and where each part comes from
- How to filter the page by year
- How to edit an individual's details and use the Manage drawer
- How profile photos, health concerns and co-occurrence are shown
- Which actions are gated to which roles

## Opening a profile

Every individual has a stable profile URL: `/individuals/{id}`. Reach it from:

- A tile on the [Individuals](/web/features/individuals/browsing/) page
- An identifier link on an encounter, in the annotator, in comments, or in another profile's panels
- A link in a notification or e-mail

The tab, inspector panel and year you have chosen are kept in the URL (`?view=`, `?panel=`, `?year=`), so a copied link opens the same view.

If the individual no longer exists — for example, it was merged into another individual — the page says so and links back to the Individuals list.

## Page layout

The profile uses the record layout shared with the encounter page:

- **Top bar** — a back link to **Individuals**, previous / next buttons that step through the population's individuals, the year filter, **Edit details**, **Manage**, and a button to show or hide the inspector.
- **Record rail** (left) — who this is and the key facts.
- **Main area** (centre) — the **Photos**, **Timeline** and **Map** tabs.
- **Inspector** (right) — the **Health** and **Co-occurrence** panels, and an **External** panel when the individual has external sightings.

<!-- screenshot: Individual profile showing the record rail, the Photos tab and the inspector -->

### Record rail

The header shows the primary identifier with any alternate IDs below it, plus status chips: **Needs review**, **Missing** (hover for who marked it and when), and **Deceased †**. Population administrators see a **Mark as reviewed** button next to the **Needs review** chip.

Below the header:

- **Record** — population, sex, birth year, death year, age, missing status, and notes. If you can edit and some facts are blank, a **Complete profile (n)** button opens the edit drawer.
- **Sightings** — a per-year bar chart of the individual's sightings. Select a bar to filter the page to that year.
- **Health** — the number of active health concerns; click it to open the Health panel.

### Year filter

The calendar button in the top bar filters the **Timeline**, the **Map** and the **Co-occurrence** chart to a single year. **All years** (or the clear button) removes the filter. Clicking a bar in the Sightings chart sets the same filter.

## Photos

The profile opens on **Photos**. Profile photos are grouped in one row per body part (category), with a tile per side. Empty sides show a placeholder (for example "No Right Dorsal fin"), and categories with no photos at all are listed underneath. A **+N** badge on a tile means there are more photos of that view.

Click a tile to open the photo viewer, which steps through every profile photo on the tab. Administrators and professionals see **Remove as profile photo** in the viewer. Removing a profile photo also removes the identification on the source encounter photo, so a different photo can take its place. This cannot be undone.

Photos appear here once an identification of the individual is confirmed. To choose a specific photo for a profile slot, find it with [advanced search](/web/features/individuals/browsing/#advanced-search) on the Individuals page and use **Set as profile image**.

## Timeline and map

- **Timeline** — every encounter in which the individual was identified, in date order, with links to the encounters. Encounters with a health concern for this individual are flagged. The tab badge shows the number of sightings.
- **Map** — the sighting locations on the same map used on the encounters page, with a heat map and recency shading. External sightings are overlaid when there are any. If none of the sightings in view have coordinates, the tab says so.

Location privacy settings apply here as they do everywhere else an encounter is shown.

## Inspector panels

### Health

Lists the individual's health concerns, active first, with resolved concerns behind **Show resolved**. Related concerns are grouped under their root concern. Click a concern to open its details: subject, when and by whom it was reported, notes, the encounter it was reported on (**View encounter**), and resolution details.

Health concerns are reported from the [annotator](/web/features/annotator/overview/) on an encounter photo, not from the profile. Users allowed to manage health concerns can edit a concern or change its status from the details drawer. Who may do this is a population setting (by default Administrator and Professional).

### Co-occurrence

A bar chart of the individuals identified in the same encounters as this one, honouring the year filter. Select a bar to open that individual's profile. Long lists show the top associates with a **Show all** button.

The panel is hidden when the population doesn't let your role see co-occurrence.

### External

Shown only when the individual has sightings from external databases via [ESI](/web/administration/esi-center/). Each sighting is marked **Matched** (a finwave encounter exists within a day and 5 km) or **Gap**; the tab badge counts the gaps. External data is not photo-verified.

### Relationships (catalog-driven)

:::note
The Relations panel is currently switched off on profiles. The description below explains what it shows when it is enabled.
:::

The Relations panel lists the relationships the [Catalog Builder](/web/workbench/catalog-builder/) records for this individual, grouped into buckets:

| Bucket | Source |
|---|---|
| **Mother** | The other end of an incoming `mother-of` edge. |
| **Father** | The other end of an incoming `father-of` edge. |
| **Siblings** | `sibling-of` partners. |
| **Mate** | `mate-of` partners. |
| **Offspring** | The other end of an outgoing `mother-of` or `father-of` edge. |
| **Associations** | `association` partners. |
| **Often seen with** | `often-seen-with` partners. |

![Diagram (Relations panel currently switched off): incoming mother-of and father-of edges fill Mother and Father, outgoing ones fill Offspring, and sibling-of, mate-of, association and often-seen-with edges fill the matching buckets.](/diagrams/features/feat-ind-profile-relationship-buckets.svg)

Each row shows the related individual's identifier, nickname, sex and a † marker when deceased, and links to that profile. Bucket headings follow the population's [relationship labels](/web/administration/relationship-labels/). The panel cites the catalog version it was drawn from.

:::note[Catalog vs Co-occurrence]
Relationships are *researcher-curated*: only what has been drawn in the Catalog Builder. Co-occurrence is *data-driven*: everyone identified in the same encounters, whether or not anyone has recorded a relationship.
:::

![Diagram: relationships come only from what researchers draw in the Catalog Builder, while co-occurrence is computed from everyone identified in the same encounters.](/diagrams/features/feat-ind-profile-catalog-vs-cooccurrence.svg)

## Editing details

**Edit details** in the top bar opens a drawer with:

- **Identifier** — the primary catalog ID. Must be unique in the population.
- **Nickname** — optional common name.
- **Alternate IDs** — other IDs the individual is known by, separated by commas. All are searchable.
- **Sex** — Male, Female or Unknown.
- **Birth year** and **Death year** — year only. Leave the death year empty for a living individual.
- **Notes**

Sex and years can be changed but not cleared once set. If you close the drawer with unsaved changes, finwave asks before discarding them.

## Manage

**Manage** in the top bar opens a drawer listing the actions you are allowed to take:

- **Mark as reviewed** — clears the needs-review flag. Population administrators only; shown when the individual is flagged.
- **Missing status** — turn **Mark missing** on or off. A reason is required. finwave records who set it and when, and shows a **Missing** tag to everyone who views the individual.
- **Move to population** — reassign the individual to another population you administer. Takes effect immediately. Encounters in which this is the only identified individual move with it; encounters shared with other individuals stay in the original population.
- **Merge into another individual** — see [Merging Individuals](/web/features/individuals/merging/).

If you can't change the individual, the drawer says so.

## Roles and permissions

| Action | Role required |
|---|---|
| View the profile | Population member |
| Edit details | Administrator or Professional |
| Mark as reviewed | Administrator |
| Mark or clear missing | Population setting (default Administrator and Professional) |
| Move to another population | Administrator or Professional; the destinations offered are the other populations you belong to |
| Merge | Administrator or Professional |
| Remove a profile photo, set a profile image from search | Administrator or Professional |
| Manage health concerns | Population setting (default Administrator and Professional) |
| See co-occurrence | Population setting (default every role) |
| Edit catalog relationships | Catalog Builder access — see [Catalog Builder](/web/workbench/catalog-builder/) |

## Related

- [Browsing Individuals](/web/features/individuals/browsing/) — the Individuals page and photo search
- [Merging Individuals](/web/features/individuals/merging/) — when two records turn out to be the same animal
- [Catalog Builder](/web/workbench/catalog-builder/) — where relationships come from
- [Relationship Labels](/web/administration/relationship-labels/) — customise relationship labels per population
