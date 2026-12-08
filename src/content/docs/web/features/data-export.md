---
title: "Data Export"
description: "Request, approve and download exports of a population's encounter data"
sidebar:
  order: 8
quickRef:
  - "Open Export in the main navigation (shown when data export is enabled for you). One export covers one population"
  - "Sections: New export, Quick export, My exports, Approvals for my data, Review queue (administrators)"
  - "Data source: Encounter metadata or File metadata. Mode: Export from my data or Export from all data"
  - "Members (and professionals exporting all data) must give a reason and research context; administrators don't"
  - "With approvals on, a non-administrator's request is reviewed by a population administrator, then by contributors whose licence requires attribution"
  - "Once an administrator approves, you can start a partial export any time; items still awaiting consent are left out"
  - "Licence rules: your own data, public data, attribution data its contributor approved, and organization-only data of your organizations"
  - "Quick export (profile, organization page or the Export rail): your own or your organization's data, no approvals"
  - "You get one e-mail when an export is ready; only the requester can download it"
  - "Re-run a finished export within 30 days; a limited number of active exports per person per population"
---

## What you'll learn

- How to request an export and what the form asks for
- How administrator review and contributor consent work
- Which data an export includes under each licence
- How to download, re-run or cancel an export
- What the quick export does

## Where to find it

Open **Export** in the main navigation. It appears when data export is enabled for you; if you don't see it, ask your population administrator. Each export covers one population: the one you are working in.

The export page has a side rail with up to five sections:

| Section | Who sees it | Purpose |
|---|---|---|
| **New export** | Everyone with export access | Request a new export |
| **Quick export** | Everyone, when a population is selected | Export your own data straight away |
| **My exports** | Everyone, when export approvals are enabled | Track, start, download, re-run or cancel your requests |
| **Approvals for my data** | Everyone, when export approvals are enabled | Approve or decline requests that include your encounters |
| **Review queue** | Population administrators, when export approvals are enabled | Approve or decline every export request for the population |

The page remembers the last section you used. A badge on **Approvals for my data** and **Review queue** counts items waiting for you.

