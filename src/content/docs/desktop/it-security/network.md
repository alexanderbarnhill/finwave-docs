---
title: "Network Requirements"
description: "Hosts finlaunch connects to, firewall rules and telemetry policy"
sidebar:
  order: 4
quickRef:
  - "Outbound HTTPS (443) only; finlaunch listens on no ports"
  - "finwave.io: sign-in, access checks, catalog and user lookups, sync, cloud scans, support uploads"
  - "*.blob.core.windows.net: photo uploads to finwave's storage, and your own Azure storage accounts if you add them"
  - "finwavepublic.blob.core.windows.net: update checks and downloads (also the APT/RPM repositories and installers)"
  - "server.arcgisonline.com: map tiles where finlaunch shows a map. fonts.googleapis.com / fonts.gstatic.com: interface font"
  - "No third-party analytics or crash reporting. Opt-in diagnostics (linked to your account) go only to finwave"
  - "Offline: scans and discovery work; sign-in, manifest previews, approval and sync need finwave"
---

In this guide you will learn:

- Which hosts finlaunch connects to, and why
- What firewall rules are needed
- What finlaunch sends about itself

## Hosts

All connections are outbound HTTPS on port 443.

| Host | Used for |
|---|---|
| `finwave.io` | Sign-in and session renewal, the access check and sync key, population catalog, user and location lookups, sync (encounters, upload sessions, commits), cloud scan jobs, manifest registration, and support uploads (logs, diagnostics) |
| `*.blob.core.windows.net` | Photo uploads go directly to finwave's Azure storage using short-lived upload links. If you add Azure storage connections, finlaunch also browses those accounts directly. |
| `finwavepublic.blob.core.windows.net` | Update checks and update downloads (also hosts the APT/RPM repositories and installers). Covered by `*.blob.core.windows.net`; list it separately if you allow named storage accounts only |
| `server.arcgisonline.com` | Map tiles, when finlaunch shows a map (location picker, pre-sync review map) |
| `fonts.googleapis.com`, `fonts.gstatic.com` | The interface font |

![Hosts finlaunch connects to over outbound HTTPS 443: finwave.io, Azure blob storage, the public release storage, map tiles and fonts; no inbound connections.](/diagrams/desktop/desk-net-hosts.svg)

Links to documentation (`docs.finwave.io`) open in your default browser, not in finlaunch.

## Firewall rules

| Direction | Protocol | Port | Destination |
|---|---|---|---|
| Outbound | HTTPS | 443 | The hosts above |

No inbound rules are required. finlaunch does not listen on any port or accept incoming connections.

:::tip
If photo uploads fail while everything else works, check that `*.blob.core.windows.net` is allowed. Uploads go straight to Azure storage, not through `finwave.io`.
:::

## Telemetry

finlaunch includes no third-party analytics, usage tracking or crash reporting services.

**Diagnostics (linked to your account)** is an opt-in setting, off by default. When it is on, finlaunch sends error and warning counts by category, the app version, build and platform to finwave when it starts. Sending logs is always a manual action. See [Diagnostics and Support Data](/desktop/it-security/diagnostics/).

## Transport security

The finwave server and Azure storage are reached over HTTPS only.

## Working offline

Scans of local folders and discovery run without a network connection. Signing in, building a manifest preview (which reads the population catalog and identifier rules), approving, syncing and cloud scans need a connection to finwave. If finlaunch can't reach finwave when it starts, it lets you into the app with your existing session so local work can continue.

## Related

- [Security Model](/desktop/it-security/security-model/) -- permissions and local encryption
- [Diagnostics and Support Data](/desktop/it-security/diagnostics/) -- what can be sent to finwave
- [Deployment](/desktop/it-security/deployment/) -- installing across an organization
