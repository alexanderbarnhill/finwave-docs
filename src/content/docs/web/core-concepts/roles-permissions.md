---
title: "Roles & Permissions"
description: "Role hierarchy, per-population permissions, and what each role can do"
sidebar:
  order: 6
quickRef:
  - "Three role scopes that don't cross over: platform, organization (per org), population (per population)"
  - "Population roles (low → high): Novice, Expert, Professional, Administrator. New members start as Novice"
  - "Administrators tune key permissions per population in Settings → Permissions (Create / Edit Annotations, Manage Encounters, Mark Individuals Missing, …)"
  - "Defaults: annotating, managing encounters, health concerns, image info, suggesting new animals and marking missing = Professionals + Administrators"
  - "Every member can submit encounters and edit or delete their own"
  - "Administrators, Professionals and contributor proxies see every encounter in the population, whatever its licence"
  - "Professionals + Administrators: edit individuals and profile images, manage members, set analysis status on any encounter"
  - "Administrators only: population administration, settings, vocabularies (prey, behaviors), sync settings, restoring deleted encounters"
  - "Workbench access is a separate per-tool layer (finwave Pro): Professionals get every tool by default, Experts and Novices none"
  - "Models: platform admins check and deploy; a population-scoped version needs its population admins' approval (ML Center › Model review). Scope decides, not model type"
---

## What you'll learn

- The different role scopes in finwave (platform, organization, population)
- What each population role can do by default
- Which permissions administrators can adjust per population
- Where to manage role assignments

## Role scopes

finwave has three scopes of roles, each governing a different level of the platform.

**Platform roles** apply across finwave. Almost everyone is a regular user; the platform **Administrator** role is reserved for the finwave team, who can act in every population and organization (for example to approve new populations, verify organizations or correct data).

**Organization roles** apply within a specific organization. A user can hold different organization roles in different organizations.

**Population roles** apply within a specific population. A user can hold different population roles in different populations, and these are the roles that decide day-to-day permissions for encounters, annotation, analysis and data access.

![Role scopes: platform (User, Administrator), organization (Member, Administrator) and population (Novice, Expert, Professional, Administrator) are independent; the platform administrator can act everywhere.](/diagrams/core-concepts/cc-role-scopes.svg)

## Organization roles

| Action | Member | Administrator |
|---|---|---|
| Submit encounters under the organization | Yes | Yes |
| See the organization's *Private within organization* data | Yes | Yes |
| Approve join requests, add and remove members | No | Yes |
| Edit the organization profile, logo and banner | No | Yes |
| Manage research permits and data preferences (default licence, non-member submissions) | No | Yes |

See [Organizations](/web/core-concepts/organizations/) for details.

## Population roles

There are four population roles, from lowest to highest:

- **Novice** — the role new members get. Can browse the population, submit encounters and manage their own submissions.
- **Expert** — the same defaults as Novice. Administrators can grant Experts extra permissions (for example annotation) in the permission matrix below.
- **Professional** — runs the catalog day to day: annotates, manages any encounter, edits individuals, manages members and, with finwave Pro, uses the Workbench.
- **Administrator** — full control of the population, including its administration area and settings.

Each person has exactly one role per population.

### Contributor proxies

An administrator can mark a member as a **contributor proxy**. Contributor proxies can submit encounters on behalf of other people and can see and edit any encounter in the population.

![Population roles as a ladder: Novice and Expert can submit and manage their own encounters; Professionals add annotation, encounter management, individuals, members and the Workbench; Administrators add administration and settings.](/diagrams/core-concepts/cc-population-role-ladder.svg)

## Adjustable permissions

Several permissions are set **per population** by its administrators under **Administration → Settings → Permissions**. Each row has a checkbox per role. The defaults are:

