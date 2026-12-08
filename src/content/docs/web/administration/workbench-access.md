---
title: "Workbench Access"
description: "Configure which roles can access each Workbench tool"
sidebar:
  order: 3
quickRef:
  - "Where: population administration → Settings → Workbench access (General group). Population administrators"
  - "Matrix: tools (rows) × roles (Administrator, Professional, Expert, Novice). Administrator column is always on and locked"
  - "Five grants: Catalog Builder, Review Queue, Social Network Analysis, Discovery Curve, Population Composition"
  - "Capture history has no grant of its own — it follows Social Network Analysis"
  - "Each checkbox saves the whole matrix immediately — no Save button"
  - "Until you change anything, Professionals implicitly get every tool even though the boxes look unchecked"
  - "First change writes the matrix as shown — re-check what Professionals should keep. Unchecking everything restores the default"
  - "People assigned to an annotation campaign get the Review Queue regardless of the matrix"
  - "Requires finwave Pro (workbench feature). Grants are kept if the plan lapses"
---

## What you'll learn

- How the Workbench permission matrix works
- What the defaults are, and a gotcha when you first change them
- How plan status affects access

## Who can configure Workbench access?

Population administrators configure it in population administration under **Settings › Workbench access** (in the General group). Platform administrators can open it for any population.

:::note
This page is about configuring who can use Workbench tools. For what the tools do, see the [Workbench Overview](/web/workbench/overview/). For other actions (annotating, managing encounters, downloading originals…), see **Settings › Permissions** in [Population Settings](/web/administration/population-settings/#permissions).
:::

## The permission matrix

"Control which roles can access each Workbench tool. Population administrators always have access to all tools."

The matrix lists the tools as rows and the roles as columns: **Administrator**, **Professional**, **Expert**, **Novice**. The Administrator column is always checked and can't be changed.

| Tool |
|------|
| Catalog Builder |
| Review Queue |
| Social Network Analysis |
| Discovery Curve |
| Population Composition |

![The Workbench access matrix: Catalog Builder, Review Queue, Social Network Analysis, Discovery Curve and Population Composition as rows, with Administrator always checked.](/screenshots/web/administration/adm-wbaccess-matrix.png)

**Capture history** has no grant of its own: members who have Social Network Analysis can also export capture histories.

Each checkbox saves as soon as you click it ("Saving..."). Changes take effect on the member's next page load. In the Workbench, tools a member can't use stay listed but locked, with the reason: their role has no access, or the tool isn't on the population's plan.

## Default permissions

Until you change the matrix, a population uses the defaults: **Professionals have every tool; Experts and Novices have none.**

:::caution
In this default state the matrix shows every Professional box unchecked, even though Professionals do have access. Your first click saves the matrix exactly as shown, so Professionals then keep only the tools that are checked. When you start customizing, check every tool Professionals should keep. If you later uncheck every box, the population goes back to the defaults.
:::

![How Workbench access is decided: plan first, then population administrator, then the role defaults or the customised matrix, plus campaign, dataset and capture-history routes.](/diagrams/administration/adm-wbaccess-resolution.svg)

Revoking access does not delete any data or in-progress work. For example, removing a role's Review Queue access does not delete their assigned tasks; if you restore access later, the tasks are still there.

## Other ways to get Workbench tools

- Anyone assigned to an **annotation campaign** gets the Review Queue for it, whatever the matrix says.
- People a **dataset** has been shared with see **Datasets** in their Workbench, even without a population.

## Pro plan requirement

Workbench tools are part of finwave Pro. Members without the workbench feature don't see the Workbench in the navigation. The grants you configure are kept if the plan lapses and take effect again when it is active.

## Related

- [Workbench Overview](/web/workbench/overview/) -- what each Workbench tool does
- [Member Management](/web/administration/member-management/) -- inviting members and assigning roles
- [Roles & Permissions](/web/core-concepts/roles-permissions/) -- understanding the role hierarchy
- [Population Settings](/web/administration/population-settings/) -- other population configuration options
