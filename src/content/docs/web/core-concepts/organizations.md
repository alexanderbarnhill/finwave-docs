---
title: "Organizations"
description: "Organization membership, roles, and data ownership"
sidebar:
  order: 4
quickRef:
  - "What it is: a real-world entity (research group, NGO, tour operator, company) that encounters are submitted with"
  - "Two roles: Member (submit under it, see its organization-only data) and Administrator (also manages members, profile, logo, permits and data preferences)"
  - "Any signed-in user can register one (user menu → Create Organization) and becomes its administrator"
  - "Join: Join organization (open enrollment) or Request to join; administrators can also add people"
  - "Org membership is independent of population membership — one doesn't imply the other"
  - "'Private within organization' encounters are visible to members of the linked organizations (plus the submitter and the population's Administrators, Professionals and contributor proxies)"
  - "An encounter can be linked to several organizations — ones you're an approved member of, and ones that accept submissions from non-members"
  - "Accept submissions from non-members (off by default) lets e.g. tour guests file encounters under an operator; optionally it also sends a join request"
  - "Verified badge = finwave confirmed the organization is a real, registered entity"
---

## What you'll learn

- What organizations are and how they relate to populations
- How organizational membership works
- What Organization Members and Administrators can do
- How organizations affect encounter visibility

## What is an organization?

An organization in finwave represents a real-world research group, conservation body, whale-watching company, or other entity that contributes data to populations. Organizations are the ownership layer between users and the data they submit.

When you submit an encounter, you can link it to one or more organizations. Together with the encounter's licence, this determines who can see it.

## Creating and joining organizations

Any signed-in user can register an organization from the user menu → **Create Organization**. You become its first administrator. When registering, you name a contact person — yourself, another finwave user, or someone new by email; anyone other than you must confirm from an emailed link before they become the contact.

To join an existing organization, find it under **Browse Organizations** (`/organizations`). Organizations with open enrollment show **Join organization**; others show **Request to join**, which sends your request to the organization's administrators. Administrators can also add people directly.

Each organization has a profile page with its description, members, the populations it contributes to and its encounters. Organizations that finwave has checked carry a [verified badge](/web/core-concepts/organization-verification/). See [Organizations (features)](/web/features/organizations/) for the directory, registration form, joining and leaving step by step.

## Organization roles

There are two roles within an organization:

**Member** -- can submit encounters under the organization and see data licensed *Private within organization* for it.

**Administrator** -- can do everything a member can, plus manage people (approve join requests, add and remove members), edit the organization profile, logo and banner, manage research permits, and set the organization's data preferences. Only administrators (and finwave administrators) can edit an organization.

Only **approved** memberships count. While your join request is pending you cannot link encounters to the organization.

## How organizations affect data

An encounter licensed **Private within organization** is visible to members of the organizations linked to it. The submitter always sees their own encounters, and the population's Administrators, Professionals and contributor proxies can see every encounter in their population. Comments and searches follow the same rule.

![A private-within-organization encounter linked to two organizations is visible to their approved members, the submitter and the population's administrators, professionals and contributor proxies — not to pending members, other members or the public.](/diagrams/core-concepts/cc-org-encounter-visibility.svg)

This makes organizations a natural grouping for data access. Research teams that need to share data internally before making it public can use organization-only licensing to control the workflow, and change the licence later.

Each organization can set a **default licence** for encounters submitted under it. Your own default (Account Settings → Preferences) takes priority; the organization's default applies when yours is blank.

### Submissions from non-members

An organization can choose to **accept submissions from non-members** — for example, so guests on a whale-watching trip can file their photos under the operator. On **Submit Data**, such organizations appear in their own group marked *Not a member*.

If the organization also has **Ask non-members to join** switched on, a non-member's submission also sends a join request to the organization's administrators. finwave tells you this before anything is saved. Both settings are off by default and are found in the organization's settings under **Data Preferences**.

![A guest submits an encounter under an organization that accepts non-member submissions; if that organization also asks non-members to join, a join request goes to its administrators.](/diagrams/core-concepts/cc-non-member-submission.svg)

:::note
Organization membership is separate from population membership. You can be a member of an organization without being a member of any population that organization contributes to, and vice versa. The two systems are complementary -- organizations control data ownership, populations control research scope.
:::

![You can hold organization roles and population roles independently: organizations control data ownership, populations control research scope; an encounter belongs to one population and can be linked to several organizations.](/diagrams/core-concepts/cc-org-vs-population-membership.svg)

## Related

- [Organizations (features)](/web/features/organizations/) -- directory, registration, joining and contact invitations
- [Organization Verification](/web/core-concepts/organization-verification/) -- what the verified badge means
- [Organization Settings](/web/administration/organization-settings/) -- managing your organization
- [Roles & Permissions](/web/core-concepts/roles-permissions/) -- the full permission picture
- [Populations](/web/core-concepts/populations/) -- how populations relate to organizations
