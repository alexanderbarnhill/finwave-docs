---
title: "Review Queue"
description: "Create review tasks from photo filters, assign them, work through the photos and track progress"
sidebar:
  order: 3
quickRef:
  - "Where: Workbench → Curate → Review tasks. The menu badge counts tasks that aren't Completed"
  - "A review task is a fixed set of photos matching filters: date range, annotation category, side, quality 0–5, one encounter, eyepatch / annotated / unconfirmed flags"
  - "Preview in the New task drawer counts matching photos before you create the task"
  - "Work a task: click a photo to open it in the annotator, tick it reviewed, add per-photo notes"
  - "Task statuses: Open, In Progress, Completed. Progress = photos reviewed / total"
  - "Population administrators change status, assign people and edit name/description; assignees are notified"
  - "Standing tasks (Side and category review, Valid/invalid classifier review) fill and resolve themselves from the data and can't be deleted"
  - "Catalog imports and Review animals can also create tasks"
  - "Workbench tool — requires finwave Pro and per-role access. Campaign assignees get it automatically"
---

## What you'll learn

- What review tasks are and common use cases
- How to create a task from photo filters
- How to work through a task and track progress
- What standing tasks are and which tools create tasks for you

## What is the Review Queue?

The Review Queue is a workflow tool for systematic photo review. You define what needs to be reviewed by setting filters, finwave gathers the matching photos into a **review task**, and reviewers work through the photos and mark each one reviewed until the task is complete.

![Diagram of the review task lifecycle: filters gather a fixed set of photos into a task, reviewers open each photo and tick it reviewed while status moves from Open to In Progress to Completed; standing tasks fill and resolve themselves from the data, and catalog imports and Review animals can also create tasks.](/diagrams/workbench/wb-rq-lifecycle.svg)

Common use cases include:

- **Labelling** -- systematically label photos that have not yet been annotated
- **Quality assurance** -- review existing annotations, or unconfirmed machine annotations, for accuracy
- **Systematic photo review** -- work through a defined set of photos methodically, ensuring nothing is missed

Open it from **Workbench → Curate → Review tasks**. The badge on the menu entry shows how many tasks are not yet completed.

![The Review tasks list: a table of tasks with statuses Open, In Progress and Completed, progress bars of photos reviewed, the creator and the created date.](/screenshots/web/workbench/wb-rq-task-list.png)

## The task list

Tasks are listed in a table, newest first:

| Column | Shows |
|---|---|
| **Name** | The task name; standing tasks carry a **Standing** chip |
| **Status** | Open, In Progress or Completed |
| **Progress** | Photos reviewed out of the total, with a progress bar |
| **Created by** | Who created the task |
| **Created** | When it was created |

Click a row to open the task. The row menu has **Delete task** (after a confirmation; standing tasks can't be deleted).

## Creating a task

Click **New task**. The **Create Review Task** drawer asks for:

**General**
- **Task Name** (required) and **Description (optional)**

**Date Range**
- **From** / **To** -- only photos captured in this range; blank = no limit

**Annotation Filters**
- **Category** -- only photos with an annotation in this category; Any = all
- **Side** -- only photos annotated on this side; Any = all

**Quality & Properties**
- **Min Quality** / **Max Quality** -- quality score bounds (0–5)
- **Encounter ID (optional)** -- restrict to one encounter

**Flags**
- **Has Eyepatch** -- only photos with an eyepatch
- **Has Annotations** -- only photos that already have annotations
- **Has Unconfirmed (Machine)** -- only photos with unconfirmed machine annotations

Click **Preview** to see how many photos match before you commit, then **Create Review Task**. Every matching photo becomes one item in the task.

:::tip
Start with a narrow filter for your first task to get a sense of how many photos it gathers and how long each takes. You can always create additional tasks to cover more data.
:::

## Working a task

Opening a task shows its details on the left -- description, status, creator, created date, progress and assignees -- and its photos on the right as a grid of cards, paged when there are many.

Each card shows the photo, the number of annotations on it, the individuals identified on it and a **View Encounter** link. To work an item:

1. **Click the photo** to open it in the annotator and do the required work (labelling, verifying or correcting annotations).
2. **Tick the checkbox** to mark the photo reviewed. The card records who reviewed it. Untick to mark it not reviewed.
3. **Add notes** if needed: click **Notes** on the card, type, and click away to save. `Esc` cancels.

![A review task open: description, status, creator, progress and assignees on the left; a grid of photo cards on the right, each with an annotation count, the identified individuals, a reviewed checkbox, a View Encounter link and Notes, with reviewed cards showing the reviewer's name.](/screenshots/web/workbench/wb-rq-working-task.png)

The task's progress updates as photos are marked reviewed.

## Managing a task

Population administrators see extra controls on a task:

- **Status** -- set Open, In Progress or Completed.
- **Assignees** -- add population members with the search field, or remove them. People you assign receive a notification about the task (subject to their notification settings).
- **Edit** -- change the name and description in a drawer.

Anyone with Review Queue access can create tasks, work them and delete non-standing tasks.

## Standing tasks

Some tasks are kept up to date from the data instead of from fixed filters. They carry a **Standing** chip, can't be deleted, and their photos can't be ticked by hand: each photo resolves on its own when the work is done, and new photos that need the work are added automatically.

- **Side and category review** -- photos with a box whose side is unknown or that has no category. Open a photo and set the side and category of each box in the annotator. When a box gets a side, its crops and any profile image made from it follow.
- **Valid/invalid classifier review** -- photos with a detection the valid/invalid classifier rejected, so it never reached identification. Open a photo to see each rejected detection, then confirm the rejection or reclassify it.

## Tasks created by other tools

- **Catalog import** -- in a full-scene catalog import, photos where the detector finds more than one individual go to a review task for that import. Open a photo, see its numbered boxes and pick the individual for each one (or mark a box as not an ID crop). The photo resolves when every box is mapped, and the import completes with the last one.
- **Review animals** -- in population administration, when a suggested new individual is rejected because nobody knows yet who it is, it can be sent to a review task so the team can find out. Review animals then shows it as in a review task, with a link to open the task.

## Where tasks open

Tasks opened from the Workbench open inside the Workbench. Population administration also lists review tasks (under **Catalog → Review Tasks**), using the same table; tasks opened from there open as a standalone page.

## Access

The Review Queue is a Workbench tool that requires finwave Pro. Your population administrator controls which roles can access it through the [Workbench Access](/web/administration/workbench-access/) settings. By default, administrators and professionals have access. Experts and novices do not unless explicitly granted.

People assigned to an [annotation campaign](/web/workbench/annotation-campaigns/) in the population get Review Queue access automatically. The same access also covers the [Confirmation Queue](/web/features/confirmation-queue/).

## Related

- [Workbench Overview](/web/workbench/overview/) -- all Workbench tools and how access works
- [Confirmation Queue](/web/features/confirmation-queue/) -- confirming model and contributor identifications
- [Annotations](/web/core-concepts/annotations/) -- how annotations work in finwave
- [Workbench Access](/web/administration/workbench-access/) -- configuring tool permissions
