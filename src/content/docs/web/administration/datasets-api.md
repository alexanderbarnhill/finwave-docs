---
title: "Datasets API"
description: "External API for downloading shared dataset versions — handshake auth, content fingerprints, and per-user grants"
sidebar:
  order: 12
quickRef:
  - "Platform admins share datasets from Platform tools → Datasets (detector and identification / re-ID datasets)"
  - "Share: pick a person → they get workbench access, an API key and an e-mail linking to the dataset in their Workbench"
  - "Recipients see their key and downloads under Workbench → Datasets ('Show a new key' replaces the old key)"
  - "Auth: X-API-KEY header with a key that has the dataset:download scope, plus an active grant for that dataset"
  - "Handshake: GET /api/datasets-api/{versionId}?format=Coco — returns a short-lived download link (default 4 h, 1–24) + fingerprint"
  - "Exports are manifests (JSON lists of files with links), not a zip. Re-handshake when links expire; don't store them"
  - "Grants default to 30 days. Revoke a grant, or invalidate the key in System Settings → API Keys"
  - "Every download is recorded: who, when, how (in finwave, copied link, API key, administrator), and from where"
  - "Sample Python downloader at /code-samples/datasets-api-downloader.py handles both zip and manifest datasets"
---

## What is the Datasets API?

A small external API that lets approved partners download frozen finwave datasets: **detector** datasets (annotated full-scene images with boxes) and **identification (re-ID)** datasets (confirmed crops labelled by individual, including training data registered by population administrators). It is separate from finwave's other APIs because it is about bulk transfer of training-grade data that took real human labour to assemble.

The flow has three steps:

1. **Handshake.** The caller hits `/api/datasets-api/{versionId}` with their `X-API-KEY` header. finwave checks the key and the caller's grant for that dataset, records the download, and returns short-lived download information along with the dataset's content fingerprint.
2. **Download.** The caller fetches the files directly from storage using the returned links. finwave is not in the byte path.
3. **Verify.** The caller compares the fingerprint with the one in the downloaded manifest.

