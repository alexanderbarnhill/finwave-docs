---
title: "Population Settings"
description: "How population administration is organized, and what each Settings section configures"
sidebar:
  order: 1
quickRef:
  - "Population administration is for population administrators (and platform admins). Opens on an Overview with Needs attention + Recent activity"
  - "Rail groups: Catalog, Data Sources, Maintenance, Analysis & ML, Community, Public Page, Configuration"
  - "Pro-locked (lock + upgrade prompt): Review Tasks, Analysis, Population Graphs, News, Public Page, Highlights, Training data"
  - "Settings groups: General, Annotation, Vocabularies, Automation, ML, Danger Zone"
  - "Details: display/species name, abbreviation, In preparation, Members Only, Require Join Request, identifier sort prefix order"
  - "General settings (autosave): primary hero image category/side, deleted-encounter retention (default 30 days, max 365), location privacy"
  - "Permissions: role × action matrix (annotate, health concerns, image info, encounters, suggest animals, original download…). Saves per checkbox"
  - "Danger Zone: delete the whole catalog (type its name); recoverable for a grace period, export a backup first"
---

## What you'll learn

- How population administration is organized
- What each section of **Settings** controls
- How population visibility and joining are configured

## Population administration

Open population administration from the administration area's scope switcher (or a population's admin link). Only the population's administrators -- and platform administrators -- can open it; anyone else sees **You don't administer** *population name*, with their role and the options **Switch population** and **Request administrator access**.

It opens on an **Overview**: facts about the population, a **Needs attention** list (animals to review, membership requests, deleted encounters, caption-integrity issues, model versions waiting for your [review](/web/ml-center/model-review/)) and **Recent activity** from the last seven days (new encounters, comments, finished analyses, new members, role changes, and model and runner decisions for the population). Every item links to the page where you act on it.

![Population administration Overview: the grouped tool rail on the left, a Needs attention list, recent activity and the About and Administrators panels.](/screenshots/web/administration/adm-popadmin-overview.png)

The left rail groups the tools by task:

| Group | Tools |
|---|---|
| **Catalog** | Individuals (and Age cohorts), Review Animals, Review Tasks, Profile Analysis |
| **Data Sources** | Catalog Onboarding, finlaunch, Sighting Intelligence |
| **Maintenance** | Caption Integrity, Deleted Encounters |
| **Analysis & ML** | Analysis, Population Data, Population Graphs, Management Areas, ML Center, Training data |
| **Community** | Members, Requests, News |
| **Public Page** | Public Page, Highlights |
| **Configuration** | Settings, Relationships (Stewards & Beneficiaries, Supporters) |

Tools that need finwave Pro -- Review Tasks, Analysis, Population Graphs (the Catalog Builder), News, Public Page, Highlights and Training data -- show a lock and an upgrade prompt when your plan doesn't include them. **Management Areas** only appears when your plan includes it.

Tools with their own sections (Settings, Relationships, ML Center, finlaunch, Sighting Intelligence, Catalog Onboarding, Population Data, Analysis) list those sections in the rail. The address records the tool and section, so links and the browser's Back button work.

## Settings

**Configuration › Settings** has these sections:

| Group | Sections |
|---|---|
| **General** | Details, Description, Banner, General settings, Permissions, Workbench access |
| **Annotation** | Categories, Identifiers, Identifier aliases, Relationship Labels |
| **Vocabularies** | Prey, Behavior, Health concerns |
| **Automation** | Automatic identification |
| **ML** | ML settings |
| | Danger Zone |

Most newer sections save each change as you make it and show whether it saved, with **Retry** and **Revert** if it didn't. Rows note whether a change applies only from now on or also to existing data.

### Details

Three tables; click a value (or **Edit**) to change it in a drawer and **Save changes**.

- **Main Settings** -- **Population Display Name**, **Population Species Name**, **Abbreviation**, and two visibility flags (both off by default):
  - **In preparation** -- the population still appears on the populations page, with an "In preparation" badge, but nobody can join or request to join yet. Members use it normally.
  - **Members Only** -- the population is hidden from the populations page for anyone who is not a member.
