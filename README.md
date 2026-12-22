# Ghosty XStream — Official Sovereign Releases (v53.1)

Welcome to the official public distribution repository for **Ghosty XStream** end-user installers (Windows & Android / Android TV).

> **Distribution Notice:** This repository hosts **compiled, hardened end-user installers and public policy documents only**. Source code and internal infrastructure remain private.

## Latest Release — v53.1 (Build 530100)

### What's New in v53.1
- **Android & Smart TV Real-Device Playback Stability & Low-Storage Guardian:**
  - Automatically detects expired/evicted ephemeral loopback torrent URLs (`127.0.0.1:<port>/stream/video_N.*`), resumes paused swarms cleanly, and re-arms live torrents from the queue or Watch History magnet instead of hitting LibVLC `EncounteredError`.
  - Prevents ephemeral loopback URLs from polluting Watch History on Android, Windows, and iOS, and resumes the exact `file_index` + `SxxEyy` episode reliably.
  - Cross-volume low-storage recovery automatically reclaims stale downloaded update APKs and orphaned torrent cache folders across internal/SD volumes while protecting the actively playing stream.
- **Windows Native Fullscreen Liquid-Glass Top Header Pill & Overlay Wheel Volume:**
  - True per-pixel alpha smoked liquid-glass **Top Title + Remaining Time + Wall Clock + Live Sub-Delay** pill glides smoothly in sync with the transparent lower control bar (ZERO black box, ZERO video resize).
  - Mouse-wheel volume control now works seamlessly even while hovering over the fullscreen liquid-glass bar.
- **All 10 Complex Smart Subtitle Detection & Injection Cores (Toggleable in Settings):**
  - Unlimited `S01–S99 / E01–E999` strict episode-lock, atomic old-subtitle purge, multi-rip pack scorer, 64-bit OSHash, auto FPS drift heal, torrent/embedded extraction, any-language 4-thread AI translation, post-injection track watchdog, UTF-8-safe multi-charset healer, and Supabase community cache + external staging.
- **Linux Thread-Safe Cloud Updater:** Hardened background download progress/finish signaling to eliminate Qt widget teardown races.
- **Fresh Windows 7 / 10 / 11 Ready:** Bundles Visual C++ Runtime & DirectX shader DLLs (`vcruntime140.dll`, `vcruntime140_1.dll`, `msvcp140.dll`, `concrt140.dll`, `d3dcompiler_47.dll`).

### Downloads ([v53.1 Release](https://github.com/funkysam996-maker/Ghosty-XStream-Releases/releases/tag/v53.1))
| Platform | Installer / Package | Notes |
| --- | --- | --- |
| **Windows x64 (Standard)** | `GhostyXStream_v53_Setup.exe` | Pure native C++20 installer with VC++ & DirectX runtime DLLs |
| **Windows x64 (Full Offline)** | `GhostyXStream_v53_FullOffline_Setup.exe` | Includes portable 64-bit libVLC + plugins (100% offline ready) |
| **Android (Universal)** | `GhostyXStream-53.1-Native-Kotlin-Universal.apk` | R8-hardened, signed (v1+v2+v3), supports `arm64-v8a` & `armeabi-v7a` |
| **Android (Modern 64-bit)** | `GhostyXStream-53.1-arm64-v8a.apk` | Lean 64-bit APK for modern Android phones & tablets |
| **Android (32-bit Legacy)** | `GhostyXStream-53.1-armeabi-v7a.apk` | Lean 32-bit APK for older Android devices |
| **Android TV / Smart TV** | `GhostyXStream-53.1-SmartTV-AndroidTV.apk` | Dedicated Leanback D-Pad TV edition |
| **Integrity Verification** | `SHA256SUMS.txt` | Verify SHA-256 hashes before installation |

## Policies & Security
- [Privacy Policy](./PRIVACY_POLICY.md)
- [Terms of Service](./TERMS_OF_SERVICE.md)
- [Security Policy](./SECURITY.md)
- [License](./LICENSE)
