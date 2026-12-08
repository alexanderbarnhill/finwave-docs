---
title: "Browsing Individuals"
description: "Browse the population's catalog of individuals and search catalog photos"
sidebar:
  order: 1
quickRef:
  - "Individuals page (/individuals): one photo tile per individual for the active population; click a tile to open the profile"
  - "Toolbar: Status (Alive / Deceased / All), Side (Left / Right), Filter by ID, health-concern toggle, Sort"
  - "Filter by ID matches identifier or nickname (case-insensitive substring), as you type"
  - "Sort: ID (natural order — CA2 before CA10), Last seen, or Most sighted"
  - "Tiles flag Missing, † Deceased, and active health concerns"
  - "Advanced search (tune icon) finds identified photos, not individuals: sources, date, individuals, body part, side, quality, animals in photo"
  - "Search results load as you scroll; sort by Date, Quality, Creator, Location or Animal ID. The search lives in the URL, so it can be shared"
  - "Click a search result to view it, open the profile or encounter, edit side/category/quality, or set it as a profile image"
  - "Administrators also have a table view under population administration → Individuals (add, edit, hero image, delete)"
---

## What you'll learn

- How the Individuals page is laid out
- How the quick filters and sort work
- How advanced search finds catalog photos
- What you can do with a search result
- Where administrators manage the list as a table

## The Individuals page

Open **Individuals** from the main navigation (`/individuals`). The page shows every catalogued individual in the active population as a photo tile, laid out in justified rows so each profile photo keeps its own proportions. The tile caption is the individual's primary identifier.

Click a tile to open that individual's [profile](/web/features/individuals/profiles/).

<!-- screenshot: Individuals page showing the toolbar and rows of profile-photo tiles -->

Tiles carry a few markers:

- **Missing** — the individual has been [marked missing](/web/features/individuals/profiles/#manage).
- **† Deceased** — a death year is recorded.
- A red health icon — the individual has an active [health concern](/web/features/individuals/profiles/#health).

If the catalog is empty, the page offers shortcuts to **Submit data** and **Browse encounters**. Individuals appear once an animal is identified and confirmed in an encounter photo.

## Quick filters and sort

The toolbar at the top of the page holds the quick filters:

| Control | What it does |
|---|---|
| **Status** | **Alive** (the default), **Deceased**, or **All**. |
| **Side** | **Left Side** (the default) or **Right Side** — which side's profile photo the tiles show. |
| **Filter by ID** | Narrows the tiles as you type. Matches the identifier or the nickname, case-insensitive, anywhere in the text. |
| Health icon | Shows only individuals with active health concerns. |
| **Sort** | **ID** (natural order, so `CA2` comes before `CA10`), **Last seen**, or **Most sighted**. |

If a filter hides everything, the page tells you which one and offers **Clear filters** or **Reset filters**.

## Advanced search

Click the **tune** icon at the right of the toolbar to open the **Search catalog photos** drawer. Advanced search returns *photos*, not individuals: one tile per identified photo that matches every filter you set. Empty filters are ignored. A badge on the icon counts the filters in use.

![Diagram: quick filters narrow the individual tiles, while advanced search returns matching photos; from a photo you can open the profile or source encounter, edit image details, or set it as a profile image.](/diagrams/features/feat-ind-browse-two-searches.svg)

| Group | Filter | Meaning |
|---|---|---|
| Scope and date | **Data sources** | Whose data to include: **Public**, **My organizations**, **Mine**. |
| | **Date** | Date range the photo was taken. |
| Individuals | **Individuals** | The photo is identified as any of these. |
| Photo | **Body part** | Annotated body part (category). |
| | **Side** | Side of the animal facing the camera. |
| | **Quality** | Grade given at identification: Noteworthy, Good, Excellent. |
| | **Animals in the photo** | **Any**, **Only one**, or **Several**. Single-animal photos make the best references. |

Click **Apply filters** to run the search, or **Reset** to clear the drawer.

:::tip
If you typed an ID in **Filter by ID** and then run an advanced search without picking individuals in the drawer, the search is scoped to the individuals whose identifier matches what you typed. If nothing matches, finwave warns you instead of searching every individual.
:::

Results load in batches as you scroll. Above the results, sort by **Date**, **Quality**, **Creator**, **Location**, or **Animal ID**, ascending or descending. Each result tile shows the identifier, alternate IDs, photographer, side, date and location.

![Catalog photo search results for J35 and J57, right side: one tile per identified photo with the individual, side, date, location and photographer, sorted by date, and the filter badge showing 2.](/screenshots/web/features/feat-ind-browse-advanced.png)

The search is stored in the page URL, so you can bookmark it or send the link to a colleague. The drawer remembers whether you left it open or closed.

### Working with a search result

Click a result to open it in the photo viewer. You can zoom (wheel, double-click, pinch, or the zoom buttons), drag to pan, and step through the other results. The side panel shows the date, location, photographer, quality, and the catalog import the photo came from, if any.

From the viewer:

- **View profile** — open the individual's profile.
- **View encounter source** — open the encounter the photo belongs to.
- **Edit image details** — change the photo's **Side**, **Category** and **Quality**. The change updates the underlying annotation, its crop, and any profile image that uses the photo.
- **Set as profile image** — make this photo the individual's profile photo for its side and body part. The **Profile slot** panel shows whether that slot already has a photo (it will be replaced) or is empty. Click **Confirm** to save. Requires Administrator or Professional.

## Managing the list (administrators)

Population administrators also have a table view of the catalog in **population administration → Individuals**. It lists **Identifier**, **Alternate IDs**, **Sex**, **Birth** and **Death** year, sorts the identifier column in natural order, and has a **Filter** box that matches any of those values. Page sizes are 10, 25 (default), 50, 100 and 500.

From the table you can:

- **Add Individual** — create a record by hand.
- **Edit** (or click the identifier) — change identifier, alternate IDs, sex, birth and death year, and missing status. If the population uses identifier rules (Pro), the identifier is checked as you type.
- **View Profile**, **Set Hero Image**, and **Delete** from each row's menu.
- **Needs side review** — appears when some profile photos had their side guessed; it filters the table to those individuals and links to the side and category review task.

The same area has an **Age cohorts** view.

## Related

- [Individual Profiles](/web/features/individuals/profiles/) — the per-individual profile page
- [Merging Individuals](/web/features/individuals/merging/) — combining duplicate records
- [Individuals (concept)](/web/core-concepts/individuals/) — what an individual record represents
- [Age cohorts](/web/administration/age-cohorts/) — cohort definitions for the catalog
