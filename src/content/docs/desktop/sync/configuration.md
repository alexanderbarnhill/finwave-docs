---
title: "Sync Configuration"
description: "The Settings page, the sync key, parallel uploads and resetting sync status"
sidebar:
  order: 2
quickRef:
  - "Settings sections: Account, Storage connections, Appearance, Version and updates, Privacy and diagnostics"
  - "Sync key: issued automatically once finlaunch access is approved. Statuses: Valid, Provisioning…, Not provisioned, Invalid, Access denied"
  - "Access denied = finlaunch access isn't enabled for this account. Request it; once approved, click Re-provision"
  - "Enter manually is only a fallback when provisioning fails; the key is checked against finwave when saved"
  - "Server is fixed by the build (shown under Settings → Account); it is not a user setting"
  - "Parallel uploads (1–4, default 2) is chosen in the sync preview and remembered on this machine"
  - "Reset to pending (Sync → ⋮) re-syncs every encounter; finwave recognizes what it already has"
  - "Refresh now (Account) reloads your organization and population memberships"
---

In this guide you will learn:

- What is on the Settings page
- How the sync key works and what its statuses mean
- How to set parallel uploads
- When to reset a manifest's sync status

## The Settings page

Open **Settings** from the sidebar footer. It has five sections:

- **Account** -- who finlaunch syncs as, the server, the sync key, your organization and populations. See below.
- **Storage connections** -- Azure Blob Storage accounts. See [Azure Blob Storage](/desktop/onboarding/azure-storage/).
- **Appearance** -- **Dark** or **Light** theme, remembered on this machine.
- **Version and updates** -- version, build, and automatic updates. See [Installation](/desktop/getting-started/installation/#updates).
- **Privacy and diagnostics** -- **Diagnostics (linked to your account)** and **Send logs**. See [Diagnostics and Support Data](/desktop/it-security/diagnostics/).

## Account

- **Signed in as** -- your account's user name (on finwave this is usually your e-mail address), with links to your finwave **Profile** and **Sign out**.
- **Server** -- the finwave server this build talks to. It is set when finlaunch is built and is not a user setting.
- **Sync key** -- the key finlaunch uses to sync (see below).
- **Organization** and **Populations** -- the organization from your finwave membership, and the populations you chose at setup. They refresh on every launch (a population you leave is removed, one you join is added; ones you left out at setup stay out); click **Refresh now** to update them immediately.

![finlaunch Settings, Account section: signed-in user, server, masked sync key with Valid status, organization and populations.](/screenshots/desktop/sync/desk-syncconf-settings-account.png)

## The sync key

finlaunch syncs with an API key that is scoped to syncing and belongs to your account. You don't need to create it: once your finlaunch access is approved, finwave issues it and finlaunch fetches it automatically. **Settings → Account → Sync key** shows a masked key and its status:

| Status | Meaning |
|--------|---------|
| **Valid** | You can sync. **Enter manually** and **Remove** are offered; **Re-provision** is not |
| **Provisioning…** | finlaunch is fetching the key |
| **Not provisioned** | No key yet. Click **Re-provision** |
| **Invalid** | finwave rejected the key. Click **Re-provision** |
| **Access denied** | finlaunch access is not enabled for your account. Request access; once it's approved, click **Re-provision** |

**Re-provision** appears only when the key isn't valid and isn't being fetched.

![Sync key states: not provisioned, provisioning, valid, invalid and access denied, with Re-provision moving back to provisioning.](/diagrams/desktop/desk-syncconf-key-states.svg)

If finwave reports the key as revoked, finlaunch discards it and fetches a new one. **Remove** deletes the stored key.

**Enter manually** is a fallback for when provisioning fails: paste a key and click **Validate and replace**. finlaunch checks it against finwave and ignores surrounding spaces; saving an empty value removes the key so a new one can be fetched.

The workspace's **Connection** panel (**API key: Ready**) and the Sync page header (**API key ready**) also show the key's status. They call the same key the *API key*; it is the sync key described here.

## Parallel uploads

**Parallel uploads** controls how many images of an encounter upload at once (1–4, default 2). Choose it in the sync preview under **Settings for this sync**; finlaunch remembers it on this machine, and the workspace's Connection panel shows the current value.

- **1** -- safest on slow or unstable connections
- **2** -- a good default
- **3–4** -- faster on fast connections

Lower it if uploads fail with timeouts.

## Reset to pending

After a manifest has synced, **⋮ → Reset to pending** on its Sync page row marks every encounter for a full re-sync. Use it when:

- encounters were deleted on finwave and need to be sent again
- a sync finished but images are missing on finwave

Then preview and start the sync again. finwave recognizes encounters and images it already has, so only what is missing is uploaded.

To update only the individuals on encounters that are already on finwave, use **⋮ → Resync individuals only** instead; it doesn't re-upload images.

## Related

- [How Sync Works](/desktop/sync/how-sync-works/) -- the sync pipeline
- [Ensure Individuals](/desktop/onboarding/pre-training/) -- creating missing animals
- [Sync Troubleshooting](/desktop/sync/troubleshooting/) -- fixing sync errors
- [Initial Setup](/desktop/getting-started/setup/) -- requesting access
