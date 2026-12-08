---
title: "Linux Package Repository"
description: "Set up the finwave APT or RPM repository for automatic updates"
sidebar:
  order: 3
quickRef:
  - "Recommended way to install finlaunch on Linux: updates arrive with your normal package upgrades"
  - "APT (Debian/Ubuntu/Pop!_OS/Mint): import GPG key, add repo, apt update + install finlaunch"
  - "RPM (Fedora/RHEL/CentOS Stream/openSUSE): import key, drop /etc/yum.repos.d/finwave.repo (repo_gpgcheck=1, gpgcheck=0), dnf install finlaunch"
  - "Updates ride along with normal apt upgrade / dnf upgrade"
  - "Check the installed version: apt policy finlaunch (APT) or rpm -q finlaunch (RPM)"
  - "x64 only; packages are built for glibc 2.35+ (Ubuntu 22.04+, Debian 12+, Fedora 36+)"
  - "Switching from a manual .deb/.rpm install: adding the repo takes over future updates; your scans and manifests are kept"
---

finwave publishes signed APT (Debian/Ubuntu) and RPM (Fedora/RHEL) repositories so you can install and update finlaunch through your system package manager. Packages are built for x64 systems with glibc 2.35 or newer (for example Ubuntu 22.04+, Debian 12+, Fedora 36+).

## APT (Debian, Ubuntu, Pop!_OS, Mint)

### Add the repository

```bash
# Import the signing key
curl -fsSL https://finwavepublic.blob.core.windows.net/apt/finwave-repo.gpg.key \
  | sudo gpg --dearmor -o /usr/share/keyrings/finwave-archive-keyring.gpg

# Add the repository
echo "deb [arch=amd64 signed-by=/usr/share/keyrings/finwave-archive-keyring.gpg] https://finwavepublic.blob.core.windows.net/apt stable main" \
  | sudo tee /etc/apt/sources.list.d/finwave.list
```

### Install

```bash
sudo apt update
sudo apt install finlaunch
```

### Update

finlaunch is updated alongside your other packages:

```bash
sudo apt update && sudo apt upgrade
```

---

## RPM (Fedora, RHEL, CentOS Stream, openSUSE)

### Add the repository

```bash
# Import the signing key
sudo rpm --import https://finwavepublic.blob.core.windows.net/rpm/finwave-repo.gpg.key

# Add the repository
sudo tee /etc/yum.repos.d/finwave.repo <<'EOF'
[finwave]
name=finwave finlaunch
baseurl=https://finwavepublic.blob.core.windows.net/rpm
enabled=1
gpgcheck=0
repo_gpgcheck=1
gpgkey=https://finwavepublic.blob.core.windows.net/rpm/finwave-repo.gpg.key
EOF
```

The repository metadata is signed with the finwave key (`repo_gpgcheck=1`), and the metadata records a checksum for every package. The individual `.rpm` files are not signed, so `gpgcheck` is off; with `gpgcheck=1`, `dnf` refuses to install them.

![Trust chain: the finwave key signs the repository metadata, which carries a checksum for each package; dnf verifies both.](/diagrams/desktop/desk-linuxrepo-trust-chain.svg)

### Install

```bash
# Fedora / RHEL 8+
sudo dnf install finlaunch

# Older RHEL / CentOS
sudo yum install finlaunch
```

### Update

finlaunch is updated alongside your other packages:

```bash
sudo dnf upgrade finlaunch
```

---

## Verifying the installation

After installing, check which version the package manager installed:

```bash
# APT
apt policy finlaunch

# RPM
rpm -q finlaunch
```

The version is also shown in finlaunch under **Settings → Version and updates**.

## Switching from manual install

If you previously installed finlaunch from a downloaded `.deb` or `.rpm` file, adding the repository takes over future updates. Your scans, manifests and settings live in finlaunch's application data folder (`~/.local/share/com.finwave.desktop`) and are kept.

## Related

- [Installation guide](/desktop/getting-started/installation/) -- platform-specific install instructions
- [Initial setup](/desktop/getting-started/setup/) -- first-launch configuration
- [Deployment](/desktop/it-security/deployment/) -- installing across an organization
