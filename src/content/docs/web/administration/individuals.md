---
title: "Managing Individuals"
description: "Add, edit, mark missing and delete individuals from population administration"
sidebar:
  order: 19
quickRef:
  - "Where: population administration → Catalog → Individuals (switch the top bar to Age cohorts for cohorts)"
  - "Table: Identifier, Alternate IDs, Sex, Birth, Death. The filter also matches alternate IDs"
  - "Add Individual: Identifier (checked against your identifier rules), Alternate IDs, Sex, Birth and Death month/year"
  - "Missing status: marking an individual missing needs a reason and shows a tag to everyone who views it"
  - "Row menu: View profile, Edit, Set Hero Image, Delete (type the identifier to confirm — permanent)"
  - "Needs side review: individuals whose profile side was guessed; fix them in the 'Side and category review' task"
  - "New individuals suggested by members wait in Review Animals; profile images are managed in Profile Analysis"
---

## What you'll learn

- How to find, add and edit individuals as an administrator
- How to mark an individual missing
- What "Needs side review" means

## The Individuals page

Open population administration → **Catalog › Individuals**. The table lists the population's individuals with **Identifier**, **Alternate IDs** (nicknames and identifiers from other catalogs), **Sex**, **Birth** and **Death**. The filter in the top bar matches identifiers and alternate IDs.

Switch the top bar from **Individuals** to **Age cohorts** to manage [age cohorts](/web/administration/age-cohorts/).

## Adding and editing an individual

Click **Add Individual**, or **Edit** in a row's menu. The drawer has:

- **Identifier** -- required. If **Settings › Identifiers** has rules and checking is on, the identifier must fit them (see [Catalog Onboarding](/web/administration/catalog-onboarding/#before-you-start-identifier-rules-and-aliases)).
- **Alternate IDs** -- add as many as needed (nicknames, IDs in other catalogs). Alternate IDs are used when matching identifiers during uploads and imports.
- **Sex** -- Male, Female or Unknown.
- **Birth** and **Death** -- month and year.
- **Missing status** (when editing) -- mark the individual missing with a required **Reason**. This is significant: it records who set it and when, and shows a "Missing" tag to everyone who views the individual.

![The population Individuals table with an individual's edit drawer open, showing identifier, alternate IDs, sex, birth and death, and missing status with its reason.](/screenshots/web/administration/adm-individuals-edit.png)

## Other row actions

- **View profile** -- opens the individual's profile.
- **Set Hero Image** -- choose the image that represents the individual.
- **Delete** -- permanently deletes the individual. You must type its identifier exactly to confirm. To combine two records for the same animal, merge them instead (see [Merging](/web/features/individuals/merging/)).

## Guessed profile sides

Some individuals got a profile image whose left/right side was guessed. **Needs side review** in the top bar shows only those individuals (with a count), and a callout offers **Open side and category review**: a standing review task where you set the side of the box. Setting it clears the flag.

![Individuals whose profile side was guessed appear under Needs side review; setting the side in the side-and-category review task clears the flag.](/diagrams/administration/adm-individuals-side-review.svg)

## Related

- [Data Maintenance](/web/administration/data-maintenance/#review-animals) -- approving individuals suggested by members
- [Profile Analysis](/web/administration/profile-analysis/) -- filling profile image slots
- [Individual Profiles](/web/features/individuals/profiles/) -- the public view of an individual
