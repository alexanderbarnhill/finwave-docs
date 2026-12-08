---
title: "Running Analyses"
description: "The analysis workspace shared by every Workbench analysis: job list, results, details, re-running and deleting"
sidebar:
  order: 0
quickRef:
  - "Every analysis opens as a workspace: your jobs on the left, the selected result in the middle, its details on the right"
  - "New analysis: the primary button in the top bar opens a drawer; settings are checked as you type and the drawer says what is wrong"
  - "Name, start date and end date are required for every analysis. The end date includes the whole day"
  - "Job list: search by name or submitter, filter by status, submitter and submission date, sort newest/oldest/name/status. Filters are remembered per analysis"
  - "Queued and running jobs update on their own — no refresh needed"
  - "Details panel: status, period, who submitted it and when, when it finished, job ID and every setting used"
  - "Run again with these settings = opens the drawer pre-filled as a new analysis. Results are never edited in place"
  - "A job that failed because of its settings can't be re-run unchanged — change the settings first"
  - "All analyses count the same sightings: confirmed identifications only; hidden and deleted encounters left out"
  - "Only population members (and platform administrators) can start an analysis"
---

## What you'll learn

- How the analysis workspace is laid out
- How to start, find, re-run and delete analyses
- Which sightings every analysis counts

## Where analyses live

The analyses are listed under **Analyze** in the [Workbench](/web/workbench/overview/) side menu:

- [Social network](/web/workbench/analyses/social-network/)
- [Seeded cohort](/web/workbench/analyses/seeded-network/)
- [Discovery curve](/web/workbench/analyses/discovery-curve/)
- [Composition](/web/workbench/analyses/composition/)
- [Capture history](/web/workbench/analyses/capture-history/)

An analysis you don't have access to stays in the menu with a lock. Clicking it explains why: either your role has not been granted the tool, or the analysis is not part of your plan.

## The analysis workspace

Every analysis uses the same three-column workspace:

- **Left: your jobs.** Each row shows the analysis name, its status (Ready, Running, Queued or Failed), who submitted it and when, and the date range it covers.
- **Middle: the selected result.** Click a job to show its result straight away. While the result downloads, or while a large network is being laid out, a loading screen is shown instead of an empty canvas.
- **Right: details.** Toggle it with the **Details** button next to the result's title.

You can drag the column edges to resize them; widths are remembered.

![The analysis workspace: the job list on the left, a discovery curve result in the middle and the details panel on the right.](/screenshots/web/workbench/an-workspace.png)

### Finding a job

Above the job list:

- **Search name or submitter**
- **Status** chips with counts (only statuses that occur are shown)
- **Submitted by**: Anyone, Me, or a specific person
- **Submitted**: Any time, Last 7 days, Last 30 days, Last 12 months
- **Sort**: Newest first, Oldest first, Name, Status (active first)

Your filters are remembered separately for each kind of analysis. When filters hide jobs, a strip shows how many are visible and offers **Clear filters**.

### Job states

- **Queued** -- waiting for a worker. The view updates by itself.
- **Running** -- the result appears when it is done. Large populations with many permutations can take 20 minutes or more.
- **Failed** -- the error message is shown. If the same settings would fail again, the page says so and **Run again** becomes **Change the settings**.

![An analysis goes from the New analysis drawer to Queued, Running and then Ready or Failed; re-running opens the drawer pre-filled as a new job.](/diagrams/workbench/an-job-lifecycle.svg)

## Starting an analysis

Click the primary button in the top bar (for example **New analysis** or **New export**). A drawer opens with the analysis settings; each field has a short explanation underneath.

- **Name**, **Start Date** and **End Date** are required.
- The end date covers that whole day, and the dates you pick stay on the same calendar day in every time zone.
- Settings are checked with the server while you fill in the form. If they can't run (for example, a minimum age above the maximum age, or a composition breakdown without an Unknown age cohort), a warning explains why and, where there is a fix, links to it. **Submit Request** stays disabled until the problem is resolved.

## The details panel

For the selected job the details panel lists:

- **Analysis** -- status, period, submitted by, submitted, finished (or failed) time and the job ID
- **Settings** -- every setting the job ran with
- Analysis-specific facts, such as data counts or "About this graph" for social networks

At the bottom:

- **Run again with these settings** -- opens the drawer pre-filled with this job's settings as a new analysis. Change what you need and submit. A finished result is never edited in place.
- **Delete** -- removes the job and its result after a confirmation. This cannot be undone.

## What counts as a sighting

All Workbench analyses count sightings the same way:

- Only **confirmed** identifications count. Attested, model-suggested and removed identifications are left out (see [Evidence Tiers](/web/core-concepts/evidence-tiers/)).
- Hidden encounters and encounters that are deleted or being deleted are left out. Imported encounters are included.
- An animal seen several times in one encounter counts once for that encounter.

![Every Workbench analysis counts the same sightings: confirmed identifications on visible encounters, imported ones included, with each animal counted once per encounter.](/diagrams/workbench/an-what-counts.svg)

## Access

Each analysis is a Workbench tool. Social network, seeded cohort and capture history share the Social Network Analysis grant; discovery curve and composition have their own grants. Administrators control them in [Workbench Access](/web/administration/workbench-access/). Only members of the population (and platform administrators) can start an analysis.

## Related

- [Workbench Overview](/web/workbench/overview/) -- all Workbench tools and how access works
- [Social Network Analysis](/web/workbench/analyses/social-network/)
- [Discovery Curves](/web/workbench/analyses/discovery-curve/)
- [Capture History Export](/web/workbench/analyses/capture-history/)
