---
title: "Age Cohorts"
description: "Define population-specific age and sex bins to drive composition breakdowns and social network analyses"
sidebar:
  order: 9
quickRef:
  - "Where: population administration → Catalog → Individuals → 'Age cohorts' in the top bar. Population administrators"
  - "Cohort = sex + age range bucket. Fields: Label, Key, Sex (Any/Male/Female), Min age (inclusive), Max age (exclusive), Description"
  - "Order matters: first match from the top wins. Drag rows to set precedence"
  - "Every version needs exactly one Unknown fallback — without it, animals with missing data drop out of compositions"
  - "New version: 3-step wizard — Start from (active version or scratch) → Cohorts → Review (note, Activate now)"
  - "Same-sex ranges with both bounds set must not overlap; use open-ended ranges or different sex groups for precedence"
  - "Activate switches the set used by new composition and SNA runs. Active version can't be deleted"
  - "Editing a version changes it in place — make a new version instead if past analyses used it"
---

## What you'll learn

- What age cohorts are and why every population defines its own
- How to create a cohort version with the wizard, and how order works
- Why every cohort set must include an "Unknown" fallback
- How versions, activation and editing work
- Where cohorts are applied

## What is an age cohort?

An **age cohort** is a labelled bucket that groups individuals by sex and an age range. Cohorts are the building block finwave uses to ask population-level questions like:

- "What is the breakdown of mature females vs. juveniles in this population?"
- "Are calves more associated with reproductive females than with adult males?"
- "How has the sub-adult class changed over the last ten years?"

Different populations carry their cetological conventions with them — a sub-adult male killer whale and a sub-adult harbor porpoise are not the same biological category. Rather than ship a single platform-wide schema, finwave lets each population administrator define a cohort set that matches the literature and field practice for that species.

## Where to find them

Open population administration → **Catalog › Individuals** and switch the top bar to **Age cohorts**. (Old links to Settings › Age Cohorts open this view.)

The page shows:

- **Active version** -- the cohorts in use now (#, cohort label and key, sex, age in years, description), with **Edit**. If there is none: "No active age cohorts".
- **Versions** -- every version with its short id (and an "Active" chip), number of cohorts, when and by whom it was created, and its note. Click a row to open it; the row menu has **Activate**, **Edit** and **Delete**.

![The Age cohorts view of a population's Individuals page: the active version's cohorts in order with sex and age bounds, and a Versions list with the active version chipped Active.](/screenshots/web/administration/adm-cohorts-page.png)

## Cohort fields

| Field | Required | Purpose |
|---|---|---|
| **Label** | yes | Display name shown in charts, tooltips, and exports (e.g. "Sub-adult male"). |
| **Key** | yes | Stable identifier (e.g. `subadult_male`), used in analysis exports. Unique within a version. |
| **Sex** | optional | **Any sex**, **Male** or **Female**. |
| **Min age** | optional | Animals with this estimated age or older match. Empty = no lower bound. |
| **Max age** | optional | Animals younger than this match. Empty = no upper bound. |
| **Description** | optional | Free-text notes, e.g. "Reproductive females aged 10+". |

Ages are in years.

## Order matters — first match wins

When finwave classifies an individual it walks the list top to bottom and assigns the first cohort whose sex and age range fit. Use open-ended ranges and sex groups to express precedence.

![An individual recorded as female aged 11 is checked against seven ordered cohorts; the first four don't fit, subadult_female matches and wins, and the Unknown fallback sits last.](/diagrams/administration/adm-cohorts-first-match.svg)

A typical orca cohort set might look like:

| Order | Key | Sex | Min age | Max age | Notes |
|---|---|---|---|---|---|
| 1 | `calf` | Any | – | 1 | Calves of either sex |
| 2 | `juvenile` | Any | 1 | 10 | |
| 3 | `subadult_male` | Male | 10 | 18 | |
| 4 | `adult_male` | Male | 18 | – | All other males |
| 5 | `subadult_female` | Female | 10 | 12 | |
| 6 | `adult_female` | Female | 12 | – | |
| 7 | `unknown` | Any | – | – | **Required** — see below |

:::caution
Two cohorts of the same sex group that both have a minimum **and** a maximum age must not overlap -- saving fails with "Cohort '…' range overlaps with '…'." Overlap is fine when one range is open-ended or the cohorts are in different sex groups (for example Male and Any).
:::

## The "Unknown" cohort is mandatory

Every version must include exactly one **Unknown** fallback. It catches individuals whose sex or age can't be determined from the catalog. Without it, individuals with missing age information would silently drop out of every composition chart, biasing the result. The Unknown cohort has no bounds and no sex filter and always sits last; its key can't be changed.

## Creating a version

1. Click **New version** in the top bar. The **New age cohort version** wizard opens.
2. **Start from** -- choose **The active version** (copies the cohorts in use now; preselected when there is one) or **Scratch** (an empty set with only the Unknown fallback).
3. **Cohorts** -- edit each cohort's label, key, sex, ages and description. **Add cohort** inserts a row above Unknown; drag rows to reorder; remove a row with its X. If the Unknown fallback is missing, **Add Unknown fallback** puts it back. Problems are listed under "Fix these first".
4. **Review** -- check the summary, add a **Version note** (e.g. "Split sub-adult class by sex"), and choose **Activate this version now** (on by default only when there is no active version yet).
5. Click **Create version** (or **Create and activate**).

### Validation

- Add at least one cohort.
- Keep exactly one Unknown fallback.
- Every cohort needs a key and a label, and keys must be unique.
- The minimum age must be below the maximum.
- Same-sex fully bounded ranges must not overlap.

## Activating, editing and deleting

- **Activate** (row menu) makes a version the set used by every new composition and social network analysis in the population. finwave asks you to confirm.
- **Edit** opens the same wizard on an existing version and saves your changes **to that version** (**Save changes** or **Save and activate**). The active version can be edited too.
- **Delete** removes an inactive version after confirmation. The active version can't be deleted -- activate another first.

![The three-step wizard creates a cohort version; one version is active, inactive ones can be activated or deleted, and analyses record the version they used, so edits in place change their meaning.](/diagrams/administration/adm-cohorts-versions.svg)

:::tip[Keep analyses reproducible]
Analyses record which cohort version they used. Editing a version changes what that version means for every analysis that used it. To change cohorts that past analyses relied on, create a new version instead and activate it.
:::

## Where cohorts are applied

| Feature | How cohorts are used |
|---|---|
| **Composition Breakdown** (Analysis) | Renders the population's age/sex breakdown with the active version's bins. The analysis refuses to run without an active cohort set that has an Unknown cohort, and links here. |
| **Social Network Analysis** (Analysis) | Optional cohort filter restricts the network to associations between selected cohorts. |
| **Analysis exports** | Composition and SNA results record the cohort version they used. |

Cohorts are population-scoped — they do not propagate to other populations, even within the same organization.

## Related

- [Population Settings](/web/administration/population-settings/) -- how population administration is organized
- [Composition](/web/workbench/analyses/composition/) -- the composition breakdown analysis
- [Social Network Analysis](/web/workbench/analyses/social-network/) -- association networks and cohort filters
