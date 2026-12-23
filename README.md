<div align="center">

<br />

<img src="public/museprime-logo-rounded.png" alt="MusePrime" width="128" height="128" />

# MusePrime

### One app. Every Muse account. Zero tab chaos.

A free, local-first multi-account client for **Muse** on **Windows** and **Android** —<br />
no browser tab clutter, no ads, no extra sign-up.

<br />

[![Download for Windows](https://img.shields.io/badge/Download_for-Windows_x64-2563eb?style=for-the-badge&logo=windows&logoColor=white)](https://github.com/shihabx01/museprime/releases/latest)
&nbsp;
[![Download for Android](https://img.shields.io/badge/Download_for-Android_APK-16a34a?style=for-the-badge&logo=android&logoColor=white)](https://github.com/shihabx01/museprime/releases/latest)

<br />

[![Release](https://img.shields.io/github/v/release/shihabx01/museprime?style=flat-square&color=2563eb&label=Version)](https://github.com/shihabx01/museprime/releases)
[![Platforms](https://img.shields.io/badge/Platforms-Windows%20%7C%20Android-0ea5e9?style=flat-square)](#%EF%B8%8F-download)
[![License](https://img.shields.io/badge/License-Apache_2.0-10b981?style=flat-square)](LICENSE)
[![Build & Release](https://github.com/shihabx01/museprime/actions/workflows/release.yml/badge.svg)](https://github.com/shihabx01/museprime/actions/workflows/release.yml)
[![Stars](https://img.shields.io/github/stars/shihabx01/museprime?style=social)](https://github.com/shihabx01/museprime/stargazers)

<p>
  <a href="#-features">Features</a> ·
  <a href="#-screenshots">Screenshots</a> ·
  <a href="#%EF%B8%8F-download">Download</a> ·
  <a href="#%EF%B8%8F-building-from-source">Build</a> ·
  <a href="#-support--sponsor">Sponsor</a>
</p>

<br />

<img src="docs/screenshots/museprime-main.png" alt="MusePrime desktop interface on Windows" width="860" />

<sub>Free & open source · Built with <strong>Tauri 2</strong>, <strong>Rust</strong>, and <strong>React</strong></sub>

</div>

---

## ✨ Features

<table>
  <tr>
    <td align="center" width="33%">
      <h3>∞ Unlimited Multi-AI Hub</h3>
      Run unlimited accounts across <b>Muse, ChatGPT, Gemini, Claude, DeepSeek, Grok, Manus &amp; Perplexity</b> in one clean workspace — 100% free, zero 8-account paywall.
    </td>
    <td align="center" width="33%">
      <h3>🗂️ Isolated Containers</h3>
      Every account gets its own isolated session storage (WebView2 <code>UserDataFolder</code> on Windows, WebView <code>MULTI_PROFILE</code> on Android) with <code>Work / Personal / Research / Creator</code> category tags.
    </td>
    <td align="center" width="33%">
      <h3>📡 Broadcast &amp; Compare</h3>
      Send one prompt across multiple AI accounts at once, compare 2–4 AI answers side by side, and save winning comparisons straight to Notes.
    </td>
  </tr>
  <tr>
    <td align="center" width="33%">
      <h3>🔒 Privacy PIN Lock</h3>
      Protect all logged-in AI sessions with a local SHA-256 4-digit PIN lock. Zero telemetry, zero ads, and encrypted local backups.
    </td>
    <td align="center" width="33%">
      <h3>🌐 Per-Account Proxies</h3>
      Assign dedicated HTTP/HTTPS/SOCKS5 proxies, custom time zones, or import cookies per account cleanly.
    </td>
    <td align="center" width="33%">
      <h3>📱 Desktop + Android</h3>
      Lightweight native Windows installer and signed Android APK, with Prompt Templates, Global Notebook, and encrypted LAN/WebDAV sync.
    </td>
  </tr>
</table>

---

## ⬇️ Download

<div align="center">

<a href="https://shihabx01.github.io/fdroid-repo/">
  <img src="https://fdroid.gitlab.io/artwork/badge/get-it-on.png" alt="Get it on F-Droid" height="72" />
</a>
<a href="https://apps.obtainium.imranr.dev/redirect?r=obtainium://add/https://github.com/shihabx01/museprime">
  <img src="https://raw.githubusercontent.com/ImranR98/Obtainium/main/assets/graphics/badge_obtainium.png" alt="Get it on Obtainium" height="72" />
</a>
<a href="https://github.com/shihabx01/museprime/releases/latest">
  <img src="https://raw.githubusercontent.com/Kunzisoft/Github-badge/main/get-it-on-github.png" alt="Get it on GitHub" height="72" />
</a>

</div>

| Platform | Package | Requirements | Latest Release |
| :--- | :--- | :--- | :--- |
| 🪟 **Windows** | NSIS Installer (`.exe`) | Windows 10 / 11 (x64) | [**Download Latest `.exe`**](https://github.com/shihabx01/museprime/releases/latest) |
| 🤖 **Android** | Signed APK (`.apk`) | Android 7.0+ (ARM64) | [**Download Latest `.apk`**](https://github.com/shihabx01/museprime/releases/latest) |
| 🍎 **macOS / iOS** | Source build | macOS 14+ / iOS 16+ | [Build from source](#%EF%B8%8F-building-from-source) |

> **Windows:** Installer is not code-signed yet — if SmartScreen prompts, click **More info → Run anyway**.  
> **Android:** Allow **Install unknown apps** when prompted, then install the signed `.apk`. Future updates install in 1 click directly inside MusePrime, F-Droid, or Obtainium!

---

## 📸 Screenshots

<div align="center">
  <img src="fastlane/metadata/android/en-US/images/phoneScreenshots/1.png" width="180" alt="MusePrime Home Hub — Unlimited AI Accounts" />
  <img src="fastlane/metadata/android/en-US/images/phoneScreenshots/2.png" width="180" alt="MusePrime 14 Connected Multi-AI Accounts" />
  <img src="fastlane/metadata/android/en-US/images/phoneScreenshots/3.png" width="180" alt="MusePrime Broadcast Prompt to 6 AIs" />
  <img src="fastlane/metadata/android/en-US/images/phoneScreenshots/4.png" width="180" alt="MusePrime Side-by-Side AI Compare" />
</div>

| Desktop Main Workspace | Add Account & Proxy Setup | Support Dialog |
| :---: | :---: | :---: |
| ![Main workspace](docs/screenshots/museprime-main.png) | ![Add Muse account modal](docs/screenshots/museprime-add-account.png) | ![Support MusePrime modal](docs/screenshots/museprime-support.png) |

---

## 🧱 Tech Stack

<div align="center">

![Tauri 2](https://img.shields.io/badge/Tauri_2-24C8DB?style=flat-square&logo=tauri&logoColor=white)
![Rust](https://img.shields.io/badge/Rust-000000?style=flat-square&logo=rust&logoColor=white)
![React 19](https://img.shields.io/badge/React_19-20232A?style=flat-square&logo=react&logoColor=61DAFB)
![TypeScript](https://img.shields.io/badge/TypeScript-3178C6?style=flat-square&logo=typescript&logoColor=white)
![Vite](https://img.shields.io/badge/Vite-646CFF?style=flat-square&logo=vite&logoColor=white)

</div>

---

## 🛠️ Building from Source

<details>
<summary><strong>Frontend (Node.js 22+)</strong></summary>

```bash
npm ci
npm run build
```

</details>

<details>
<summary><strong>Windows Desktop App (Rust + MSVC Build Tools + WebView2)</strong></summary>

```bash
npm ci
node scripts/fetch-sing-box.mjs --targets x86_64-pc-windows-msvc
npm run tauri -- build --target x86_64-pc-windows-msvc --bundles nsis --config src-tauri/tauri.desktop.conf.json
```

</details>

<details>
<summary><strong>Android APK (JDK 17 + Android SDK/NDK + Rust <code>aarch64-linux-android</code>)</strong></summary>

```bash
npm ci
npm run tauri -- android init --ci --skip-targets-install
npm run tauri -- android build --apk --target aarch64
```

</details>

<details>
<summary><strong>iOS IPA (macOS + Xcode + <code>xcodegen</code>)</strong></summary>

```bash
npm ci
./scripts/build-ios-ipa.sh
```

</details>

---

## 💛 Support / Sponsor

If MusePrime saves you time, you can support its development via **Binance Pay** — scan the QR code below with the Binance app. Every bit helps, and starring the repo is free and hugely appreciated!

<div align="center">
  <img src="public/sponsor-binance.png" alt="Binance Pay QR code to support MusePrime" width="240" />
</div>

---

## 👥 Contributors

<table>
  <tr>
    <td align="center">
      <a href="https://github.com/shihabx01">
        <img src="https://github.com/shihabx01.png?size=96" width="76" alt="Shihab Mahmud" /><br />
        <sub><b>Shihab Mahmud</b></sub>
      </a><br />
      <sub>Maintainer</sub>
    </td>
    <td align="center">
      ✨<br />
      <sub><b>Muse Spark</b></sub><br />
      <sub>AI Co-author</sub>
    </td>
  </tr>
</table>

---

## 🙏 Credit & License

MusePrime is a Muse-focused fork of [ldjx7/multi-agent-account-manager](https://github.com/ldjx7/multi-agent-account-manager) by **ldjx7**, licensed under the **Apache License 2.0**. All original copyright and license notices are preserved — see [LICENSE](LICENSE) for full details.

**Key fork changes:**
- Rebranded to **MusePrime** (`com.museprime.app`) with custom branding, icons, and signed Android builds
- Focused exclusively on the **Muse** provider
- Removed upstream community/sponsor links and connected in-app auto-updater to MusePrime GitHub Releases (`latest.json`)

<sub>MusePrime is an independent open-source project and is not affiliated with or endorsed by Meta.</sub>

---

<div align="center">

⭐ **If you find MusePrime useful, consider giving this repo a star!**

Made with ❤️ by **[Shihab Mahmud](https://github.com/shihabx01)** 🇧🇩

[Releases](https://github.com/shihabx01/museprime/releases) · [Report a Bug](https://github.com/shihabx01/museprime/issues/new?template=bug_report.yml) · [Request a Feature](https://github.com/shihabx01/museprime/issues/new?template=feature_request.yml) · [Contributing](CONTRIBUTING.md) · [Security](SECURITY.md)

</div>
