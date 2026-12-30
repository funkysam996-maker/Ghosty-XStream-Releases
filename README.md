# Ghosty XStream v68.0 (`Build 680000`) — Official Releases

> **Sovereign Native Cross-Platform 4K HDR Media Suite for Windows, Linux, Android, Smart TV, iOS & Browser**
> *Instant <150ms Realtime Chat & Fixed Private Video/Audio Calling (Notification Bar Ring + Crisp Undistorted Front Camera) • 19-Pack Universal Multi-Device USB & Wi-Fi Direct Cast Hub (Zero-Install Receiver Popup + Sender-Controlled Settings) • 5 Animated Snow Styles & 7 Futuristic Animated Backgrounds (Dev-Admin Global Picker) • Remote Hot-Patch Engine • Supabase Free-Tier Hard-Cap Shield & 50,000 MAU Upgrade Guardian*

---

## Official Downloads (v68.0 — Latest)

Download exclusively from the **[Releases](https://github.com/funkysam996-maker/Ghosty-XStream-Releases/releases/latest)** page (or update automatically inside any Ghosty XStream app via our 5TB Google Drive CDN) and verify integrity against `SHA256SUMS.txt`:

| Platform | Recommended Package | Notes |
|---|---|---|
| **Windows 10 / 11 (64-bit)** | `GhostyXStream_v68_Setup.exe` | Online installer. Native C++20 + WebView2 + 64-bit libVLC (Zero Python), Instant Realtime Chat & Fixed Private Calls, 19-Pack Universal USB/Wi-Fi Direct Cast Hub (with ADB USB popup launch), 5 Snow Styles & 7 Futuristic Backgrounds, Dev-Admin 50k MAU Quota Guard & Remote Hot-Patch. |
| **Windows Full Offline (64-bit)** | `GhostyXStream_v68_FullOffline_Setup.exe` | 100% self-contained offline setup bundling all native runtimes. |
| **Windows Portable** | `GhostyXStream_v68.0_Windows_Universal_Suite.zip` | Unzip and run `GhostyXStream.exe` directly. |
| **Android Mobile (Modern 64-bit)** | `GhostyXStream-68.0-arm64-v8a.apk` | Signed release APK (`versionCode 680000`) with Fixed Sharp Aspect-Fill Front Camera, Incoming Call Notification Bar (`Accept`/`Decline`) + Looping Ringtone, Instant <150ms Realtime Chat, 5 Animated Snow Styles + 7 Futuristic Backgrounds & 19-Pack Universal USB/Wi-Fi Cast Hub. |
| **Android Mobile (Universal)** | `GhostyXStream-68.0-Native-Kotlin-Universal.apk` | Dual-ABI (`arm64-v8a` + `armeabi-v7a`) for any Android 8.0+ phone or tablet. |
| **Android TV / Google TV / Smart TV** | `GhostyXStream-68.0-SmartTV-AndroidTV.apk` | Leanback D-Pad TV UI with 1-click remote navigation, 5 Snow Styles, 7 Futuristic Backgrounds & Instant Realtime Chat (`arm64-v8a` & `armeabi-v7a` splits also included). |

---

## Key Highlights in v68.0

- **Instant <150ms Realtime Chat + Fixed Private Video & Audio Calls (All 6 Apps):**
  - Switched Chat & Private Call signaling to **Supabase Realtime WebSocket Broadcast** (0 bytes DB storage, >90% lower Log Ingestion) paired with fixed `account_sessions` (`token_hash` / `account_email`) durable RPC fallback.
  - **Crisp Undistorted Front Camera**: Proper Android Camera2 `StreamConfigurationMap` sizing + `SENSOR_ORIENTATION` + aspect-preserving center-crop Matrix + front mirror, plus HD `1280x720` `object-fit: cover` across WebRTC/Windows/Linux/iOS/Extension.
  - **Guaranteed Incoming Call Alerts Everywhere**: Looping `CallRingtone.mp3` + popup Accept/Decline overlay over ANY tab/screen + native Android Notification Bar `CallStyle` incoming call alert (green **Accept** & red **Decline** buttons directly from the shade/lockscreen!) & iOS/Desktop OS call notifications.
  - **Compressed 100% Google Drive Chat Media Vault**: Outgoing images & media are compressed, `GXE2` AES-256-GCM encrypted, and stored on 5TB Google Drive (`Encrypted_Chat_Vault/`) with zero Supabase Storage bloat.
- **Universal Multi-Device USB Direct Cast & Wi-Fi Cast Hub + 19-Pack 5TB Google Drive Driver Vault:**
  - Expanded from 13 to **19 SHA-256-verified compressed driver packs** on 5TB Google Drive covering **Android Phones/Tablets (`adb reverse`/`scrcpy`/RNDIS)**, **iOS iPhone/iPad (`usbmuxd`/`iproxy`/AirPlay)**, **Windows PCs/Laptops (WinUSB/RNDIS/NCM/UVC/FCast)**, **Linux PCs/Laptops (`udev`/GStreamer/UxPlay/FCast)**, **Zero-Install Smart TV Interactive Receiver**, **Cross-Device USB Tunnel Kit**, and all **13 Smart TV & Legacy Plasma families**.
  - **Zero-Install Receiver Confirmation Popup + Sender-Controlled Settings**: Target Smart TVs, phones, or PCs (even WITHOUT Ghosty XStream installed!) display a sleek `[✓ Accept Direct Cast] / [✕ Decline]` confirmation prompt while **100% of live stream settings** (Resolution, Aspect/Fit, Overscan Fix, Audio Output/Mute, Subtitles, Play/Pause/Seek) stay in the hands of the sender app!
- **5 Distinct Animated Snow Styles + All-App Particle Studio + 7 Futuristic Animated Backgrounds (Dev-Admin Global Picker):**
  - 5 bespoke animated snow styles (`Alpine Powder`, `Moonlit Starlight`, `Velvet Cinema`, `Arctic Breeze`, `Aurora Frost`) + futuristic particle styles (`Quantum Dust`, `Aurora Embers`, `Cyber Fireflies`, `Starfield Warp`) + 7 responsive futuristic animated backgrounds (`Quantum Nebula`, `Cyber Horizon`, `Liquid Obsidian`, `Holographic Prism`, `Deep Starfield`, `Neural Matrix`, `Cinema Dark`) pushable globally to all users & all 6 apps by Developer Admin.
- **Global Websites Push Fix + Remote Hot-Patch Layer + Supabase Free-Tier Hard-Cap Shield & 50,000 MAU Upgrade Guardian:**
  - Fixed `record "v_existing" is not assigned yet` in `rpc_admin_upsert_global_website`, added `rpc_get_remote_hotfix` for zero-reinstall emergency patches, and added live Dev-Admin **Supabase Free-Tier Health & 50,000 MAU Upgrade Warnings** across all apps.

---

## Legal, Licensing & Author Protection
Use of Ghosty XStream is governed by our legal policies included in this repository:
- [End User License Agreement (EULA)](./EULA.md)
- [Privacy & Security Policy](./PRIVACY_POLICY.md)
- [Copyright, Intellectual Property & DMCA Compliance Notice](./COPYRIGHT_DMCA.md)
- [Author Rights & Distribution License](./LICENSE)

**Copyright © 2025–2026 Samuel Gabriel Mărgean (Ghosty XStream Studio). All Rights Reserved.**
