---
title: "Initial Setup"
description: "Sign in, request access, and choose your populations"
sidebar:
  order: 4
quickRef:
  - "First launch: Sign in → (request access, first time only) → choose populations → Open workspace"
  - "Sign in with the same email and password you use on the web app. You can create an account from the sign-in screen"
  - "finlaunch access is switched on per account by a finwave admin. Request it in the app; you get an email when it's decided"
  - "While a request is pending you can close finlaunch; it opens straight into the workspace once access is granted"
  - "Only populations you're a member of are listed. Join more from the web app"
  - "Memberships refresh on every launch or with Settings → Account → Refresh now; your setup choice is kept (left populations drop, newly joined ones are added)"
  - "finlaunch keeps its own long-lived session on this device; signing in elsewhere doesn't sign it out"
---

In this guide you will learn:

- How to sign in to finlaunch
- How to request finlaunch access for your account
- How to choose the populations you work with
- What happens on later launches

## Overview

The first time you open finlaunch you sign in, request access if your account doesn't have it yet, and choose the populations you will sync to. It takes a couple of minutes, plus however long the access review takes.

![First launch: sign in, request access if needed and wait for review, choose populations, then open the workspace. Later launches go straight to the workspace.](/diagrams/desktop/desk-setup-first-launch-flow.svg)

## Step 1: Sign in

Sign in with the email and password you use on the finwave web app. finlaunch syncs on behalf of that account. If you don't have an account yet, choose **Create an account** on the sign-in screen. If you forgot your password, use **Forgot password?**.

finlaunch keeps its own long-lived session on each device and renews it in the background, so signing in to the web app or on another device doesn't sign finlaunch out.

## Step 2: Request access (first time only)

finlaunch access is switched on per account. If your account doesn't have it yet, finlaunch shows **finlaunch needs to be enabled for your account** instead of the workspace.

1. Optionally add a message for the admins, for example which archive you want to import and roughly how large it is.
2. Click **Request access**.

![The finlaunch access request screen with a message for the administrators and the Request access button.](/screenshots/desktop/getting-started/desk-setup-request-access.png)

A finwave administrator reviews the request. While it is pending, finlaunch shows **Your request is under review** and checks for a decision every minute; click **Check again** to check right away. You get an email when it is decided, and you can close finlaunch in the meantime: once access is granted, it opens straight into setup or the workspace.

If the request isn't approved, finlaunch shows the reason (if one was given). You can add context and **Submit a new request**.

:::note
When access is granted, finlaunch is issued a sync key for your account automatically. You can see its status under **Settings → Account → Sync key**. See [Sync Configuration](/desktop/sync/configuration/).
:::

## Step 3: Choose populations

finlaunch lists the populations your account is a member of. Select the ones you will sync to and click **Continue with N populations**. Each population gets its own section in the sidebar, with its scans and manifests underneath.

![finlaunch setup screen listing three populations, two selected, with the Continue with 2 populations button.](/screenshots/desktop/getting-started/desk-setup-choose-populations.png)

If a population is missing, join it (or ask its administrator to add you) in the web app. If you aren't a member of any population yet, you can continue and join one later.

## Step 4: Done

The **You're set up** screen lists your populations. Click **Open workspace** to start. Your first step is usually a [new scan](/desktop/discovery/discovery/).

## Later launches

finlaunch remembers your session and opens straight into the workspace. On each launch it refreshes your organization and population memberships from finwave. The populations you chose at setup are kept: one you are no longer a member of is removed, and one you joined since the last refresh is added. A population you left out at setup stays out. To refresh without restarting, open **Settings → Account** and click **Refresh now**.

To sign out, use the avatar menu in the top-right corner or **Settings → Account → Sign out**. Signing out closes the local database; your scans and manifests stay on the machine for the next sign-in.

## Related

- [What Is the Desktop Client?](/desktop/getting-started/what-is-it/) -- what finlaunch does
- [The Workspace](/desktop/getting-started/workspace/) -- find your way around the app
- [Discovery](/desktop/discovery/discovery/) -- run your first scan
- [Sync Configuration](/desktop/sync/configuration/) -- the sync key and account settings
