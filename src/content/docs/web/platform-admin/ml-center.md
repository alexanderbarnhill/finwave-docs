---
title: "Platform ML Center"
description: "Managing models, training, inference pipelines, fusion, drift, public reports and inference runners across all populations"
sidebar:
  order: 4
quickRef:
  - "Administration → ML Center. Rail: Overview; Models (Models, Deployed); Training (Training, Recipes); Inference (Pipeline runs, Performance, Usage, Pipelines, Fusion, Inference workers); Monitoring (Drift, Reports)"
  - "Overview → Needs attention: failed training runs, deployed models not registered, registered models on no live runner, models missing an output schema, fusion artifact missing"
  - "Inference runs on enrolled runners. Deployed comes from runner heartbeats; a model with no live runner can't run, be tested or be registered"
  - "Test Endpoint and Detect Outputs are jobs sent to a live runner that hosts the model; they fail at once if none does"
  - "Detectors and identifiers need an output schema (Detect Outputs) before pipeline gate conditions can use them"
  - "Inference workers: Live = heartbeat within 5 min; 'Not heard from' after that; a platform alert opens after 15 min"
  - "Enroll a runner: mint an enrollment key (shown once, scope worker:enroll), copy the install command, run it on the Linux/macOS host"
  - "Revoke removes a runner from the pool; re-running the installer with a valid enrollment key enrolls it again"
  - "Pipelines → Open in builder edits a population's DAG pipeline; each activation is frozen as an immutable version"
---

## What you'll learn

- How the platform ML Center is organized
- How models, deployed models and inference runners relate
- How to enroll, monitor and revoke an inference runner
- Where to look when inference is failing

:::note
This page covers the **platform** ML Center, which spans every population. Population members use the population ML Center described in [ML Center Overview](/web/ml-center/overview/).
:::

## Layout

Open **Administration → ML Center**. The rail groups the sections:

| Group | Section | What it is for |
| --- | --- | --- |
| | **Overview** | What needs attention, what's running, inference at a glance |
| Models | **Models** | The registry of inference models, system-wide and per population |
| Models | **Deployed** | Models the enrolled inference runners have loaded |
| Training | **Training** | Training runs, their stages, sweeps and metrics |
| Training | **Recipes** | A builder for training commands |
| Inference | **Pipeline runs** | Every inference pipeline run, with results and timings |
| Inference | **Performance** | Run times and per-model latency |
| Inference | **Usage** | Runs per day, by population, by requester, and calls per model |
| Inference | **Pipelines** | Each population's active pipeline and version history |
| Inference | **Fusion** | Co-occurrence fusion readiness per population |
| Inference | **Inference workers** | The enrolled runners, their health and the models they host |
| Monitoring | **Drift** | Drift analysis per population |
| Monitoring | **Reports** | Public model reports |

Each section has a refresh icon in its top bar. The address records the section (`?module=`), so the browser's back and forward buttons and shared links work. Datasets aren't managed here. They have their own **Datasets** page in platform administration.

## Overview

- **Needs attention.** Worst first:
  - Training runs that failed.
  - Deployed models that aren't registered in finwave.
  - Registered models that no live runner hosts.
  - Detector or identifier models with no output schema. Pipeline gate conditions can't reference these models.
  - Populations with fusion turned on and an identification model, but no co-occurrence artifact.
- **Running now.** Training runs and dataset generation jobs in progress.
- **Inference at a glance.** Registered and active models, system-wide versus population models, models on live runners, populations with a custom pipeline, annotations scored and the human revision rate.
- **Deployed by role.** Counts of deployed detectors, identifiers, side classifiers, validators, quality scorers and classifiers.

Click an item to open the section that deals with it.

## Models

The model registry has two groups: **System-Wide Models**, which run across all populations, and **Population-Specific Models**. Turn on **Show inactive** to include inactive models.

**New Model** opens the registration form. It asks for:

