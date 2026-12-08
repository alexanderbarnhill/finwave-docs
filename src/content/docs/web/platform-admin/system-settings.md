---
title: "System Settings"
description: "Platform-wide settings, content and access tools, feature gates, and the platform health overview"
sidebar:
  order: 2
quickRef:
  - "Administration → System Settings. Rail: Overview; Settings (General, Drift monitoring, Storage routing); Content (E-mail translations, Static Pages); Access (API Keys, Slug Requests); Feature gates (Features, Cohorts, Limits)"
  - "Settings rows save as you change them, with Retry and Revert if a save fails"
  - "Overview → Needs attention lists open problems worst first: e-mail failing, platform health issues, e-mail not configured, drift off, API keys expiring within 14 days, draft static pages, e-mail languages under 80% translated"
  - "E-mail failing: the Hub signs in to the mail server ~20 s after start and every 15 min; the mail server's own reason is shown. Fix the mail server sign-in, then watch for 'Working'"
  - "Inference failing: ≥10 finished runs in the last hour and ≥20% failed. Start at ML Center → Pipeline runs and Inference workers"
  - "Runner offline: an enrolled runner silent for 15 min (but less than 7 days). Check the machine and its runner services"
  - "Dead letters growing: 25+ new dead-lettered messages on one queue within an hour. Inspect them in Worker Center → Dead letters"
  - "Each incident sends one in-app notification to every platform admin; it isn't repeated while the problem stays open"
---

## What you'll learn

- What each System Settings section controls
- How the Overview reports platform problems, and what to do first for each one
- How feature gates, cohorts and limits decide who gets a feature

## Opening System Settings

Go to **Administration → System Settings**. The rail on the left has these sections:

| Group | Section | What it holds |
| --- | --- | --- |
| | **Overview** | Needs attention, and an at-a-glance summary |
| Settings | **General** | Landing page, Export menu, parallel uploads |
| Settings | **Drift monitoring** | The nightly model drift analysis and its thresholds |
| Settings | **Storage routing** | Regions, storage accounts and which population uses which account |
| Content | **E-mail translations** | The strings in notification e-mails, per language |
| Content | **Static Pages** | Public pages such as the ones linked in the site footer |
| Access | **API Keys** | Keys for scripts and external integrations |
| Access | **Slug Requests** | Population subdomain requests |
| Feature gates | **Features**, **Cohorts**, **Limits** | Who has which feature, named groups of users, per-population limits |

The section you open is part of the address (`?module=`), so you can bookmark it or share a link to it.

## Overview

The Overview has two panels: **Needs attention** and **At a glance**.

**At a glance** summarizes the current state: parallel uploads per browser, e-mail languages and their lowest coverage, static pages and how many are published, active API keys, e-mail delivery (sent and failed in the last 24 hours), whether drift monitoring is on, and how many storage accounts there are. Click a row to open its section.

![System Settings Overview with a Needs attention item for an offline inference runner, and the At a glance summary.](/screenshots/web/platform-admin/pa-system-settings-overview.png)

### Needs attention

**Needs attention** lists what is wrong right now, worst first. Click an item to open the section that fixes it.

| Item | Severity | What it means |
| --- | --- | --- |
| **E-mail delivery is failing since …** | Critical | finwave can't send e-mail. Shows how many e-mails failed in 24 hours and the mail server's reason. |
| **Inference pipeline runs are failing** | Critical | A large share of identification pipeline runs failed in the last hour. |
| **Inference runner … is offline** | Critical | An enrolled inference runner stopped sending heartbeats. |
| **Messages are being dead-lettered on …** | Critical | A background worker is failing on messages and they are piling up. |
| **E-mail is not configured** | Warning | No mail server is set, so no e-mail is sent at all. |
| **Drift monitoring is disabled** | Warning | No nightly drift analysis is running, so there are no drift alerts. |
| **API keys expiring soon** | Warning | Active keys that expire within 14 days. |
| **Unpublished pages** | Info | Static pages that are still drafts. |
| **Languages below 80% of e-mail strings translated** | Info | Recipients of those languages get some e-mail text untranslated. |

