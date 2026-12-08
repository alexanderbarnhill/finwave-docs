---
title: "Annotation Campaigns"
description: "Find the campaigns you are assigned to and score their stages: quality, scar drawing, cross-image matching and body condition"
sidebar:
  order: 4
quickRef:
  - "Where: Workbench → Assignments → Annotation campaigns. Appears only while you have a campaign assignment, with or without a population"
  - "The assignment e-mail links straight to the campaign; the list covers campaigns in every population"
  - "Roles: Assignee (score stages), Editor (score + agreement reports, can't grant access), Administrator (full control)"
  - "A campaign in Draft is not open for scoring — your queue stays empty until an administrator activates it"
  - "Campaign page: assignees see the stages table only; editors and administrators get Stages / Sample pool / Agreement tabs. Click Score on a stage to open its annotator"
  - "Scoring opens full-screen. Leaving mid-sample asks: Keep labelling or End session & leave"
  - "Quality: 1–9 answers the highlighted question and moves on, ↑/↓ change question, 0 reset view, Enter save and next"
  - "Scar drawing: D draw, S select, P pan, E new event, Enter commit line, Esc cancel, Ctrl+Z / Ctrl+Shift+Z undo/redo, H hide markings. Save and next is click-only"
  - "Matching: ←/→ candidate, Enter or M pick, [ ] previous/next scar, G review unmatched T+1 scars; there N new, L not labeled"
  - "Body condition: 1–K score, Q/W/E confidence low/medium/high, N not scoreable, Enter save and next, Esc back"
---

## What you'll learn

- How you get to the campaigns you are assigned to
- What each campaign role can do
- How the campaign page is organised
- How to use the four scoring stages and their keyboard shortcuts

## What are annotation campaigns?

An annotation campaign is a structured scoring project run by finwave administrators: a pool of sample images and one or more **stages**, each asking scorers to do one kind of work on each sample. Several people score the same samples so their agreement can be measured.

![Diagram of an annotation campaign: a sample pool is scored through one or more stages (quality questionnaire, scar polyline drawing, cross-image matching and body-condition scoring) by several raters, whose scores feed a per-stage agreement report; roles are Assignee, Editor and Administrator.](/diagrams/workbench/wb-camp-structure.svg)

This page is for the people assigned to a campaign. Creating and configuring campaigns is done in platform administration.

## Getting there

- **From the e-mail** -- when someone assigns you to a campaign you receive an e-mail naming the campaign and your role, with an **Open the campaign** link.
- **From the Workbench** -- open **Workbench** from the top bar or user menu, then **Annotation campaigns** under **Assignments** in the side menu. The entry appears only while you have at least one campaign assignment.

Being assigned gives you Workbench access, even if you belong to no population. Without a population the Workbench opens unscoped and lists Annotation campaigns (and any [shared datasets](/web/workbench/datasets/)).

### The campaigns list

The list covers campaigns you are assigned to in **all populations**, not only the current one:

| Column | Shows |
|---|---|
| **Campaign** | Name and description |
| **Role** | Your role on the campaign (hover for what it allows) |
| **Status** | The campaign's status |
| **Assigned** | When you were assigned |

Click a row to open the campaign.

## Roles

| Role | What you can do |
|---|---|
| **Assignee** | Score the assigned stages. |
| **Editor** | Score, and see the agreement reports and per-rater statistics. Cannot grant or revoke access. |
| **Administrator** | Full control: score, run reports, manage assignments, edit the pool and stages, activate, archive or delete the campaign. |

## The campaign page

The left column holds the campaign facts (status, population, your role, stage count, created and updated dates) and the sample-pool facts. Bands at the top explain states such as **Draft: not open for scoring yet**, **No assignment on this campaign**, or **You are assigned as an Assignee** / **an Editor**.

What the main area shows depends on your role on the campaign:

- **Assignees** see only the stages table: every stage with its type (Quality questionnaire, Polyline drawing, Cross-image matching or Body-condition scoring), image presentation and disqualifying rule. Click **Score** to open the stage's annotator; it serves you the next sample in your queue.
- **Editors and administrators** get three tabs:
  - **Stages** -- the same stages table with **Score** buttons.
  - **Sample pool** -- the sample crops, shown whole. Loads when you open the tab.
  - **Agreement** -- inter-labeller agreement per stage, run on demand.

![An annotation campaign page seen by an assignee: campaign facts (status, population, your role, stages, dates) and the sample pool on the left, and the stages table with four stages, their kind, image presentation and a Score button.](/screenshots/web/workbench/wb-camp-detail.png)

When your queue for a stage is empty, the annotator says **You're caught up** and offers **Back to campaign**.

## Scoring: common controls

All four annotators open full-screen, without the usual navigation, so you can concentrate on the image.

