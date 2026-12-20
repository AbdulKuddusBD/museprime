<div align="center">

# MusePrime

<img src="public/museprime-logo.png" alt="MusePrime logo" width="160" />

### One app. Every Muse account. Zero tab chaos.

**Free, forever. No ads, no trial, no sign-up beyond your own Muse accounts.**

[![Download for Windows](https://img.shields.io/badge/Download_for-Windows-2563eb?style=for-the-badge&logo=windows&logoColor=white)](https://github.com/shihabx01/museprime/releases/tag/v0.9.5)
[![GitHub Release](https://img.shields.io/github/v/release/shihabx01/museprime?style=for-the-badge&color=10b981)](https://github.com/shihabx01/museprime/releases)
[![License](https://img.shields.io/badge/License-Apache_2.0-blue?style=for-the-badge)](LICENSE)

[![Windows build](https://github.com/shihabx01/museprime/actions/workflows/windows-build.yml/badge.svg)](https://github.com/shihabx01/museprime/actions/workflows/windows-build.yml)
[![Stars](https://img.shields.io/github/stars/shihabx01/museprime?style=social)](https://github.com/shihabx01/museprime/stargazers)

⭐ Like it? Give it a star — stars are how people find it.

<img src="docs/screenshots/museprime-main.png" alt="MusePrime on Windows" width="820" />

**Windows 10 & 11 (x64)** · Android build from source · Built with Tauri 2 + Rust

</div>

> [!WARNING]
> MusePrime is an **unofficial** client and is **not affiliated with or endorsed by Meta**.
> Signing in with a Muse account is at your own risk and may violate the service's terms.
> Never test it with an account you cannot afford to lose. The installer is not code-signed,
> so Windows SmartScreen may warn — choose **More info → Run anyway** only if you trust this build.

---

<table>
<tr>
<td align="center" width="25%">

### 👥 Multi-account
Add several Muse accounts, switch in one click

</td>
<td align="center" width="25%">

### 🗂️ Isolated
Every account keeps its own login and data

</td>
<td align="center" width="25%">

### 💬 Native chat
The real Muse interface, no browser tabs

</td>
<td align="center" width="25%">

### 🔒 Local-first
Sessions stay on your device, no cloud

</td>
</tr>
</table>

## 📸 Screenshots

| Desktop | Android accounts | Android chat |
| :---: | :---: | :---: |
| ![Desktop](docs/screenshots/museprime-main.png) | ![Android accounts](docs/screenshots/android-muse-accounts.png) | ![Android chat](docs/screenshots/android-muse-chat.png) |

## ⬇️ Download

| Platform | Download |
| --- | --- |
| 🪟 Windows 10 / 11 (x64) | [MusePrime_0.9.5_x64-setup.exe](https://github.com/shihabx01/museprime/releases/tag/v0.9.5) |
| 🤖 Android | Build from source (below) until the first signed release |

## 🛠️ Building

Frontend (any OS with Node.js):

```bash
npm install
npm run build
```

Windows desktop app (Windows PC with Rust + MSVC Build Tools + WebView2):

```bash
npm install
npm run tauri build
```

Android app (Android Studio, SDK + NDK installed):

```bash
npm install
npm run tauri android init   # first time only
npm run tauri android build
```

## 💛 Support / Sponsor

If MusePrime is useful to you, you can support its development via
**Binance Pay** — scan the QR code below with the Binance app. Thank you!

<div align="center">
<img src="public/sponsor-binance.png" alt="Binance Pay QR code to support MusePrime" width="260" />
</div>

## 👥 Contributors

| Maintainer | AI Co-author |
| :---: | :---: |
| [![shihabx01](https://github.com/shihabx01.png?size=80)](https://github.com/shihabx01)<br>**[Shihab Mahmud](https://github.com/shihabx01)** | ✨<br>**Muse Spark**<br><sub>by Meta</sub> |

## 🙏 Credit & License

MusePrime is a Muse-only fork of
[ldjx7/multi-agent-account-manager](https://github.com/ldjx7/multi-agent-account-manager)
by **ldjx7**, used under the **Apache License 2.0** — all original copyright
and license notices are retained. See [LICENSE](LICENSE) for the full text.

Fork changes: rebranded to MusePrime (`com.museprime.app`) with its own logo,
only the Muse provider is registered, upstream sponsor/community links removed,
and the updater endpoints blanked until MusePrime has its own releases.

<div align="center">

Made with ❤️ by **[Shihab Mahmud](https://github.com/shihabx01)** 🇧🇩 for the Muse community

[⬇️ Download](https://github.com/shihabx01/museprime/releases) · [📸 Screenshots](#-screenshots) · [🛠️ Building](#️-building) · [💛 Support](#-support--sponsor)

</div>
