---
title: "Getting Help"
description: "Where to look when something goes wrong, and how to send diagnostics"
sidebar:
  order: 7
quickRef:
  - "Start with the Workspace's 'Needs your attention' list and the task center, then the Activity log (filter to Errors)"
  - "Settings → Privacy and diagnostics → Send logs sends the last hour, 24 hours or 7 days of the activity log, with an optional note"
  - "Copy the build line under Settings → Version and updates into any bug report"
  - "Manifest problems: More actions → Send rules / Send preview to finwave shares the configuration with the finwave team"
  - "Contact: info@finwave.io. Platform availability: the status page"
  - "Access denied / no sync key: finlaunch access isn't enabled for the account yet; request it, or re-provision once approved"
  - "Sync errors: Retry re-uploads only what failed; moved files: re-run discovery"
  - "Cloud scan shows failed: the worker may still be running; use Resume cloud scan to collect results"
---

In this guide you will learn:

- Where finlaunch shows problems
- How to send logs and manifest details to the finwave team
- Quick fixes for common issues

## Where problems show up

- **Workspace → Needs your attention** lists failed scans, discovery and syncs, and syncs that finished with errors. Click an item to open it.
- **Task center** (top bar) shows each running task and, under **Recent**, finished tasks with their failure message.
- **Activity log** (sidebar footer) records everything the app did. Click **Errors** to show only failures. Entries that belong to a scan or manifest open it. See [Activity Log](/desktop/it-security/audit-log/).
- **Sync page** groups sync errors by encounter.

![Troubleshooting path: check Needs your attention, then the task center, then the activity log filtered to errors, then send logs, build info or manifest details to finwave.](/diagrams/desktop/desk-help-triage-path.svg)

## Sending details to finwave

- **Send logs** -- In **Settings → Privacy and diagnostics**, pick **Last hour**, **Last 24 hours** or **Last 7 days**, optionally describe what you were doing, and click **Send logs**. You can also send the entries that match the current filters from the activity log's **Export → Send to finwave**.
- **Build info** -- **Settings → Version and updates → Build** shows the exact build; the copy button puts it on the clipboard for a bug report.
- **Manifest details** -- On a manifest page, **More actions** (⋮) offers **Send rules to finwave** and **Send preview to finwave**, which share the manifest's configuration or encounter list with the finwave team.

![Settings, Privacy and diagnostics: the Send logs control with Last 24 hours selected and a note.](/screenshots/desktop/getting-started/desk-help-send-logs.png)

Sending needs a valid sync key. See [Diagnostics and Support Data](/desktop/it-security/diagnostics/) for what each option contains.

You can reach the team at [info@finwave.io](mailto:info@finwave.io). If finwave itself seems down, check the [status page](/status/).

## Common quick fixes

| Problem | Solution |
|---------|----------|
| "finlaunch needs to be enabled for your account" | Request access from that screen and wait for the email. See [Initial Setup](/desktop/getting-started/setup/#step-2-request-access-first-time-only) |
| Sync key shows "Access denied" | Access isn't enabled for the account. Once it is, open **Settings → Account** and click **Re-provision** |
| **Preview sync** is disabled | Hover it for the reason: usually the sync key isn't ready, or another sync is running for the population |
| Encounters held back or flagged | Open the manifest's approval checklist. See [Manifest Editing](/desktop/discovery/manifest-editing/#the-approval-checklist) |
| "Files moved or missing" | Re-run discovery for the scan so finlaunch can re-link them. See [Sync Troubleshooting](/desktop/sync/troubleshooting/) |
| Sync finished with errors | Click **Retry** on the sync card. Only failed images upload again |
| Some encounters skipped as "not yours to submit" | Ask a population administrator for the contributor proxy role, then sync again |
| Cloud scan shows "Scan failed" | Click **Resume cloud scan** to collect results if the cloud worker finished |

## Related

- [Sync Troubleshooting](/desktop/sync/troubleshooting/) -- fixing specific sync errors
- [Activity Log](/desktop/it-security/audit-log/) -- reading and exporting the log
- [Diagnostics and Support Data](/desktop/it-security/diagnostics/) -- what you can send, and what it contains
