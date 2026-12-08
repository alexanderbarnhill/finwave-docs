---
title: "Browsing Encounters"
description: "Search, filter, sort, and map view for encounters, and finding your way around an encounter page"
sidebar:
  order: 1
quickRef:
  - "Toolbar: List View / Map View toggle, sort (Date, Photographer, Location; ascending or descending), result count, and the tune icon for filters"
  - "List view loads more encounters as you scroll; sorted by date, it is split into month headings with each month's full count"
  - "Map view clusters every matching encounter (up to the 10,000 most recent); open one from its marker"
  - "Card pills show identified individuals with a tier icon: person outline (attested), sparkle (model corroborated), check badge (confirmed)"
  - "Status column on cards: analysis dot (red new, amber in progress, green finished), coverage icon, knife-and-fork for predation, licence logos"
  - "Filters: data sources (Public, My organizations, Mine), date range, individuals, photographers, locations, management areas, behaviors, coverage, identification progress, health concerns"
  - "Encounters must match every filter you set; filters live in the URL, so a filtered view can be bookmarked or shared"
  - "On an encounter: Edit details and Manage in the top bar, previous / next steps through your search results"
---

## What you'll learn

- How the encounters page is organized
- What each encounter card shows
- How to sort, filter, and switch to the map
- How an encounter page is laid out

## The encounters page

Open **Encounters** from the main navigation. The page shows the encounters of your active population as a grid of image-first cards. Switching to another population clears the current search and its filters.

A single toolbar sits at the top of the page:

- **List View / Map View** — switch between the card grid and the map
- **Sort** — order by **Date**, **Photographer**, or **Location**, ascending or descending, with the total result count alongside
- **Filter** (tune icon) — opens the filter drawer on the right; a badge shows how many filters are active

The list loads more encounters automatically as you scroll; there are no page buttons. When the list is sorted by date, encounters are grouped under month headings that show each month's full count, even before all of that month's encounters have loaded. (If months are too sparse to fill a row, the headings are left out.)

![The Encounters page: List View / Map View, Sort by Date with the result count and the filter button, month headings with encounter counts, image cards with animal pills, and the filter drawer open on the right.](/screenshots/web/features/feat-enc-browse-grid.png)

## Encounter cards

Each card shows the encounter's preview photo with its details:

- **Date**, **location**, and **photographer**
- **Image count**
- **Identified individuals** — one pill per animal, each with an icon for its [evidence tier](/web/core-concepts/evidence-tiers/): person outline for *attested* (reported by the contributor), sparkle for *model corroborated* (the model agrees with an attested record, awaiting review), and a check badge for *confirmed* (human-reviewed). Hover a pill for details. A line above the pills counts attested and model-corroborated IDs that still need attention.

If you filtered by individuals, the matching animal's pill is highlighted on each card.

Click a card to open the encounter page. If you came from a search, the encounter page's **previous / next** buttons step through the same list.

### Status icons

The right-hand side of each card carries status indicators:

**Analysis status** — a coloured dot showing identification progress:
- Red — new, analysis not started
- Amber — in progress
- Green — finished

**Coverage** — whether every animal present was photographed (hover for the full wording):
- Filled circle — complete
- Partial circle — incomplete
- Question mark — unknown

**Predation** — a knife-and-fork icon marks an encounter with a predation event.

**Split in progress** — a split icon appears while photos are being moved to a new encounter.

**Archived** — population professionals and administrators see a marker on encounters flagged as archived by another system.

**Licence** — the encounter's sharing terms:
- CC + non-commercial logos — public, Creative Commons non-commercial
- CC + non-commercial + attribution logos — public, attribution (contact) required
- Organization logo — usage within the selected organizations
- Private logo — private usage only

