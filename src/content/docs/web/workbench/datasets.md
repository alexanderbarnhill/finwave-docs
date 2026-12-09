---
title: "Shared Datasets"
description: "Download datasets that were shared with you, script downloads with your API key, and see your download history"
sidebar:
  order: 5
quickRef:
  - "Where: Workbench → Data → Datasets. Appears only while someone has shared a dataset with you"
  - "Works with or without a population — people outside any population get a Workbench with just Datasets (and any campaigns)"
  - "The share e-mail links straight here and highlights the new dataset"
  - "Table: dataset (and version), kind (Detector / Identification), access until, download button"
  - "Download = one click, or pick a format when several are offered. ⋮ menu copies a short-lived download link per format"
  - "Row states: Export pending (no download built yet), Access expired (share ended), No longer available (dataset deleted or withdrawn)"
  - "Scripted downloads: X-API-KEY header on GET /api/datasets-api/<id>?format=<Format> returns a short-lived URL"
  - "Show a new key replaces your current key — scripts using the old one stop working. The full key is shown once"
  - "Your downloads lists every download: when, which dataset and format, and how (in finwave, copied link, API key, by an administrator)"
---

## What you'll learn

- Where datasets shared with you appear
- How to download a dataset in the browser or with a script
- How your API key works
- What the download history shows

## What are shared datasets?

finwave administrators can share a training dataset -- a detector dataset or an identification (re-ID) dataset -- with a specific person. When they do, you receive an e-mail and the dataset appears in your Workbench under **Data → Datasets**, ready to download.

Sharing also gives you Workbench access, so you can use this page even if you are not a member of any population. In that case the Workbench opens without a population: the switcher at the top of the side menu shows **No population** and the menu lists Datasets (and any [annotation campaigns](/web/workbench/annotation-campaigns/) you are assigned to).

![The Datasets page in a Workbench with no population: a dataset shared with you with its kind, access-until date and download count, marked No longer available, your downloads, and the Scripted downloads section with an example curl command and the last characters of your API key.](/screenshots/web/workbench/wb-datasets-page.png)

## Getting there

- **From the e-mail** -- the share e-mail links to the Datasets page and highlights the new dataset. The e-mail also says until when your access lasts.
- **From the app** -- open **Workbench** from the top bar or the user menu, then **Datasets** in the side menu. The entry appears in every population's Workbench while you hold an active share.

## The datasets table

The page lists every dataset shared with you, from any population:

| Column | Shows |
|---|---|
| **Dataset** | The dataset name (with its version when it has more than one) and when it was shared |
| **Kind** | **Detector** or **Identification** |
| **Access until** | When your access ends, or **No expiry** |
| *(actions)* | **Download**, and a menu with copyable links |

Use the refresh button in the top bar to reload the list.

### Downloading

Click **Download**. If the dataset is offered in more than one format (for example YOLO, COCO or Pascal VOC), pick one from the menu. finwave creates a short-lived download link for you and opens it.

To download somewhere else -- for example on a training machine -- open the row's **⋮** menu and choose **Copy ... download link** for the format you want. The link works for a limited time; the confirmation tells you until when.

When a dataset can't be downloaded, the row says why:

| State | Meaning |
|---|---|
| **Export pending** | The dataset version is shared with you, but no download has been built yet. It appears once an administrator exports it. |
| **Access expired** | Your share has passed its access-until date. |
| **No longer available** | The dataset has been deleted or withdrawn. |

## Scripted downloads

Below the table, **Scripted downloads** shows how to fetch a dataset with your API key. Calling the datasets API with your key returns a short-lived download URL:

```
curl -H "X-API-KEY: <your key>" "https://<finwave host>/api/datasets-api/<dataset-id>?format=<Format>"
```

The page fills in an example with one of your datasets.

![Diagram: an administrator shares a dataset, you get an e-mail linking to Workbench Datasets; downloading in the browser, copying a link, or calling the datasets API with your API key all produce a short-lived download link, and every download is recorded in Your downloads.](/diagrams/workbench/wb-datasets-flow.svg)

### Your API key

You get one personal key for dataset downloads; it covers every dataset shared with you, now and later.

- When a key exists, the page shows its last characters.
- **Show a new key** creates a new key and shows the full value **once** -- copy it straight away with **Copy key**. This replaces your current key: scripts that use the old key stop working.
- If you have no key yet, the page says so.

For the full API (handshake, fingerprints, revocation) see [Datasets API](/web/administration/datasets-api/).

## Your downloads

**Your downloads** lists every download of the datasets shared with you, newest first: when, which dataset and format, and how it was made -- **Downloaded in finwave**, **Copied link**, **API key**, or **By an administrator**. Administrators see the same history on the dataset.

## Related

- [Workbench Overview](/web/workbench/overview/) -- all Workbench tools and how access works
- [Datasets API](/web/administration/datasets-api/) -- the API behind scripted downloads
- [Annotation Campaigns](/web/workbench/annotation-campaigns/) -- the other Workbench entry that works without a population
