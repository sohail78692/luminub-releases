<div align="center">

<img src="assets/icon.png" width="96" alt="Luminub icon">

# Luminub

### Your battery has a mood

A tiny, glowing desktop companion for Windows and macOS whose face and glow mirror your battery.
Cozy when charging, sleepy when low — free, native, and completely offline.

<p>
  <a href="https://luminub.pages.dev/#download">
    <img src="https://img.shields.io/badge/Website-Download%20Now-7be0b0?style=for-the-badge&logo=googlechrome&logoColor=1d1d1f" alt="Download from website">
  </a>
  <a href="https://apps.microsoft.com/detail/9N5K7WXT6JT3">
    <img src="https://img.shields.io/badge/Microsoft%20Store-Get%20Luminub-0078D4?style=for-the-badge&logo=microsoft&logoColor=white" alt="Get Luminub on Microsoft Store">
  </a>
</p>

<p>
  <a href="https://github.com/sohail78692/luminub-releases/releases">
    <img src="https://img.shields.io/badge/latest-v0.1.2-16141d" alt="Latest version v0.1.2">
  </a>
  <img src="https://img.shields.io/badge/Windows-10%20%7C%2011-0A84FF" alt="Windows 10 and 11">
  <img src="https://img.shields.io/badge/macOS-12%2B%20Universal-1d1d1f" alt="macOS 12+ Universal">
  <img src="https://img.shields.io/badge/price-free-22a06b" alt="Free">
  <img src="https://img.shields.io/badge/telemetry-none-22a06b" alt="No telemetry">
</p>

<br>

<img src="assets/hero.png" width="760" alt="Luminub desktop battery companion banner showing the glowing blob character">

</div>

---

## Contents

