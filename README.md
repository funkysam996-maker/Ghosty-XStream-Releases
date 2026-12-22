# Ghosty XStream — Official Sovereign Releases (v53.0)

Welcome to the official public distribution repository for **Ghosty XStream** end-user installers (Windows & Android / Android TV).

> **Distribution Notice:** This repository hosts **compiled, hardened end-user installers and public policy documents only**. Source code and internal infrastructure remain private.

## Latest Release — v53.0 (Build 530000)

### What's New in v53.0
- **10 Complex Smart Subtitle Detection & Injection Cores (All Toggleable in Settings):**
  1. **Strict Unlimited Multi-Season Episode-Lock (`S01`–`S99`, `E01`–`E999`, `14x05`, `Season 14 Episode 3`)** — hard-rejects mismatched episodes & TV/movie cross-contamination.
  2. **Atomic Old-Subtitle Purge & Generation Guard** — instantly wipes previous episode subtitles when an episode ends or you click Play Next so episodes never mix up.
  3. **Multi-Provider Waterfall & Multi-Rip Pack Scorer** — downloads & scores top rip variants (`WEB-DL`, `BluRay`, `BDRip`, `DVDRip`, `AMZN`, `NF`, `REMUX`) and injects cleanly.
  4. **64-Bit OpenSubtitles MovieHash (OSHash)** exact byte-fingerprint matching.
  5. **Automatic PAL/NTSC/Cinema FPS Drift Rescaler (`23.976 ↔ 24.000 ↔ 25.000`)**.
  6. **Active Torrent Sibling & Embedded MKV/MP4 Track Auto-Extractor**.
  7. **Universal Any-Language Fallback + 4-Thread Parallel AI Translation + Glossary Lock**.
  8. **Post-Injection Track Auto-Select Verification Watchdog**.
  9. **UTF-8-Safe Multi-Charset Diacritic Healer (Cyrillic/Romanian/German/French/Spanish verified!) + Optional SDH/Ad Stripper**.
  10. **Supabase Community-Verified Best-Sync Cache + External Player Auto-Staging** (VLC, PotPlayer, MPV, MPC-HC, MX Player).
- **Android "No Box" Subtitle Fix & Pixel-Exact Touch VFX:** Hardware-safe dual-pass outlined `Arial / White / Normal / 2px / Box: None` subtitle renderer stays cleanly elevated above `VLCVideoLayout` without ever requiring a dark background box, plus pixel-exact `getLocationOnScreen()` tap coordinates and new minimal futuristic animations (`Minimal Futuristic Halo`, `Photon Dual Ring`, `Minimal Silk Glow Ribbon`).
- **Windows True Per-Pixel Alpha Transparent Fullscreen Liquid-Glass Bar + Minimal Futuristic Cursors & VFX:** Zero black box, zero movie resizing, custom vector icons, smooth auto-hide, and 13 animated cursor styles (including `Minimal Futuristic Halo`, `Precision Glass Dot`, `Minimal Silk Ribbon`).
- **Fresh Windows 7 / 10 / 11 Ready:** Bundles Visual C++ Runtime & DirectX shader DLLs (`vcruntime140.dll`, `vcruntime140_1.dll`, `msvcp140.dll`, `concrt140.dll`, `d3dcompiler_47.dll`).

### Downloads ([v53.0 Release](https://github.com/funkysam996-maker/Ghosty-XStream-Releases/releases/tag/v53.0))
| Platform | Installer / Package | Notes |
| --- | --- | --- |
| **Windows x64 (Standard)** | `GhostyXStream_v53_Setup.exe` | Pure native C++20 installer with VC++ & DirectX runtime DLLs |
| **Windows x64 (Full Offline)** | `GhostyXStream_v53_FullOffline_Setup.exe` | Includes portable 64-bit libVLC + plugins (100% offline ready) |
| **Android (Universal)** | `GhostyXStream-53.0-Native-Kotlin-Universal.apk` | R8-hardened, signed (v1+v2+v3), supports `arm64-v8a` & `armeabi-v7a` |
| **Android (Modern 64-bit)** | `GhostyXStream-53.0-arm64-v8a.apk` | Lean 64-bit APK for modern Android phones & tablets |
| **Android (32-bit Legacy)** | `GhostyXStream-53.0-armeabi-v7a.apk` | Lean 32-bit APK for older Android devices |
| **Android TV / Smart TV** | `GhostyXStream-53.0-SmartTV-AndroidTV.apk` | Dedicated Leanback D-Pad TV edition |
| **Integrity Verification** | `SHA256SUMS.txt` | Verify SHA-256 hashes before installation |

## Policies & Security
- [Privacy Policy](./PRIVACY_POLICY.md)
- [Terms of Service](./TERMS_OF_SERVICE.md)
- [Security Policy](./SECURITY.md)
- [License](./LICENSE)