The first four are platform health incidents. They are explained below.

:::note
Health incidents are tracked in memory by the running Hub. After a restart the list starts empty, and problems that are still there come back at the next check. E-mail is checked about 20 seconds after the restart. Inference and runners are checked after a few minutes. Dead-letter growth is measured again from the restart. Until the first e-mail check runs, e-mail delivery shows as "Not checked yet".
:::

### One notification per incident

When a health incident opens, every platform administrator gets **one in-app notification** that links to System Settings. You aren't notified again while the incident stays open. The next notification comes only after it clears and then happens again. These notifications are in the app only. An e-mail can't tell you that e-mail is broken.

### E-mail delivery is failing

**What it checks.** E-mail state comes from two places: every real send, and a sign-in check against the mail server (no message is sent). The check runs about 20 seconds after the Hub starts and then every 15 minutes. So a bad password or a changed mail setting shows up within minutes of a deploy, not when someone notices a missing e-mail.

**When it shows.** The item appears when the latest send or check failed. It also appears when the state isn't known to be working, at least one e-mail failed in the last 24 hours and none were sent. The title gives the time the failure started. The description gives the failure count and the mail server's own error text, for example an authentication error.

**What it affects.** Every e-mail: notifications, invitations, password resets, the e-mail side of problem report replies.

**First steps**

1. Read the mail server's reason in the item. An authentication error (such as a `535` response) means the SMTP sign-in credentials are wrong, expired or rotated. A timeout or connection error points to the mail server or the network.
2. Fix the mail server sign-in in the Hub's e-mail configuration. Check both the stored secrets and any plain environment settings that override them.
3. Wait for the next check (at most 15 minutes) or restart the Hub. **At a glance** should show **E-mail delivery: Working**, and the sent count should start rising.
4. E-mails that failed during the outage are **not** re-sent automatically. Ask the engineering team whether to replay the notification e-mails for the outage window.

### E-mail is not configured

No mail server address or port is set, so finwave sends no e-mail at all. This is expected on a local or demo install. On a real deployment, set the e-mail configuration and restart.

### Inference pipeline runs are failing

**What it checks.** Every 5 minutes, finwave looks at the pipeline runs that finished in the last hour, leaving out test runs.

**When it opens.** At least 10 runs finished and **20% or more** of them failed. The description gives the count ("12 of 40 pipeline runs in the last hour failed") and the most common error with how often it occurred.

**When it clears.** No runs failed, or fewer than 5% of at least 10 runs failed.

**What it affects.** Automatic detection and identification on new uploads. Users see photos without detections or matches.

**First steps**

1. Read the most common error in the item.
2. Open **ML Center → Pipeline runs**, filter to failed runs, and open a few. Each run shows its error and per-model timings.
3. Open **ML Center → Inference workers**. Check whether one runner is unhealthy, isn't ready, or lacks models the pipeline needs. A runner that runs out of GPU memory, for example, fails every run it takes.
4. Fix or restart that runner, or revoke it so other runners take its jobs.

### Inference runner is offline

**What it checks.** Every 5 minutes, finwave looks for enrolled, active runners whose last heartbeat is more than **15 minutes** old. A runner normally reports about once a minute. A runner silent for more than **7 days** is treated as retired and doesn't raise an alert.

**When it clears.** The runner sends a heartbeat again, or you revoke it.

**What it affects.** That runner's share of inference jobs waits until it comes back or another runner takes them.

**First steps**

1. Open **ML Center → Inference workers**, select the runner and check its last heartbeat.
2. Check that the machine is on and that the runner's services (the inference server and the worker) are running. Restart them if not.
3. If the machine is gone for good, **Revoke** the runner so it leaves the pool.

