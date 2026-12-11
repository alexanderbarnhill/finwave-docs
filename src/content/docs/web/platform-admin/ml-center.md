---
title: "Platform ML Center"
description: "Managing models, training, inference pipelines, fusion, drift, public reports and inference runners across all populations"
sidebar:
  order: 4
quickRef:
  - "Rail: Overview; Models; Training (Training, Recipes); Inference (Pipeline runs, Performance, Usage, Pipelines, Fusion, Inference workers); Monitoring (Drift, Reports)"
  - "A training run uploads a model version; nothing reaches a runner until a platform admin deploys an approved version"
  - "Models: 'Needs you' strip on top; one row per model; click for Versions, Runners, Usage and metrics, Settings. Check → Release (population or system-wide) or Discard with a note"
  - "Released to a population: its admins approve or reject in their ML Center › Model review. System-wide: the release approves it. Scope decides, not model type"
  - "Deploy (approved only): choose who it serves and which admitted runners; owners on Ask must accept. Active deployments: End, Roll back"
  - "One current model per population, annotation category and model type (a slot); deploying fills it. A version without a category can't be deployed"
  - "Inference workers: Live = heartbeat within 5 min; alert after 15 min. New runners are Pending until you Admit them; Suspend empties a runner's manifest"
  - "Regional models go only to runners approved for the region: propose with a basis; a population admin of that region approves, for 12 months"
  - "Test Endpoint and Detect Outputs need a live runner hosting the model; they fail at once if none does"
  - "Pipelines → Open in builder edits a population's DAG pipeline; each activation is frozen as an immutable version"
---

## What you'll learn

- How the platform ML Center is organized
- How a trained model reaches the inference runners: platform check, population review, deployment and runner owner consent
- How to deploy, end and roll back a model version
- How to enroll, admit, monitor and revoke an inference runner, and approve it for a region
- Where to look when inference is failing

:::note
This page covers the **platform** ML Center, which spans every population. Population members use the population ML Center described in [ML Center Overview](/web/ml-center/overview/).
:::

## Layout

Open **Administration → ML Center**. The rail groups the sections:

| Group | Section | What it is for |
| --- | --- | --- |
| | **Overview** | What needs attention, what's running, inference at a glance |
| Models | **Models** | Every model with its versions, review, deployments, runners, usage and settings |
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

## How models reach runners

A trained model gets to the inference runners in steps. Uploading a model doesn't put it on any runner.