![Datasets API sequence: the partner's script calls the handshake with its API key, finwave checks the key and grant and returns short-lived links plus a fingerprint, the script downloads directly from storage and verifies the fingerprint.](/diagrams/administration/adm-dsapi-handshake.svg)

## Sharing a dataset

Platform administrators manage datasets on **Platform tools → Datasets** (`/administration/datasets`). The page lists detector and identification datasets separately, with filters for population, stage and "Out of date", and a **New dataset** wizard. Population administrators can also register a population's training data as an identification dataset (see [Population Data](/web/administration/population-data/#training-data)), which then appears here.

To give someone access, open the dataset and click **Share**:

1. Find the person under **Name or e-mail**.
2. Optionally set **Access until** (empty: 30 days from today) and **Link lifetime (hours)** -- how long each download link works, 1 to 24 (empty: 4).
3. Click **Share**.

The person gets workbench access, an API key (if they don't have one with the `dataset:download` scope; it is valid for one year) and an e-mail with a link to the dataset in their Workbench. Recipients don't need to belong to any population.

### What recipients see

Shared datasets appear in the recipient's **Workbench → Datasets** under "Shared with you", with one-click **Download** and a copyable download link per format. The **Scripted downloads** panel shows the last characters of their API key; **Show a new key** creates a new key and replaces the old one. Their own download history is listed there too. See [Datasets in the Workbench](/web/workbench/datasets/).

![Sharing a dataset gives the recipient a grant, workbench access, an API key and an e-mail, so it appears in their Workbench; access ends by revoking the grant, invalidating the key, or expiry.](/diagrams/administration/adm-dsapi-sharing.svg)

## Auditing

Each dataset's detail page lists everyone with access: user, status (Active, Inactive or Revoked), who granted it and when, number of downloads and last download, with **Revoke access** in the row menu. **Active** means downloads work right now. **Inactive** means they are refused: the grant has expired, the person has no valid API key, or the Datasets API is switched off or not granted to them.

![A dataset's detail page: its summary and versions, the access list with the user, status, grant, downloads and last download, and the download history showing when, who, how, what and from which IP address.](/screenshots/web/administration/adm-dsapi-dataset-detail.png)

**Download history** records every download from 25 November 2026 onwards -- when, who, how ("Download in finwave", "Copied link", "API key" or "Administrator"), what was downloaded, and from which IP address -- and can be filtered by person.

The download count is a count of handshakes (fresh links handed out), not of completed transfers.

## Revoking access

| You want to… | Do this |
|---|---|
| Take one person off one dataset | **Revoke access** on the dataset's detail page |
| Stop a compromised key | Invalidate it in **System Settings → API Keys**, or have the person use **Show a new key** |
| Wind down a partnership | Revoke all of that person's grants and invalidate their key |

Download links already handed out keep working until they expire (by default 4 hours). That short lifetime is why callers should re-handshake for every download rather than storing links.

## Sample downloader

A Python reference implementation is published at [`/code-samples/datasets-api-downloader.py`](/code-samples/datasets-api-downloader.py). It handles the handshake and both delivery shapes: a single zip (`downloadUrl`), or a manifest (`manifestJson`), in which case it saves `manifest.json` and downloads every listed item beside it. Re-running it after the links expire resumes where it stopped.

:::note
The sample needs Python 3 and the `requests` package; everything else is standard library.
:::

## API reference

### `GET /api/datasets-api/{versionId}` — handshake

Headers:
- `X-API-KEY: <your key>` (required)
- `Accept: application/json`

Query parameters:
- `format` — export format for detector datasets: `Coco` (default), `Yolo` or `PascalVoc`. The format must have been exported.

Success (`200 OK`):
```json
{
  "datasetVersionId": "8b91...",
  "parentDatasetId": "cf2a...",
  "name": "Orca Detector v3",
  "versionNumber": 3,
  "fingerprint": "ad5e3b...",
  "format": "Coco",
  "downloadUrl": "https://...",
  "manifestJson": null,
  "sasExpiresAt": "2026-12-08T17:00:00Z",
  "grantExpiresAt": "2027-01-07T13:00:00Z"
}
```

- For a single-file export (older zip exports), `downloadUrl` is the link to fetch and `manifestJson` is `null`.
- For a **manifest export**, `manifestJson` holds the manifest, in which each item carries its own pre-signed `Url`. For identification datasets and registered training data `downloadUrl` is empty. For detector datasets `downloadUrl` still links to the raw manifest file (without item links), so read `manifestJson` whenever it is present.

Error responses:

| Status | Meaning |
|---|---|
| `401` | Missing or invalid `X-API-KEY` |
| `403` | Key valid but missing the `dataset:download` scope, *or* no grant on this dataset |
| `404` | Dataset version doesn't exist, *or* the requested format hasn't been exported yet |
| `410` | Grant has expired, *or* the dataset was unregistered or deleted after it was shared (`DATASET_UNAVAILABLE`) |
| `503` | The Datasets API is switched off, or your account does not have the Datasets API feature |

### `GET /api/datasets-api/{versionId}/manifest` — metadata only

Same auth as the handshake. Returns the version's metadata, fingerprint and available formats *without* creating download links. Use it as a cheap preflight check.

```json
{
  "datasetVersionId": "8b91...",
  "parentDatasetId": "cf2a...",
  "name": "Orca Detector v3",
  "versionNumber": 3,
  "fingerprint": "ad5e3b...",
  "sampleCount": 5000,
  "annotationCount": 9821,
  "includesNegatives": false,
  "frozenAt": "2026-12-01T08:30:00Z",
  "availableFormats": ["Coco", "Yolo"]
}
```

## Verifying the download

The handshake returns a **content fingerprint** -- SHA-256 over the canonical version content (sorted classes, sorted samples with rounded box coordinates). It identifies the dataset version, not the bytes of any particular file.

Exports are delivered as **manifests**: JSON documents listing every file with its path and, for detector datasets, its boxes. A detector export manifest carries the same value in its top-level `Fingerprint` field. If the two match, you have the version the administrator shared with you.

Older detector exports were a zip with a `manifest.json` inside; for those, compare `manifest["version"]["fingerprint"]` instead.

## Related

- [Datasets in the Workbench](/web/workbench/datasets/) -- what recipients see
- [Population Data](/web/administration/population-data/) -- creating and registering a population's training data
