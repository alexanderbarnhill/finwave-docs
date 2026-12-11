---
title: "ML Issues"
description: "When the ML Center looks broken — what each empty or placeholder state actually means"
sidebar:
  order: 3
quickRef:
  - "'—' means no data for that metric (e.g. no reviewed annotations yet), not zero"
  - "'Preliminary' badge: fewer reviewed annotations than the population's threshold (default 100) — numbers can still swing"
  - "Metrics are recomputed nightly; 'Metrics as of …' shows when. Refresh queues an immediate recomputation"
  - "'Metrics refresh queued. Results will update shortly.' = accepted; 'Failed to queue metrics refresh.' = retry"
  - "Overview 'No inference runs in this period' = nothing ran in the chosen 7/30/90 days; pick a longer period"
  - "Fusion card 'No shadow data yet for the last N days' = no encounter has been scored with fusion in that window yet"
  - "Debounce queue 'No fusion fires pending' = steady state; confirming an annotation queues one for ~20 s"
  - "Rejected detections are reviewed as a standing review task (Catalog → Review Tasks), no longer in the ML Center"
  - "A model missing entirely (no row) is probably not deployed for this population"
  - "A new model isn't used yet: uploading isn't deploying. Check its status in ML Center › Model review or on the training run page"
---

## What you'll learn

- How to tell an empty state from a real problem in a population's ML Center
- When to refresh and when to wait
- Why a new model isn't used yet, and why a deploy is refused
- What to capture if something genuinely looks wrong

The population ML Center is in **Administration → Analysis & ML → ML Center**. Its sections are **Overview** (recent inference runs), **Co-occurrence** (fusion), **Models** (per-model metrics and trends), **History** (recent revisions), **Training**, **Model review** and **Runner regions**.

## Read this first

The ML Center has many empty states by design. A model with no reviews shows "—". A population where nothing ran recently shows no inference runs. A queue with nothing waiting says so. None of these are errors — they are accurate steady states.

Before reporting an issue, match what you see against the list below.

## Common placeholder states

### "—" instead of a percentage

A metric with no data is shown as `—` (an em-dash) so you can tell *no data* from a real `0%` or `100%`. If a column shows `—`:

- The model has no reviewed annotations contributing to that metric, **or**
- The metric doesn't apply to that model (e.g., a side-classification metric on an identification model)

Wait for reviews to accumulate, or pick a different model — there is nothing to "fix".

### "Preliminary" badge

The badge appears next to a model when the number of annotations it produced (reviewed or not) is below the population's **Metric sample threshold** (default **100**). The tooltip reads:

> Fewer than 100 annotations. Metrics are preliminary.

The threshold is part of the population's ML settings — larger populations may want a higher bar. Below it, a few reviews change the metrics noticeably; above it, the numbers stabilise.

![ML Center Models section with every model marked Preliminary and dashes instead of metrics; the Preliminary tooltip reads "Fewer than 100 annotations. Metrics are preliminary." and the header shows Metrics as of.](/screenshots/web/troubleshooting/ts-ml-center-placeholders.png)

### "Metrics as of" is in the past

ML Center metrics are *materialized*: a nightly job aggregates review history into snapshots, and the page reads those snapshots instead of recomputing on load. So:

- Reviews you just did won't show until the next nightly run
- The header shows **Metrics as of** with the snapshot's date and time
- The **Refresh** button queues an immediate recomputation. You'll see `Metrics refresh queued. Results will update shortly.` — watch the timestamp to know when it lands.

If Refresh fails you'll see `Failed to queue metrics refresh.` — usually a transient problem; try again.

The Models section's trend chart shows *"No trend data available yet. Metrics snapshots are recorded nightly."* until at least one nightly snapshot exists.

![Metrics come from a nightly job that turns review history into a snapshot shown as 'Metrics as of'; Refresh queues an immediate recomputation.](/diagrams/troubleshooting/ts-ml-metrics-refresh-cycle.svg)

### Overview: "No inference runs in this period"

The Overview summarises identification pipeline runs for the chosen period (7, 30 or 90 days). If nothing ran in that window you see this message. If the population has run before, choose a longer period; if it never has, runs appear once photos go through the identification pipeline.

### Fusion: "No shadow data yet for the last N days"

The *Potential lift if you enable fusion* card shows this when no encounter has been scored with fusion in shadow mode in that window. The fix is in the message itself:

