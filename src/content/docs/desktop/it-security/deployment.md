---
title: "Deployment"
description: "Installing finlaunch across an organization, updates and per-user data"
sidebar:
  order: 3
quickRef:
  - "Installers: Windows .exe (wizard) and .msi, macOS .dmg (Apple Silicon and Intel, signed and notarized), Linux .deb/.rpm/.AppImage"
  - "Linux fleets: use the signed APT/RPM repositories so updates ride along with system upgrades"
  - "Each user signs in with their own finwave account; access is approved per account by a finwave admin"
  - "Per-user data lives in the OS app-data folder for com.finwave.desktop: encrypted database, .db_keys/, logs/"
  - "In-app updates (Windows .exe, macOS, AppImage): automatic by default, applied on restart; users can turn automatic updates off"
  - "The finwave server is fixed in the build; there is no server setting to manage"
  - "Not available yet: pre-configured silent installs, MDM/group-policy-managed settings, lockable settings"
---

In this guide you will learn:

- Which installer to use for managed installs
- How updates work and how to manage them
- What each user needs to do
- Where finlaunch stores per-user data

## Installers

| Platform | Files | Notes |
|---|---|---|
| Windows (x64) | `finlaunch_x.y.z_x64-setup.exe`, `finlaunch_x.y.z_x64_en-US.msi` | The MSI suits software-distribution tools. Edge WebView2 is required |
| macOS | `finlaunch_x.y.z_aarch64.dmg` (Apple Silicon), `finlaunch_x.y.z_x64.dmg` (Intel) | Signed with a Developer ID and notarized |
| Linux (x64) | `.deb`, `.rpm`, `.AppImage` | glibc 2.35 or newer; APT/RPM repositories available |

Download them from the [downloads page](/desktop/download/). For Linux, see [Linux Package Repository](/desktop/getting-started/linux-repo/). Step-by-step instructions are in [Installation](/desktop/getting-started/installation/).

## Updates

- **Windows `.exe`, macOS and Linux AppImage** use finlaunch's built-in updater. Update packages are signed and verified before install. **Automatic updates** is on by default: finlaunch checks on launch and every 6 hours, installs in the background and applies the update the next time the user restarts it. Users can turn this off under **Settings → Version and updates**; finlaunch then checks on launch only and installs when the user chooses.
- **Linux `.deb` and `.rpm`** installs update through the package manager. Use the finwave repositories so updates arrive with normal system upgrades.

![Windows exe, macOS and AppImage installs update through finlaunch's signed built-in updater; deb and rpm installs update through the finwave package repositories.](/diagrams/desktop/desk-deploy-update-channels.svg)

finlaunch never restarts itself to apply an update, so a running sync is not interrupted.

## Per-user setup

After installation, each user:

1. signs in with their own finwave account
2. requests finlaunch access if their account doesn't have it (a finwave administrator approves it)
3. chooses the populations to work with

See [Initial Setup](/desktop/getting-started/setup/). The finwave server is set in the build, so there is no server address to configure.

## Application data

finlaunch stores its data per operating-system user, in the application data folder for `com.finwave.desktop` (for example `%APPDATA%\com.finwave.desktop` on Windows, `~/Library/Application Support/com.finwave.desktop` on macOS, `~/.local/share/com.finwave.desktop` on Linux):

| Data | Location |
|---|---|
| Encrypted database (scans, manifests, sync state, storage connections) | Application data folder |
| Database encryption key | `.db_keys/` subfolder (restricted permissions on macOS and Linux) |
| Activity log | `logs/` subfolder, one file per day, kept 30 days |

![Per-user data: the com.finwave.desktop app data folder with the encrypted database, key folder and logs, plus webview storage and the OS keychain.](/diagrams/desktop/desk-deploy-per-user-data.svg)

Sign-in state, the sync key and preferences are kept in the app's webview storage, and a per-device ID in the operating-system keychain. finlaunch does not change the folders it scans. See [Security Model](/desktop/it-security/security-model/).

On Linux, finlaunch also adds an application-menu entry and icon under `~/.local/share/applications` and `~/.local/share/icons`.

## Not yet available

- Silent installation with pre-configured settings
- Settings managed through MDM or group policy
- Settings that users cannot change

## Related

- [Installation](/desktop/getting-started/installation/) -- download and install steps
- [Initial Setup](/desktop/getting-started/setup/) -- first-launch flow
- [Security Model](/desktop/it-security/security-model/) -- permissions and local data security
- [Network Requirements](/desktop/it-security/network/) -- hosts and firewall rules
