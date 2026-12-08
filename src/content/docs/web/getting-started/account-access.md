---
title: "Signing In & Account Access"
description: "Creating an account, confirming your email, signing in and resetting your password"
sidebar:
  order: 4
quickRef:
  - "Sign up: Sign Up in the top bar (/register). First name, last name, email, password (min 8 characters)"
  - "The sign-up form catches common email typos and offers a one-click 'Did you mean …?' fix"
  - "Confirm your email from the link we send; expired or used link → enter your email on that page and click 'Send a new link'"
  - "Unconfirmed accounts see a banner with Resend Confirmation"
  - "Forgot password? on the sign-in page → enter your email → reset link by email (check spam). The reply never says whether the address has an account"
  - "Reset links are short-lived (about two hours) — request a new one if it has expired"
  - "'Your session has expired. Please log in again.' = sign in again; your data is not affected"
  - "Platform status link on the sign-in page works even when finwave itself is down"
---

## What you'll learn

- How to create a finwave account and confirm your email
- How to sign in and what to do if you can't
- How to reset a forgotten password
- How email unsubscribe links work

## Creating an account

Click **Sign Up** in the top bar (or **Create an account** on the sign-in page). Enter your first name, last name, email address and a password of at least 8 characters, repeat the password, and click **Create account**.

If your email looks like a typo of a common provider (for example `gmail.con`), the form suggests the correction — click it to fix the address.

One account works for every population and organization you join, and for the desktop client.

## Confirming your email

finwave sends a confirmation email to the address you signed up with. Click the link in it. finwave confirms the address and opens the [welcome page](/web/getting-started/welcome/#the-welcome-page-and-tours).

- **Didn't get the email?** Check your spam folder. While you are signed in with an unconfirmed address, a banner at the top of the app offers **Resend Confirmation**.
- **Link expired or already used?** The confirmation page lets you enter your email and click **Send a new link**.
- **Already confirmed?** Opening an old confirmation link simply takes you into the app.

![Sign-up flow: a confirmation email is sent, clicking its link confirms the address and opens the welcome page; if the email is missing or the link expired, you can resend it.](/diagrams/getting-started/gs-email-confirmation-flow.svg)

Until your address is confirmed, the banner reminds you that confirming unlocks all features. On some deployments signing in is blocked until you confirm; the sign-in page then tells you so.

## Signing in

Click **Log In** in the top bar and enter your email and password. After signing in you land on the page chosen under **Settings → Preferences → Home page** (see [Account Settings](/web/getting-started/account-settings/#preferences-1)).

![The finwave sign-in page: a Welcome back card with Email and Password fields, Forgot password?, Sign in, a Create an account link and Platform status below.](/screenshots/web/getting-started/gs-sign-in-page.png)

If you were sent a link to a page that needs you to be signed in, finwave returns you to that page after you sign in.

### When you get signed out

If your session runs out you'll see **"Your session has expired. Please log in again."** Sign in again — nothing you had already saved is lost. Unsaved edits in an open form may be lost, so save before leaving a tab idle for a long time.

## Resetting your password

1. On the sign-in page, click **Forgot password?**
2. Enter the email linked to your account and click **Send reset link**.
3. Open the email and follow the link. Enter a new password (at least 8 characters) and click **Reset password**.

For your privacy, the confirmation message after step 2 is the same whether or not the address has an account: *"If an account exists for that address, we've sent reset instructions."* It can take a few minutes to arrive — check your spam folder.

Reset links are only valid for a short time (about two hours). If yours has expired, request a new one.

![Password reset: request a reset link, always receive the same neutral reply, then use the emailed link within about two hours to set a new password.](/diagrams/getting-started/gs-password-reset-flow.svg)

To change a password you still know, use **Settings → Password & Security** instead.

## Email unsubscribe links

Every notification email ends with an unsubscribe link. It opens a finwave page that works **without signing in**, where you can:

- stop emails for that one category,
- **Unsubscribe from all emails**, or
- **Manage notification preferences** category by category.

Unsubscribing only stops email. In-app notifications (the bell) keep working. You can turn emails back on at any time in [Account Settings → Notifications](/web/getting-started/account-settings/#notifications).

## Can't reach finwave at all?

The sign-in page and the user menu both link to **Platform status** ([docs.finwave.io/status](/status/)). That page is served separately from the platform, so it still loads during an outage and shows whether finwave is up.

## Related

- [Quick Start](/web/getting-started/quickstart/) — from a new account to your first encounter
- [Account Settings](/web/getting-started/account-settings/) — profile, notifications and preferences
- [Getting Help](/web/getting-started/getting-help/) — reporting a problem