- [Download](#download)
- [What it does](#what-it-does)
- [Install](#install)
- [Privacy](#privacy)
- [FAQ](#faq)
- [Updates and changelog](#updates-and-changelog)
- [Support & contact](#support--contact)

---

## Download

| | Best for | |
| --- | --- | --- |
| **Microsoft Store** | Windows 10 & 11 users who want a signed package that updates automatically | **[Get it from the Store](https://apps.microsoft.com/detail/9N5K7WXT6JT3)** |
| **Windows portable** (`Luminub.exe`, ~3.87 MB) | Zero-install portable executable that runs right away | **[Download from website](https://luminub.pages.dev/downloads/Luminub.exe)** |
| **macOS Universal** (`Luminub.dmg`, ~8.78 MB) | Apple Silicon & Intel Macs running macOS 12+ | **[Download from website](https://luminub.pages.dev/downloads/Luminub.dmg)** |

Tagged builds and `SHA256SUMS.txt` checksums are also published on the **[Releases page](https://github.com/sohail78692/luminub-releases/releases)**. Try the live interactive playground on **[luminub.pages.dev](https://luminub.pages.dev)**.

---

## What it does

### Seven moods that match your battery

Luminub sits softly on top of your desktop, clicks through on transparent pixels, and reacts to OS power events in real time — no polling loops.

| Mood | Range | What you see |
| --- | --- | --- |
| ⚡ **Charging** | Plugged in | Warm golden glow with a happy charge animation |
| ✨ **Full** | 100% on AC | Tells you once per charge so you can unplug |
| 😊 **Happy** | 60% and up | Bright, relaxed idle float |
| 🙂 **Okay** | 30 to 59% | Calm mid-day pace |
| 🥺 **Hungry** | 10 to 29% | One gentle nudge at 20% |
| 😰 **Panicking** | 5 to 9% | Worried nudge at 10% |
| 😴 **Fading** | Under 5% | Sleepy low-battery glow |

<p align="center">
  <img src="assets/hero-moods.png" width="49%" alt="Luminub moods overview">
  <img src="assets/seven-moods.png" width="49%" alt="All seven battery moods">
</p>

### Gentle bubbles & built-in personality

- **Double-click** Luminub for a quick status bubble with exact percentage, charge/discharge wattage, and estimated time remaining.
- **Click** for a little hop reaction.
- **Edge Peek** tucks it half off any screen edge until you hover over it.
- **Magnetic snapping** keeps it neatly aligned to your taskbar or screen corners.
- **Desktop PCs supported:** if no battery is detected, Luminub stays happy and reports `Desktop PC (AC)`.

<p align="center">
  <img src="assets/speech-bubbles.png" width="49%" alt="Luminub speech bubbles and status readout">
  <img src="assets/tray-and-features.png" width="49%" alt="Luminub tray menu and features">
</p>

### Light, native, and customizable

- **Two built-in pets:** **Luminub Blob** and **Kawaii Cat** — switch any time from the Windows tray or macOS menu bar.
- **Four themes:** Classic Cream, Midnight Ink, Sakura Blossom, and Matcha Sprout.
- **Size & opacity:** scale from 1x to 3x and fade opacity down to 15%.
- **Battery Saver & fullscreen friendly:** pauses idle animations in Battery Saver / Low Power Mode and hides automatically during fullscreen video or games.
- **Tiny footprint:** ~2.42 MB idle private memory and ~0% CPU when idle.

<p align="center">
  <img src="assets/lightweight-native.png" width="72%" alt="Luminub lightweight native performance metrics">
</p>

---

## Install

### Microsoft Store (Windows)

Open **[Luminub on the Microsoft Store](https://apps.microsoft.com/detail/9N5K7WXT6JT3)** and click **Get**. It installs as a signed package and updates automatically.

### Windows portable (`Luminub.exe`)

1. Download `Luminub.exe` from **[luminub.pages.dev](https://luminub.pages.dev/downloads/Luminub.exe)** or the **[Releases page](https://github.com/sohail78692/luminub-releases/releases)**.
2. Run it directly — no installer required.
3. Right-click the pet (or its tray icon) to customize pet, theme, scale, opacity, Edge Peek, chimes, or **Start with Windows**.

### macOS (`Luminub.dmg`)

1. Download `Luminub.dmg` from **[luminub.pages.dev](https://luminub.pages.dev/downloads/Luminub.dmg)** or the **[Releases page](https://github.com/sohail78692/luminub-releases/releases)**.
2. Open the DMG and drag **Luminub.app** to **Applications**.
3. On first launch, because the Mac build is ad-hoc signed, right-click **Luminub.app** → **Open** (or allow it in **System Settings → Privacy & Security**). You only need to do this once.

### Requirements

- **Windows:** Windows 10 (19041+) or Windows 11 (x64)
- **macOS:** macOS 12+ (Universal: Apple Silicon & Intel)

### Uninstall

Quit Luminub from the tray / menu bar. For the Microsoft Store version, uninstall via **Settings → Apps**. For the portable Windows `.exe`, delete the file. On macOS, drag **Luminub.app** from Applications to the Trash.

---

## Privacy

Luminub has **no telemetry, no analytics, no ads, and no accounts**. The desktop app makes zero network requests.

| Component | Where it runs | What leaves your device |
| --- | --- | --- |
| Desktop app (Windows & macOS) | Locally on your computer | **Nothing** — 100% offline |
| Settings (`config.json`) | Local app-data folder | **Nothing** |
| Website (`luminub.pages.dev`) | Cloudflare Pages | Basic page views & download clicks via GA4 ([Privacy Policy](https://luminub.pages.dev/privacy.html)) |

---

## FAQ

<details>
<summary><b>Will it drain my battery?</b></summary>
No. Luminub never polls in a loop — it waits for Windows or macOS to report a power change. Idle usage is about 2.42 MB RAM and ~0% CPU, and animations pause in Battery Saver / Low Power Mode.
</details>

<details>
<summary><b>How do I switch to Kawaii Cat?</b></summary>
Right-click the Luminub icon in the Windows tray (or click it in the macOS menu bar), choose <b>Pet</b>, and select <b>Kawaii Cat</b>.
</details>

<details>
<summary><b>Does it work on a desktop PC with no battery?</b></summary>
Yes. Luminub detects the missing battery, stays in its happy plugged-in look, and displays <code>Desktop PC (AC)</code> on double-click.
</details>

<details>
<summary><b>Direct download or Microsoft Store?</b></summary>
Same app either way. The direct <code>.exe</code> is portable and runs immediately; the Store version installs as a signed package with automatic updates.
</details>

<details>
<summary><b>macOS says it can't verify the developer. What should I do?</b></summary>
The Mac build is ad-hoc signed. Right-click <b>Luminub.app</b> and choose <b>Open</b>, or allow it under <b>System Settings → Privacy &amp; Security</b>. You only need to do this once.
</details>

<details>
<summary><b>Is it really free?</b></summary>
Yes — free with no ads, no trials, and no account required on Windows, macOS, and the Microsoft Store.
</details>

---

## Updates and changelog

Every tagged release (`v*`) publishes Windows (`Luminub-*-windows-x64.exe`), macOS (`Luminub-*-macos-universal.dmg`), and `SHA256SUMS.txt` automatically to the **[Releases page](https://github.com/sohail78692/luminub-releases/releases)**.

---

## Support & contact

- **Website & interactive demo:** [luminub.pages.dev](https://luminub.pages.dev)
- **Bug reports or custom pet requests:** [sohail786akh@gmail.com](mailto:sohail786akh@gmail.com)
- **Support development:** [GitHub Sponsors](https://github.com/sponsors/sohail78692) · [Buy me a coffee](https://buymeacoffee.com/sohail786akh)

---

<div align="center">

Made with ❤️ by Sohail Akhtar.

</div>
