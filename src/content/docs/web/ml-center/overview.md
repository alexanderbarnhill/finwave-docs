---
title: "ML Center Overview"
description: "What the population ML Center shows, how metrics are computed, and how to interpret model performance"
sidebar:
  order: 1
quickRef:
  - "Where: population administration → Analysis & ML → ML Center. Sections: Overview, Co-occurrence, Models, History, Training, Model review, Runner regions"
  - "Model review: approve or reject new model versions the platform team released to the population. Runner regions: approve runners for a regional population"
  - "Overview: pipeline runs in the last 7 / 30 / 90 days — outcomes, median and P95 run time, per-model calls and timings"
  - "Models: one table per phase (Detection, Classification, Identification). Click a model for every metric and its trends"
  - "Metrics are computed by a background job about once a day; 'Metrics as of' in the top bar shows when"
  - "Refresh icon (population admins) queues a recomputation now; the page can take up to about an hour to show new numbers"
  - "Preliminary chip = fewer annotations than the Metric sample threshold (default 100, Settings › ML settings)"
  - "Missing metrics show as '—' rather than 0% or 100%, so empty is distinguishable from extreme"
---

## What you'll learn

- What the ML Center is and who can open it
- How finwave's ML pipeline processes encounter images in three phases
- What each ML Center section shows, including training runs, model review and runner regions
- How metrics are computed and refreshed

## What is the ML Center?

The ML Center is a population administration page that shows how your population's ML models are running and how well they perform. Every time a researcher reviews an ML-generated annotation in the annotator -- confirming it, correcting it, or deleting it -- that action is recorded as a **revision**. The ML Center aggregates revisions into performance metrics so you can see whether your models are improving, degrading, or ready for retraining.

![Flow: uploaded photos pass through detection, classification and identification; reviewer actions and automatic steps are recorded as revisions; a daily background job turns revisions into per-model metric snapshots shown in the ML Center.](/diagrams/ml-center/ml-revisions-to-metrics.svg)

Open your population's administration and choose **ML Center** in the **Analysis & ML** group of the left rail. The entry is always there; if no models serve the population, the Models section says "No inference models are deployed for this population."

The ML Center is part of population administration, so it is open to the population's administrators (and to platform administrators for every population). The **ML Center** item in the rail shows a count when model versions are waiting for your review.

:::note
The ML Center's settings (metric sample threshold and co-occurrence fusion) are not on this page. They live in population **Settings › ML settings**.
:::

## The three phases of ML processing

When you upload encounter images, finwave runs them through up to three ML phases:

1. **Detection** -- Object detection models locate features of interest in each image (dorsal fins, eye patches, or other category-specific markers) and draw bounding boxes around them.
2. **Classification** -- Side determination models classify each detection as left or right.
3. **Identification** -- Identification models compare each detection against known individuals in the population and predict which animal it belongs to.

Each phase has its own headline metrics: detection models are measured by precision, recall, F1 and **Avg IoU** (how far off the boxes reviewers resized were); classification models by side accuracy; identification models by ID accuracy. Every model also gets review coverage metrics (**Reviewed %**, **Acc (Reviewed)** and **Min Acc**) and a revision-rate trend.

![The three ML phases, detection, classification and identification, each with their headline metrics, plus the review-coverage metrics every model gets.](/diagrams/ml-center/ml-three-phases-metrics.svg)

## Sections

The ML Center has seven sections in its left rail: **Overview**, **Co-occurrence**, **Models**, **History**, **Training**, **Model review** and **Runner regions**.

### Overview

How automatic identification has been running. Pick a period (**7 days**, **30 days** or **90 days**; default 30):

- **Pipeline runs** -- Runs, Succeeded, No detections, Failed, Identifications, **Median run time** and **P95 run time** (end to end, from dispatch to result, for finished runs).
- **Models that ran** -- each model with its role, number of calls and average, P50 and P95 time per call. Older runs may show "Not recorded" where per-model times were not captured. Click a row to open that model's details.
- **Latest runs** -- start time, photo, status, run time and identifications for the most recent runs.

### Co-occurrence

Explains what co-occurrence fusion does (re-ranking identification suggestions using which individuals are usually seen together) and shows whether it is supported, stale, active or disabled for your population, with charts of the strongest priors and co-occurrence log-lift. Fusion only changes identifications nobody has confirmed yet. When fusion is off or its artifact is missing, an **Open ML settings** button takes you to Settings › ML settings, where it is configured.

