---
title: "Catalog Onboarding"
description: "Import an existing catalog of identified individuals and their ID photos without creating encounters"
sidebar:
  order: 13
quickRef:
  - "Where: population administration → Data Sources → Catalog Onboarding. Population administrators only"
  - "Imports a roster of individuals plus ID photos — no encounters are created"
  - "Each run targets one profile slot (a side + a category). Run again for other sides or categories"
  - "Roster: CSV or one ID per line. Columns identifier/id, nickname/name, sex, alternate_ids (;-separated), dob, dod, notes"
  - "New individuals from the roster land in Review Animals; existing ones are matched and only blank fields are filled"
  - "Pre-cropped photos: ID from the file name (a trailing _left/_r etc. is stripped) or a filename → ID mapping CSV"
  - "Full-scene photos: a detector finds animals; confirm single-animal crops in a grid, multi-animal photos go to a review task"
  - "Each attached photo becomes that slot's profile image, replacing an existing one. Unknown IDs are not attached"
  - "Previous imports → open an unfinished import → Resume import (draft, detection running) or Resume: confirm crops"
---

## What you'll learn

- When to use catalog onboarding instead of submitting encounters
- How to start an import and upload a roster
- How pre-cropped and full-scene photos are matched to individuals
- What happens to your catalog when an import completes

## What is catalog onboarding?

Many research groups already have a curated photo-ID catalog: a list of known individuals with one or more reference photos each. Catalog onboarding brings that catalog into finwave directly, as individuals with confirmed ID photos, **without** creating encounters for photos that were never really sightings.

Open your population's administration and choose **Catalog Onboarding** in the **Data Sources** group. The page has two sections in its rail: **Import** and **Previous imports**. Only population administrators can onboard a catalog.

![Catalog onboarding flow: a roster creates or matches individuals, then pre-cropped photos are matched by file name while full-scene photos go through a detector, and every attached photo becomes the profile image for the chosen slot, without creating encounters.](/diagrams/administration/adm-onboard-flow.svg)

:::note
The photo steps are currently in beta. If they fail with "Catalog onboarding is not enabled for your account.", ask the finwave team to enable catalog onboarding for you. Creating an import and uploading a roster work without it.
:::

## Before you start: identifier rules and aliases

Onboarding uses your population's identifier settings, so set them up first:

- **Settings › Identifiers** -- rules describing what a valid identifier looks like. If **Check identifiers against your rules** is on, roster rows that don't fit are rejected. The **Set up from examples** wizard works the rules out from a few of your identifiers and checks them against your catalog before saving.
- **Settings › Identifier aliases** -- rules that map variants to the real identifier (for example `ML015` should match `M015`, left side). **New rule from examples** builds a rule from examples and shows which individuals it would find. Alias rules are applied to roster rows and photo file names during onboarding.

## Starting an import

1. Click **Start a catalog import**.
2. Enter a **Catalog / source name** (for example "Center for Whale Research 2026").
3. Choose the **profile slot** this run fills: **Side** (Left, Right, Front, Back, Other; default Left) and **Category** (Dorsal fin, Eye patch, Head, Fluke, Body, Other; default Dorsal fin).
4. Leave the photo-type toggle off for **already-cropped ID photos**, or turn on **These are full-scene photos** and choose a **Detector** (your population's detectors are listed first, then global ones marked "(global)").
5. Click **Start import**.

The import is saved as a draft; you can close the drawer and come back to it.

## Step 1: the individual ID roster

Upload a CSV, or paste one identifier per line, then click **Upload roster** (up to 25 MB).

If the first row contains a known column name it is read as a header. Recognized columns (case-insensitive):

| Column | Meaning |
|---|---|
| `identifier` or `id` | The individual's identifier (required) |
| `nickname` or `name` | Nickname |
| `sex` | Sex |
| `alternate_ids` or `aliases` | Alternate IDs, separated by `;` |
| `date_of_birth` or `dob` | Date of birth |
| `date_of_death` or `dod` | Date of death |
| `notes` | Notes |

The result shows how many individuals were **created**, **matched** and **invalid**, with a line for each problem. A row is invalid when its identifier is blank, appears twice in the file, doesn't fit your identifier rules, or matches several existing individuals ("merge the duplicates first").

- **Matched** individuals already exist in your catalog. Roster values only fill fields that are blank; nothing is overwritten.
- **Created** individuals are new and are flagged for review, so they appear in [Review Animals](/web/administration/data-maintenance/#review-animals) until an administrator approves them.

## Step 2a: pre-cropped ID photos

Choose how each photo is matched:

- **ID is in the filename** -- the file name without its extension is the identifier. A trailing side marker (`_left`, `-left`, `_l`, `_right`, `_r`, …) is stripped.
- **Use a filename → ID mapping CSV** -- a CSV with `filename, identifier` (and optionally `side`), matched by file name regardless of case.

Drop the photos and click **Upload and commit**. Every photo gets the run's side and category. The result reports photos **attached**, **to review** and **failed**.

:::caution
Photos whose identifier is not in the catalog are counted as "to review" but are **not attached** to anyone. Add the missing individuals to the roster and import those photos again.
:::

## Step 2b: full-scene photos

Drop the photos and click **Upload and detect**. Detection runs in the background on finwave's inference runners and can take a few minutes for a large import; keep the panel open to follow it.

- **Photos with exactly one detected animal** appear as crops in a grid. For each crop, fill in the **Individual ID** (leave blank to skip) and check **Side** and **Category**, then click **Confirm assignments**.
- **Photos with more than one animal** go to a standing review task named "Catalog import: *source name*". The import shows "Waiting on the review task" with **Open review task**. In the task, map each box to an individual on the roster, or mark it as not an ID crop. The import completes when the last photo is mapped.

![A full-scene catalog import after detection: a grid of single-animal crops, each with an Individual ID field and Side and Category selectors, two of them filled in, above the Confirm assignments button.](/screenshots/web/administration/adm-onboard-crop-grid.png)

Detection can only run once per import; to detect again, start a new import.

## What an import changes

For each attached photo, finwave creates a confirmed annotation and crop for the individual (without an encounter) and makes it the individual's **profile image for that side and category**, replacing any existing image in that slot. No e-mails or notifications are sent.

:::tip
If your existing profile images are better than the catalog photos, onboard into a slot you haven't filled yet, or review the results in [Profile Analysis](/web/administration/profile-analysis/) afterwards.
:::

## Previous imports

**Previous imports** lists your imports with source (tagged "full-scene" where relevant), slot, status, attached photos (and failures) and date. Open one to see its counts and failure list. You can **Delete draft** on a draft import and **Archive** a completed one.

An unfinished import can be picked up where it stopped: **Resume import** on a draft, or on a full-scene import whose detection is still running, and **Resume: confirm crops** on a full-scene import that is awaiting confirmation (it reloads the crop grid). Closing the page mid-import doesn't lose the detected crops.

## Related

- [Profile Analysis](/web/administration/profile-analysis/) -- check and fill profile images after an import
- [Data Maintenance](/web/administration/data-maintenance/) -- approving the individuals a roster created
- [Population Settings](/web/administration/population-settings/) -- identifier rules and aliases
