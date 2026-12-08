---
title: "Download"
description: "Download finlaunch for Windows, macOS, or Linux"
sidebar:
  order: 1
quickRef:
  - "Detects your OS and offers the latest release, read from latest.json on the public release storage"
  - "Windows: .exe (setup wizard) or .msi (managed installs)"
  - "macOS: aarch64.dmg for Apple Silicon, x64.dmg for Intel"
  - "Linux: .deb / .rpm / .AppImage (x64, glibc 2.35+). Recommended: the APT or RPM repository"
  - "After installing, sign in with your finwave account; finlaunch access is enabled per account on request"
  - "Updates install from inside the app (Settings → Version and updates), except .deb/.rpm installs, which update through the package manager"
---

## finlaunch

<p id="detected-os" style="opacity: 0.6; font-size: 14px; margin-bottom: 24px;"></p>

<div id="loading-state" style="padding: 24px 0; opacity: 0.5;">
  Loading latest release...
</div>

<div id="download-links" style="display: none;">

### Recommended for you

<div id="primary-download"></div>

### All platforms

<div id="all-downloads" style="margin-top: 16px;"></div>

</div>

<div id="error-state" style="display: none; padding: 16px; border-radius: 8px; font-size: 14px;">
  Unable to load download information. Please try again later.
</div>

<script type="text/javascript">
(function() {
  var RELEASES_BASE = 'https://finwavepublic.blob.core.windows.net/desktop-releases';

  var PLATFORMS = [
    ['windows-x64',   'Windows (x64)',            '.exe,.msi'],
    ['macos-arm64',   'macOS (Apple Silicon)',     '.dmg'],
    ['macos-x64',     'macOS (Intel)',             '.dmg'],
    ['linux-x64',     'Linux (x64)',               '.AppImage,.deb,.rpm']
  ];

  function detectPlatform() {
    var ua = navigator.userAgent.toLowerCase();
    if (ua.indexOf('win') !== -1) return 'windows-x64';
    if (ua.indexOf('mac') !== -1 || ua.indexOf('darwin') !== -1) {
      // Apple Silicon Macs report maxTouchPoints > 0 even on "MacIntel" platform string
      if (typeof navigator.maxTouchPoints === 'number' && navigator.maxTouchPoints > 0) {
        return 'macos-arm64';
      }
      return 'macos-arm64';  // Default to Apple Silicon for modern Macs
    }
    if (ua.indexOf('linux') !== -1) return 'linux-x64';
    return null;
  }

  function makeFilename(version, key, ext) {
    if (ext === '.exe') return 'finlaunch_' + version + '_x64-setup.exe';
    if (ext === '.msi') return 'finlaunch_' + version + '_x64_en-US.msi';
    if (ext === '.dmg' && key === 'macos-arm64') return 'finlaunch_' + version + '_aarch64.dmg';
    if (ext === '.dmg' && key === 'macos-x64') return 'finlaunch_' + version + '_x64.dmg';
    if (ext === '.deb') return 'finlaunch_' + version + '_amd64.deb';
    if (ext === '.rpm') return 'finlaunch-' + version + '-1.x86_64.rpm';
    if (ext === '.AppImage') return 'finlaunch_' + version + '_amd64.AppImage';
    return '';
  }

  function loadRelease() {
    var loadingEl  = document.getElementById('loading-state');
    var linksEl    = document.getElementById('download-links');
    var errorEl    = document.getElementById('error-state');
    var primaryEl  = document.getElementById('primary-download');
    var allEl      = document.getElementById('all-downloads');
    var osEl       = document.getElementById('detected-os');
    var userPlatform = detectPlatform();

    fetch(RELEASES_BASE + '/latest.json')
      .then(function(r) { if (!r.ok) throw new Error(); return r.json(); })
      .then(function(release) {
        var version = release.version;

        if (userPlatform) {
          for (var i = 0; i < PLATFORMS.length; i++) {
            if (PLATFORMS[i][0] === userPlatform) {
              osEl.textContent = 'Detected: ' + PLATFORMS[i][1];
              break;
            }
          }
        }

        var primaryHtml = '';
        var tableHtml = '<table><thead><tr><th>Platform</th><th>Downloads</th></tr></thead><tbody>';

        for (var i = 0; i < PLATFORMS.length; i++) {
          var key = PLATFORMS[i][0];
          var label = PLATFORMS[i][1];
          var exts = PLATFORMS[i][2].split(',');
          var baseUrl = release.platforms[key];
          if (!baseUrl) continue;

          var links = '';
          for (var j = 0; j < exts.length; j++) {
            var fn = makeFilename(version, key, exts[j]);
            if (!fn) continue;
            var url = baseUrl + fn;
            var extLabel = exts[j].replace('.', '').toUpperCase();
            links += '<a href="' + url + '" style="display:inline-block;margin:4px 8px 4px 0;padding:6px 14px;border-radius:6px;background:rgba(109,151,207,0.15);color:#6d97cf;text-decoration:none;font-size:13px;border:1px solid rgba(109,151,207,0.3);">' + extLabel + '</a>';
          }

          tableHtml += '<tr><td>' + label + '</td><td>' + links + '</td></tr>';

          if (key === userPlatform) {
            primaryHtml = '<div style="padding:20px;border-radius:10px;border:1px solid rgba(109,151,207,0.3);background:rgba(109,151,207,0.08);margin-bottom:24px;">'
              + '<strong style="font-size:16px;">' + label + '</strong>'
              + '<span style="opacity:0.5;font-size:13px;margin-left:8px;">v' + version + '</span>'
              + '<div style="margin-top:12px;">' + links + '</div>'
              + '</div>';
          }
        }

        tableHtml += '</tbody></table>';

        primaryEl.innerHTML = primaryHtml || '<p style="opacity:0.5;font-size:14px;">Could not detect your platform. Choose from the list below.</p>';
        allEl.innerHTML = tableHtml;
        loadingEl.style.display = 'none';
        linksEl.style.display = 'block';
      })
      .catch(function() {
        loadingEl.style.display = 'none';
        errorEl.style.display = 'block';
      });
  }

  if (document.readyState === 'loading') {
    document.addEventListener('DOMContentLoaded', loadRelease);
  } else {
    loadRelease();
  }
})();
</script>

---

## System requirements

| Platform | Supported |
|----------|-----------|
| Windows | Windows 10 or 11, x64, with Microsoft Edge WebView2 |
| macOS | Apple Silicon or Intel |
| Linux | x64 with glibc 2.35 or newer (for example Ubuntu 22.04+, Debian 12+, Fedora 36+) |
| Memory | 8 GB or more recommended for scans of 100,000+ images |
| Network | Needed to sign in, build manifests and sync |

:::note
finlaunch access is enabled per finwave account. If your account doesn't have it yet, you can request it from the app after signing in. See [Initial Setup](/desktop/getting-started/setup/).
:::

## Next steps

- [Installation guide](/desktop/getting-started/installation/) — platform-specific install instructions and updates
- [Linux Package Repository](/desktop/getting-started/linux-repo/) — install and update through APT or RPM
- [Initial setup](/desktop/getting-started/setup/) — sign in, request access and choose populations
- [What is finlaunch?](/desktop/getting-started/what-is-it/) — purpose and workflow overview
