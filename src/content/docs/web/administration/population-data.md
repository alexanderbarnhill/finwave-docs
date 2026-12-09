---
title: "Population Data & Exports"
description: "Behavior and prey data views, the full-catalog export, export-request rules and approvals, and identification training data"
sidebar:
  order: 18
quickRef:
  - "Population Data (Analysis & ML): Behavior/Prey distribution, Behavior/Prey by assigner, Catalog export, Export requests"
  - "Data views share filters (period, individuals present, assigners, role) and export CSV, JSON or a printable PDF report"
  - "Export full catalog: encounters, individuals, original photos + annotations, a re-importable data file, Darwin Core occurrences. E-mailed when ready"
  - "Exported photos are the full-size JPEG: the upload itself, or the upright working copy for HEIC, PNG, TIFF, raw or rotated uploads"
  - "Export requests: every request is reviewed by population administrators first, then contributors whose photos need consent are asked"
  - "Reminder interval 1–90 days (default 7); Stop reminders after 1–365 (default 30); Expire requests after 0–365 (0 = never)"
  - "Training data (finwave Pro): identification (re-ID) crops labelled by individual, as a downloadable manifest"
  - "New training data: dates, categories, live preview, attribution and grouping options; optionally register as a dataset"
  - "Registered training data appears on the platform Datasets page for sharing; Unregister removes access at once"
---

## What you'll learn

- How to explore and export behavior and prey records
- What the full-catalog export contains
- How data export requests are approved, and the rules you control
- How to build identification training data from your catalog

## Population Data

Open population administration → **Population Data** (Analysis & ML group). The rail has two groups:

| Group | Sections |
|---|---|
| **Data views** | Behavior distribution, Behavior by assigner, Prey distribution, Prey by assigner |
| **Export** | Catalog export, Export requests |

### Data views

The data views show what is recorded in your encounters and by whom:

- **Behavior distribution** / **Prey distribution** -- which behaviors or prey are recorded: overall, over time, by individual, and by the group of individuals present in each encounter. Prey views also count the items recorded.
- **Behavior by assigner** / **Prey by assigner** -- what each submitter records, with their role. Click an assigner to compare them with everyone else and see their history over time; **Show only this assigner** filters the views to them.

Filters are shared between the four views: **Period** (dates or a **Quick period**), **Individuals** present, **Assigners** and **Role**; **Clear filters** resets them. **Export** downloads the current view as **CSV**, **JSON** or a **PDF (printable report)**.

![The Behavior distribution data view filtered to last year, with the Period, Quick period, Individuals, Assigners and Role filters above summary counts, the overall behavior chart, behaviors by month and the by-individual table.](/screenshots/web/administration/adm-popdata-behavior.png)

### Catalog export

"A complete, portable copy of this catalog. It is your data, to keep or to take anywhere." Click **Export full catalog**. The archive is assembled in the background and you get an e-mail with a download link when it is ready. It contains:

- **Encounters** -- every encounter with its date, location, photographer and photo records.
- **Individuals** -- every individual with its profile images, relationships and the encounters it was identified in.
- **Original photos** -- with their annotations. Each is the full-size image: the upload itself for upright JPEGs, and the upright JPEG working copy for HEIC, PNG, TIFF, camera raw or rotated JPEG uploads (see [How your photos are stored](/web/features/encounters/creating/#how-your-photos-are-stored)).
- **Re-importable data file** -- one structured file that finwave (or your own tools) can read back in.
- **Darwin Core occurrences** -- a standard occurrence sheet for GBIF, OBIS and other biodiversity portals.

The same export is offered in **Settings › Danger Zone** as a backup before deleting a catalog.

## Export requests and approvals

Members request data exports from the **Data export** page (Export in the top navigation), which has **New export** and **Quick export**, **My exports**, **Approvals for my data** and -- for population administrators -- a **Review queue**.

:::note
The approval flow below applies when the requester has finwave's export audit-trail feature. Without it, an export runs straight away and simply leaves out encounters the requester's licence rules don't allow. The Data export page itself is currently a beta feature.
:::

How a request is approved:

1. **Administrator review.** Every export request for your population comes to the **Review queue** first, and population administrators get an e-mail. A request made by a population administrator is approved automatically.
2. **Contributor consent.** After you approve, contributors whose encounters can't be exported without their consent (for example photos licensed "Public with Attribution") are asked by e-mail to **Accept** or **Reject**. They answer under **Approvals for my data**.
3. **Export.** Once the required contributors have agreed, the requester can start the export. They get one "Your encounter export is ready" e-mail with a download link.

![An export request goes through administrator review (skipped for population administrators), then contributor consent with periodic reminders, then the requester starts the export and gets a download link by e-mail.](/diagrams/administration/adm-popdata-export-approval.svg)

In the review queue you can approve or decline a request, exclude contributors and **Save with exclusions**, and reopen a declined or expired request. Toolbar filters include **Only mine**, **Show cancelled** and **Pending author approvals only**. A completed export can be re-run up to 10 times within 30 days.

### Export-request rules

**Population Data › Export requests** sets when people are reminded and when unanswered requests lapse. Changes save as you make them.

| Setting | Range | Default | What it does |
|---|---|---|---|
| **Reminder interval** | 1–90 days | 7 | Days between reminder e-mails while an approval is pending |
| **Stop reminders after** | 1–365 days | 30 | No more reminders once a request is this old |
| **Expire requests after** | 0–365 days | 0 | An unanswered request expires this many days after it was made (or reopened). 0 keeps requests open until someone resolves them |

No request receives more than five reminders. Changes apply from the next reminder or expiry run, to open requests too.

## Training data

**Training data** (Analysis & ML group; part of finwave Pro) creates **identification (re-ID) training data**: confirmed crops of this population's individuals, labelled by individual, for training and testing re-identification models. Each one is a manifest of crops you can download, and it can be registered with finwave's Datasets to share it with researchers.

### Creating training data

Click **New training data**. The wizard has two steps:

1. **Scope** -- **From** and **To** encounter dates (leave both empty for everything; an open end keeps the dataset current when it is rebuilt) and **Categories** (leave empty for all; a re-ID model is usually trained on one). A live **Preview** shows how many crops, individuals and encounters it would contain, sample crops and the distribution of crops per individual. Only confirmed crops (human-confirmed boxes and identities) are included.
2. **Confirm** -- check the summary and choose the options:
   - **Include photos that require attribution** -- off leaves out photos whose contributors require credit when their images are used.
   - **Group crops by encounter in the manifest** -- on lists each crop under its encounter; off is a flat list per individual.
   - **Register it as a dataset when it is built**.

The new entry shows **Building** with progress until it is ready.

### Using training data

Click an entry to see its status, contents preview, scope (encounters, categories, options), who requested it and when it was built. Its actions:

- **Download manifest** -- a JSON list of every crop with download links.
- **Register as dataset** -- lists it on the platform **Datasets** page, where platform administrators can share it with researchers. Until registered, only this population's administrators can download it.
- **Unregister** -- people it was shared with lose access immediately. You can register it again at any time.
- **Delete** -- removes its manifest (and, if registered, takes it off the platform's Datasets).

![Training data is scoped and confirmed, built into a manifest of confirmed crops, then downloaded or registered as a dataset that platform administrators can share; unregistering ends shared access.](/diagrams/administration/adm-popdata-training-lifecycle.svg)

## Related

- [Datasets API](/web/administration/datasets-api/) -- how shared datasets are downloaded
- [Data Maintenance](/web/administration/data-maintenance/) -- keeping the catalog clean before exporting
- [Population Settings](/web/administration/population-settings/) -- Danger Zone and backups
