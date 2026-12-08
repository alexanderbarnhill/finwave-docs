---
title: "Installation"
description: "Download, install, system requirements and updates"
sidebar:
  order: 2
quickRef:
  - "Windows: finlaunch_x.y.z_x64-setup.exe (wizard) or _x64_en-US.msi (managed installs). Edge WebView2 is required"
  - "macOS: aarch64.dmg for Apple Silicon, x64.dmg for Intel. The app is signed and notarized by Apple"
  - "Linux: APT/RPM repository recommended. Manual .deb/.rpm/.AppImage also available (x64, glibc 2.35+)"
  - "Updates: Settings → Version and updates. Automatic updates are on by default and apply on the next restart"
  - "In-app updates cover the Windows .exe, macOS and Linux AppImage; .deb/.rpm installs update through the package manager"
  - "Local data lives in the OS app-data folder for com.finwave.desktop, not in your photo folders"
  - "First launch: sign in, request access if needed, choose populations"
---

In this guide you will learn:

- Which installer to download for your system
- How to install on Windows, macOS and Linux
- How finlaunch updates itself
- Where finlaunch keeps its local data

## Download

Download the installer from the [downloads page](/desktop/download/), which picks the right build for your system. The files are:

| Platform | File | Format |
|----------|------|--------|
| Windows | `finlaunch_x.y.z_x64-setup.exe` | Setup wizard |
| Windows | `finlaunch_x.y.z_x64_en-US.msi` | MSI package |
| macOS (Apple Silicon) | `finlaunch_x.y.z_aarch64.dmg` | Disk image |
| macOS (Intel) | `finlaunch_x.y.z_x64.dmg` | Disk image |
| Linux (x64) | `finlaunch_x.y.z_amd64.deb` / `finlaunch-x.y.z-1.x86_64.rpm` / `finlaunch_x.y.z_amd64.AppImage` | Package or portable image |

![Decision tree for choosing the finlaunch installer: Windows exe or msi, macOS aarch64 or x64 dmg, Linux repository, deb/rpm or AppImage.](/diagrams/desktop/desk-install-which-installer.svg)

:::tip
If your operating system warns you about the installer, consult your IT team or finwave support before continuing.
:::

## System requirements

| Requirement | Supported |
|-------------|-----------|
| Windows | Windows 10 or 11, x64, with Microsoft Edge WebView2 |
| macOS | Apple Silicon or Intel |
| Linux | x64 with glibc 2.35 or newer (for example Ubuntu 22.04+, Debian 12+, Fedora 36+) |
| Memory | 8 GB or more recommended for scans of 100,000+ images |
| Network | Needed to sign in, build manifests and sync. Scanning and discovery work offline |

## Install on Windows

1. Run the downloaded `.exe` installer.
2. Follow the setup wizard. The default installation folder is fine for most users.
3. If Microsoft Edge WebView2 is not installed, allow the installer to add it.
4. Click **Finish**.

Use the `.msi` package if your IT team deploys software centrally. See [Deployment](/desktop/it-security/deployment/).

## Install on macOS

1. Open the downloaded `.dmg` file.
2. Drag **finlaunch** into the **Applications** folder.
3. Open finlaunch from Applications.

Apple Silicon Macs use the `aarch64.dmg` build; Intel Macs use the `x64.dmg` build. The downloads page detects which you need.

## Install on Linux

### Recommended: package repository

Installing from the finwave package repository keeps finlaunch up to date with your other packages. See [Linux Package Repository](/desktop/getting-started/linux-repo/) for full instructions.

```bash
# Quick start — Debian/Ubuntu
curl -fsSL https://finwavepublic.blob.core.windows.net/apt/finwave-repo.gpg.key \
  | sudo gpg --dearmor -o /usr/share/keyrings/finwave-archive-keyring.gpg
echo "deb [arch=amd64 signed-by=/usr/share/keyrings/finwave-archive-keyring.gpg] https://finwavepublic.blob.core.windows.net/apt stable main" \
  | sudo tee /etc/apt/sources.list.d/finwave.list
sudo apt update && sudo apt install finlaunch
```

### Manual install

```bash
# Debian / Ubuntu
sudo apt install ./finlaunch_x.y.z_amd64.deb

# Fedora / RHEL
sudo dnf install ./finlaunch-x.y.z-1.x86_64.rpm
```

The `.AppImage` runs without installing or root access:

```bash
chmod +x finlaunch_x.y.z_amd64.AppImage
./finlaunch_x.y.z_amd64.AppImage
```

The first time it runs, finlaunch adds itself to your desktop's application menu. The menu entry points at the AppImage file, so keep the file where it is (or run it once more after moving it).

## Updates

finlaunch checks for new versions itself. Open **Settings** and find **Version and updates**:

- **Version** shows the installed version, with **Check now**.
- **Build** shows the exact build (commit, platform and build date), with a copy button for bug reports.
- **Automatic updates** (on by default) checks on launch and every 6 hours while finlaunch is open, and downloads and installs updates in the background. With it off, finlaunch checks on launch only and installs when you click **Update now**.

An installed update applies the next time you restart finlaunch. finlaunch never restarts on its own, so a running sync is not interrupted. When an update is ready, a banner offers **Restart now**.

![Update lifecycle: finlaunch checks on launch and every six hours, installs in the background, and applies the update only when you restart it.](/diagrams/desktop/desk-install-update-lifecycle.svg)

In-app updates are available for the Windows `.exe` install, macOS and the Linux AppImage. If you installed the `.deb` or `.rpm` package, update through your package manager.

## Where finlaunch keeps its data

finlaunch stores its encrypted database, encryption key and activity logs in the operating system's application data folder for `com.finwave.desktop`:

| OS | Folder |
|----|--------|
| Windows | `%APPDATA%\com.finwave.desktop` |
| macOS | `~/Library/Application Support/com.finwave.desktop` |
| Linux | `~/.local/share/com.finwave.desktop` |

finlaunch does not change the files in the folders you scan.

## First launch

On first launch you sign in with your finwave account. If finlaunch access is not yet enabled for your account, you can request it from the app. Then you choose the populations to work with. See [Initial Setup](/desktop/getting-started/setup/).

## Related

- [Initial Setup](/desktop/getting-started/setup/) -- sign in, request access and choose populations
- [Linux Package Repository](/desktop/getting-started/linux-repo/) -- APT and RPM setup
- [Deployment](/desktop/it-security/deployment/) -- installing across an organization
