# Ghosty XStream v63.0 (`Build 630000`) — Official Releases

> **Sovereign Native Cross-Platform 4K HDR Media Suite for Windows & Android / Smart TV**
> *Cloud-First Full-Season Play • Pinned 10TB Cloud Library • Animated Subtitle Vote & Cloud Auto-Save • On-Demand 20s Audio Speech Sync • Volumetric 3D Cyber-Hare • Fast 10TB Google Drive CDN OTA Updates*

---

## Official Downloads (v63.0 — Latest)

Download exclusively from the **[Releases](https://github.com/funkysam996-maker/Ghosty-XStream-Releases/releases/latest)** page and verify integrity against `SHA256SUMS.txt`:

| Platform | Recommended Package | Notes |
|---|---|---|
| **Windows 10 / 11 (64-bit)** | `GhostyXStream_v63_Setup.exe` | Online installer (~24 MB). Native C++20 + WebView2 + 64-bit libVLC (Zero Python). |
| **Windows Full Offline (64-bit)** | `GhostyXStream_v63_FullOffline_Setup.exe` | 100% self-contained offline setup (~93 MB) bundling all native runtimes. |
| **Windows Portable** | `GhostyXStream_v63.0_Windows_Universal_Suite.zip` | Unzip and run `GhostyXStream.exe` directly. |
| **Android Mobile (Modern 64-bit)** | `GhostyXStream-63.0-arm64-v8a.apk` | Signed release APK (`versionCode 630000`) with Pinned 10TB Cloud Cinema shelf, Liquid-Glass Dock & hardware-accelerated playback. |
| **Android Mobile (Universal)** | `GhostyXStream-63.0-Native-Kotlin-Universal.apk` | Dual-ABI (`arm64-v8a` + `armeabi-v7a`) for any Android 8.0+ phone or tablet. |
| **Android TV / Google TV / Smart TV** | `GhostyXStream-63.0-SmartTV-AndroidTV.apk` | Leanback D-Pad TV UI with 1-click remote navigation (`arm64-v8a` & `armeabi-v7a` splits also included). |

---

## Installation Instructions

### Windows (10 / 11 64-bit)
1. Download **`GhostyXStream_v63_Setup.exe`** (or **`GhostyXStream_v63_FullOffline_Setup.exe`** for offline installs).
2. Run the installer. If Windows SmartScreen prompts for an unrecognized publisher, click **More info → Run anyway** (verify the file hash against `SHA256SUMS.txt` first).
3. The installer safely closes older versions, registers desktop & Start Menu shortcuts, and refreshes Windows Explorer's icon cache.
4. **Zero Downloads Pollution:** All transient stream & subtitle caches live strictly inside `%LOCALAPPDATA%\GhostyXStream\cache` and auto-clean on exit. Snapshots save to `Pictures\GhostySnapshots`.

### Android & Smart TV
1. Download **`GhostyXStream-63.0-arm64-v8a.apk`** (phones/tablets) or **`GhostyXStream-63.0-SmartTV-AndroidTV.apk`** (Android TV / Google TV / Fire TV).
2. Enable **Install unknown apps** for your browser or file manager when prompted.
3. Tap the APK to install or upgrade directly over any previous Ghosty XStream release (your local settings, vault, and profile stay preserved).

---

## How to Update
- **Fast Automatic In-App OTA Updates (10TB Google Drive CDN + Supabase Failover):** Open **Studio / Profile → Check for Updates**. Ghosty XStream fetches updates directly from our high-speed **10TB Google Drive CDN** with automatic failover to Supabase Storage & GitHub, verifying PE/APK signatures and exact SHA-256 checksums before applying.
- **Manual Update:** Download and run the latest `Setup.exe` or `.apk` from the Latest Release — your saved settings, profile, and watchlist migrate automatically.

---

## Key Highlights in v63.0
- **Universal 10TB Cloud Library & Cloud-First Full-Season Play (NEW in v63.0):**
  - Dedicated pinned **`☁ 10TB Cloud Cinema`** home shelf right at the top of Android & Smart TV Discover, plus **`☁ 10TB Cloud`** tabs on Windows, Linux, and iOS PWA so every cloud-stored movie, series, and season is immediately accessible everywhere.
  - Opening any cached Movie or Series Season turns the Cloud Orb **🟢 GREEN**, pins a **⚡ Play Full Season (Ep 1 → Finale • 0 Peers)** hero card + 1-click episode pills, and collapses P2P torrents cleanly underneath as an optional fallback.
- **Animated Floating Subtitle Vote Popup (Normal + Fullscreen) & Cloud Auto-Save (NEW in v63.0):**
  - Compact Liquid-Glass popup appears in BOTH Normal and Fullscreen playback: **`✓ Keep Cloud`** bakes your live sync offset and mirrors the verified `.srt` straight into Supabase & 10TB Google Drive `Subs/` for all users/devices; **`✕ No • Fix`** blacklists the bad hash and immediately re-searches the native waterfall without AI translation unless zero native subs exist.
- **On-Demand 20-Second Audio Speech-Onset (VAD) Subtitle Sync Core (NEW in v63.0):**
  - Runs strictly **on-demand** when subtitles look off / when clicked (zero 20s background polling loop, zero idle CPU/RAM!). Extracts 300–3400Hz speech-band Voice Activity across `[-12s .. +12s]` using bundled `libVLC` / `MediaCodec` / `ffmpeg` and locks subtitle timing cleanly.
- **Volumetric 3D-Shaded Articulated Cyber-Hare (NEW in v63.0):**
  - Zero shape-glitching procedural 24-frame Muybridge rotary gallop + 16-frame seated idle (holo-clover grazing + ear grooming & blink) built from ONE conserved biomechanical 3D skeleton across Windows, Android/Smart TV, Linux & iOS.
- **Fixed Windows In-App OTA Updater & YouTube oEmbed Live Trailer Gate (NEW in v63.0):**
  - Repaired Windows OTA URL parsing, WinHTTP query-string handling & redirect following; added live YouTube oEmbed verification across Windows, Android, Linux & Oracle Worker so unavailable trailers are never embedded.
- **Watch Together Zero-Loop Frame Sync & Deterministic Cloud Subtitles:** Native C++20 Background Admin Sync Engine + Keyframe-Safe Anti-Loop Hysteresis + Admin Pre-Broadcast Verified-Sync Gate across Windows, Android/Smart TV & Linux.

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
