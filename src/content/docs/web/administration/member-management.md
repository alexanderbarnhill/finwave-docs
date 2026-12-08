---
title: "Member Management"
description: "Invite or add members, change roles, confirm and remove members, and answer join requests"
sidebar:
  order: 2
quickRef:
  - "Where: population administration → Community → Members (and Requests for join requests)"
  - "Table: Name, Email, Role (with a Proxy chip for contributor proxies), Joined. Search by name or email in the top bar"
  - "Click a member → drawer with status, role, proxy, joined/confirmed dates; actions Edit role, Confirm (if unconfirmed), Remove"
  - "Invite member → 'Quick add existing user' adds someone already on finwave at once (confirmed Novice, no e-mail)"
  - "Or invite by e-mail: First/Last Name, Email, Assigned Role (default Novice), personal message. They are added straight away"
  - "New addresses get an account and a set-password link (valid 2 hours); existing users get a link to start submitting"
  - "Remove asks first; it removes the membership only — their encounters stay"
  - "Requests: Respond → Accept (joins as confirmed Novice) or Reject, with a message included in the e-mail to the applicant"
---

## What you'll learn

- Where the members list is and what it shows
- How to add existing finwave users and invite new people
- How to change a member's role, confirm and remove members
- How to answer join requests

![Four ways into a population: quick add and e-mail invitations create confirmed members, join requests become confirmed Novices when accepted, and direct joins start unconfirmed until an administrator confirms them.](/diagrams/administration/adm-members-ways-in.svg)

## The Members page

Open population administration and choose **Community › Members**. The top bar shows the member count, a **Search by name or email** box and **Invite member**.

| Column | What it shows |
|---|---|
| **Name** | The member's name |
| **Email** | Their account e-mail (hidden on narrow screens) |
| **Role** | Their role in the population, with a **Proxy** chip if they may submit on behalf of others |
| **Joined** | When they became a member |

Click a member to open their drawer: status (**Confirmed** or **Not confirmed**), role, whether they are a contributor proxy, joined and confirmed dates, and their e-mail. **View profile** opens their profile.

## Adding someone

Click **Invite member**. The **Invite new member** drawer offers two ways in.

### Someone already on finwave

Under **Already on finwave?**, type at least two characters of their name or e-mail in **Quick add existing user** and pick them. They are added at once as a confirmed **Novice**, without an e-mail. Change their role afterwards if needed. Your plan's member limit applies.

### Invite by e-mail

Fill in **First Name**, **Last Name** and **Email**, choose an **Assigned Role**, and optionally edit **Personalize your invitation** (pre-filled with "We're looking forward to your contribution!"). Click **Send invitation**.

![The Members page with the Invite new member drawer open: quick add for existing finwave users above an e-mail invitation form with name, e-mail, role and personal message.](/screenshots/web/administration/adm-members-invite.png)

The role list only contains roles you are allowed to assign, and defaults to the lowest one (Novice), so adjust it before sending if you want to grant more.

The person becomes a member with that role straight away; there is no pending invitation to accept or expire. The e-mail depends on whether they already have an account:

- **New to finwave** -- an account is created for them and the e-mail contains a link to set their password. The link is valid for 2 hours.
- **Already registered** -- the e-mail links them to start submitting.

Only population administrators can invite by e-mail.

## Changing a member's role

Open the member's drawer and click **Edit role**. Choose the **Role** and, if they should be able to submit encounters on behalf of other people, turn on **Contributor proxy** ("Submit on behalf of others"). Click **Save changes**. Only population administrators can change roles.

For what each role can do, see [Roles & Permissions](/web/core-concepts/roles-permissions/) and this population's **Settings › Permissions** matrix.

## Confirming a member

People who join an open population directly start as **Not confirmed** Novices. Open their drawer and click **Confirm**. Members added through quick add, an invitation or an accepted join request are already confirmed.

## Removing a member

Open the member's drawer and click **Remove**. finwave asks you to confirm: the person loses access to the population, but their encounters stay, and you can invite them again later. Their finwave account and memberships elsewhere are unaffected.

## Join requests

**Community › Requests** lists people asking to join, with the applicant, when they asked, and their message. Population administrators are notified when a request arrives. Click **Respond** (or a row) to open the request:

1. Read **Their message**.
2. Optionally write a **Response message** -- it is included in the e-mail the applicant receives either way.
3. Click **Accept** or **Reject**.

An accepted applicant joins as a confirmed **Novice**. A request can only be answered once.

To make requests the only way in, turn on **Require Join Request** in **Settings › Details**; direct joins are then refused. While a population is **In preparation**, nobody can join or request to join.

## Related

- [Roles & Permissions](/web/core-concepts/roles-permissions/) -- what each role can do
- [Workbench Access](/web/administration/workbench-access/) -- per-tool permissions on top of role
- [Population Settings](/web/administration/population-settings/) -- visibility and join settings
- [Organization Settings](/web/administration/organization-settings/) -- organization members (a different list)