> Run an encounter through the pipeline to populate this.

Other fusion notices — *Co-occurrence fusion is not enabled for this population*, *No fusion artifact has been built yet* — describe the configuration, not a fault. A population administrator can enable fusion in the population's settings and build the artifact.

### Fusion debounce queue: "No fusion fires pending"

The **Debounce queue** button opens a live view of encounters waiting to re-run fusion. When it is empty you see:

> No fusion fires pending. Confirm an annotation to see one queued here.

Each confirmation or ID change pushes the encounter's timer back by 20 seconds, and the view refreshes every 2 seconds. Confirming an annotation in the annotator should produce an entry within a few seconds.

![Each confirmation or ID change restarts the encounter's 20-second fusion timer; fusion re-runs when the timer elapses, and the debounce queue lists the encounter meanwhile.](/diagrams/troubleshooting/ts-fusion-debounce.svg)

### Where did Junk Review go?

Detections that gate models reject are no longer reviewed on an ML Center page. They are a standing **review task**: open **Administration → Catalog → Review Tasks** and work through the rejected detections photo by photo. An empty task simply means nothing has been rejected.

## New models and deployment

### A new model isn't being used

A training run uploads its model to finwave, but that doesn't put it on any runner. Check the **Model:** chip on the run's page, or **ML Center → Model review**:

| Status | What happens next |
|---|---|
| **Uploaded, being checked by the platform team** | The platform team checks it. Nothing for you to do yet |
| **Sent to you for review** | A population administrator approves or rejects it with a note. See [Model review](/web/ml-center/model-review/) |
| **Approved** | A platform administrator deploys it to the runners |
| **Deployed** | The runners use it |
| **Not released** or **Rejected** | It won't be deployed. The note says why |

### "Approve" is refused: being checked by the platform team

A population administrator can open a version as soon as it is uploaded, but can only approve or reject it after the platform team releases it to the population. The review says **Being checked by the platform team** until then. You'll be told in the app and by e-mail when it is released.

### Deploy is disabled (platform administrators)

In **ML Center → Models**, open the model's **Versions** tab. The Deploy button's tooltip says why:

- "Release this version in its review first" or "Waiting for the population's administrators to approve it": only an approved version can be deployed.
- In the deploy drawer, a runner can't be chosen when it is offline, hasn't been heard from in 7 days, or, for a model stored in a population's own region, isn't approved for that region. Propose it for the region under **Inference workers**, then wait for a population administrator of the region to [approve it](/web/ml-center/runner-regions/).
- "This version can't be deployed" with "has no annotation category": every model needs the [annotation category](/web/core-concepts/annotation-categories-and-pipelines/) it works on. Set it in the model's **Settings** tab, or run **Assign annotation categories** from the **Maintenance** menu.
- A newly enrolled runner isn't listed until it is [admitted](/web/platform-admin/ml-center/#admitting-a-runner).

### Deployed, but a runner doesn't load it

In the model's **Runners** tab:

- **Waiting for owner**: the runner's owner asks before hosting. They accept or decline in [Settings › My runners](/web/getting-started/account-settings/#my-runners).
- **Declined** or **Withdrawn**: the owner said no; their note is in the status tooltip.
- **Accepted** but never **Loaded**: check that the runner is live, under **Inference workers**. The **Needs you** strip on Models lists deployments no runner has loaded after 15 minutes, and owners who haven't answered for 2 days.

Runners older than 1.1.0 can't unload models: after an end, a withdrawal or a rollback they keep the old model until they update.

## When something genuinely looks wrong

If you see a state that doesn't match any of the above, capture:

- The model name (visible on the row)
- The exact text of any empty state or error
- The **Metrics as of** timestamp
- Whether **Refresh** changes anything

and send it with **Report a Problem** in the user menu.

For metric definitions (what each percentage counts), the metric pages document each formula:

- [Detection Metrics](/web/ml-center/detection-metrics/) — precision, recall, IoU
- [Classification Metrics](/web/ml-center/classification-metrics/) — side accuracy
- [Identification Metrics](/web/ml-center/identification-metrics/) — top-1, top-N, mAP@K
- [Revision Rate](/web/ml-center/revision-rate/) — overall human-correction effort

## Related

- [ML Center Overview](/web/ml-center/overview/) — what the page is and how the metrics are computed
- [Common Issues](/web/troubleshooting/common-issues/) — generic error messages
