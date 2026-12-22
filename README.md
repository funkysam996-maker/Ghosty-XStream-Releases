# Ghosty XStream — Official Sovereign Releases (v52.0)

Welcome to the official public distribution repository for **Ghosty XStream** end-user installers (Windows & Android / Android TV).

> **Distribution Notice:** This repository hosts **compiled, hardened end-user installers and public policy documents only**. Source code and internal infrastructure remain private.

## Latest Release — v52.0 (Build 520000)

### What's New in v52.0
- **True Per-Pixel Alpha Transparent Fullscreen Liquid-Glass Bar (Windows):** Floats directly over the untouched 100% fullscreen movie with zero black box, zero video resizing, smooth slide/fade auto-hide, custom vector icons, interactive plasma scrubber, volume slider, and instant dropdown pickers for Audio, Subtitles, Aspect Ratio, Smart Fill, and Speed.
- **Next-Gen Multi-Rip Auto-Subtitle Sync & Any-Language / Embedded Track AI Translation:** Queries multiple free subtitle sources + active torrent packs, downloads top rip variants (`WEB-DL`, `BluRay`, `BDRip`, `DVDRip`, `AMZN`, `NF`, `REMUX`), automatically scores and selects the best-synced subtitle for the live playing movie or exact `SxxEyy` episode, and automatically translates from ANY available language or integrated MKV/MP4 embedded subtitle track when your preferred language isn't available yet — working seamlessly in both the Integrated Cinema and External Players (VLC, PotPlayer, MPV, MPC-HC, MX Player).
- **Android Subtitle Rendering & Search Upgrade:** Crisp dual-pass 2px outlined `Arial / White / Normal / Box: None` subtitle renderer directly over hardware video surfaces, live zero-restart styling, GZIP/redirect-safe subtitle fetching, and automatic current-episode search sync.
- **Upgraded Animated Cursors, Trails, Hover/Click VFX & Android Touch Effects:** 10 animated physics cursors & plasma trails, 8 hover effects, 8 click VFX bursts, hardware-accelerated Android/Smart TV touch bursts & drag trails, 5 futuristic SFX packs, and interactive Live Preview Pads in Studio Settings.
- **2D SDF Liquid Fission Search Bar:** Translucent smoked glass search capsule with glowing cyan-violet button and live poster-cover results.
- **Fresh Windows 7 / 10 / 11 Ready:** Bundles essential Visual C++ Runtime & DirectX shader DLLs (`vcruntime140.dll`, `vcruntime140_1.dll`, `msvcp140.dll`, `concrt140.dll`, `d3dcompiler_47.dll`) out of the box.

### Downloads ([v52.0 Release](https://github.com/funkysam996-maker/Ghosty-XStream-Releases/releases/tag/v52.0))
| Platform | Installer / Package | Notes |
| --- | --- | --- |
| **Windows x64 (Standard)** | `GhostyXStream_v52_Setup.exe` | Pure native C++20 installer with VC++ & DirectX runtime DLLs |
| **Windows x64 (Full Offline)** | `GhostyXStream_v52_FullOffline_Setup.exe` | Includes portable 64-bit libVLC + plugins (100% offline ready) |
| **Android (Universal)** | `GhostyXStream-52.0-Native-Kotlin-Universal.apk` | R8-hardened, signed (v1+v2+v3), supports `arm64-v8a` & `armeabi-v7a` |
| **Android (Modern 64-bit)** | `GhostyXStream-52.0-arm64-v8a.apk` | Lean 64-bit APK for modern Android phones & tablets |
| **Android (32-bit Legacy)** | `GhostyXStream-52.0-armeabi-v7a.apk` | Lean 32-bit APK for older Android devices |
| **Android TV / Smart TV** | `GhostyXStream-52.0-SmartTV-AndroidTV.apk` | Dedicated Leanback D-Pad TV edition |
| **Integrity Verification** | `SHA256SUMS.txt` | Verify SHA-256 hashes before installation |

## Policies & Security
- [Privacy Policy](./PRIVACY_POLICY.md)
- [Terms of Service](./TERMS_OF_SERVICE.md)
- [Security Policy](./SECURITY.md)
- [License](./LICENSE)
