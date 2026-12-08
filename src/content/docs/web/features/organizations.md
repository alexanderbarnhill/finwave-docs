---
title: "Organizations"
description: "Browse organizations, register a new one, join or leave, and confirm an organization-contact invitation"
sidebar:
  order: 10
quickRef:
  - "Directory at /organizations: search name, description, location and tags; filter by type (research / other) and Verified only"
  - "Create organization opens the Register a new organization drawer; you become its administrator"
  - "Register needs name (3+ characters), location, contact e-mail and website (https://); description, mission and initial members are optional"
  - "Research organization toggle asks for a permit number; each permit number can belong to only one organization"
  - "Contact person: you, an existing finwave user, or someone new by e-mail. They must confirm from an e-mailed link (valid 14 days)"
  - "Open enrollment orgs show Join organization; others show Request to join with a message to the administrators"
  - "Profile tabs: Encounters, Members, Populations. Members also get Quick export and Leave organization"
  - "Accept submissions from non-members lets people who aren't members file encounters under the organization; optionally each such submission sends a join request"
---

## What you'll learn

- How to find organizations in the directory
- What an organization's profile page shows
- How to register a new organization
- How joining, join requests and leaving work
- How submissions from non-members work
- What happens when someone names you as an organization's contact

For what organizations are and how they affect data visibility, see [Organizations](/web/core-concepts/organizations/). Administrator settings (logo, banner, members, permits, data preferences) are covered in [Organization Settings](/web/administration/organization-settings/).

## The organization directory

Open **Organizations** at `/organizations`. Every organization on finwave is listed in a sortable table with three columns:

| Column | What it shows |
|---|---|
| **Organization** | Logo, name (links to the profile) and short description |
| **Location** | Where the organization is based |
| **Type** | A **Research** chip for research organizations and a **Verified** chip for verified ones |

The top bar holds the controls:

- **Search organizations** -- matches name, description, location and tags
- **Type** -- All types, Research organizations, or Other organizations
- **Verified only** -- hides organizations that are not verified (see [Organization Verification](/web/core-concepts/organization-verification/))
- **Create organization** -- opens the registration drawer

Search and filters are kept in the URL, so you can share or bookmark a filtered view. Click a row to open that organization's profile.

## Organization profiles

An organization's profile lives at `/organization/{id}`.

The left rail shows the organization's logo and banner, description, mission, and an **About** group (location, website, contact e-mail, founding year, tags) plus any social links. If the organization supports populations, a **Supporter of N populations** group lists them.

The main area has three tabs:

- **Encounters** -- a timeline of encounters filed under the organization, with the photographer shown
- **Members** -- everyone in the organization, with an **Administrator** chip on admins and a search box
- **Populations** -- populations the organization contributes to, stewards, benefits from or supports. Chips show its role (**Steward**, **Beneficiary**, **Active**, **Supporter**); active populations show encounter, image and detection counts

The buttons in the top bar depend on your relationship to the organization:

| You are | Buttons |
|---|---|
| Not a member | **Join organization** (open enrollment) or **Request to join** |
| A member | **Quick export** (when you have a current population) and a menu with **Leave organization** |
| An administrator | **Settings**, plus a **Complete profile** link when profile fields are missing |

![An organization profile as seen by one of its administrators: logo, banner, verified badges, description and mission in the left rail; the Populations tab with role chips; and Settings, Quick export and the overflow menu in the top bar.](/screenshots/web/features/feat-org-profile.png)

## Registering an organization

Any signed-in user can register an organization. Click **Create organization** in the directory (the welcome page links here too). The **Register a new organization** drawer has five sections.

### Identity

- **Organization name** (required, at least 3 characters). As you type, finwave checks for organizations with a similar name. If one is already on finwave, ask to join it instead of registering a duplicate.
- **Short description** and **Mission statement** -- optional, shown on the profile.

### Contact and location

- **Location** (required) -- city, region, country.
- **Contact person** -- choose one:
  - **Me** -- you are the contact; the contact e-mail is filled in with your account's e-mail.
  - **Another finwave user** -- find a finwave user by name (at least two letters; e-mail addresses are not searched). They get an e-mail asking them to confirm.
  - **Someone new** -- first name, last name and e-mail for someone without an account. They get an e-mail asking them to confirm, and set up an account if they accept.
- **Contact e-mail** (required) -- shown on the profile. If you named someone else, it stays yours until they confirm.
- **Website** (required) -- the full address, starting with `https://`.

### Research

Turn on **Research organization** if the organization holds a research permit, then enter the **Permit number** (required) and optionally the permit name, issuer, validity dates and what it covers. Each permit number can belong to only one organization. A platform administrator checks the permit before the organization shows as verified research. You can add more permits later under **Permits** in settings.

### Membership and submissions

- **Open enrollment** -- anyone can join without approval. Leave it off to approve join requests yourself. The organization is listed in the directory either way.
- **Accept submissions from non-members** -- lets people who aren't members file encounters under the organization, such as guests on a whale-watching trip.
- **Ask non-members to join** -- each non-member submission also sends you a join request from that person. Needs the setting above.

### Initial members

Optionally add people by name. They join as members; you are the organization's administrator.

Click **Register organization**. finwave opens the new organization's settings so you can add a logo, banner and the rest of the profile.

## Joining and leaving

On an organization's profile:

- **Join organization** appears for open-enrollment organizations. You join right away.
- **Request to join** appears otherwise. A dialog asks for a message to the administrators ("Why would you like to join?"); the message is required. The administrators accept or decline the request. If you've already asked, finwave tells you so instead of sending another.

![Diagram: you can join an open-enrollment organization at once, request to join with a message that administrators accept or decline, or send a join request when submitting under an organization that asks non-members to join.](/diagrams/features/feat-org-join-paths.svg)

To leave, open the menu in the profile's top bar and choose **Leave organization**. You lose access to the organization's data and permissions; to come back you need to join again.

## Submitting under an organization you're not in

When an organization accepts submissions from non-members, it appears on the [submission form](/web/features/encounters/creating/#organization-association) in a separate **Open to non-members** group, marked **Not a member**. If the organization turns such submissions into join requests, the option says so, and finwave asks you to confirm (**Submit and request to join**) before anything is saved. **Back** returns you to the form with nothing sent.

## Being named as an organization's contact

When someone registers an organization and names you as its contact, you get an e-mail with a link to a confirmation page. You don't need to sign in: the link itself is the credential.

The page shows the organization's name, location, website, description, research permit (if any), who registered it and when, and how long the link is valid. Choose:

- **Confirm, I'm the contact** -- you become the organization's contact and a member, and its profile shows your e-mail. If you're new to finwave, you're asked to **Choose a password** to finish setting up your account.
- **Decline** -- nothing about you is added to the organization.

![Diagram: when someone names you as an organization's contact you receive a link valid for 14 days; confirming makes you the contact and a member (new users choose a password), declining adds nothing.](/diagrams/features/feat-org-contact-invite.svg)

Invitations are valid for **14 days**. If yours has expired, ask the organization's administrators to send a new one.

## Related

- [Organizations](/web/core-concepts/organizations/) -- what organizations are and how they affect data
- [Organization Verification](/web/core-concepts/organization-verification/) -- what the verified badge means
- [Organization Settings](/web/administration/organization-settings/) -- profile, members, permits and data preferences
- [Creating Encounters](/web/features/encounters/creating/) -- associating encounters with organizations
