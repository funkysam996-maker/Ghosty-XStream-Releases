# Ghosty XStream v66.0 (`Build 660000`) — Official Releases

> **Sovereign Native Cross-Platform 4K HDR Media Suite for Windows, Linux, Android, Smart TV, iOS & Browser**
> *Universal Wi-Fi & USB Cable TV Cast Hub (AllCast-Grade DLNA/UPnP, Roku, AirPlay, Chromecast, TV Web Receiver & USB-HDMI/RNDIS) • Google Drive Cloud TV & USB Driver Auto-Download Registry (Older Plasma, Hisense VIDAA/Linux, Samsung, LG, Panasonic, Sony, Pioneer, Philips, Apple TV & More) • Floating Top-Most Cast Control Popup • Google Drive 5TB Zero-Limit OTA • 6 Studio SFX Packs + Futuristic VFX*

---

## Official Downloads (v66.0 — Latest)

Download exclusively from the **[Releases](https://github.com/funkysam996-maker/Ghosty-XStream-Releases/releases/latest)** page (or update automatically inside any Ghosty XStream app via our Google Drive 5TB CDN) and verify integrity against `SHA256SUMS.txt`:

| Platform | Recommended Package | Notes |
|---|---|---|
| **Windows 10 / 11 (64-bit)** | `GhostyXStream_v66_Setup.exe` | Online installer. Native C++20 + WebView2 + 64-bit libVLC (Zero Python) + Wi-Fi DLNA/Roku/AirPlay & USB/HDMI TV Cast Hub. |
| **Windows Full Offline (64-bit)** | `GhostyXStream_v66_FullOffline_Setup.exe` | 100% self-contained offline setup bundling all native runtimes. |
| **Windows Portable** | `GhostyXStream_v66.0_Windows_Universal_Suite.zip` | Unzip and run `GhostyXStream.exe` directly. |
| **Android Mobile (Modern 64-bit)** | `GhostyXStream-66.0-arm64-v8a.apk` | Signed release APK (`versionCode 660000`) with AllCast-grade Wi-Fi TV Cast, USB Cable/HDMI/RNDIS TV Transfer, Google Drive Auto-Driver Registry & Floating Top-Most Control Popup. |
| **Android Mobile (Universal)** | `GhostyXStream-66.0-Native-Kotlin-Universal.apk` | Dual-ABI (`arm64-v8a` + `armeabi-v7a`) for any Android 8.0+ phone or tablet. |
| **Android TV / Google TV / Smart TV** | `GhostyXStream-66.0-SmartTV-AndroidTV.apk` | Leanback D-Pad TV UI with 1-click remote navigation + D-pad SFX (`arm64-v8a` & `armeabi-v7a` splits also included). |

---

## Key Highlights in v66.0 (Includes Complete v65.0 + v66.0 Upgrades)

- **Universal Wi-Fi TV Casting (AllCast-Grade+) Across All 6 Platforms (NEW in v66.0):**
  - Cast directly from Ghosty's integrated player over Wi-Fi to **Smart TVs and older networked Plasma TVs** using real **SSDP / UPnP DLNA MediaRenderer (`AVTransport` + `RenderingControl`)**, **Roku ECP (`PlayOnRoku`)**, **Apple AirPlay 2 / RAOP**, **Chromecast / mDNS**, **Miracast / Wireless Display**, and Ghosty's built-in **Universal Smart TV HTML5 Web Receiver (`/tv`)** with D-pad remote control, WebVTT subtitles, and vendor-specific DIDL-Lite subtitle quirks (`sec:CaptionInfoEx` for Samsung, strict `text/srt` + `Content-Length` for Hisense VIDAA, LG webOS/NetCast, and Panasonic Viera).
- **USB Data Cable Video & Audio Transfer to Older Plasma, Hisense Linux & Smart TVs (NEW in v66.0):**
  - Supports **USB-C DisplayPort Alt Mode / MHL / SlimPort -> Native HDMI `Presentation`** at the TV's **exact maximum hardware EDID resolution & refresh rate**, **USB-to-HDMI OTG bridge chipsets** (DisplayLink `0x17E9`, MacroSilicon `0x534D`/`0x345F`, Fresco Logic FL2000 `0x1D5C`, EZCast/MiraScreen `0x2D33`/`0x10D6`), **Direct USB Data Cable RNDIS/NCM LAN Cast** (`usb0`/`rndis0`/`ncm0`, zero Wi-Fi router needed for Linux/Hisense VIDAA/webOS/Kodi TVs!), plus **Legacy USB-Only Plasma TV Compatibility Remux Profiles**.
- **Google Drive Cloud TV & USB Driver Compatibility Registry (NEW in v66.0):**
  - 13 SHA-256-verified TV & USB Driver Packs hosted on **Google Drive 5TB Cloud Storage** covering **Hisense VIDAA/Linux/Plasma**, **Samsung Plasma/Orsay/Tizen**, **LG Plasma/NetCast/webOS**, **Panasonic Viera Plasma/MyHomeScreen**, **Sony Bravia Linux/Android**, **Pioneer Kuro Plasma**, **Philips Saphi/TitanOS**, **TCL/Roku**, **Vizio SmartCast/VIA**, **Toshiba/Sharp/Vestel Linux**, **Apple TV/tvOS/AirPlay**, **Android TV/Fire TV/Kodi/Xbox/PS**, and **USB-HDMI Bridge Chipsets**.
  - When a TV or USB cable is detected, Ghosty automatically identifies the TV/chipset, downloads & SHA-256-verifies the exact optimal driver pack from Google Drive, and caches it locally for offline use.
- **Floating Always-On-Top Cast Choice Buttons Popup + Full In-App TV Cast Settings (NEW in v66.0):**
  - Automatically displays a sleek Liquid-Glass **Cast & USB Transfer Choice Case** on top of everything (`SYSTEM_ALERT_WINDOW` / Always-On-Top Window / Top Overlay + interactive Notification) with instant controls for **Resolution (`TV Max Native`, 4K, 1080p, 1366×768 Plasma, 720p, 480p)**, **Audio Routing (Send to TV / Phone-PC Only / Dual Sync + Volume + Codec)**, **Plasma Overscan Safe-Zone (0% / -2% / -3% / -5%)**, **Aspect Fit**, **Subtitles Toggle**, **Transport Mode**, and **Live Playback Controls**.
  - Full **TV Cast & USB Cable Transfer Settings** section inside every app's Studio tab to customize all default behaviors, pre-download drivers for offline use, and manage cache.
- **Complete v65.0 Foundation Included & Verified:**
  - Google Drive 5TB Primary OTA Auto-Updates (Supabase Storage kept < 6% of Free Tier!), Zero-JWT License Key Activation + 256-bit HMAC-SHA256 security hardening, Next-Gen Futuristic Snow/Rain/Splash/Spirit Hare/Cyber-Crystal Bats VFX, 6 Studio SFX Packs + Custom `StartupMusic`, and Developer Admin Aspect & Section Visibility Controls.

---

## Legal, Licensing & Author Protection
Use of Ghosty XStream is governed by our legal policies included in this repository:
- [End User License Agreement (EULA)](./EULA.md)
- [Privacy & Security Policy](./PRIVACY_POLICY.md)
- [Copyright, Intellectual Property & DMCA Compliance Notice](./COPYRIGHT_DMCA.md)
- [Author Rights & Distribution License](./LICENSE)

**Copyright © 2025–2026 Samuel Gabriel Mărgean (Ghosty XStream Studio). All Rights Reserved.**
