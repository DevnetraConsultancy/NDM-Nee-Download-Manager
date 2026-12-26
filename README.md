<div align="center">

<img src="docs/images/hero.png" alt="Nee Download Manager — fast, free and open-source download manager for Windows" width="100%">

<br><br>

<a href="https://github.com/DevnetraConsultancy/NDM-Nee-Download-Manager/releases/latest"><img src="docs/images/button.png" alt="Download NDM 1.0.6 for Windows" height="56"></a>

[![Latest release](https://img.shields.io/github/v/release/DevnetraConsultancy/NDM-Nee-Download-Manager?label=release&color=E8B640&style=flat-square)](https://github.com/DevnetraConsultancy/NDM-Nee-Download-Manager/releases/latest)
[![Downloads](https://img.shields.io/github/downloads/DevnetraConsultancy/NDM-Nee-Download-Manager/total?color=E8B640&style=flat-square)](https://github.com/DevnetraConsultancy/NDM-Nee-Download-Manager/releases)
[![Build](https://img.shields.io/github/actions/workflow/status/DevnetraConsultancy/NDM-Nee-Download-Manager/ci.yml?branch=main&label=build%20%26%20tests&style=flat-square)](https://github.com/DevnetraConsultancy/NDM-Nee-Download-Manager/actions/workflows/ci.yml)
[![License: MIT](https://img.shields.io/badge/license-MIT-3FB950?style=flat-square)](LICENSE)
[![Platform](https://img.shields.io/badge/Windows%2010%20%7C%2011-x64-0078D4?style=flat-square&logo=windows&logoColor=white)](#-install)
[![C++17](https://img.shields.io/badge/C%2B%2B17-Win32%20native-00599C?style=flat-square&logo=cplusplus&logoColor=white)](#-build-from-source)
[![Stars](https://img.shields.io/github/stars/DevnetraConsultancy/NDM-Nee-Download-Manager?style=flat-square&color=E8B640)](https://github.com/DevnetraConsultancy/NDM-Nee-Download-Manager/stargazers)

<sub>[Features](#-features) &nbsp;·&nbsp; [Screenshots](#-screenshots) &nbsp;·&nbsp; [Compared with IDM](#-compared-with-idm) &nbsp;·&nbsp; [Install](#-install) &nbsp;·&nbsp; [Build](#-build-from-source) &nbsp;·&nbsp; [FAQ](#-faq)</sub>

<br>

<img src="docs/images/stats.png" alt="32 connections per file · 1000+ video and audio sites · 0 ads, trials or telemetry · 450+ automated checks per push" width="100%">

</div>

## <picture><source media="(prefers-color-scheme: dark)" srcset="docs/icons/dark/gauge.svg"><img src="docs/icons/light/gauge.svg" width="20" height="20" align="absmiddle" alt=""></picture> Why NDM

NDM does what a premium download manager does — splits every download over many
connections, catches downloads from your browser, puts a small download button on
videos, resumes after crashes and power cuts — and it is **free and MIT-licensed**.
The whole code base is here: a native C++17 / Win32 app, a Chrome / Edge / Firefox
extension and an offline installer.

Everything NDM shows is real. The quality list comes from the site itself, the audio
list shows the actual codec and bitrate of each track, sizes marked `~` are estimates
and unknown sizes stay blank. Nothing is invented to look good.

## <picture><source media="(prefers-color-scheme: dark)" srcset="docs/icons/dark/list-checks.svg"><img src="docs/icons/light/list-checks.svg" width="20" height="20" align="absmiddle" alt=""></picture> Features

<img src="docs/images/features.png" alt="Features: fast safe downloads, video audio photos, browser integration, full control, real scheduler, torrents built in" width="100%">

<details>
<summary><b>Full feature list</b></summary>

<table>
<tr>
<td width="50%" valign="top">

### <img src="docs/icons/zap.svg" width="20" align="top"> Fast, Safe Downloads
- Up to 32 connections per file (8 by default) with **dynamic segmentation** (idle connections take over the slowest part)
- Pause / resume, resume after restart, **resume after a power cut** (parts are flushed before progress is saved)
- **Refresh download address** — paste a new link for an expired one and continue where you stopped
- If a server changes the file, NDM notices (size, ETag, Last-Modified) instead of joining two versions
- One refused connection never fails the whole download; automatic retry with back-off
- Auto-resume when the network comes back or the PC wakes up

</td>
<td width="50%" valign="top">

### <img src="docs/icons/video.svg" width="20" align="top"> Video, Audio and Photos
- A small download button in the corner of videos on **YouTube, X, Instagram, Facebook, Reddit, TikTok** and most other sites
- **Best** quality first (up to 4K / 8K), then every resolution — video and audio merged into one file
- **Real audio list**: *Best Audio (Opus 160 kbps)*, the site's other tracks, and honest MP3 conversions marked *(converted)*
- Photos in full resolution (Instagram, X `orig`, Pinterest, Reddit)
- Multi-video X posts: the clicked video is the one you get

</td>
</tr>
<tr>
<td valign="top">

### <img src="docs/icons/globe.svg" width="20" align="top"> Browser Integration
- Chrome, Edge and Firefox extension: downloads are handed to NDM with cookies and referrer, so signed-in downloads work
- *Download with NDM* and *Download all links* in the right-click menu
- Leaves the browser alone when NDM is closed, for form (POST) results and in private windows
- Clipboard watching and drag-and-drop of links and `.torrent` files

</td>
<td valign="top">

### <img src="docs/icons/gauge.svg" width="20" align="top"> Control
- **Per-download speed limit** and **priority** (High / Normal / Low), changeable while downloading
- Global speed limit from the tray in one click
- **Scheduler**: start and stop times, days of the week, one-off dates, max simultaneous downloads
- When done: Sleep, Hibernate or Shut down — with a 30-second cancel window
- Queue order, search, Date column, categories
- **Drag finished files out** of the download window or the list: a plain drag moves the file (NDM follows it), Shift + drag copies it

</td>
</tr>
<tr>
<td valign="top">

### <img src="docs/icons/magnet.svg" width="20" align="top"> Torrents
- Magnet links and `.torrent` files (aria2 engine), with file selection
- Live speed limits, resume from the cached torrent even if the original link is gone

</td>
<td valign="top">

### <img src="docs/icons/shield.svg" width="20" align="top"> Privacy and Security
- No telemetry, no ads, no account
- Mark-of-the-Web on every file, so Windows SmartScreen checks downloads
- Cookies stored encrypted with Windows DPAPI; the browser bridge is a per-user pipe locked to your account
- Never overwrites a file without asking

</td>
</tr>
</table>

</details>

## <picture><source media="(prefers-color-scheme: dark)" srcset="docs/icons/dark/images.svg"><img src="docs/icons/light/images.svg" width="20" height="20" align="absmiddle" alt=""></picture> Screenshots

> Site content behind NDM's controls is blurred on purpose. The red numbers point at NDM's own controls.

<table>
<tr><td align="center"><img src="docs/images/app-main.png" alt="NDM main window" width="100%"><br><sub>Main window — categories, Date column, live status bar</sub></td></tr>
</table>

<img src="docs/images/drag-out.png" alt="Drag a finished file from the download window or the list onto a folder, the desktop or an app: a plain drag moves it, Shift + drag copies it" width="100%">

<img src="docs/images/legend.png" alt="What the numbers mean: 1 download button, 2 best quality first, 3 real audio tracks, 5 photo button, 6 download window, 7 completion notice, 8 save dialog" width="100%">

**X (Twitter) — video and photo**
<img src="docs/images/collage-x.png" alt="NDM on X: video quality list and photo download" width="100%">

**Instagram — reel and photo**
<img src="docs/images/collage-instagram.png" alt="NDM on Instagram: reel quality list and photo download" width="100%">

**YouTube (up to 4K) and Facebook reels**
<img src="docs/images/collage-youtube-facebook.png" alt="NDM on YouTube and Facebook" width="100%">

<table>
<tr>
<td width="60%"><img src="docs/images/app-download-window.png" alt="Download window tabs" width="100%"><br><sub>Download window: status, per-download Speed Limiter, Options on completion</sub></td>
<td width="40%"><img src="docs/images/app-scheduler.png" alt="Scheduler" width="100%"><br><sub>Scheduler</sub><br><br><img src="docs/images/app-dialog.png" alt="Themed dialog" width="100%"><br><sub>Every dialog follows the dark theme</sub></td>
</tr>
</table>

## <picture><source media="(prefers-color-scheme: dark)" srcset="docs/icons/dark/scale.svg"><img src="docs/icons/light/scale.svg" width="20" height="20" align="absmiddle" alt=""></picture> Compared with IDM

Internet Download Manager is the best-known download manager on Windows. Here is a
factual, feature-by-feature comparison. If you spot an error, please open an issue.

<img src="docs/images/compare.png" alt="Feature comparison of NDM and IDM" width="100%">

<details>
<summary><b>Same table as text</b></summary>

| | NDM | IDM |
|---|:---:|:---:|
| Price | <img src="docs/icons/check.svg" width="16"> Free | Paid licence (trial first) |
| Source code | <img src="docs/icons/check.svg" width="16"> Open (MIT) | <img src="docs/icons/x.svg" width="16"> Closed |
| Ads, trial or registration prompts | <img src="docs/icons/check.svg" width="16"> None | <img src="docs/icons/x.svg" width="16"> Trial / registration prompts |
| Multi-connection downloads, dynamic segmentation | <img src="docs/icons/check.svg" width="16"> | <img src="docs/icons/check.svg" width="16"> |
| Browser capture (Chrome, Edge, Firefox) | <img src="docs/icons/check.svg" width="16"> | <img src="docs/icons/check.svg" width="16"> |
| Video download button with quality list | <img src="docs/icons/check.svg" width="16"> | <img src="docs/icons/check.svg" width="16"> |
| Audio list with real codec and bitrate | <img src="docs/icons/check.svg" width="16"> | <img src="docs/icons/minus.svg" width="16"> Limited |
| Full-resolution photo button | <img src="docs/icons/check.svg" width="16"> | <img src="docs/icons/minus.svg" width="16"> Limited |
| BitTorrent and magnet links | <img src="docs/icons/check.svg" width="16"> Built in | <img src="docs/icons/x.svg" width="16"> |
| Per-download speed limit | <img src="docs/icons/check.svg" width="16"> | <img src="docs/icons/check.svg" width="16"> |
| Download priority (High / Normal / Low) | <img src="docs/icons/check.svg" width="16"> | <img src="docs/icons/minus.svg" width="16"> Queue order only |
| Scheduler and shut down when done | <img src="docs/icons/check.svg" width="16"> | <img src="docs/icons/check.svg" width="16"> |
| Refresh an expired download address | <img src="docs/icons/check.svg" width="16"> | <img src="docs/icons/check.svg" width="16"> |
| Power-cut-safe resume (flushed parts, list backup) | <img src="docs/icons/check.svg" width="16"> | <img src="docs/icons/minus.svg" width="16"> Not documented |
| Code you can audit and build yourself | <img src="docs/icons/check.svg" width="16"> | <img src="docs/icons/x.svg" width="16"> |
| Signed installer | <img src="docs/icons/x.svg" width="16"> Not yet | <img src="docs/icons/check.svg" width="16"> |
| Firefox add-on that stays installed | <img src="docs/icons/minus.svg" width="16"> Temporary for now | <img src="docs/icons/check.svg" width="16"> |
| Site grabber (crawl a whole site) | <img src="docs/icons/minus.svg" width="16"> Page links only | <img src="docs/icons/check.svg" width="16"> |

</details>

<sub>IDM and Internet Download Manager are trademarks of Tonec Inc. NDM is an independent
project and is not affiliated with, endorsed by or derived from Tonec Inc. or IDM.
Comparison made in November 2026 from public information; corrections are welcome.</sub>

## <picture><source media="(prefers-color-scheme: dark)" srcset="docs/icons/dark/thumbs-up.svg"><img src="docs/icons/light/thumbs-up.svg" width="20" height="20" align="absmiddle" alt=""></picture> Pros and Cons

<table>
<tr>
<td width="50%" valign="top">

**<img src="docs/icons/check.svg" width="16" align="top"> Pros**
- Free and open source under MIT — use it at work, fork it, ship it
- Native C++ / Win32: small memory use, starts instantly
- Video, audio, photos, files and torrents in one app
- Honest quality and audio lists, real sizes
- Careful with your data: power-cut-safe, never overwrites silently
- One offline installer, nothing downloaded during setup

</td>
<td width="50%" valign="top">

**<img src="docs/icons/x.svg" width="16" align="top"> Cons (today)**
- Windows only (10 / 11, 64-bit)
- Installer not code-signed yet, so SmartScreen warns on first run
- Browser extension is loaded unpacked; on Firefox it is temporary until it is signed by Mozilla
- Installer is about 120 MB because it bundles FFmpeg, yt-dlp, Deno and aria2
- Video sites change often; NDM keeps yt-dlp up to date, but a site can break for a short time

</td>
</tr>
</table>

## <picture><source media="(prefers-color-scheme: dark)" srcset="docs/icons/dark/download.svg"><img src="docs/icons/light/download.svg" width="20" height="20" align="absmiddle" alt=""></picture> Install

1. Download **`NDM-1.0.6-x64-Setup.exe`** from the [latest release](https://github.com/DevnetraConsultancy/NDM-Nee-Download-Manager/releases/latest) and run it. It installs offline to `C:\Program Files\Devnetra\NDM` and shows up in *Apps & features* (also in tools such as Revo Uninstaller).
   SmartScreen may say *Windows protected your PC* because the installer is not signed yet: choose **More info → Run anyway**. You can check the file against the SHA-256 on the release page.
2. On first start NDM asks whether to start with Windows and to capture browser downloads.

### <picture><source media="(prefers-color-scheme: dark)" srcset="docs/icons/dark/badge-check.svg"><img src="docs/icons/light/badge-check.svg" width="20" height="20" align="absmiddle" alt=""></picture> Verify Your Download

| File | SHA-256 |
| --- | --- |
| `NDM-1.0.6-x64-Setup.exe` | `697c0f0728e9f6bd5816da118c2ba16ade6508e347eed9503cf50605c9173a18` |

```powershell
Get-FileHash .\NDM-1.0.6-x64-Setup.exe
```

### <picture><source media="(prefers-color-scheme: dark)" srcset="docs/icons/dark/puzzle.svg"><img src="docs/icons/light/puzzle.svg" width="20" height="20" align="absmiddle" alt=""></picture> Add the Browser Extension

| Browser | Steps |
|---|---|
| Chrome / Edge | Open `chrome://extensions` (or `edge://extensions`), turn on **Developer mode**, then drag `C:\Program Files\Devnetra\NDM\ext\chrome` onto the page (or **Load unpacked**). |
| Firefox | `about:debugging` → **This Firefox** → **Load Temporary Add-on** → `C:\Program Files\Devnetra\NDM\ext\firefox\manifest.json`. Firefox removes temporary add-ons when it closes; load it again after a restart. |

### <picture><source media="(prefers-color-scheme: dark)" srcset="docs/icons/dark/trash-2.svg"><img src="docs/icons/light/trash-2.svg" width="20" height="20" align="absmiddle" alt=""></picture> Uninstall

*Apps & features* → NDM → Uninstall. You are asked whether to remove your download list and settings too; downloaded files are never touched. Silent uninstall: `Uninstall.exe /S` (add `/removedata` to remove settings as well).

## <picture><source media="(prefers-color-scheme: dark)" srcset="docs/icons/dark/hammer.svg"><img src="docs/icons/light/hammer.svg" width="20" height="20" align="absmiddle" alt=""></picture> Build from Source

Requirements: Visual Studio 2022 Build Tools (C++ x64), CMake 3.20+, Ninja, PowerShell 5.1, Python 3 and Node.js for the tests.

```powershell
# third-party tools (pinned versions, SHA-256 verified)
powershell -ExecutionPolicy Bypass -File tools\fetch_tools.ps1
powershell -ExecutionPolicy Bypass -File tools\fetch_aria2.ps1

# full build + offline installer -> dist\NDM-1.0.6-x64-Setup.exe
build_sfx.bat

# developer build only (no installer)
tools\dev_build.bat build_dev
```

Set `NDM_SIGN_CERT` (and optionally `NDM_SIGN_TIMESTAMP`) to code-sign the installer.

### <picture><source media="(prefers-color-scheme: dark)" srcset="docs/icons/dark/flask-conical.svg"><img src="docs/icons/light/flask-conical.svg" width="20" height="20" align="absmiddle" alt=""></picture> Tests

More than 450 automated checks run on every push ([CI](.github/workflows/ci.yml)); see [`tests/README.md`](tests/README.md).

| Suite | What it covers |
|---|---|
| Engine fault tests | A local server that breaks on purpose: dropped ranges, changed files, CDN ETags, refused connections, speed limits and priorities measured on the wire |
| Queue | Power-cut recovery of the download list, scheduler maths, refresh address, auto-retry |
| Extension | Capture rules, cookies (SameSite), media button, quality and audio lists, Chrome and Firefox copies |
| UI logic, uninstaller, loopback server | Dialog rules, settings round-trips, safe data removal, playlist server |

## <picture><source media="(prefers-color-scheme: dark)" srcset="docs/icons/dark/workflow.svg"><img src="docs/icons/light/workflow.svg" width="20" height="20" align="absmiddle" alt=""></picture> How It Works

<img src="docs/images/arch.png" alt="Browser extension talks to NDMMsgHost.exe over native messaging, which talks to NDMan.exe over a per-user pipe; NDMan runs the WinHTTP engine, yt-dlp + FFmpeg and aria2" width="100%">

```
src/
  common/      shared types, Mark-of-the-Web
  network/     WinHTTP segmented engine, bandwidth allocator
  core/        NDMan.exe, queue, settings
  scheduler/   schedule maths
  media/       yt-dlp / FFmpeg runner, loopback playlist server
  torrent/     aria2 engine
  ui/          Win32 UI (dark + gold theme)
  msghost/     native messaging host and pipe server
  browser_ext/ Chrome / Edge (MV3) and Firefox (MV2) extension
  shellext/    Explorer context menu
  installer/   offline self-extracting installer
  uninstaller/ Uninstall.exe
```

## <picture><source media="(prefers-color-scheme: dark)" srcset="docs/icons/dark/circle-question-mark.svg"><img src="docs/icons/light/circle-question-mark.svg" width="20" height="20" align="absmiddle" alt=""></picture> FAQ

<details><summary><b>Is NDM really free? What is the catch?</b></summary>

It is free and MIT-licensed. There are no ads, no telemetry, no paid tier and no account.
</details>

<details><summary><b>Why does Windows warn about the installer?</b></summary>

The installer is not code-signed yet. Signing certificates cost money and need company verification; it is planned. Until then, check the SHA-256 on the release page and choose *More info → Run anyway*.
</details>

<details><summary><b>Which sites work for video?</b></summary>

Every site supported by [yt-dlp](https://github.com/yt-dlp/yt-dlp) (well over a thousand), plus plain video files and HLS / DASH streams on other pages. DRM-protected streams (Netflix, Prime Video and similar) are not supported.
</details>

<details><summary><b>Is downloading videos legal?</b></summary>

Download only what you have the right to download, and follow each site's terms. NDM is a tool; you are responsible for how you use it.
</details>

## <picture><source media="(prefers-color-scheme: dark)" srcset="docs/icons/dark/git-pull-request.svg"><img src="docs/icons/light/git-pull-request.svg" width="20" height="20" align="absmiddle" alt=""></picture> Contributing

Bug reports, site fixes and translations are welcome — see [CONTRIBUTING.md](CONTRIBUTING.md).
Security issues: please follow [SECURITY.md](SECURITY.md) instead of opening a public issue.

## <picture><source media="(prefers-color-scheme: dark)" srcset="docs/icons/dark/package.svg"><img src="docs/icons/light/package.svg" width="20" height="20" align="absmiddle" alt=""></picture> Third-party Software

NDM bundles separate programs that keep their own licences: yt-dlp (Unlicense), FFmpeg
(LGPL v3 build), aria2 (GPL-2.0), Deno (MIT). Details and source offers are in
[THIRD_PARTY_NOTICES.txt](THIRD_PARTY_NOTICES.txt). README icons are from [Lucide](https://lucide.dev) (ISC).

## <picture><source media="(prefers-color-scheme: dark)" srcset="docs/icons/dark/file-text.svg"><img src="docs/icons/light/file-text.svg" width="20" height="20" align="absmiddle" alt=""></picture> License

Released under the [MIT License](LICENSE).

## <picture><source media="(prefers-color-scheme: dark)" srcset="docs/icons/dark/building-2.svg"><img src="docs/icons/light/building-2.svg" width="20" height="20" align="absmiddle" alt=""></picture> About

<table>
  <tr>
    <td width="270" align="center" valign="middle">
      <picture>
        <source media="(prefers-color-scheme: dark)" srcset="docs/brand/devnetra-main-white.svg">
        <img src="docs/brand/devnetra-main-black.svg" alt="Devnetra Consultancy" width="240">
      </picture>
    </td>
    <td valign="middle">
      <strong>Devnetra Consultancy</strong> designs and builds thoughtful, privacy-first software.<br>
      NDM answers a simple question: why should a good download manager cost money?
    </td>
  </tr>
</table>

### <picture><source media="(prefers-color-scheme: dark)" srcset="docs/icons/dark/layout-grid.svg"><img src="docs/icons/light/layout-grid.svg" width="20" height="20" align="absmiddle" alt=""></picture> More from Devnetra

<table>
<tr><th colspan="3" align="left"><br>Web Apps</th></tr>
<tr>
<td width="64" align="center"><a href="https://devnetra.in/sentinel"><img src="docs/logos/sentinel.png" width="36" height="36" alt="Sentinel logo"></a></td>
<td width="190"><a href="https://devnetra.in/sentinel"><b>Sentinel</b></a></td>
<td width="584">Geography, polity, maths, reasoning and static GK in one app</td>
</tr>
<tr>
<td width="64" align="center"><a href="https://devnetra.in/products/neeline"><img src="docs/logos/neeline.png" width="36" height="36" alt="NeeLine logo"></a></td>
<td width="190"><a href="https://devnetra.in/products/neeline"><b>NeeLine</b></a></td>
<td width="584">All of history on one number line</td>
</tr>
<tr>
<td width="64" align="center"><a href="https://devnetra.in/products/godwatch"><img src="docs/logos/godwatch.png" width="36" height="36" alt="GodWatch logo"></a></td>
<td width="190"><a href="https://devnetra.in/products/godwatch"><b>GodWatch</b></a></td>
<td width="584">A daily habit tracker with streaks and analytics</td>
</tr>
<tr>
<td width="64" align="center"><a href="https://devnetra.in/products/familyvista"><img src="docs/logos/familyvista.png" width="36" height="36" alt="FamilyVista logo"></a></td>
<td width="190"><a href="https://devnetra.in/products/familyvista"><b>FamilyVista</b></a></td>
<td width="584">Private family photo albums, shared by email</td>
</tr>
<tr>
<td width="64" align="center"><a href="https://devnetra.in/products/gammagym"><img src="docs/logos/gammagym.png" width="36" height="36" alt="GammaGym logo"></a></td>
<td width="190"><a href="https://devnetra.in/products/gammagym"><b>GammaGym</b></a></td>
<td width="584">A gym plan on your phone, set by set</td>
</tr>
<tr><th colspan="3" align="left"><br>Chrome Extensions</th></tr>
<tr>
<td width="64" align="center"><a href="https://github.com/DevnetraConsultancy/Sutra-Fast-Bookmark-Manager"><img src="docs/logos/sutra.png" width="36" height="36" alt="Sutra logo"></a></td>
<td width="190"><a href="https://github.com/DevnetraConsultancy/Sutra-Fast-Bookmark-Manager"><b>Sutra</b></a></td>
<td width="584">A fast, private new tab with your bookmarks in groups</td>
</tr>
<tr>
<td width="64" align="center"><a href="https://github.com/DevnetraConsultancy/Smriti-Auto-Fast-Browser-Form-Filler"><img src="docs/logos/smriti.png" width="36" height="36" alt="Smriti logo"></a></td>
<td width="190"><a href="https://github.com/DevnetraConsultancy/Smriti-Auto-Fast-Browser-Form-Filler"><b>Smriti</b></a></td>
<td width="584">A private form filler: one click fills the whole form</td>
</tr>
<tr>
<td width="64" align="center"><a href="https://github.com/DevnetraConsultancy/Kshan"><img src="docs/logos/kshan.png" width="36" height="36" alt="Kshan logo"></a></td>
<td width="190"><a href="https://github.com/DevnetraConsultancy/Kshan"><b>Kshan</b></a></td>
<td width="584">Screenshots of any area or a whole page, in one click</td>
</tr>
<tr>
<td width="64" align="center"><a href="https://github.com/DevnetraConsultancy/Vismriti"><img src="docs/logos/vismriti.png" width="36" height="36" alt="Vismriti logo"></a></td>
<td width="190"><a href="https://github.com/DevnetraConsultancy/Vismriti"><b>Vismriti</b></a></td>
<td width="584">A cache cleaner that keeps you signed in</td>
</tr>
</table>

See them all at [devnetra.in/products](https://devnetra.in/products).

<div align="center">

<br>

If NDM saves you time, star the repository and tell a friend who still waits for downloads.

<a href="https://devnetra.in/connect?product=NDM"><img src="docs/connect.svg" alt="Connect with Us" height="52"></a>

<br><br>

<sub>Released under the <a href="LICENSE">MIT License</a> · © 2026 Devnetra Consultancy · Icons by <a href="https://lucide.dev">Lucide</a>, under the <a href="docs/icons/LICENSE.txt">ISC License</a></sub>

</div>