:::note
Some populations run exports without the approval workflow. In that case only **New export** and **Quick export** are shown, and an export starts as soon as you submit it — limited to the data your licence rules allow (see [What an export includes](#what-an-export-includes)).
:::

## Requesting an export

**New export** is a form with a summary panel beside it listing what is still missing.

![The New export form with Data source Encounter metadata, Export mode, Date field and date range filled and a purpose entered; the Summary panel and the Requirements checklist on the right.](/screenshots/web/features/feat-export-new-form.png)

### Source and mode

- **Data source** — **Encounter metadata** (one row per encounter) or **File metadata** (one row per photo)
- **Export mode** — **Export from my data** (only encounters you submitted) or **Export from all data** (the population's data, subject to licences and approvals)

### Date range

Choose which date to filter on — for encounter metadata, **Encounter date** or **Upload date**; for file metadata, **Creation date** or **Upload date** — and set both a start and an end date.

### Purpose

When the approval workflow is on, members — and professionals exporting from all data — must describe why they want the data. Administrators and contributors read this when deciding. The fields and their minimum lengths:

| Field | Minimum |
|---|---|
| What do you need this data for? | 100 characters |
| Collaborators and funders | 30 characters |
| What is the analysis for? | 30 characters |
| Methodology | 100 characters |
| Final outputs of the project | 30 characters |

Population administrators don't need to fill these in.

### Filters

Optionally narrow the export to particular **individuals**, **photographers** and **behaviors**, and to encounters with or without **predation events** (All / Yes / No).

### Administrator options

Population administrators also see:

- **Exclude data that was already exported**
- **Exclude data that was already archived**
- **Mark encounters as archived after the export**

### Limits

Each person can have only a limited number of active exports per population (five unless your plan sets another number). The summary panel shows how many slots you have left. If you've reached the limit, cancel an export or wait for one to finish.

Click **Submit request**. With the approval workflow on, the request then waits for review (below) and you start it from **My exports**; without it, the export starts straight away. Exports are generated in the background, and you get an e-mail when yours is ready.

## Review and consent

When the approval workflow is on, every request from someone who isn't a population administrator goes through administrator review. If it includes other people's attribution-licensed data, contributor consent follows.

![Diagram: a request goes to the population administrators' review queue; once approved, contributors with attribution-licensed data approve or decline, others are approved automatically; the requester then starts the export, downloads it when ready and can re-run it within 30 days.](/diagrams/features/feat-export-approval-flow.svg)

### 1. Administrator review

Every request appears in the population administrators' **Review queue**. Administrators open a request to read the purpose and see whose encounters it includes, then:

- **Approve export** — contributors are asked for their consent
- **Decline export** — optionally with a reason; the requester is told and sees the reason
- **Reopen** — bring back a declined request (it returns to pending review and the requester is notified) or an expired one (the consent window starts again)

Population administrators receive an e-mail when a new request arrives, with a link that opens the decision page directly. Only administrators can decide. Administrators don't see approve/decline on their own export requests.

### 2. Contributor consent

After an administrator approves, each other contributor whose encounters in the export use the **Public (attribution required)** licence is asked to approve or decline. Contributors whose encounters are all under a licence without attribution are approved automatically (shown as "+N auto").

Contributors respond from **Approvals for my data** or from the e-mail they receive. In the request drawer a contributor can:

- **Approve** — include all their attribution encounters
- **Review encounters** — switch individual encounters off before approving (switching every encounter off counts as a decline)
- **Decline** — none of their encounters are included, including their public ones
- add an optional message for the requester

Contributors can change their decision later (**Edit decision**, **Revoke approval**, **Re-approve**). A change applies to future re-runs; an export that has already finished keeps the decision it ran with.

Contributors who haven't answered receive reminder e-mails. If the population sets an expiry, the request drawer shows a **Respond by** date, and a request still open after that date expires; an administrator can reopen it, which starts the window again.

### Exports by administrators

An export requested by a population administrator is approved at once and includes every public, attribution-required and organization-private encounter in the scope: contributor declines and exclusions don't apply, and contributors aren't contacted.

## What an export includes

Whatever the route, an export contains only encounters you are allowed to receive:

| Encounter licence | Included when |
|---|---|
| Your own encounters | Always |
| **Public** | Always |
| **Public (attribution required)** | The contributor approved (always for an administrator's export) |
| **Private within organization** | You belong to one of the encounter's organizations (always for an administrator's export) |

A contributor who declined is left out entirely, including their public encounters. Encounters a contributor switched off are left out.

## Tracking your exports

**My exports** lists your requests with their status, the administrator decision and how many contributors have approved. Filter by status, search by reason, and choose whether to show cancelled requests. Click a request to open its drawer with the full details.

From the list or drawer you can:

- **Start export** — once an administrator has approved. If some contributors haven't answered yet, you can start a partial export now; their attribution encounters are left out, and you can re-run later as more people respond.
- **Download** — when the export has finished
- **Re-run export** — generate a fresh file with the same scope and the current approvals. Available for 30 days after the original export finished, a limited number of times.
- **Cancel export** — while the request is open or has failed. This can't be undone.

![My exports with a request drawer open: admin decision Approved, authors Partially approved, export status, the request and research context, and Cancel export and Start export buttons.](/screenshots/web/features/feat-export-my-exports.png)

## E-mails

| E-mail | Sent to |
|---|---|
| New export request to review | Population administrators |
| Request to approve your data | Contributors who need to approve, after an administrator approves |
| Reminders | Administrators while review is pending; contributors while their answer is pending |
| Export declined / reopened | The requester |
| Export ready | The requester — one e-mail per export |

The **Data Exports** category under user menu → **Settings** → **Notifications** controls the export-ready notification.

The links in these e-mails open focused pages:

- **Approval link** — records your approval or opens the decline form. You must be signed in as the person the e-mail was sent to; if you've already answered, the page says so.
- **Administrator decision link** — the request summary with approve and decline. Only population administrators can decide.
- **Download link** — the file's details and a **Download** button. Only the person who requested the export can download it.

## Quick export

Quick export is the fast route for your own data. It skips administrator review and contributor consent because no one else's data needs permission.

Open it from:

- **Quick export** on your profile — encounters you contributed. If you have encounters in more than one population, choose the population in the drawer.
- **Quick export** in the export page's rail — the same, for the current population
- **Quick export** on an organization's page (members only) — encounters associated with that organization

The drawer pre-fills the date range with your full submission window and previews how many encounters and images the export will contain. Click **Request export**; you get an e-mail when it is ready. Quick exports follow the same licence rules as every other export.

An organization quick export includes only what you may export without asking anyone: your own encounters, public (CC0) encounters, and encounters private to your organizations. Other members' **Public (attribution required)** encounters are left out, because a quick export doesn't ask contributors for consent; request a regular export to include them. Population administrators get every encounter. The preview counts are taken before these rules, so the file can contain fewer encounters.

## Related

- [Creating Encounters](/web/features/encounters/creating/#rights-and-licensing) — how licences are chosen
- [Organizations](/web/core-concepts/organizations/) — organization-only data
- [Roles & Permissions](/web/core-concepts/roles-permissions/) — administrators, professionals and experts
