<div align="center">

# ✨ MusePrime

**One app. Every Muse account. Zero tab chaos.**

[![Windows build](https://github.com/shihabx01/museprime/actions/workflows/windows-build.yml/badge.svg)](https://github.com/shihabx01/museprime/actions/workflows/windows-build.yml)
[![License: Apache 2.0](https://img.shields.io/badge/License-Apache_2.0-blue.svg)](LICENSE)
[![Tauri](https://img.shields.io/badge/Built_with-Tauri_2-24C8DB.svg)](https://tauri.app)
[![Platform](https://img.shields.io/badge/Platform-Windows%20%7C%20Android-lightgrey.svg)](#-download)

MusePrime is a sleek, Muse-only multi-account manager.
Sign in with multiple Muse accounts, switch between them in one click,
and keep every conversation in its own clean workspace.

</div>

> [!WARNING]
> MusePrime is an **unofficial** client and is **not affiliated with or endorsed by Meta**.
> Signing in with a Muse account is at your own risk and may violate the service's terms.
> Never test it with an account you cannot afford to lose.

---

## 🚀 Features

- 👥 **Multi-account** — add several Muse accounts, switch instantly
- 🗂️ **Isolated sessions** — every account keeps its own login and data
- 💬 **Native chat experience** — the real Muse interface, no browser tabs
- 🖥️ **Desktop + mobile** — Windows installer and Android build from one codebase
- 🎨 **Clean, premium UI** — dark, minimal, fast (Tauri 2 + Rust)
- 🔒 **Local-first** — your sessions stay on your device

## 📸 Screenshots

| Desktop | Android accounts | Android chat |
| :---: | :---: | :---: |
| ![Desktop](docs/screenshots/windows-muse.png) | ![Android accounts](docs/screenshots/android-muse-accounts.png) | ![Android chat](docs/screenshots/android-muse-chat.png) |

## ⬇️ Download

- **Windows** — grab the NSIS installer from the latest
  [Windows build](https://github.com/shihabx01/museprime/actions/workflows/windows-build.yml)
  run (Artifacts section), or from Releases once published.
- **Android** — build from source (below) until the first signed release.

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

Fork changes: rebranded to MusePrime (`com.museprime.app`), only the Muse
provider is registered, upstream sponsor/community links removed, and the
updater endpoints blanked until MusePrime has its own releases.

<div align="center">

Made with ❤️ for the Muse community

</div>