- **Progress** -- a progress bar at the top shows where you are in the stage.
- **Zoom and pan** -- the mouse wheel zooms on the cursor; once zoomed in, drag to move around (or hold Space). **Reset view** / `0` fits the image again.
- **Image adjustments** -- Brightness, Contrast, Saturation and Sharpness sliders, with a reset to no adjustment. They only change how the image is shown to you.
- **Keyboard help** -- the **?** button lists the stage's keyboard commands and tips.
- **Leaving mid-sample** -- going back or navigating away while a sample is in progress asks **End this labelling session?** Choose **Keep labelling** or **End session & leave**. Closing or reloading the tab triggers the browser's own warning.

## Quality questionnaire

Answer a short set of questions about each image. The questions are defined by the campaign -- for example which side is shown, whether the fin and saddle are in view, whether scars are scoreable, the lighting, or spray. Each question shows its scale description as a hint.

| Key | Action |
|---|---|
| `1` -- `9` | Answer the highlighted question; moves to the next one |
| `↑` / `↓` | Change the highlighted question |
| `0` | Reset view |
| `Enter` | Save and next (when every required answer is given) |

You can add **Notes**. If a sample is categorically wrong, reject it with a reason -- **Wrong side**, **Wrong individual / subject**, **Not annotatable** or **Other**. It is removed from your queue and doesn't count against you.

## Polyline drawing (scars)

Trace scars as polylines. Lines that belong to one rake mark are grouped into a **scar event**; each line in it is a tooth track.

| Key | Action |
|---|---|
| `D` | Draw mode: each click adds a vertex |
| `Enter` | Commit the line in progress into the current event (or finish editing a selected line) |
| `Esc` | Cancel the line in progress, or deselect |
| `E` or `Shift` + `N` | Start a new scar event |
| `1` -- `9` | Pick a label, when the stage defines labels |
| `S` | Select mode: click a track to select it |
| `Del` / `Backspace` | Remove the selected tooth track (Select mode) |
| `P` | Pan mode (also middle-drag or hold Space) |
| `H` | Hide or show the markings to inspect the bare scar |
| `0` | Fit to image |
| `Ctrl` + `Z` / `Ctrl` + `Shift` + `Z` (or `Ctrl` + `Y`) | Undo / redo |

Undo and Redo are also toolbar buttons, so the tool works with the mouse alone. In Select mode, drag a handle to move a point, click the selected line again to add a point, and double-click a handle to remove one. To add a missed track to an earlier rake mark, use **Draw into this event** on that event in the side list; the list also lets you move a track to another event or delete an event with all its tracks.

Each line needs the number of vertices the stage asks for. **Save and next** is click-only, so a stray `Enter` never skips a sample.

## Cross-image matching

Two images of the same animal at different times (T and T+1) are shown side by side with their drawn scar events. Decide, event by event, how they correspond:

- Link a T event to the T+1 event it continues as.
- Mark a T event **Healed** (confidently gone in T+1) or, where the stage allows it, **Not visible**.
- Mark a leftover T+1 event **New** (acquired since T) or **Not labeled** (present in T but never drawn).

![Diagram of cross-image matching: each scar event in image T is linked to the event it continues as in image T+1, or marked Healed or Not visible; each leftover T+1 event is marked New or Not labeled before Save & next is enabled.](/diagrams/workbench/wb-camp-matching.svg)

You can click a line of a T event and then a line of a T+1 event to link them, or use the focus bench below the images, which works through one scar at a time:

| Key | Action |
|---|---|
| `←` / `→` | Cycle the candidates for the current T scar |
| `Enter` or `M` | Pick the focused candidate |
| `[` / `]` | Previous / next T scar |
| `G` | Switch between matching T scars and reviewing unmatched T+1 scars |
| `N` / `L` | (reviewing T+1) mark New / Not labeled |
| `Enter` | (reviewing T+1) Save & next, once every T+1 event is decided |

**Save & next** stays disabled until every T+1 event has a decision.

## Body-condition scoring

Score the animal's body condition against the stage's rubric. The animal's age/sex class is shown for context.

| Key | Action |
|---|---|
| `1` -- `K` | Pick a score (K = number of rubric levels) |
| `Q` / `W` / `E` | Confidence Low / Medium / High |
| `N` | Toggle not scoreable |
| `Enter` | Save and next |
| `Esc` | Back to the campaign |

Notes are optional.

## Access

Campaign access comes from your assignment, not your population role. Reading a campaign needs an assignment on it (or administration of its population); managing it needs the Administrator role on the campaign. An assignment also grants the Review Queue tool in the campaign's population, so the Workbench link appears in your menu.

## Related

- [Workbench Overview](/web/workbench/overview/) -- all Workbench tools and how access works
- [Shared Datasets](/web/workbench/datasets/) -- the other Workbench entry that works without a population
- [Review Queue](/web/workbench/review-queue/) -- review tasks in a population