Population administrators also see encounters that have been deleted but not yet purged. These carry a red **Being deleted** ribbon with the removal date. See [Managing Encounters](/web/features/encounters/managing/#deleting-and-restoring).

## Filtering

Click the tune icon to open **Filter encounters**. Encounters must match every filter you set; empty filters are ignored. Click **Apply filters** to run the search, or **Reset** to clear everything.

![Diagram: each filter accepts any of its chosen values, and an encounter must match every non-empty filter to be shown; empty filters are ignored and the search is kept in the page address.](/diagrams/features/feat-enc-browse-filter-logic.svg)

**Scope and date**
- **Data sources** — whose data to include: **Public**, **My organizations**, and **Mine**. All three are on by default.
- **Date** — encounter date range, both ends included.

**Animals and people**
- **Individuals** — encounters in which any of these animals was identified. Only identifications the card would show count; model suggestions still waiting in the confirmation queue don't.
- **Photographers** — encounters submitted by any of these people, including encounters they contributed photos to before a merge.

**Place**
- **Locations** — the encounter's named location.
- **Management areas** — encounters positioned inside an area; choosing an area with sub-areas includes all of them. See [Management Areas](/web/administration/management-areas/).

**Encounter details**
- **Behaviors** — any of these behaviors was recorded.
- **All animals photographed?** — Any, Yes, No, or Unknown (the coverage reported by the photographer).
- **Identification** — Any, New, Ongoing, or Done.
- **Health concerns** — Any, Yes, or No: whether a health observation was recorded.

Your filters, sort order, and view are kept in the page address, so you can bookmark a search or send the link to a colleague.

:::tip
Combine **Individuals** with a date range to review the sighting history of specific animals over a season.
:::

## Map view

**Map View** plots every encounter that matches your search and filters, not just the ones loaded in the list. Markers are grouped into clusters as you zoom out. Each marker shows the place, date, photographer, and photo count; click **View encounter** to open it.

Very large results show the 10,000 most recent encounters, with a note asking you to narrow the search.

If your population uses location privacy, coordinates are generalized on the list and map for people the setting applies to. You always see your own submissions at their exact position.

## The encounter page

An encounter page has four parts:

- **Top bar** — a link back to Encounters, **previous / next** buttons, **Edit details** (see [Editing Encounters](/web/features/encounters/editing/)), and **Manage** (see [Managing Encounters](/web/features/encounters/managing/)).
- **Left panel** — the encounter's facts, grouped into **Record** (population, date, location, status, photographer, organizations, images, coverage, licence), **Observed** (**Predation** and **Behaviours**), and **Location** (a map centred on the encounter, coordinates, and the management areas it falls in). Predation kill sites recorded with their own position appear on the map as separate markers. If you can edit the encounter, the **Status** and **Coverage** values are clickable to change them in place.
- **Gallery** — the encounter's photos, filling the middle of the page. See [Gallery Management](/web/features/encounters/gallery-management/).
- **Inspector** — toggled from the gallery toolbar, with three tabs:
  - **Animals** — who labelled the encounter (each contributor's share of confirmed annotations; automatic labelling is credited to "finwave"), the animals identified in it with their evidence tier, and active health concerns with their evidence photos. Use the focus button on an animal to show only its photos in the gallery.
  - **Notes** — encounter notes, plus analyst notes for those allowed to see them.
  - **Comments** — the encounter's discussion thread. See [Comments](/web/features/comments/).

![An encounter page: the top bar with previous/next, Edit details and Manage; the record rail; the photo gallery with its annotation filter, search, Add and Manage; and the inspector on the Animals tab.](/screenshots/web/features/feat-enc-browse-encounter-page.png)

Opening an encounter, including from an e-mail or notification link, switches your active population to the encounter's population.

### Removing a wrong individual

If an individual was wrongly attached to an encounter, open the inspector's **Animals** tab and use the remove (×) button on its row. Population administrators can remove an individual completely, whatever its evidence tier: every box that names it stays in its photo, unidentified and unconfirmed, and its crops and any profile photos from those boxes are removed. The dialog lists exactly what will change and only proceeds once you type the individual's ID. Depending on population settings, other members may be allowed to remove attested identifications.

## Related

- [Encounters](/web/core-concepts/encounters/) -- what encounters represent in finwave
- [Evidence Tiers](/web/core-concepts/evidence-tiers/) -- attested, model corroborated, and confirmed
- [Creating Encounters](/web/features/encounters/creating/) -- uploading images and submitting encounters
- [Editing Encounters](/web/features/encounters/editing/) -- modifying encounter details
- [Managing Encounters](/web/features/encounters/managing/) -- merge, move, delete, and maintenance
