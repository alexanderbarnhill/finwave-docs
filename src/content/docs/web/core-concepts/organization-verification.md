---
title: "Organization Verification"
description: "What a verified badge means on finwave, and how the verification workflow works"
sidebar:
  order: 5
quickRef:
  - "What it confirms: identity and registration of a real entity. Not an endorsement of research quality"
  - "Three stages: Acknowledgement → Decision (verified/rejected) → Ongoing status"
  - "Acknowledgement can be re-sent if email didn't land or contact info changed; each send is logged"
  - "Decisions email org admins with the outcome and an optional shareable note"
  - "Verified can be Revoked (e.g. org no longer exists) — revoke is blocked while the org is an active population steward"
  - "Internal verification notes are admin-only; only the shareable note is sent in emails"
  - "Verified Research Organization is a separate stricter status that also requires an active research permit"
  - "All emails respect Organizations notification preferences and route through the email link tracker"
---

## What you'll learn

- What the verified badge on an [organization](/web/core-concepts/organizations/) profile means
- The stages of verification — acknowledgement, decision, and ongoing status
- What verification does *not* imply

## What the verified badge means

When you see a verified badge next to an organization name on finwave, it means the finwave team has:

1. Confirmed the organization is a real, registered entity.
2. Reviewed the organization's official registration details (tax ID, charity registration, business number, or equivalent for the organization's jurisdiction).
3. Recorded the verification on an auditable record that includes who performed the review and when.

Verification is a lightweight confirmation of identity and registration — nothing more. It is **not** an endorsement of the organization's research quality, data practices, or scientific claims.

In the organization directory (`/organizations`), verified organizations carry a **Verified** chip, and you can filter the list to verified organizations only.

## How verification works

![Verification workflow: an organization is acknowledged, then verified or rejected; a rejected or revoked organization can be re-acknowledged. Decisions and revocations e-mail the organization's administrators.](/diagrams/core-concepts/cc-org-verification-states.svg)

### 1. Acknowledgement

Before verification can start, a finwave administrator acknowledges the organization. This is a record that the finwave team has seen the organization exists on the platform. The acknowledgement step optionally sends an email to the organization's administrators inviting them to complete their profile (description, mission, location, contact details).

Acknowledgement can be updated and resent at any time — for example if the initial invitation email didn't land or if contact information has changed. Each send is logged.

### 2. Decision

Once the organization profile is reasonably complete, a finwave administrator records a **verify** or **reject** decision:

- **Verified** — The finwave team has reviewed the organization's registration and recorded the identifying details. The verified badge appears on the organization's public profile.
- **Rejected** — The finwave team could not verify the organization at this time (e.g. missing details, not a registered entity in its jurisdiction). A rejected organization can be re-acknowledged to reopen review.

In either case, the organization's administrators receive an email with the decision. The email may include a note from the finwave team explaining the outcome.

### 3. Ongoing status

A verified organization's status can change over time:

- **Revoked** — Verification can be revoked (e.g. if the organization ceases to exist or circumstances change that invalidate the original verification). Revocation removes the verified badge and notifies organization administrators. An organization cannot be revoked while it is actively listed as a population steward — stewardship must be transferred first.
- **Re-verified** — After revocation, an organization can be acknowledged again to restart the workflow.

## What's never shared externally

Platform administrators may keep **internal verification notes** on each organization's record. These notes are for audit purposes and are never visible to organization administrators or members. Only the **shareable note** attached to a decision is sent via email.

## Email notifications and preferences

All notifications in the verification workflow respect each recipient's notification preferences (under the "Organizations" category on the user's notification settings page). Every link in a verification email is routed through finwave's email link tracker so you can still click through without exposing your email address or third-party identifiers.

## Frequently asked

**Does my organization have to be a research organization to be verified?**
No — verification confirms that the entity is real and registered. A separate "Verified Research Organization" status is granted when finwave has also verified an active research permit for the organization. Organization administrators add permits under **Research Permits** in the organization's settings; a newly added permit starts unverified until a finwave administrator verifies it.

**How long does verification take?**
There is no fixed SLA. Most reviews are completed within a few business days once the organization's profile is complete.

**My organization was rejected — what now?**
A rejection isn't final. Complete your organization profile, then contact [support](mailto:info@finwave.io) to request re-review. A finwave administrator can re-acknowledge your organization to reopen the workflow.