1. **Upload.** A training run's register stage uploads the new version through finwave and records it. Only platform administrators are told: an in-app notification, and a count on **Models** in the rail. The population's run page shows "Uploaded, being checked by the platform team".
2. **Platform check.** A platform administrator opens the version's review and checks it against the deployed model. They **Release** it or **Discard** it with a note (see [Checking a version](#checking-a-version)).
3. **Population review.** A version released to its population goes to that population's administrators. They get an e-mail and an in-app notification, and approve or reject it with a note in their own ML Center, [Model review](/web/ml-center/model-review/). A version released system-wide is approved by the release.
4. **Deploy.** A platform administrator deploys the approved version: who it serves and which runners host it. It becomes the current model of its [slot](#model-slots) (see [Deploying a version](#deploying-a-version)).
5. **Runner owners.** Each runner's owner has a hosting policy. With **Auto-accept** the runner loads the model within about a minute. With **Ask** the owner accepts or declines in [Settings › My runners](/web/getting-started/account-settings/#my-runners) first.

The scope chosen at release is the only thing that decides who approves a version. A population's detector, side classifier or quality model goes through population review exactly like its identifier. A model of a population that keeps its data in its own region is stored in that region and goes only to runners [approved for the region](#region-approvals).

![How a model version reaches the runners: upload, platform check (release to the population, release system-wide, or discard with a note), the population's review, approval, a deploy by a platform administrator to chosen runners, each owner's consent, and loaded; regional models only go to runners approved for their region.](/diagrams/platform-admin/pa-model-review-deploy-flow.svg)

Every step is recorded in the platform activity, and in the population's activity when the version belongs to a population. When a system-wide model is updated on the runners, every population whose pipeline uses it gets an entry in its recent activity too. See [Roles & Permissions](/web/core-concepts/roles-permissions/#models-and-runners-who-decides-what) for who decides what.

:::note
API keys can upload a model version but can't release, approve or deploy one, activate a model for a population or change a served model's new-individual threshold, even when the key belongs to a platform administrator. A deploy applies the version's own threshold.
:::

## Models

**Models** lists every model once: the registered models, the versions uploaded for them, their deployments and what the runners serve. The rail item shows a count of versions waiting for the platform check. **How models reach runners** in the toolbar opens this page.

### Needs you

A strip at the top lists what needs a platform administrator, one line each. It appears only when something does, shows five items, then **Show all**:

- a version waiting for the platform check, with **Review**;
- runner owners who haven't answered a deployment for more than 2 days, with **Runners**;
- a deployed model that no runner has loaded after 15 minutes, with **Runners**;
- an active model without an annotation category (deploys of it are refused), with **Set category**;
- a version with a population's administrators for review (status only).

### The model list

Rows are grouped: **System defaults**, then each population, then **Not registered in finwave** (models the runners or the uploaded versions know but that have no model row in finwave). Inside a group, rows are sorted by annotation category, then by model type in pipeline order.

| Column | Shows |
| --- | --- |
| **Model** | Display name, with the key (the model's name on the runners) underneath. **Inactive** chip, and a warning when its output fields aren't declared |
| **Category, type** | The [annotation category](/web/core-concepts/annotation-categories-and-pipelines/) and model type, or **No category** in amber |
| **Current version** | The version the runners serve, and any version in review |
| **Runners** | For example "2 of 3 loaded", amber when not every runner has loaded it; "not deployed" or "untracked" |
| **Annotations**, **Accuracy**, **Last used** | Annotations made, F1 for detectors or accuracy for other models, and the last use |

Search matches names, keys, populations, categories, types and versions. **Show inactive** includes inactive models. A row's menu has **Open**, **Versions**, **Runners**, **Edit**, **Test Endpoint**, **Detect outputs** and **Activate** / **Deactivate**, or **Register** for a model that isn't registered.

**New Model** opens the registration form. It asks for:

- A name and a **URL / Identifier** (the model's key on the runners).
- A population. Leave it blank for a system-wide model.
- The **Pipeline node type**, which sets the model's input and output contracts.
- The **Annotation category**: for a detector, the category its boxes carry (required); for a check or an identifier, the category of the crops it takes.
- Description and tags.
- Its output fields.

**Test Endpoint** checks the model before you register it. **Set as active after creation** activates it straight away.

### The model drawer

Click a model to open its drawer. The header shows its key, whether it is a system default or a population's model, its category and type, the version the runners serve and its runner figure, and when another model is current in its slot. It has four tabs:

- **Versions.** Every uploaded version with its **Category**, who it **Serves**, **Status** and upload. **Check** (for a version waiting for the platform check) or **Review** opens the review in place; **Deploy** (**Change runners** for a deployed version) opens the deploy drawer. Deploy is enabled only for an approved version.
- **Runners.** The model's active deployment, with each runner's state, **Review**, **Roll back** and **End**. When the model is in the runners' shared list, **Remove from runners** takes it out.
- **Usage and metrics.** Aggregate metrics, identification accuracy for identifiers, **Suggestions by version**, usage by population and details.
- **Settings.** The edit form, and **Test Endpoint**, **Detect outputs** and **Activate** / **Deactivate**. A model that isn't registered offers **Register** instead.

Links to a model open its drawer: `?module=Models&model=<key>&tab=versions&review=<version id>`.

#### Version statuses

| Status | Meaning |
| --- | --- |
| **Uploaded, awaiting the platform check** | New; a platform administrator checks it |
| **In the platform check** | A platform administrator has its review open |
| **Waiting for the population's review** | Released to the population; its administrators decide |
| **Approved** / **Deployed** | Approved, and on runners when Deployed |
| **Rejected** | Rejected in the population's review; it can be reopened |
| **Not released** | Discarded in the platform check, with a note |
| **Approval revoked** | Taken back; it can't be deployed again |

Hover a status to see the latest note.

### Checking a version

The review compares the version with the deployed version of the same model, or the last approved one. Its sections:

1. **Decision bar.** Status, the latest decision and note, and the actions.
2. **Release gate.** What the gate checked (calibration, the exported file, the test split). The gate is a floor, not an approval.
3. **What changed in the training data.** Individuals in both, added and removed; photos added, removed and relabelled; new encounters and catalogue imports; where the labels came from; and a **Self-training risk** warning when added photos lean on automatically promoted labels. "Not available" with a reason when the version has no training-data lineage.
4. **Same-ground evaluation.** The toolkit's comparison on this version's test photos: individuals both models know (this version, the deployed model as served, and the deployed model re-enrolled on the new data), individuals new to this version, and how often the deployed model flags those as new.
5. **Production acceptance.** For the deployed version (and this one, if it has served): suggestions, accepted, rejected, auto-confirmed, pending.
6. **Decisions.** The full history.

In the platform check you choose **Release to**:

- **The population:** **Release for population review**. Its administrators are told in the app and by e-mail, and approve or reject it. You can still decide yourself.
- **System-wide:** **Release system-wide (approve)**. The release is the approval. A version with no population can only be released system-wide.

Or **Discard** it. Discarding needs a note; nobody is notified, and the population's run page and Model review list show "Not released" with your note. A note is optional for Release and Reopen and required for every other decision. Population administrators see your notes on their training run page.

Later, **Reopen review** brings back a rejected or not-released version, and **Revoke approval** (**Revoke and remove from runners** when deployed) takes an approval back.

### Deploying a version

**Deploy** opens a drawer:

- **Serves:** *population* **only**, or **Every population** (every population that routes to the model uses it).
- **Fills:** the [model slot](#model-slots) the version fills, for example "Fills: NKW / Dorsal fin / Identifier", and what it replaces, or that it is the first model for the slot.
- **Runners:** admitted runners only, starting from the runners serving the model now. Each shows liveness, owner, **Hosting** (**Auto-accept** or **Ask owner**) and runners older than 1.1.0. A runner can't be chosen when it is offline, hasn't been heard from in 7 days, or, for a regionally stored version, isn't approved for that region (or its approval is only proposed, expired or revoked).
- **Note** (optional). Owners who are asked see it with the request.
- A summary: how many runners load it at once, how many owners are asked, older runners, and what it replaces (runners not selected drop the model).

**Deploy to N runners** creates the deployment and replaces the model's active one. A version without an annotation category, or whose category differs from its model row's, can't be deployed: the drawer says **This version can't be deployed** and why. Set the category in the model's **Settings**.

### Active deployments

A deployment is an approved version, who it serves (one population or **Every population**) and the runners chosen for it. Each model has at most one active deployment, on its drawer's **Runners** tab. It shows the slot it fills (**Current**, or **Not current** when another model is current there), and the runner table lists each runner's **Owner**, **Consent** (**Auto-accept**, **Owner asked** or **Before consent**), **Status** and **Decided**:

| Status | Meaning |
| --- | --- |
| **Waiting for owner** | The owner's hosting policy is Ask and they haven't answered |
| **Accepted** | The owner accepted (or accepts automatically); the runner loads it at its next refresh |
| **Loaded** | The runner reports this version |
| **Declined** / **Withdrawn** | The owner declined it, or withdrew it later |
| **Removed** | The deployment no longer includes this runner |

- **Roll back to** *version* restores the last approved version that served the same population, on the runners that served it, where they are still admitted, running and allowed to hold it. Owners' earlier acceptance is reused unless they withdrew it. A model with no earlier version can roll back to the model that was current in its slot before, if that one is still deployed and approved; no runner changes.
- **End** takes the model off its runners at their next refresh (about a minute), with a reason. The version stays approved and can be deployed again. The slot goes back to the model that was current before, if it is still deployed and approved; otherwise the system default applies, or the category is annotated by hand.

Runners older than 1.1.0 can't unload a model: an end, a withdrawal or a rollback takes effect on them when they update.

### Model slots

A population has at most one current model per annotation category and model type, for example one dorsal fin identifier and one eye patch identifier. That is a **slot**. System defaults (such as FIN_DETECT, VVI_DETECT, FIN_SIDE and the eye patch detector) fill system slots, which apply where a population has no model of its own.

- A deployment to one population fills that population's slot. A deployment to every population fills the system slot, except for a population's own model, which stays in its population's slot.
- Each change appears in the platform activity and in the activity of the populations concerned, for example "Dorsal fin identifier: NKW_miew_id v2 replaced NKW_old v1".

See [Annotation categories and pipelines](/web/core-concepts/annotation-categories-and-pipelines/) for how pipelines use the slots.

### Maintenance

The **Maintenance** menu in the bar holds one-off jobs. Each first checks what it would do and asks for confirmation, listing what it skips or leaves unset:

- **Register untracked models as versions.** Models put on the runners before version tracking become approved, deployed versions with a deployment to every admitted runner, so review, owner consent and rollback apply to them. The runners keep exactly the models they have.
- **Assign annotation categories.** Model rows and versions without a category get the one the rules derive from their name, type and population. Rows the rules can't place stay unset.
- **Create model slots.** Fills each slot with the model its active deployment or model row already serves. A slot two models want is left empty and listed: deploy the model you want there.
- **Backfill annotation source** and **Archive snapshots & recompute**.

### Testing and probing models

Models live only on enrolled inference runners. They can't be called directly. **Test Endpoint**, **Detect outputs** and registration each send a job to a **live runner that hosts the model**, on the runners' priority queue, so a test never waits behind a backlog.

- If no live runner hosts the model, the request fails at once with a message saying so. Deploy an approved version of the model to a runner first. It appears in that runner's heartbeat.
- The test dialog shows "Waiting for response…" until the runner answers.

![The model registry, enrolled runners reporting their models by heartbeat, the Models page that matches the two, and jobs dispatched only to a live runner hosting every model needed.](/diagrams/platform-admin/pa-registry-runners-deployed.svg)

## Deployed

Uploaded versions, their review, deployments and what the runners serve are on [Models](#models). Links to the Deployed address, including links in e-mails and notifications, open the right model and review there. See [Checking a version](#checking-a-version), [Deploying a version](#deploying-a-version) and [Active deployments](#active-deployments).

#### Register as versions

Now **Register untracked models as versions** in the [Maintenance](#maintenance) menu.

## Training

**Training** is an inbox of training runs.

- Search the runs and filter them by status (**Running**, **Pending**, **Completed**, **Failed**), type and stage.
- The selected run opens with a rail of its stages, each with its state (**Waiting**, **Running**, **Passed**, **Failed**, **Not run**) and duration. Click a stage to see what it does, why, and what it did in this run. **How a run works** explains the whole pipeline and the release gate.
- One progress bar follows the current stage: sweep trials, training epochs with time left, or the steps of later stages. For a hyperparameter sweep it shows the trial count, how many trials finished or stopped early, whether the search is still exploring at random, the best score so far and the time left, with a second bar labelled **This trial: epoch e of n**. Below it the sweep section lists every trial, with a leaderboard.
- The header shows **Model:** with where the run's model stands (for example "Uploaded, awaiting the platform check" or "Approved"), and **Review** or **Open review** to open it. The Register stage explains the same status and what happens next.
- **Details** has the run's details and configuration. A finished run can be registered with **Register in Hub**.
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

**Pipelines** lists populations. Filter them by **Custom pipeline**, **Default pipeline** (the population runs the default pipeline, built from its [model slots](/web/core-concepts/annotation-categories-and-pipelines/)) or **Has inactive versions**. The selected population shows its active pipeline as a graph, the models in it, and the full version history. From here you can activate a version or choose **Open in builder**.

#### Pipeline builder

The pipeline builder edits one population's DAG pipeline (`/administration/populations/<id>/pipeline-builder`, platform administrators only):

- Drag nodes from the palette (pipeline nodes, system models and population models). Connect them in connect mode, and set each node's options in the **Node Inspector**.
- The toolbar shows whether the pipeline is valid. Click the error count to see what's wrong and how to fix it. The pipeline won't run until every issue is cleared.
- A model step with an annotation category has a **Model** section in the Node Inspector. **Follow the population's model** makes the step run the population's current model for its category and type ("This population's dorsal fin identifier (NKW v2)"), which changes when a new one is deployed. Turned off, the step is **Pinned to** one model and keeps it. When the population has no model for a followed step, the step is skipped and that category is annotated by hand. Only population administrators (and platform administrators) can switch it, after the pipeline is saved.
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

A runner that isn't admitted shows **Pending** or **Suspended**, and the strip counts the runners **waiting to be admitted**.

A runner that stays silent for **15 minutes** opens a [platform alert](/web/platform-admin/system-settings/#inference-runner-is-offline). A runner silent for more than 7 days is treated as retired and doesn't raise an alert.

### One runner

Select a runner to see:

- **Runner**: its name, machine and worker IDs, **Runner version**, when it enrolled, and its last heartbeat.
- **Inference server**: whether it is ready, how many models it has loaded, and **Manifest**, the generation of the model list it last applied.
- **Hosting**: its admission, owner, **Hosting policy** (**Auto-accept** or **Ask each time**), whether it can unload models (runners older than 1.1.0 can't), and when it last read its model list.
- **Deployed models**: the active deployments that include it, with its status in each.
- **Region approvals**: see [Region approvals](#region-approvals).
- **Advertised models**: every model it reported in its last heartbeat, linked to the registry entry when there is one. Jobs go to a runner that hosts **every** model a pipeline needs.

Each runner reads its own model list from finwave through a signed link. The list holds the active deployments it accepted, and each model in it carries short-lived download links. A revoked runner's link stops working.

### Admitting a runner

A newly enrolled runner is **Pending**: nothing can be deployed to it. **Admit** makes it available when a model is deployed; nothing goes to it until a platform administrator deploys a model and its owner accepts. **Suspend** (with a reason) empties its model list: it gets no new models or updates and can't be chosen until it is admitted again. It keeps what it has loaded. Runners enrolled before admission existed are admitted.

### Region approvals

A model of a population that keeps its data in its own region (for example Norway) goes only to runners approved for that region.

1. Under **Propose for a region**, choose the **Region** and write the **Basis**: who runs the machine, where it is, and the agreement that covers it. Population administrators read it when they decide. Choose **Propose**.
2. An administrator of a population stored in that region approves it in their population ML Center, [Runner regions](/web/ml-center/runner-regions/). If no population is stored in the region, a platform administrator approves it alone, and the approval says so.
3. An approval lasts 12 months. Its status is **Proposed**, **Approved**, **Expired** or **Revoked**.

**Turn down** a proposal or **Revoke** an approval with a reason. Revoking takes the region's models off the runner.

### Enrolling a runner

1. Choose **Enroll a runner**.
2. Give the enrollment key a **Key name**, which also shows in [API Keys](/web/platform-admin/system-settings/#api-keys), and pick how long it's **Valid for**. Choose **Mint enrollment key**.
3. **Copy the key now.** It's shown once. The key only lets a machine enroll (scope `worker:enroll`). Each runner then gets its own token, so an expired enrollment key doesn't stop runners that are already enrolled.
4. Copy the install command and run it on the Linux or macOS machine that will host the models. It downloads the latest published runner release, checks its checksum, writes the runner's configuration with this Hub and the key, and runs the installer. The installer builds the server and worker, enrolls the runner and starts both as services.
5. The runner appears in the list with its first heartbeat, as **Pending**. [Admit](#admitting-a-runner) it before deploying anything to it.

Enrolling a runner for one specific population needs the administrator role in that population (or platform administrator).

![Enrolling a runner: mint a one-time key, run the install command on the host, the runner enrolls as Pending with no models, and a platform administrator admits it; after 5 minutes of silence it is 'Not heard from' and at 15 minutes an alert opens.](/diagrams/platform-admin/pa-runner-enrollment-liveness.svg)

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
- [Model review](/web/ml-center/model-review/) and [Runner regions](/web/ml-center/runner-regions/) (population administrators)
- [My runners](/web/getting-started/account-settings/#my-runners) (runner owners)
- [Roles & Permissions](/web/core-concepts/roles-permissions/#models-and-runners-who-decides-what)
- [System Settings](/web/platform-admin/system-settings/)
- [Operations and support](/web/platform-admin/operations/)
