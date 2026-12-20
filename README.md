# MusePrime

**MusePrime** is an unofficial, Muse-only fork of
[ldjx7/multi-agent-account-manager](https://github.com/ldjx7/multi-agent-account-manager)
(「叠号」), used under the Apache License 2.0. All original copyright and
license notices are retained — see [LICENSE](LICENSE). Credit for the
original application goes to its author, ldjx7.

MusePrime is **not affiliated with or endorsed by Meta**. It is an
unofficial client: signing in with a Muse account is at your own risk and
may violate the service's terms.

## What changed in this fork

- Rebranded to **MusePrime** (`com.museprime.app`).
- Only the **Muse** provider is registered. Hark, Cue/Manus, Xiaodou,
  ChatGPT Dot, Gemini, Instinct and Grok were removed from the provider
  registry (`src-tauri/src/providers.rs`); their upstream protocol modules
  remain in-tree but are unreachable through the registry.
- Upstream sponsor/community QR codes and group links were removed, the
  in-app updater's upstream endpoints were blanked (disabled until
  MusePrime has its own releases), and the sync-server Docker workflow
  was disabled (`.github/workflows/sync-server-docker.yml.disabled`) so
  nothing publishes under the original author's name.

## Screenshots

Interface preview (Muse account screens):

| Desktop | Android accounts | Android chat |
| --- | --- | --- |
| ![Desktop](docs/screenshots/windows-muse.png) | ![Android accounts](docs/screenshots/android-muse-accounts.png) | ![Android chat](docs/screenshots/android-muse-chat.png) |

## Support / Sponsor

If MusePrime is useful to you, you can support its development via
Binance Pay — scan the QR code below with the Binance app. Thank you!

<img src="public/sponsor-binance.png" alt="Binance Pay QR code to support MusePrime" width="260" />

## Building

Frontend (any OS with Node.js):

```bash
npm install
npm run build
```

Windows desktop app (on a Windows PC with Rust + MSVC Build Tools +
WebView2):

```bash
npm install
npm run tauri build
```

Android app (with Android Studio, SDK + NDK installed):

```bash
npm install
npm run tauri android init   # first time only
npm run tauri android build
```

Alternatively, build the Windows installer with GitHub Actions: run the
**Windows build** workflow (`.github/workflows/windows-build.yml`) from
the repository's Actions tab; the NSIS installer is uploaded as a build
artifact.

---
## Credit & License

MusePrime is a fork of
[ldjx7/multi-agent-account-manager](https://github.com/ldjx7/multi-agent-account-manager)
by ldjx7, used under the Apache License 2.0. See [LICENSE](LICENSE) for
the full license text. This fork is unofficial and not affiliated with
Meta or the original author.