- **Location Settings** -- **Location Name**.
- **Submission Settings** -- **Require Join Request** (people must request to join; a direct join is refused, and requests appear under Community › Requests) and **Identifier Sort Prefix Order** (comma-separated prefixes, for example `T, CA`, that set how identifiers are sorted).

### Description and Banner

- **Description** -- the public-facing description of the population, its habitat and research goals (**Edit Description**, then Save). It is used on the population's pages and its [public page](/web/administration/public-pages/).
- **Banner** -- **Select Image** (or **Change Image**) and crop the banner shown on the population's pages.

### General settings

- **Profile images** -- **Primary hero image: category** (default Dorsal fin) and **Primary hero image: side** (default Left): the view used to choose each individual's main profile image. Applies the next time an individual's profile image is chosen.
- **Deleted encounters** -- **Keep deleted encounters for** N days (1–365, default 30). See [Data Maintenance](/web/administration/data-maintenance/#deleted-encounters).
- **Location privacy** -- **Generalize coordinates** (off by default) rounds encounter coordinates to **Decimal places kept** (0–6, default 1, about 11 km) for roles that don't see precise coordinates. Choose per role with **Administrators / Professionals / Experts / Novices see precise coordinates** (by default administrators and professionals do). This applies to existing encounters too.

![With Generalize coordinates on, roles without precise access see coordinates rounded to the chosen decimal places (one place is about 11 km), while administrators and professionals see them precisely by default.](/diagrams/administration/adm-popsettings-location-privacy.svg)

### Permissions

A matrix of actions (rows) by role (Administrator, Professional, Expert, Novice). Each checkbox saves when you change it. Defaults:

| Permission | Default roles |
|---|---|
| Co-occurrence (see which individuals are seen together) | All roles |
| Create / Edit Annotations | Administrator, Professional |
| Manage Health Concerns | Administrator, Professional |
| Edit Image Information | Administrator, Professional |
| Manage Encounters | Administrator, Professional |
| Suggest New Animals | Administrator, Professional |
| Mark Individuals Missing | Administrator, Professional |
| Delete Attested Identifications | Administrator |
| Download Original Image | Administrator |

![The Permissions matrix in population Settings: actions as rows, Administrator, Professional, Expert and Novice as columns of checkboxes.](/screenshots/web/administration/adm-popsettings-permissions.png)

Workbench tools have their own matrix: see [Workbench Access](/web/administration/workbench-access/).

### Annotation

- **Categories** -- the annotation categories used in this population and their order.
- **Identifiers** -- rules describing a valid identifier, built from examples with a wizard (finwave Pro). See [Catalog Onboarding](/web/administration/catalog-onboarding/#before-you-start-identifier-rules-and-aliases).
- **Identifier aliases** -- rules that map variants such as `ML015` to `M015`, built from examples.
- **Relationship Labels** -- see [Relationship Labels](/web/administration/relationship-labels/).

### Vocabularies

**Prey**, **Behavior** and **Health concerns** are the population's own lists used when recording encounters. Search in the top bar; click a row to rename, retire or delete it in a drawer.

### Automation and ML

- **Automatic identification** -- auto-tagging from file names and metadata, model matching and auto-confirm thresholds, and the image size sent to the models. See [Automatic Identification](/web/administration/sync-settings/).
- **ML settings** -- the **Metric sample threshold** behind the ML Center's Preliminary chip, and co-occurrence fusion (on/off, artifact, weights). See [ML Center Overview](/web/ml-center/overview/).

### Danger Zone

**Delete this catalog** hides the entire catalog -- every encounter, individual and photo -- from everyone. First use **Export full catalog** to keep a backup (a "No backup" chip shows when none exists). To delete, type the catalog name exactly and click **Delete catalog**. A deleted catalog shows when it will be purged and can be brought back with **Recover catalog** until then.

## Related

- [Member Management](/web/administration/member-management/) -- inviting members and handling join requests
- [Community](/web/administration/community/) -- stewards, supporters and news
- [Data Maintenance](/web/administration/data-maintenance/) -- review animals, caption integrity, deleted encounters
- [Population Data](/web/administration/population-data/) -- data views, catalog export, export requests, training data
- [Public Pages](/web/administration/public-pages/) -- the public landing page