| Permission | Novice | Expert | Professional | Administrator |
|---|---|---|---|---|
| Co-occurrence (see an individual's co-occurrence panel) | ✓ | ✓ | ✓ | ✓ |
| Create / Edit Annotations (draw, correct and confirm boxes and IDs) | — | — | ✓ | ✓ |
| Manage Health Concerns | — | — | ✓ | ✓ |
| Edit Image Information (side, category, quality …) | — | — | ✓ | ✓ |
| Manage Encounters (edit, merge, split, move and delete other people's encounters) | — | — | ✓ | ✓ |
| Suggest New Animals (create a provisional individual while annotating) | — | — | ✓ | ✓ |
| Delete Attested Identifications | — | — | — | ✓ |
| Download Original Image (full-resolution upload) | — | — | — | ✓ |
| Mark Individuals Missing | — | — | ✓ | ✓ |

![The Permissions matrix in a population's Settings: one row per adjustable permission and a checkbox for each of Administrator, Professional, Expert and Novice.](/screenshots/web/core-concepts/cc-permissions-matrix.png)

The same page also decides which roles can see an individual's **co-occurrence** (who it is seen with). When a population **generalizes coordinates** for privacy, **Settings → General settings** decides which roles still see exact locations (Professionals and Administrators by default).

## Fixed rules

These follow the role and are not adjustable:

| Action | Novice / Expert | Professional | Administrator |
|---|---|---|---|
| Submit encounters | ✓ | ✓ | ✓ |
| Edit, split or delete **your own** encounters, set their analysis status | ✓ | ✓ | ✓ |
| See public encounters, your own, and your organizations' private ones | ✓ | ✓ | ✓ |
| See **every** encounter in the population, whatever its licence | — | ✓ | ✓ |
| Set the analysis status of any encounter | — | ✓ | ✓ |
| Edit individuals' details and profile images | — | ✓ | ✓ |
| Add, confirm and remove members | — | ✓ | ✓ |
| Open population administration and change settings | — | — | ✓ |
| Add, rename or remove prey and behaviors | — | — | ✓ |
| Change sync and auto-confirm settings | — | — | ✓ |
| Review and restore deleted encounters | — | — | ✓ |
| Approve or reject model versions released to the population, and approve runners for its region | — | — | ✓ |
| Remove an individual from an encounter completely | — | — | ✓ |

A population's ML Center and analyses are open to its members only. In the app the ML Center sits in population administration, and analyses run from the Workbench, which needs finwave Pro and Workbench access (below).

:::note
Non-members cannot open a population's members-only pages. finwave answers "not a member" rather than "not found" so you know to ask for access.
:::

## Models and runners: who decides what

New identification and detection models reach the inference runners in steps, and each step belongs to a different person. The **scope** a model is released to decides who approves it, never the kind of model: a population's detector, side classifier or quality model goes through the same steps as its identifier.

| Decision | Who makes it |
|---|---|
| Upload a new model version (a training run's register stage) | The training machine's API key. Uploading doesn't put the model on any runner |
| Platform check: **Release** a version or **Discard** it with a note | Platform administrators |
| Approve or reject a version released **to a population** | That population's administrators, in the population ML Center, [Model review](/web/ml-center/model-review/). Platform administrators can also decide |
| Approve a version released **system-wide** | Nobody else: the platform administrator's release is the approval |
| Deploy an approved version, choose its runners, end or roll back a deployment | Platform administrators only |
| Host a model on a runner | The runner's owner, in [Settings › My runners](/web/getting-started/account-settings/#my-runners): accept automatically, or be asked each time and accept or decline; withdraw later |
| Admit or suspend a new runner | Platform administrators |
| Approve a runner for a region whose populations keep their data there | An administrator of a population in that region, in the population ML Center, [Runner regions](/web/ml-center/runner-regions/). With no population in the region, the platform administrator who proposed it |
| Enroll a runner for a specific population | That population's administrators (or platform administrators) |

API keys can upload a model but can't release, approve, deploy or change a served model's settings, even when the key belongs to a platform administrator. See [How models reach runners](/web/platform-admin/ml-center/#how-models-reach-runners).

## Workbench access

Workbench tools (catalogs, the confirmation queue, review tasks and analyses) are part of finwave Pro and use an additional, per-tool layer of access that population administrators configure under **Settings → Workbench access**. By default, Professionals have every Workbench tool and Experts and Novices have none. Administrators always have full access. Tools you can't use stay visible in the Workbench menu with a lock.

See [Workbench Access](/web/administration/workbench-access/) for details.

## Summary table

| Scope | Roles | Inherits |
|---|---|---|
| Platform | User, Administrator | Administrator can act everywhere |
| Organization | Member, Administrator | Administrator inherits Member |
| Population | Novice, Expert, Professional, Administrator | Each inherits all below; some permissions are adjustable |

## Related

- [Workbench Access](/web/administration/workbench-access/) -- configuring which roles can use each Workbench tool
- [Member Management](/web/administration/member-management/) -- inviting members and assigning roles
- [Organizations](/web/core-concepts/organizations/) -- organization membership and roles
- [Populations](/web/core-concepts/populations/) -- what a population is
