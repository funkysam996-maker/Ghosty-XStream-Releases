# Ghosty XStream v62.1 (`Build 620100`) — Official Releases

> **Sovereign Native Cross-Platform 4K HDR Media Suite for Windows & Android / Smart TV**
> *Crowned Sovereign Plasma Edition • Zero-Downloads-Pollution Cache • 28-Language Smart Subtitles • Universal Watch Together • Optional 10 TB Personal Google Drive Cloud Cinema*

---

## Official Downloads (v62.1 — Latest)

Download exclusively from the **[Releases](https://github.com/funkysam996-maker/Ghosty-XStream-Releases/releases/latest)** page and verify integrity against `SHA256SUMS.txt`:

| Platform | Recommended Package | Notes |
|---|---|---|
| **Windows 10 / 11 (64-bit)** | `GhostyXStream_v62_Setup.exe` | Online installer (~19 MB). Native C++20 + WebView2 + 64-bit libVLC + Rust core (Zero Python). |
| **Windows Full Offline (64-bit)** | `GhostyXStream_v62_FullOffline_Setup.exe` | 100% self-contained offline setup (~88 MB) bundling all native runtimes. |
| **Windows Portable** | `GhostyXStream_v62.1_Windows_Universal_Suite.zip` | Unzip and run `GhostyXStream.exe` directly. |
| **Android Mobile (Modern 64-bit)** | `GhostyXStream-62.1-arm64-v8a.apk` | Signed release APK (`versionCode 620100`) with Liquid-Glass Dock & hardware-accelerated playback. |
| **Android Mobile (Universal)** | `GhostyXStream-62.1-Native-Kotlin-Universal.apk` | Dual-ABI (`arm64-v8a` + `armeabi-v7a`) for any Android 8.0+ phone or tablet. |
| **Android TV / Google TV / Smart TV** | `GhostyXStream-62.1-SmartTV-AndroidTV.apk` | Leanback D-Pad TV UI with 1-click remote navigation (`arm64-v8a` & `armeabi-v7a` splits also included). |

---

## Installation Instructions

### Windows (10 / 11 64-bit)
1. Download **`GhostyXStream_v62_Setup.exe`** (or **`GhostyXStream_v62_FullOffline_Setup.exe`** for offline installs).
2. Run the installer. If Windows SmartScreen prompts for an unrecognized publisher, click **More info → Run anyway** (you can verify the file hash against `SHA256SUMS.txt` first).
3. The installer automatically closes older versions safely, registers desktop & Start Menu shortcuts with the new crowned **Sovereign Plasma** icon, and refreshes Windows Explorer's icon cache.
4. **Zero Downloads Pollution:** All transient stream & subtitle caches live strictly inside `%LOCALAPPDATA%\GhostyXStream\cache` and auto-clean on exit. Snapshots save to `Pictures\GhostySnapshots`.

### Android & Smart TV
1. Download **`GhostyXStream-62.1-arm64-v8a.apk`** (phones/tablets) or **`GhostyXStream-62.1-SmartTV-AndroidTV.apk`** (Android TV / Google TV / Fire TV).
2. Enable **Install unknown apps** for your browser or file manager when prompted.
3. Tap the APK to install or upgrade directly over any previous Ghosty XStream release (your local settings, vault, and profile stay preserved).

---

## How to Update
- **Automatic In-App OTA Updates:** Open **Studio / Profile → Check for Updates**. Whenever a newer version is published, Ghosty XStream verifies the SHA-256 checksum and applies the update cleanly in one click.
- **Manual Update:** Simply download and run the latest `Setup.exe` or `.apk` from the Latest Release — your saved settings, profile, and watchlist migrate automatically.

---

## Key Highlights in v62.1
- **Watch Together Zero-Loop Frame Sync & Deterministic Cloud Subtitles (NEW in v62.1):** Native C++20 Background Admin Sync Engine keeps exact `libVLC` timestamps streaming every 3.5s & instantaneously on fullscreen controls even with WebView2 hidden; Keyframe-Safe Anti-Loop Hysteresis (`1.06×/0.94×` micro-rate glide, 6.5s seek cooldown, stale snapshot guard) eliminates 2–4s playback loops across Android/Windows/Linux; deterministic SHA-256 cloud `.srt` uploads + semantic deduplication stop repeated subtitle reloads and give Admins/Co-Admins instant subtitle/OFF control.
- **Episode-Swap Smart Subtitle Auto-Sync & Admin Pre-Broadcast Verification (NEW in v62.1):** Resets stale `subDelayMs` / `spu_delay` and clears prior episode subtitle caches on every episode swap (`Ep 1 → 2 → 3`), enforces strict `SxxExx` hard-reject + exact `-GROUP` release matching + 9s live-duration alignment + Core-5 PAL↔NTSC auto-heal, and ensures Watch Together Admins only broadcast Episode N+1's subtitle after sync verifies cleanly.
- **10TB Google Drive Deduplication, Authentic Posters, Exact-Match Trailers & 6-Stage Integrity Gate (NEW in v62.1):** Groups cached Series cleanly into 1 card per show with a Cached Episodes quick-picker (plus new `☁ 10TB Cloud` mode pill on Android/Smart TV), replaces attachment-blocked Drive poster links with instant `HTTP 200` inline covers, prioritizes exact IMDb-ID official trailers (eliminating mismatched/duplicated clips), and hardens the Oracle Cloud Worker with `ffprobe` + 3-point `ffmpeg` frame decode verification and automatic rollback on failed uploads.
- **Ultra-Low Windows RAM & CPU:** WebView2 renderer capped cleanly (~143–174 MB RAM, **~1.2% WebView2 CPU** during fullscreen 64-bit libVLC playback).
- **5 Upgraded Animated Brand Emblems:** Crowned icy-plasma **Sovereign Plasma Crown (`solar_aegis`)** default icon across all platforms + new **Astral Horizon Star (`astral_horizon`)**.
- **28-Language Smart Subtitles & Diacritics Core:** Exact release-year disambiguation (no remake mix-ups), automatic stale series/movie state purge, sticky language memory, and universal CP1250/1251/1253/1254/1255/1256 + UTF-8 mojibake repair.
- **Smart Intro & Credits+3s Detection:** Powered by IntroDB + chapter markers so **Skip Intro** jumps to the exact intro end and **Play Next Episode / Play Next Season** appears 3 seconds into credits.
- **Universal Watch Together & Social:** Top-left auto-hide Liquid-Glass HUD (Admin avatar, dynamic green/cyan/red sync ring, 3s left tuck + hover/swipe recall), Co-Admin 3-movie session cap with Admin Approval/Decline/Room-Vote banner, conditional `+ Friend` button, and real-time incoming Friend Request glass popups.
- **AAA Interactive Seasonal & Weather VFX Engine:** Photorealistic Unreal/Cyberpunk sprites (compact top-rim crystal Christmas & prism Neon bulbs with pendulum hover sway, sub-zero glacial frost corners, volumetric storm clouds with click-to-strike HDR forked lightning, zero-halo Gothic Vampire Bats with upside-down perching & sonar swoop, ledge-snapped Holographic Spirit Hare with sitting/nibbling/scratching idle & click super-leap, macro snowflakes, and 3D velvet rose petals / sakura / maple / emerald leaves) with live Size, Intensity & Animation Style Studio controls — auto-pausing to 0% CPU during active video playback.
- **Optional Personal Cloud Storage Integration:** Compatible with user-owned Google Drive / `rclone` personal media libraries (`Movies/<Title> (<Year>)/Subs/` & `Series/<Title> (<Year>)/Season XX/Subs/`).

---

## Keyboard & Touch Controls
- **Desktop:** `Space` Play/Pause • `F` / Double-Click Fullscreen • `← / →` Seek ±10s • `↑ / ↓` Volume • `S` / `C` Cycle Subtitles • `Ctrl+K` Command Palette • `Esc` Exit Fullscreen
- **Android Touch:** Left-edge vertical swipe = Brightness (side gauge) • Right-edge vertical swipe = Volume (side gauge) • Horizontal hold-and-swipe = Center animated skip preview (`±90s`) • Double-tap left/right = ±10s

---

## Legal, Licensing & Author Protection
Use of Ghosty XStream is governed by our legal policies included in this repository:
- [End User License Agreement (EULA)](./EULA.md)
- [Privacy & Security Policy](./PRIVACY_POLICY.md)
- [Copyright, Intellectual Property & DMCA Compliance Notice](./COPYRIGHT_DMCA.md)
- [Author Rights & Distribution License](./LICENSE)

**Copyright © 2025–2026 Samuel Gabriel Mărgean (Ghosty XStream Studio). All Rights Reserved.**