### Messages are being dead-lettered

**What it checks.** Every 5 minutes, finwave reads the dead-letter count of every worker queue. Commands and results are both covered, for ingestion, annotation, export, analysis, discovery, external sightings, training datasets, inference and public artifacts.

**When it opens.** One queue's dead-letter count grew by **25 or more** within an hour. The total alone doesn't raise an alert. An old backlog that isn't growing stays quiet, and new failures still raise one.

**When it clears.** The count stops growing for a full hour.

**What it affects.** The jobs on that queue. For example, an ingestion queue that dead-letters means uploads aren't processed.

**First steps**

1. Open **Worker Center → Dead letters**, find the queue and choose **Inspect**.
2. Read the error description and properties of a few messages. They usually share one cause.
3. Fix the cause in the worker, then **Requeue** the messages that should run again, or **Delete** the ones that shouldn't. See [Worker Center](/web/platform-admin/operations/#worker-center).

## General

Each row saves as soon as you change it and shows whether it saved. If a save fails, use **Retry** or **Revert**.

| Setting | What it does |
| --- | --- |
| **Public landing page** | Shows the finwave landing page at the site root. When off, signed-out visitors go straight to sign-in and signed-in users go to their dashboard. |
| **Export in the navigation** | Shows the Export entry in the top navigation. Users also need the BetaDataExport feature to see it. |
| **Parallel uploads per browser** | How many photos one browser uploads at the same time, in Submit data and Add images. Higher is faster on good connections and more error-prone on poor ones. |

All three apply when someone next opens or reloads finwave. Tabs that are already open, and uploads already running, keep the old value.

## Drift monitoring

Drift monitoring runs **once a day**. It compares each active model's recent precision, recall, F1, revision rate, confidence distribution and latency with its baseline. When a model drifts to **High** or **Critical**, it alerts that population's administrators. Settings apply to every population.

**Performance thresholds** each have a **Warn** and a **Critical** value:

| Measure | Unit |
| --- | --- |
| Precision drop | percentage points |
| Recall drop | percentage points |
| F1 drop (also used for classification and identification drops) | percentage points |
| Revision rate rise | percentage points |

One measure past its critical value makes a model's drift **High**, and two make it **Critical**. Both send an alert. Warnings alone give **Low** (one or two) or **Medium** (three or more). Those levels show in the ML Center without an alert.

![Drift levels: two or more critical measures mean Critical and one means High, both alerting population admins; warnings alone give Medium or Low, shown in the ML Center without an alert.](/diagrams/platform-admin/pa-drift-levels.svg)

**Data thresholds:** distribution shift (PSI) of confidence scores and predicted categories (around 0.1 is a small shift, 0.25 a large one), and the latency trend (how fast the 95th-percentile inference time grows, in ms/day).

**Windows and alerts:**

| Setting | Range |
| --- | --- |
| Recent window | 1–30 days |
| Baseline window | 7–90 days |
| Minimum recent snapshots | 1–14 |
| Minimum baseline snapshots | 3–30 |
| Alert cooldown (no repeat alert for the same model) | 1–30 days |

Changes take effect at the next daily run. Turning drift monitoring off keeps past analyses but stops new ones and their alerts.

## Storage routing

Storage routing decides where each population's photos are stored and which regional workers process its jobs. It has three sections:

- **Regions.** Each region has a short code (2–4 lowercase letters, fixed once created), a display name, an informational cloud location, and optionally its own message-bus namespace. The **Queues** column shows whether that region's command queues exist and can be reached (**Healthy**, **Missing queues**, **Unreachable**). Use **Re-check queues** to test again.
- **Storage accounts.** The blob storage accounts population data can live in. Only account names are stored. Access uses managed identity, never keys. Exactly one account is the **default**, and it serves every population that isn't assigned one. An account can belong to a region, which sends its populations' jobs to that region's workers.
- **Population assignments.** Pick an account per population. A change saves at once.

