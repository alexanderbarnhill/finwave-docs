---
title: "Operations and Support"
description: "Worker Center, Security Findings, problem report triage, the analyst report and developer tools"
sidebar:
  order: 5
quickRef:
  - "Worker Center: Overview, Dead letters, Internal inference queue, then one entry per worker. Attention = dead letters or failures in the last hour"
  - "Send ping puts a health ping on a worker's command queue and waits up to 15 s for the echo"
  - "Dead letters → Inspect: read each message's error, then Requeue or Delete (delete can't be undone)"
  - "Security Findings: Scanner tab (latest Semgrep scan, new and resolved since the previous one) and Audit catalog. Run scan now takes about two minutes"
  - "Problem Reports: Inbox, Groups, Metrics. Statuses New, In Progress, Resolved, Dismissed, Reopened; impact Low to Critical"
  - "Replies in a report's conversation are e-mailed to the reporter; Admin Notes stay internal"
  - "Stack similar errors collapses reports with the same diagnosis; Resolve all / Archive all act on a whole stack"
  - "Analyst report: Usage Metrics › Workload → Analyst report → Save as PDF (browser print)"
  - "Developer Tools: Email Testing (preview every template, send tests), Integrity Checks, Caption Integrity"
---

## What you'll learn

- How to read worker health and deal with dead-lettered messages
- What Security Findings shows
- How to triage problem reports and reply to reporters
- How to produce the analyst productivity report
- What the developer tools are for

## Worker Center

**Administration → Worker Center** shows the background workers that run ingestion, annotation, export, analysis, discovery and other jobs. Its rail has:

- **Overview**: every worker in one table.
- **Dead letters**: every queue that holds dead-lettered messages.
- **Internal inference queue**: the Hub's own database-backed inference queue. This is separate from the external inference runners.
- **One entry per worker.** An entry is flagged when the worker needs attention.

### Worker health

| Status | Meaning |
| --- | --- |
| **Attention** | The worker has dead-lettered messages, or jobs failed in the last hour. |
| **Healthy** | Jobs are processing now or succeeded in the last hour, with no failures. |
| **Idle** | Nothing ran in the last hour, and nothing is wrong. |
| **Unknown** | finwave couldn't read the worker's queues. |

The Overview table shows each worker's status, queue depth, jobs in flight, jobs done and failed in the last hour, dead-letter count and last job. Filter it by status, and click a row to open the worker. If a second deployment shares the same queues, **Queue stats from** switches whose queue figures you see. Activity figures always come from this Hub's own job records.

![The Worker Center overview listing background workers with status, queue depth, jobs in flight, jobs done and failed in the last hour, dead-letter count and last job.](/screenshots/web/platform-admin/pa-worker-center.png)

### One worker

A worker's page shows its queue depth, jobs in flight, jobs done and failed in the last hour, average duration and last job. Below that are its command and results **Queues** (active, scheduled and dead-letter counts) and its **Recent jobs**.

**Send ping** puts a health ping on the worker's command queue and waits up to 15 seconds for the echo on its results queue. A success shows the round-trip time and which worker answered. A failure shows the error. Use it to tell a stuck worker from an idle one.

### Dead letters

A message is dead-lettered when its worker keeps failing on it. Open **Dead letters**, or a worker's **Queues**, and choose **Inspect** on a queue to see its messages. Each message shows its error description, its application properties and its JSON (which you can copy).

- **Requeue** sends a message, or every selected message, back to be processed again. Do this after fixing the cause.
- **Delete** removes a message for good. It asks for confirmation and cannot be undone.

![A worker takes messages from its command queue and writes results; messages that keep failing go to the dead-letter queue, where an administrator inspects them and requeues or deletes them. Send ping tests the round trip.](/diagrams/platform-admin/pa-dead-letter-flow.svg)