- A name and a **URL / Identifier** (the model's name on the runners).
- A population. Leave it blank for a system-wide model.
- The **Pipeline node type**, which sets the model's input and output contracts.
- For detectors, the **Detection category**: the annotation category its boxes carry.
- Description and tags.
- Its output fields.

**Test Endpoint** checks the model before you register it. **Set as active after creation** activates it straight away.

Each model's row menu has these actions:

- **Edit**
- **Test Endpoint.** Runs the model on a picked or random image from its population and shows the raw answer.
- **Detect Outputs** / **Re-detect Outputs.** Asks a runner for the model's output schema and stores it.
- **Activate** / **Deactivate**

### Testing and probing models

Models live only on enrolled inference runners. They can't be called directly. **Test Endpoint**, **Detect Outputs** and registration each send a job to a **live runner that hosts the model**, on the runners' priority queue, so a test never waits behind a backlog.

- If no live runner hosts the model, the request fails at once with a message saying so. Deploy the model to a runner first. It appears in that runner's heartbeat.
- The test dialog shows "Waiting for response…" until the runner answers.

![The model registry, enrolled runners reporting their models by heartbeat, the Deployed view that matches the two, and jobs dispatched only to a live runner hosting every model needed.](/diagrams/platform-admin/pa-registry-runners-deployed.svg)

## Deployed

**Deployed** lists what the enrolled runners report in their heartbeats, matched against the model registry. Models are grouped by scope (**System models**, **Population-specific models**, **Unregistered in finwave**) and then by role.

- Each model shows how many **live runners** host it, or **No live runner**.
- If no runner is live, a banner says so. Inference pipeline jobs stay queued until a runner picks them up, but model tests, **Detect Outputs** and registration need a live runner hosting the model and fail at once without one (see [Testing and probing models](#testing-and-probing-models)). The banner's own wording says these wait too; they don't.
- A model that runners serve but finwave doesn't know has a **Register** button. It opens an inline form with an endpoint test.
- **Hide** removes a model from the list. Hidden models collect in a **Hidden** group that you can expand.

## Training

**Training** is an inbox of training runs.

- Search the runs and filter them by status (**Running**, **Pending**, **Completed**, **Failed**), type and stage.
- The selected run shows its stage progress, configuration, metrics, errors and individual runs.
- For hyperparameter sweeps, it also shows progress, agents, the frontrunner and a trial leaderboard.
- A finished run whose model is deployed can be registered with **Register in Hub**.
- You can select runs and delete them.

**Recipes** builds a training command from a task, species, dataset and W&B project. Copy the generated command to run it. Saved recipes are stored in your browser only.

## Inference

### Pipeline runs

Every inference pipeline run, newest first.

- Filter by status (**Failed**, **Succeeded**, **No detections**, **Processing**, **Pending**, **Cancelled**), by population and by requester.
- The selected run shows its encounter, who requested it, its duration, detections and identifications, any auto-assignment, per-model timings and the error if it failed.
- A pending run can be cancelled.

This is the first place to look when the [Inference pipeline runs are failing](/web/platform-admin/system-settings/#inference-pipeline-runs-are-failing) alert opens.

### Performance and Usage

- **Performance**: end-to-end run time (median and 95th percentile per day, from dispatch to result) and each model's daily latency, with average, P50, P95 and maximum.
- **Usage**: runs per day by outcome, runs by population, top requesters (an upload, a re-run or a pipeline test), and calls per model.

Both have a period picker.

### Pipelines

**Pipelines** lists populations. Filter them by **Custom pipeline**, **Default pipeline** (the population runs the system default) or **Has inactive versions**. The selected population shows its active pipeline as a graph, the models in it, and the full version history. From here you can activate a version or choose **Open in builder**.

#### Pipeline builder

The pipeline builder edits one population's DAG pipeline (`/administration/populations/<id>/pipeline-builder`, platform administrators only):

- Drag nodes from the palette (pipeline nodes, system models and population models). Connect them in connect mode, and set each node's options in the **Node Inspector**.
- The toolbar shows whether the pipeline is valid. Click the error count to see what's wrong and how to fix it. The pipeline won't run until every issue is cleared.
- Gate conditions read a model's output fields. A model with no output schema yet can't be used in a gate until you run **Detect Outputs**.
- **Test** runs the active pipeline against a random population image and shows what each stage produces.
- **Save** stores your edits. The active switch turns the pipeline on, and every activation is frozen as an immutable version. **History** lists the versions and lets you **Restore this version**.
- If you try to leave with unsaved changes, the builder asks first.

![The pipeline builder with the node palette, a detection-to-identification graph on the canvas and the Node Inspector open for the identifier node.](/screenshots/web/platform-admin/pa-pipeline-builder.png)

Fusion and reconciliation of identification results happen after the pipeline runs. The platform applies them, and they aren't configured in the builder.

### Fusion

**Fusion** lists populations by readiness for co-occurrence fusion re-ranking:

- **Ready**: an active identification model, posteriors for at least 80% of identifications, and a co-occurrence artifact.
- **Partly ready**: some posteriors or an artifact, but not both in full.
- **Not ready**: no active identification model, or nothing to fuse yet.

The selected population shows its identification model, posterior coverage, the co-occurrence artifact (when it was built, encounters, individuals, pairs), the fusion weights actually applied, and **What is missing**.

## Inference workers

Inference runs on **enrolled runners**: machines that host the models, pull jobs and report a heartbeat about once a minute. Open **ML Center → Inference workers**. The old Inference workers address redirects here.

### The runner list

Each runner shows its liveness:

| Liveness | Meaning |
| --- | --- |
| **Live** | A heartbeat arrived within the last 5 minutes. |
| **Not heard from** | Enrolled, but no heartbeat for more than 5 minutes (or none yet). |
| **Offline** | Revoked or marked offline. It gets no jobs. |

![The ML Center's Inference workers section listing three enrolled runners as Live, Not heard from and Offline, with one runner's details, health and advertised models.](/screenshots/web/platform-admin/pa-inference-workers.png)

The strip above the list shows how many runners are live out of those enrolled. You can filter by liveness and search by name.

A runner that stays silent for **15 minutes** opens a [platform alert](/web/platform-admin/system-settings/#inference-runner-is-offline). A runner silent for more than 7 days is treated as retired and doesn't raise an alert.

### One runner

Select a runner to see:

- **Runner**: its name, machine and worker IDs, version, when it enrolled, and its last heartbeat.
- **Health**: whether its inference server is up and ready, and how many models it has loaded.
- **Advertised models**: every model it reported in its last heartbeat, linked to the registry entry when there is one. Jobs go to a runner that hosts **every** model a pipeline needs.

### Enrolling a runner

1. Choose **Enroll a runner**.
2. Give the enrollment key a **Key name**, which also shows in [API Keys](/web/platform-admin/system-settings/#api-keys), and pick how long it's **Valid for**. Choose **Mint enrollment key**.
3. **Copy the key now.** It's shown once. The key only lets a machine enroll (scope `worker:enroll`). Each runner then gets its own token, so an expired enrollment key doesn't stop runners that are already enrolled.
4. Copy the install command and run it on the Linux or macOS machine that will host the models. It downloads the latest published runner release, checks its checksum, writes the runner's configuration with this Hub and the key, and runs the installer. The installer builds the server and worker, enrolls the runner, downloads the models and starts both as services.
5. The runner appears in the list with its first heartbeat.

![Enrolling a runner: mint a one-time key, run the install command on the host, the runner enrolls and its first heartbeat marks it Live; after 5 minutes of silence it is 'Not heard from' and at 15 minutes an alert opens.](/diagrams/platform-admin/pa-runner-enrollment-liveness.svg)

To **update** a runner, run the command for a newer release on the same machine. It keeps the same machine ID and the same entry in the list.

:::caution
The enrollment key and the generated runner configuration are secrets. Paste them only on the machine you are enrolling, and don't share them in chat or tickets.
:::

### Revoking a runner

**Revoke** asks for confirmation, then removes the runner from the pool. Its token is revoked and it stops receiving jobs. Re-running the installer with a valid enrollment key enrolls it again.

## Drift

Pick a population in the top bar. The page shows:

- **Population data drift**: one measurement per population of how all models combined are seeing the data.
- **Per-model drift**, with drift trends and the model's training dataset.

The thresholds, windows and alerts are set in [System Settings → Drift monitoring](/web/platform-admin/system-settings/#drift-monitoring).

## Reports

**Reports** manages public model reports: shareable landing pages that present a model's headline metrics. Filter the list by population and status. Each report shows:

- Its **Model wiring**: the detector and identifier models, and the **Inference endpoint**. The endpoint is resolved automatically from the identifier model. You can override it, for example with a canary endpoint.
- Its public page and live demo.
- Its rate-limit cap, which you can reset.
- Linked training runs, usage and evaluation.

**Take offline** immediately revokes public access: the public page, sample images and live demo stop working. You can reinstate the report later. **Delete report** under **Danger zone** can't be undone. Use it for abandoned drafts.

## Related pages

- [ML Center Overview](/web/ml-center/overview/) (population ML Center)
- [System Settings](/web/platform-admin/system-settings/)
- [Operations and support](/web/platform-admin/operations/)