![Populations are assigned to storage accounts, unassigned ones use the default; each account can belong to a region whose workers process that population's jobs. Changing an assignment does not copy files.](/diagrams/platform-admin/pa-storage-routing.svg)

:::caution
Changing a population's account applies to existing data within a minute. Every read and write of its photos, including older ones, goes to the new account, and new worker jobs go to that account's region. **Files are not copied.** Copy the population's container to the new account first.
:::

finwave also checks the regional queues about every 10 minutes and logs an error when a region's queue is missing or its namespace can't be reached.

## E-mail translations

This section lists and edits only the strings the server puts into notification e-mails. App text is translated elsewhere. Pick a language tab, then filter by template (**Namespace**), search keys or values, or turn on **Missing Only**. Edit a value in place and save it.

**Export** downloads the selected language as JSON. **Import** loads a JSON file into it. Coverage figures count only e-mail strings. The Overview flags any language below 80%.

## Static Pages

Static pages are public pages at `/pages/<address>`. They're listed by site footer column, in footer order. Drag a page within its column to change its place in the footer (clear the search first).

For each page you set a **Title** (the page heading and the footer link text), an **Address** and a **Footer column**. The band at the top shows whether the page is **Published** or a **Draft**:

- **Published.** Anyone can open the page, and it's listed in its footer column.
- **Draft.** Only platform administrators can see it here. Visitors get "page not found" and the footer leaves it out.

Switching between published and draft applies at once. Unsaved edits below the switch stay unsaved.

## API Keys

API keys give scoped access to an external integration or a script. Each key **acts as one user**, with at most that user's permissions.

- **Create key.** Give it a **Key name** (so you can tell keys apart), an **Assigned user** and an **Expiration date**. Under **Scopes**, leave every scope unchecked for full access, or check specific scopes to restrict it.
- Click a row to open the key. The drawer shows its status (**Active**, **Expired** or **Invalidated**), scopes, last use and usage. The actions are **Copy key**, **Invalidate** and **Delete**.
- The table shows only the first and last four characters of each key.

Keys created to enroll inference runners appear here too, under the name you gave them in the ML Center.

## Slug Requests

Population administrators can request a subdomain (`<slug>.finwave.io`) for their population. Pending requests are listed here. **Approve** accepts the slug. **Reject** asks for confirmation, then clears the requested slug.

## Feature gates

Feature gates decide who gets features that aren't open to everyone yet.

### Features

Features are grouped as **Pro**, **Beta**, **Desktop**, **Datasets** and **Platform policies**. Select a feature to see its key and description, then choose **Who has it**:

- **Everyone.** Every signed-in user has the feature. Existing grants are kept, but nobody needs one.
- **Only granted.** Only the populations, cohorts and users listed under **Grants** have it. With no grants, nobody does.

**Add grant** gives the feature to a **Population**, a **Cohort** or a **User**.

**Platform policies** are plain platform-wide switches (**On** / **Off**) with no grants.

![A feature is either on for everyone or only for granted populations, cohorts and users; cohorts are filled with individual users or everyone in a population at a role.](/diagrams/platform-admin/pa-feature-gate-resolution.svg)

### Cohorts

A cohort is a named set of users you can grant features to, so you don't have to list people one by one. Create one with **New cohort**, then use **Add members** for individual users or **Add from population** to add everyone in a population at a chosen role. Members already in the cohort are skipped. Removing a member asks for confirmation.

### Limits

Limits are numeric caps per population. Pick a population to see each limit's default and current value. You can type a new value to override the default, choose **Make unlimited**, go back with **Enforce the default limit**, or **Reset to default**. The population list shows how many overrides each population has.

## Related pages

- [Platform administration overview](/web/platform-admin/)
- [Platform ML Center](/web/platform-admin/ml-center/)
- [Operations and support](/web/platform-admin/operations/)
