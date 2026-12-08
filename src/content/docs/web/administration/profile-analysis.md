---
title: "Profile Analysis"
description: "Check which individuals are missing profile images and fill the ten standard slots automatically or by hand"
sidebar:
  order: 14
quickRef:
  - "Where: population administration → Catalog → Profile Analysis. Population administrators"
  - "Ten standard slots per individual: Left/Right × Dorsal fin, Eye patch, Head, Fluke, Body"
  - "Table: Individual, Status (Profiled / No profile), Filled slots (n of 10), Fillable, Images"
  - "'Missing profiles only' = individuals with no profile image at all"
  - "Preview auto-fill (one individual) or Auto-fill all: always previews first and only fills EMPTY slots"
  - "Auto-fill picks from confirmed crops: single-animal photos first, then highest quality, then newest"
  - "Select manually: wizard — choose slots, pick an image per slot (up to 40 candidates), review, Save"
  - "Picking an image for a filled slot in the wizard replaces it; auto-fill never replaces"
---

## What you'll learn

- What profile slots are and why they matter
- How to find individuals with missing profile images
- How to fill slots automatically, with a preview
- How to choose images by hand with the wizard

## Profile slots

Each individual has up to ten standard **profile slots**: left and right side for each of Dorsal fin, Eye patch, Head, Fluke and Body. A slot holds the image used to represent the individual for that view -- on its profile, in the catalog and in comparisons. Profile images of other sides or categories are listed separately as "Other profile images" and are left alone by everything on this page.

Candidate images for a slot are the individual's crops of that side and category, which exist only for **confirmed** identifications.

![The ten profile slots (left and right for dorsal fin, eye patch, head, fluke and body) in filled, fillable and empty states, and auto-fill's preference: single-animal photos, then quality, then newest.](/diagrams/administration/adm-profile-slots.svg)

## The Profile Analysis page

Open your population's administration and choose **Profile Analysis** in the **Catalog** group. The top bar shows how many individuals are profiled ("X/Y profiled"), a search field (identifier or nickname), the **Missing profiles only** toggle (individuals with no profile image at all) and **Auto-fill all**.

The table lists each individual with:

| Column | Meaning |
|---|---|
| **Individual** | Identifier and nickname |
| **Status** | Profiled, or No profile |
| **Filled slots** | How many of the ten slots have an image ("n of 10") |
| **Fillable** | Empty slots that have at least one candidate image |
| **Images** | Number of crops available |

Click an individual to open its drawer: its slots as pictures, grouped Left and Right. Filled slots show when they were set (hover for who set it); empty slots show how many candidates they have. **View profile** opens the individual's page. The drawer's address can be shared, and Back closes it.

## Auto-fill one individual

1. In the individual's drawer, click **Preview auto-fill** (disabled when nothing is fillable).
2. The drawer shows the proposed image for each empty slot. Click an image to leave that slot out ("Left out").
3. Click **Apply N images**, then confirm **Set N images**. Or **Discard preview**.

![An individual's Profile Analysis drawer previewing auto-fill: the proposed image for an empty slot highlighted with a check, the filled slots, and the Discard preview and Apply 1 image buttons.](/screenshots/web/administration/adm-profile-autofill-preview.png)

Auto-fill only fills **empty** slots; nothing already set is replaced. For each slot it prefers photos showing a single animal, then the highest quality, then the newest.

## Auto-fill the whole population

1. Click **Auto-fill all** in the top bar. A preview covers the whole population (not just the current page): images to set, individuals changed, individuals checked, and a table of what would be filled.
2. Click **Apply to N individuals** and confirm.

:::caution
Auto-fill all can't be undone in one step. Check the preview first. If a slot was filled or an image changed since the preview, that slot is skipped and the result tells you how many were skipped.
:::

## Choose images by hand

Click **Select manually** in the drawer to open the wizard. Each step has its own address, so the browser's Back and Forward move between steps.

1. **Slots** -- "Which slots?" The missing slots that have candidates are pre-selected; use **Missing**, **All** or **None** to change the selection. Choosing a slot that is already filled will replace its image.
2. **One step per slot** -- pick a candidate (click again to unpick). Up to 40 candidates are shown, best quality and newest first, each with a quality label (Excellent, Good, Noteworthy, Unknown). The button reads **Skip** until you pick one, then **Next**.
3. **Review** -- current versus picked image for each slot, with **Change** or **Pick**. Click **Save N images**.

## Related

- [Catalog Onboarding](/web/administration/catalog-onboarding/) -- importing catalog photos, which also sets profile images
- [Individual Profiles](/web/features/individuals/profiles/) -- where profile images appear
- [Catalog Builder profile images](/web/workbench/catalog-builder/profile-images/) -- how profile images are used in the catalog builder
