---
title: "Getting Help"
description: "Tours, problem reports, the job center, platform status and where to follow changes"
sidebar:
  order: 6
quickRef:
  - "Everything is in the user menu: Documentation, Platform status, Changelog, Roadmap, Take a tour, Report a Problem, My Reports"
  - "Is finwave down? Platform status (docs.finwave.io/status) works even during an outage"
  - "Report a Problem: describe it (up to 2000 characters), pick a category and impact. The page address, browser, window size, app version, population and your role are attached automatically"
  - "My Reports (/my-reports): your reports and the conversation with the finwave team. A dot in the user menu = unread reply"
  - "Background jobs (exports, analyses …): bell → Jobs tab; full history in the job center (/jobs)"
  - "A red ring on the jobs count = a job failed since you last looked"
  - "Error with a trace id? Include it in your report — support can find the exact server log entry"
  - "Replay the welcome tour any time: user menu → Take a tour"
---

## What you'll learn

- Where to check whether finwave is working
- How to report a problem and follow up on it
- Where to see the progress of exports, analyses and other background jobs
- How to replay the guided tour and follow what's new

![Where to get help: Platform status if finwave is unreachable, Report a Problem and My Reports for errors, the Jobs tab and job center for stuck background work, and the docs and tours for how-to questions.](/diagrams/getting-started/gs-help-decision.svg)

## Is finwave down?

Open **Platform status** from the user menu or the sign-in page, or go to [docs.finwave.io/status](/status/). It shows live availability, monthly uptime and recent incidents. The status page is served separately from the platform, so it keeps working during an outage.

If the status page shows everything is fine but you can't connect, the problem is usually your own network or VPN — see [Common Issues](/web/troubleshooting/common-issues/).

## Reporting a problem

Choose **Report a Problem** in the user menu. Fill in:

- **What went wrong?** — up to 2000 characters. Say what you were doing and what you expected.
- **Category** — UI, Upload, Data, Performance, Access or Other.
- **Impact Level** — Low (easy workaround), Medium (affects my workflow but I can continue), High (significantly blocks my work) or Critical (cannot use the platform at all).

Click **Submit Report**. finwave attaches the page address, your browser, window size, the app version, the active population and your role there automatically, so you don't need to describe those.

![The Report a Problem dialog with a description filled in, Category set to Upload and Impact Level Medium, and the Cancel and Submit Report buttons.](/screenshots/web/getting-started/gs-report-problem.png)

:::tip
If an error message showed a **trace id**, paste it into the description. It lets the team find the exact request in the server logs.
:::

## Following up: My Reports

**My Reports** in the user menu (`/my-reports`) lists every problem report and feature suggestion you've sent, with its status. Select one to see the conversation with the finwave team and reply. When the team replies, you get a notification and an unread dot appears next to **My Reports** in the user menu. Use **Report a problem** at the top of the page to send a new one.

## Background jobs

Exports, analyses and other long-running work run in the background so you can keep using finwave.

- **Quick check:** click the bell and open the **Jobs** tab. The bell's jobs count shows how many are running; a red ring means a job failed since you last opened the tab.
- **Full history:** the **All jobs** button in that tab opens the **job center** (`/jobs`). Jobs are grouped by kind in the left menu; each row shows the status, details or error, progress, when it was queued and when it finished. Click a job to see its details.

![The job center: categories (Analysis, Annotation, Discovery, ESI Sync, Export, Inference, Ingestion, Public Artifact, Training Dataset, Other) in the left menu and a job row showing its status, details, progress, queued and finished times.](/screenshots/web/getting-started/gs-job-center.png)

## Tours

The guided welcome tour points out the population switcher, the main links, the submit page and the individuals catalog. It starts automatically for new users and can be skipped at any step. To run it again, choose **Take a tour** in the user menu. Completed tours are marked there.

## What's new and what's next

- **Changelog** (user menu) — every user-facing change, newest first. Public at `/changelog`.
- **Roadmap** (user menu) — what is in progress, scoped, on the back burner or shipped. Use **Suggest a feature** to send an idea, or **Add your use case** on an existing item.

See [Changelog, Roadmap and Model Reports](/web/features/changelog-and-roadmap/) for details.

## Related

- [Common Issues](/web/troubleshooting/common-issues/) — what the error messages mean
- [Upload Errors](/web/troubleshooting/upload-errors/) — when photos don't upload
- [Navigating the App](/web/getting-started/navigation/) — the bell panel and user menu