### Models

One table per phase -- **Object Detection**, **Classification**, **Identification** -- with five columns:

| Phase | Columns |
|---|---|
| Detection | Model, Annotations, F1, Reviewed %, Revisions |
| Classification / Identification | Model, Annotations, Accuracy, Reviewed %, Revisions |

**Revisions** is the total number of review actions recorded against the model, confirmations included. Click a model to open its details drawer:

- **Metrics** -- every metric for its phase (see the phase pages below), plus Reviewed %, Acc (Reviewed) and Min Acc.
- **Usage** -- annotations, encounters, revisions, and the model's own fusion weights if it has them.
- **Novelty threshold** (classification and identification models; population administrators) -- when the best match scores below 1 minus this value, the box is flagged as a possible new individual instead of being assigned. It is not applied when the encounter lists its known individuals. Leave it empty to turn it off.
- **Matching-configuration history** -- who changed the model's fusion weights or novelty threshold, and when.
- **Metrics Trend** -- daily snapshots over 30, 60 or 90 days (default 90), including the revision rate.

![The population ML Center's Models section with the Object Detection, Classification and Identification tables, and the identification model's drawer open showing its metrics, usage, novelty threshold and 90-day metrics trend.](/screenshots/web/ml-center/ml-population-ml-center-models.png)

### History

**Recent Revisions** lists the latest review actions: date, type (Category Changed, Side Changed, Box Resized, ID Changed, Deleted, Confirmed, Human Added, Fusion Re-ranked), annotation, model and actor. Expand a row to see the old and new value.

Detections rejected by the valid/invalid classifier are no longer reviewed here; they have a standing review task, "Valid/invalid classifier review". Use **Open review tasks** to go there.

### Training

The population's training runs, read-only. A run shows its stages, progress, results and the sections the platform team shared with the population. The header's **Model:** chip says where the run's model stands, for example "Uploaded, being checked by the platform team" or "Sent to you for review", with **Review** or **Open review**.

### Model review

New model versions for the population. The platform team checks each upload first; when they release one to the population, you approve or reject it here with a note. See [Model review](/web/ml-center/model-review/).

### Runner regions

For populations whose data is stored in their own region: approve or revoke the inference runners that may host the population's models. See [Runner regions](/web/ml-center/runner-regions/).

## How metrics are computed

Metrics are **materialized**, not computed on the fly. A background job aggregates revisions into a snapshot for each model roughly once every 24 hours. This means:

- The top bar shows **Metrics as of** with the date and time of the latest snapshot, in your local time.
- Daily snapshots accumulate over time and feed the trend charts in each model's drawer.

Revisions come from people reviewing in the annotator, but also from automatic steps: a match that is confirmed automatically (see [Automatic identification](/web/administration/sync-settings/)) records a Confirmed revision, and co-occurrence fusion records Fusion Re-ranked revisions. Automatic confirmations therefore count towards a model's Confirmed total.

:::tip
To recompute now, use the **refresh** icon in the top bar ("Metrics are updated nightly. Use this to refresh now."). Only population administrators can queue a refresh. You'll see "Metrics refresh queued. Results will update shortly." The page does not tell you when it is done, and cached numbers can take up to about an hour to change.
:::

## Reading the numbers

- **Preliminary chip** -- shown next to a model whose total annotation count is below the **Metric sample threshold** (default 100, set in Settings › ML settings). The numbers are still shown but may shift significantly as more data comes in.
- **Dashes** -- if there is not enough data to compute a metric (for example, zero confirmed annotations), it shows "—" instead of a misleading 0% or 100%.
- **Colour** -- a model's headline metric is shown as good at 90 or above and as a warning below 70.

## Related

- [Detection Metrics](/web/ml-center/detection-metrics/) -- Precision, recall, F1 and IoU
- [Classification Metrics](/web/ml-center/classification-metrics/) -- Side accuracy
- [Identification Metrics](/web/ml-center/identification-metrics/) -- ID accuracy
- [Revision Rate](/web/ml-center/revision-rate/) -- Overall correction effort and review coverage
- [Model review](/web/ml-center/model-review/) -- Approving new model versions
- [Runner regions](/web/ml-center/runner-regions/) -- Approving runners for a regional population
- [Automatic identification](/web/administration/sync-settings/) -- Auto-tagging and auto-confirm thresholds
- [Confirming Annotations](/web/features/annotator/confirming/) -- How reviewing annotations generates metric data