When dead letters on a queue grow quickly, platform administrators are alerted. See [Messages are being dead-lettered](/web/platform-admin/system-settings/#messages-are-being-dead-lettered).

## Security Findings

**Administration → Security Findings** has two tabs:

- **Scanner.** The latest automated Semgrep scan of the codebase. The banner says when it ran, on which branch and commit, how many findings were found in how many files, and how many are new or resolved since the previous scan. You can filter by severity, show new findings only, group the table, and search. Each finding shows its rule, location, CWE and OWASP references, and a link to the rule's documentation.
- **Audit catalog.** The F-* security audit findings, each with its category, severity, CWE, location and status (Open, Staged, Deferred, Verified, Fixed or Mitigated).

The scan runs nightly. **Run scan now** starts it on GitHub, which takes about two minutes, and the page refreshes when the results arrive. If the banner says no automated scan has arrived, or that this Hub doesn't accept scan uploads, ask the engineering team to connect the scan workflow to this Hub.

## Problem Reports

Users report problems from the app, and suggestions from the roadmap arrive here too. **Administration → Problem Reports** has three views: **Inbox**, **Groups** and **Metrics**. The rail and the Overview show how many reports are new.

### Inbox

- **Status tabs.** **New**, **In Progress**, **Resolved**, **Dismissed** and **Reopened**, each with a count.
- **Filters.** Impact (**Low**, **Medium**, **High**, **Critical**), category (**UI**, **Upload**, **Data**, **Performance**, **Access**, **Feature**, **Other**), group and text search. Turn on **Show archived** to include archived reports.
- **Stack similar errors.** Collapses reports that share a diagnosis into one row. **Resolve all**, **Archive all** and **Assign to group** act on the whole stack.
- **Select mode.** Pick several reports to update, archive or delete together.

Select a report to see its diagnosis, the full stack trace, its context (page, browser, version, population, organization, role) and the actions the user took before reporting.

### Triage and replies

- **Triage** sets the report's status, impact, category and group. You can also right-click a report, or use its menu, for **Set Status**, **Set Impact**, **Set Category** and **Assign to Group**.
- **Conversation.** Replies you send are e-mailed to the reporter.
- **Email Reporter** writes to the reporter outside the conversation.
- **Admin Notes** are internal and never sent.
- **Copy JSON to clipboard** and **Download JSON** export the full report for an engineer. **Delete Report** removes it for good.

![Problem report statuses from New through In Progress to Resolved or Dismissed, with reopening; replies reach the reporter by e-mail while admin notes stay internal.](/diagrams/platform-admin/pa-problem-report-lifecycle.svg)

### Groups

Groups bundle related reports so they can be triaged and resolved together. Create, rename, archive and delete them here. Deleting a group leaves its reports ungrouped.

### Metrics

- Distribution of reports by status, category and impact.
- **Time to Resolved** (average, median, P90) and **Reopen Rate** (how often a resolved report is reopened).
- **Feedback & Conversation**: message threads and who started them.
- **Top 10 Reporters**.

## Analyst report

The analyst productivity report is part of [Usage Metrics](/web/administration/usage-metrics/). In **Usage Metrics › Workload**, choose a population, role and period, then choose **Analyst report**. The report opens as a printable A4 page:

- Totals for the period: encounters analysed, images, confirmed annotations and median time per encounter.
- Each analyst's share of encounters analysed, as a pie chart.
- Analysts ranked by encounters analysed, then by images.

An encounter counts for the analyst who marked it as analysed in the period. Time per encounter runs from the first confirmation to completion.

Choose **Save as PDF** to open the browser's print dialog, then save from there. The report always uses the light paper style, so the preview matches the PDF.

## Developer Tools

**Administration → Developer Tools** holds testing and diagnostic tools:

- **Email Testing.** Every e-mail template, rendered with sample data in light or dark and at desktop or phone width. Nothing is sent until you press **Send test**. **Send all** sends every variant to the test inbox. **Live test** sends every encounter and animal template using a real encounter's data.
- **Integrity Checks.** Backfills and consistency checks. Each check lists its last run and explains what it does, and you can set its population and batch size and run it. The run history shows each run's child worker jobs.
- **Caption Integrity.** A caption-to-annotation coverage report. It lists captioned photos without an annotation and attestation issues, with links to the photo, encounter and individual.

:::caution
Integrity checks and backfills change data. Read what a check does, and try it on one population with a small batch, before you run it widely.
:::

## Related pages

- [Platform administration overview](/web/platform-admin/)
- [System Settings](/web/platform-admin/system-settings/)
- [Usage Metrics](/web/administration/usage-metrics/)
