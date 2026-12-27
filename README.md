<div align="center">

**English** · [فارسی](README.fa.md) · [中文](README.zh.md)

![Arcgon banner](assets/banner.png)

# 🐉 Arcgon

### Arc's cozy UI, Gecko's heart ✨

*Real Firefox extensions, a tab strip, floating popups and per-site
superpowers — tucked inside the Arc Search interface we all fell for.*

![showcase](assets/showcase.gif)

[![Morphe](https://img.shields.io/badge/Morphe-patches-7D7585?style=for-the-badge)](https://morphe.software)
[![Arc Search](https://img.shields.io/badge/Arc%20Search-1.12.11-C99379?style=for-the-badge)](#-compatibility)
[![Gecko](https://img.shields.io/badge/Gecko-162-38506A?style=for-the-badge)](#-whats-inside)
[![License](https://img.shields.io/badge/license-GPL--3.0-7991A8?style=for-the-badge)](LICENSE)

</div>

---

## 🌙 What is Arcgon?

Arc Search had a *gorgeous* interface… and a rather sleepy engine.
Arcgon keeps the cozy Arc look and feel, but swaps the tab engine for
**Gecko/GeckoView** (the Firefox engine) — so the browser underneath
finally matches the beauty on top. 🦊💜

This repo is the **public, source-only** home of the Morphe patch set.
You bring your own copy of Arc Search, and
[Morphe](https://morphe.software) Manager (on-device) or Morphe Desktop
applies the patches locally, on your device. No Arc code, no prebuilt
APK, and no signing keys are distributed here — just patches, love,
and a little dragon tail. 🐉✨

## 🧸 Arcgon vs. stock Arc Search

| | 🌐 Stock Arc Search | 🐉 Arcgon |
|---|---|---|
| **Engine** | Chromium WebView | **Gecko / GeckoView 162** 🦊 |
| **Extensions** | ❌ none | ✅ real Firefox extensions (uBlock Origin, Dark Reader, …) with install confirmation |
| **Ad blocking** | built-in, basic | your choice of extension blockers 🛡️ |
| **Tab strip** | ❌ | ✅ desktop-style strip, top or bottom, rounded or flat, auto-hide |
| **Popups** | blocked / new tab | ✅ floating popup window with close + fullscreen |
| **Per-site settings** | minimal | ✅ JavaScript, cookies, autoplay, permissions, download manager, **timezone** 🌍 |
| **Timezone** | system only | ✅ global + per-site: system / manual search with pins 📌 / automatic from IP |
| **Video** | basic fullscreen | ✅ true immersive fullscreen, tab & popup |
| **Web prompts** | basic dialogs | ✅ all PromptDelegate sheets: select, date/time, color, auth, share… |
| **Downloads** | internal only | ✅ optional external download manager (ADM, 1DM+, …) |
| **Autofill / passkeys** | WebView-limited | ✅ Bitwarden autofill + passkeys 🔑 |
| **AI Summarize / Browse for Me** | Arc backend (gone 💤) | ✅ your own provider: OpenAI / Gemini / custom, your key, your model |
| **Error page** | plain | 🐉 *"A dragon ate this page."* |
| **Branding** | Arc | Arcgon logo (variant 7) + 3/6/8 icon options, rebranded onboarding |
| **Updates popup** | "Important updates…" 😴 | removed, forever |
| **Package** | `company.thebrowser.arc` | `company.thebrowser.arc.gecko.morphe`, side-by-side |

## ✨ What's inside

- 🦊 **Gecko engine** in every tab — real web compatibility, real extensions
- 🧩 **Extension manager** — AMO installs, popups, options pages, full-panel UI
- 🗂️ **Tab strip** — dynamic capsules, stable order, press/close animations
- 🪟 **Floating popups** — `window.open` and long-press *Open in Pop-up*
- 🌍 **Timezone control** — global & per-site, searchable, pinnable, IP-auto
- 🎬 **Video fullscreen** — immersive, orientation-aware, back-gesture friendly
- 🤖 **AI Provider** — Summarize & Browse for Me through your own API key
- 🔒 **Incognito tabs**, per-site permissions, tracking protection controls
- 📥 **External download manager** support + silent internal download notifications
- 🎨 **Arcgon branding** — layered adaptive icon (dragon tail in the
  monochrome layer, so themed icons & icon packs keep it 🐉)

## 📸 Screenshots

<div align="center">

<img src="assets/screenshots/splash.png" width="240" alt="Arcgon splash">
<img src="assets/screenshots/gecko-engine.png" width="240" alt="Gecko engine, Firefox on Linux">
<img src="assets/screenshots/settings.png" width="240" alt="Arcgon app settings">

</div>

## 📦 Compatibility

- 📱 Arc Search `company.thebrowser.arc`, version **1.12.11** only
  (the app is discontinued, so this target is stable — cozy forever)
- 🦾 arm64-v8a, Android 10+ (minSdk 29)
- 🏷️ Patched package: `company.thebrowser.arc.gecko.morphe`
  ("Arcgon Morphe") — installs **side-by-side** with Arc Search,
  your original app and data stay untouched 🤍

## 🚀 Getting started

1. Install [Morphe Manager](https://morphe.software) 📲
2. Add Arcgon as a patch source with one tap:
   [**➕ Add Arcgon to Morphe**](https://morphe.software/add-source?github=Daaarlis/Arcgon-Morphe&name=Arcgon)
   — or add it manually in Morphe Manager (Sources → +), or download
   the `.mpp` bundle from Releases and add it as a local source
3. Pick **Arc Search 1.12.11**, select the Arcgon patches, and patch ✨
4. Install the result next to your Arc Search and enjoy 🐉

> 💡 Morphe Desktop works too — same bundle, patched on your computer.

## 🛠️ How the patches are built

Bundle **0.3.4** is the clean public shape, verified by applying it
with Morphe Desktop to stock Arc 1.12.11:

- 🪡 Host hooks ship as **instruction-level diffs**
  (`patches/src/main/resources/arcgon/hooks.txt`) — only Arcgon's
  inserted/replaced instructions, anchored against stock classes.
  No Arc class bodies are carried.
- 📝 The manifest patch is **additions-only**
  (`manifest-additions.xml`); stock Arc's manifest is edited in place.
- 🦊 Gecko native libraries and `omni.ja` are fetched from Mozilla
  Maven (`org.mozilla.geckoview:geckoview-arm64-v8a:162.0.20261218144139`,
  sha256-pinned) at bundle-build time, never committed.
- ✅ Verification: zero resource-ID changes vs stock, identical class
  set, all 36 hook classes instruction-identical to the reference
  build. Details in [`docs/MORPHE_NOTES.md`](docs/MORPHE_NOTES.md).

The `.mpp` bundle is distributed as a **release asset**, not committed
to this repo. Honest limit: the payload/GeckoView extension dexes and
added resources are still produced by the private reference pipeline,
so the bundle cannot yet be rebuilt from this source alone. 🌱

## 🚫 Deliberately NOT in this repo

- Original Arc APK, decompiled Arc code, or modified Arc classes
- Built `.mpp` bundles or patched APKs (releases only)
- Signing keystores, passwords, API keys, or any secret 🔐
- GeckoView binaries (Mozilla, MPL-2.0; fetched from Maven at build time)

## 💌 Licenses & thanks

Patch source in this repository: **GPL-3.0** (see [`LICENSE`](LICENSE)).

Arc Search is © The Browser Company; this project is unaffiliated and
made out of love for a discontinued little browser. 🤍
Gecko/GeckoView is © Mozilla under MPL-2.0.
Morphe is its own wonderful thing — go say hi. ✨

<div align="center">

*🌙 made with love, stars & a little dragon tail 🐉*

</div>
