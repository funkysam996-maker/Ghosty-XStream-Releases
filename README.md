# Ghosty XStream v51.0 — Official Releases (Windows & Android)

Official, signed, hardened end-user installers for **Ghosty XStream v51.0** on **Windows (7/10/11 64-bit)** and **Android Mobile & Smart TV (Android TV / Google TV)**.

> [!NOTE]
> This repository distributes **official signed installable binaries, SHA-256 verification checksums, and user policies only**. Source code, internal infrastructure, and credentials are never published here.

## Downloads (v51.0)

Visit the [Releases](../../releases/latest) page to download the verified installers:

### Windows (Windows 7 / 10 / 11 — 64-bit Native C++20)
- **`GhostyXStream_v51_Setup.exe`** — Standard Online/Self-Contained Installer (includes bundled `VCRUNTIME140.dll`, `MSVCP140.dll`, `CONCRT140.dll`, `D3DCompiler_47.dll`, and automatic Edge WebView2 detection/install for fresh Windows machines).
- **`GhostyXStream_v51_FullOffline_Setup.exe`** — 100% Offline Complete Installer with bundled 64-bit libVLC runtime, DirectX/VC++ DLLs, and all 5 futuristic SFX packs.

### Android Mobile & Smart TV (Signed & Hardened APKs)
- **`GhostyXStream-51.0-Native-Kotlin-Universal.apk`** — Recommended universal Android Mobile APK (`arm64-v8a` + `armeabi-v7a`).
- **`GhostyXStream-51.0-arm64-v8a.apk`** — Optimized 64-bit ARM APK for modern Android phones & tablets.
- **`GhostyXStream-51.0-armeabi-v7a.apk`** — Optimized 32-bit ARM APK for legacy Android devices.
- **`GhostyXStream-51.0-SmartTV-AndroidTV.apk`** — Leanback D-Pad optimized Smart TV / Android TV / Fire TV APK.

### Verification
Verify every download against `SHA256SUMS.txt` attached to the release:
```powershell
Get-FileHash .\GhostyXStream_v51_Setup.exe -Algorithm SHA256
```

## What's New in v51.0
- **Fresh Windows 7/10/11 Out-of-the-Box Compatibility**: Bundled VC++ runtime DLLs (`VCRUNTIME140.dll`, `MSVCP140.dll`, `CONCRT140.dll`), `D3DCompiler_47.dll`, Direct3D11/Direct3D9/WinGDI video fallback, and hardened TorrentCore startup.
- **Smarter Subtitles & Live Zero-Restart Styling**: Default style set to **Arial / White / Normal / 2px Outline / Transparent Box (None)** with live style updates while video plays, automatic `SxxEyy` episode sync & track auto-selection, and community-verified subtitle sync voting.
- **End-of-Season Auto/Manual Next Season**: Automatically streams the best next-season pack or fastest 1080p/2K/4K episode when a season finishes — or opens the next-season picker in Manual mode.
- **2D SDF Liquid Fission Search Bar**: Smoked transparent glassy capsule with glowing gradient button and floating live poster cover results.
- **Animated Custom Cursors, Hover/Click VFX & 5 Futuristic SFX Packs**: Configurable in Studio Settings with an interactive Live Preview Pad.
- **Fullscreen UX Polish**: Smooth animated auto-hide control bar, 5-second idle fullscreen cursor hide, and animated transparent Liquid-Glass **Skip Intro** & **Play Next Episode** controls in both Normal and Fullscreen modes.

## Policies
- [Privacy Policy](./PRIVACY_POLICY.md)
- [Terms of Service](./TERMS_OF_SERVICE.md)
- [Security Policy](./SECURITY.md)
