---
title: "Workbench Overview"
description: "What the Workbench is, which tools it includes, and how access works"
sidebar:
  order: 1
quickRef:
  - "What it is: population-scoped power tools beyond browse/submit/view — curation, review, and analysis"
  - "Open it from Workbench in the top bar or the user menu. It has its own side menu headed by a population switcher"
  - "Side menu groups: Curate (Catalogs, Confirmation queue, Review tasks), Analyze (Social network, Seeded cohort, Discovery curve, Composition, Capture history), Assignments (Annotation campaigns), Data (Datasets)"
  - "Tools you can't use stay visible with a lock; clicking one says why (no role access, or not on your plan)"
  - "Badges: Confirmation queue = identifications awaiting confirmation; Review tasks = tasks not completed"
  - "Switching population in the switcher (or the app's top bar) moves the Workbench with you"
  - "Requires finwave Pro. Access is per-role per-population: admins always; professionals by default; experts/novices only when granted"
  - "Campaign assignees and people a dataset was shared with get the Workbench too — even without any population"
---

## What you'll learn

- What the Workbench is and how it fits into finwave
- Which tools it includes and how they are grouped
- How to open it and switch populations
- How access is granted and what requires finwave Pro

## What is the Workbench?

The Workbench is a collection of population-scoped power features that go beyond the standard browse, submit, and view workflows. It is the part of finwave where research teams build catalogs, confirm and review identifications, and run analyses. The Workbench is the core of finwave Pro.

Unlike population administration, which focuses on managing settings and members, the Workbench is where analytical and operational work happens.

## Opening the Workbench

Click **Workbench** in the top bar, or choose **Workbench** in the user menu. It opens the Workbench of your current population.

The Workbench has its own side menu. At the top, a **population switcher** shows which population you are working in; pick another population there to open its Workbench. Switching population anywhere else in the app (for example from the top bar) moves the Workbench with you, and a Workbench link or bookmark for another population switches the app to that population.

The first page is the **Overview**: every tool, grouped as in the side menu, with a one-line description. At the bottom of the side menu, **About the workbench** links to this page.

![The Workbench Overview: a side menu headed by the population switcher, with Curate, Analyze and Assignments groups and badges on Confirmation queue and Review tasks; the main area lists every tool with a one-line description.](/screenshots/web/workbench/wb-overview-shell.png)

## Tools

### Curate

- **[Catalogs](/web/workbench/catalog-builder/)** -- the population's catalog graphs. Model relationships between individuals, organize sub-graphs, and manage profile images in the Catalog Builder.
- **[Confirmation queue](/web/features/confirmation-queue/)** -- check model-corroborated identifications and confirm them in a photo. The badge counts identifications awaiting confirmation.
- **[Review tasks](/web/workbench/review-queue/)** -- work through assigned sets of photos and mark them reviewed. The badge counts tasks that are not completed.

### Analyze

- **[Social network](/web/workbench/analyses/social-network/)** -- association network of the whole population, with significance testing and community detection.
- **[Seeded cohort](/web/workbench/analyses/seeded-network/)** -- association network around a focal cohort and the individuals seen with it.
- **[Discovery curve](/web/workbench/analyses/discovery-curve/)** -- how quickly new individuals are added over time.
- **[Composition](/web/workbench/analyses/composition/)** -- the individuals sighted, broken down by sex and age cohort.
- **[Capture history](/web/workbench/analyses/capture-history/)** -- sighting matrices per individual, ready to export for capture-recapture models.

All analyses share one workspace; see [Running Analyses](/web/workbench/analyses/running-analyses/).

### Assignments

- **[Annotation campaigns](/web/workbench/annotation-campaigns/)** -- campaigns you are assigned to, across all populations. Shown only while you have a campaign assignment.

### Data

- **[Datasets](/web/workbench/datasets/)** -- datasets shared with you, ready to download. Shown only while a dataset is shared with you.

## Locked tools

Tools you can't use stay in the side menu and on the Overview with a lock icon, so you can see what exists. Clicking a locked tool explains why:

- **No access** -- your role has not been granted the tool in this population. Contact your population administrator to request access.
- **Pro** -- the analysis is not enabled for you; it is available with finwave Pro.

Opening a locked tool's address directly brings you back to the Overview with a notice that you don't have access to it.

## The Workbench without a population

People who are not members of any population can still have a Workbench: when a dataset is shared with them, or when they are assigned to an annotation campaign. The switcher then shows **No population**, and the Workbench lists **Datasets** and **Annotation campaigns**.

If you belong to populations but have none selected, the population tools are listed locked with a hint to pick a population in the switcher. If you are not part of any population yet, the Overview also offers **Find your organization** and **Find a population to contribute to**.

## How access works

The Workbench requires finwave Pro. Within a population, access to each tool is granted per role:

- **Population administrators** (and platform administrators) always have access to every tool.
- **Professionals** have access to all tools by default.
- **Experts and novices** start with no Workbench access.

![Diagram of Workbench access: administrators always reach every tool, professionals by default, experts and novices only when granted through Workbench Access; finwave Pro gates all tools; campaign assignees get the Review Queue and Annotation campaigns; dataset recipients get Datasets even without a population.](/diagrams/workbench/wb-overview-access.svg)

Administrators change this in [Workbench Access](/web/administration/workbench-access/). The access grants are: Catalog Builder (Catalogs), Review Queue (Confirmation queue and Review tasks), Social Network Analysis (Social network, Seeded cohort and Capture history), Discovery Curve, and Population Composition. Each analysis also needs its Pro feature.

Two kinds of access come from assignments rather than roles:

- Being assigned to an **annotation campaign** grants the Review Queue tool in the campaign's population.
- Having a **dataset shared** with you shows Datasets in every Workbench.

Without a current population, the Workbench opens at `/workbench` and offers only **Datasets** (if a dataset is shared with you) and **Annotation campaigns** (if you're assigned to one); population tools are listed locked until you pick a population (or left out if you belong to none).

The **Workbench** link in the top bar and user menu appears only when you have access to at least one tool in the current population. Without a population it appears only when a dataset is shared with you — a campaign assignee with no population opens the campaign from the link in their assignment e-mail, which goes to the campaign population's Workbench.

## Related

- [Workbench Access](/web/administration/workbench-access/) -- configuring which roles can use each tool
- [Roles & Permissions](/web/core-concepts/roles-permissions/) -- understanding the role hierarchy
- [Catalog Builder](/web/workbench/catalog-builder/) -- modeling population relationships
- [Review Queue](/web/workbench/review-queue/) -- systematic review workflows
- [Running Analyses](/web/workbench/analyses/running-analyses/) -- the shared analysis workspace
