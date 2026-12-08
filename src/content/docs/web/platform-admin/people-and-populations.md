---
title: "People and Populations"
description: "Managing platform users, reviewing population applications, and the platform-wide populations overview"
sidebar:
  order: 3
quickRef:
  - "User management: search by name or e-mail, filter by role and status; click a row for the user's account, activity and population memberships"
  - "System role is platform-wide and replaces the current one; population roles are managed per population"
  - "Deactivate blocks sign-in until reactivated. Delete removes the account permanently. Both ask first"
  - "Add user creates an unclaimed account; 'Send activation email' sends the link to set a password"
  - "Population Applications: New → Acknowledge (In Review) → Approve or Reject; Rejected can be Re-opened. The applicant is notified at each step"
  - "Approve creates the population with the applicant as its admin, carries the study area over and links their organization as Steward"
  - "Check the overlap map before approving: it shows existing populations whose area overlaps the request"
  - "Populations: members, pending join requests, active models, encounters and animals for every population, sortable"
---

## What you'll learn

- How to find users and change their platform role or account status
- How to create an account for someone
- How to review and approve population applications
- What the populations overview shows

## User management

Go to **Administration → User Management**. The table lists every user with their **Name**, **Email**, **Role** and **Status**. On narrow screens, the e-mail and role columns are hidden.

- **Search by name or email** in the bar.
- Filter by **Role** (the platform role) and **Status**.
- **Clear filters** resets both.

### Account status

| Status | Meaning |
| --- | --- |
| **Active** | The user can sign in. |
| **Unclaimed** | The account exists, but the person hasn't set a password yet (for example, it was created for them). |
| **Inactive** | The account was deactivated and can't sign in. |

### A user's details

Click a row to open the user's drawer:

- **Account**: status, system role, e-mail, last active (latest sign-in, page view or session refresh), last sign-in and join date.
- **Activity**: encounters, photos, individuals and locations they contributed.
- **Populations**: every population they belong to, with their role there.

The drawer footer has the actions:

- **Change role.** Pick a new platform-wide role. It **replaces** the current one. Population roles aren't affected. Manage those in each population's [member management](/web/administration/member-management/).
- **Deactivate** / **Activate.** Deactivating asks for confirmation. The user can't sign in until an administrator activates the account again. This option isn't offered for unclaimed accounts.
- **Delete.** Removes the user and their account. This cannot be undone, and it asks for confirmation.

![User Management with a user's drawer open, showing account status, activity, population memberships and the Change role, Deactivate and Delete actions.](/screenshots/web/platform-admin/pa-user-drawer.png)

:::caution
Changing someone's system role to **Administrator** gives them every platform tool described in this section. See [Platform administration overview](/web/platform-admin/#who-has-access).
:::

### Adding a user

Choose **Add user** and fill in **First name**, **Last name** and **Email**. The account is created **unclaimed**: the person can't sign in until they set a password. Leave **Send activation email** on to send them the link to do that.

## Population applications

Applications to create a new population arrive in **Administration → Population Applications**, and platform administrators get a notification for each new one.

The list has a tab per status, each with a count: **All**, **New**, **In Review**, **Accepted** and **Rejected**. You can search the list and sort it by date, status or name. Click an application to open it.

### Reviewing an application

The application drawer shows what the applicant submitted, each section only when it was filled in: **Applicant**, **Usage Reason**, **Institutional Affiliation** (with its default licence and permits), **Request Details** (dataset size, photo and animal counts, years of data, existing catalog, expected growth and users), the study area or requested location, **Other Organizations** and the **Applicant's Message**. Below them are any **Reviewer Comments**, the **Admin Notes** and the **Status History**; the actions (**Acknowledge**, **Approve**, **Reject**, **Re-open**) depend on the status. Two parts help with the decision:

- **Study area and overlaps.** A map of the requested area or location with any existing populations it overlaps. If nothing overlaps, the drawer says so. Check this before approving so you don't create a duplicate of an existing population.
- **Admin Notes.** Internal notes for other platform administrators. The applicant doesn't see them.

![A population application drawer with the applicant, the usage reason, the requested study area on a map with the existing population it overlaps, the applicant's message and admin notes.](/screenshots/web/platform-admin/pa-application-drawer.png)

### Moving an application through review

| Current status | Action | Result |
| --- | --- | --- |
| **New** | **Acknowledge** | Moves to **In Review**. |
| **In Review** | **Approve** | Asks for comments for the applicant, then moves to **Accepted** and creates the population. |
| **In Review** | **Reject** | Asks for comments for the applicant, then moves to **Rejected**. |
| **Rejected** | **Re-open** | Moves back to **In Review**. |

![Population applications move from New to In Review, then to Accepted or Rejected; rejected ones can be re-opened. Approving creates the population with the applicant as administrator, copies the study area and links their organization as steward.](/diagrams/platform-admin/pa-application-lifecycle.svg)

The applicant is notified at every status change. When you approve or reject, your comments are included in the message.

### What approving does

Approving an application:

1. Creates the population from the application's name, species and location, with the **applicant as its administrator**.
2. Copies the study area the applicant drew onto the new population.
3. If the applicant named an organization, links it to the population as **Steward**. The population's default licence is taken from the organization's default licence, if it has one.

After that, the applicant manages the population from [Population Settings](/web/administration/population-settings/).

## Populations overview

**Administration → Populations** summarizes every population in one sortable table:

| Column | What it counts |
| --- | --- |
| **Name**, **Species** | The population |
| **Members** | Population members |
| **Pending Requests** | Join requests not yet approved or rejected |
| **Active Models** | Active inference models scoped to the population |
| **Encounters** | All encounters |
| **Animals** | All individuals |

## Organization verification

Organizations ask to be verified before they can steward a population. Review them in **Administration → Organization Verification**, which has **Pending** and **Verified** tabs. For a pending organization:

1. **Acknowledge** the request (or **Resend acknowledgement**). You must acknowledge an organization before you can verify or reject it.
2. Enter its registration details so it can be checked against the national register.
3. **Verify** or **Reject** it. Rejecting needs a shareable note.

A verified organization can later be **revoked**. What verification means for users is described in [Organization Verification](/web/core-concepts/organization-verification/).

## Related pages

- [Platform administration overview](/web/platform-admin/)
- [Roles and permissions](/web/core-concepts/roles-permissions/)
- [Member management](/web/administration/member-management/)
- [Populations](/web/core-concepts/populations/)
