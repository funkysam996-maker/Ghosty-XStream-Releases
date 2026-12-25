# Privacy & Security Policy — Ghosty XStream

**Effective Date:** December 25, 2026
**Author:** Samuel Gabriel Mărgean (Ghosty XStream Studio)

Ghosty XStream is engineered with a **Privacy-First, Zero-Tracking** architecture.

## 1. Local-First Data Storage
- **No Ad Trackers or Behavioral Telemetry Selling:** Ghosty XStream contains zero advertising SDKs, zero third-party analytics trackers, and never sells or shares user data.
- **OS-Private Transient Cache:** Temporary playback buffers and subtitle caches are stored strictly inside OS-private cache directories (`%LOCALAPPDATA%\GhostyXStream\cache` on Windows, `~/.cache/ghosty_xstream` on Linux, app `cacheDir` on Android) and cleaned automatically. The app does not pollute your `Downloads` folder.
- **Encrypted Credential Storage:** Sensitive tokens and configuration secrets are protected using Windows DPAPI (`CryptProtectData`), Android Keystore / Encrypted Preferences, or OS-native keychains.

## 2. Optional Cloud Sync, Chat & Watch Together
If you voluntarily sign in to Ghosty Cloud Sync:
- **Account Data:** Only your chosen display name, profile ID (`GXS-...`), optional email/avatar, friends/followers relationships, encrypted chat messages, and watch-progress bookmarks are synchronized over **TLS 1.3 (HTTPS)** with Row-Level Security (RLS) enforced on Supabase PostgreSQL.
- **Sign Out & Deletion:** You can sign out at any time from **Profile → Sign Out**, immediately clearing local session tokens, or request account data removal through the Author contact channel.

## 3. Optional Personal Cloud Storage (Google Drive / `rclone`)
- If you connect your own personal Google Drive account(s) via a self-hosted `rclone` worker, OAuth credentials stay strictly on your own device/VPS and are never transmitted to other Ghosty XStream users or embedded in public installers.

## 4. Network & Third-Party Public APIs
When enabled by you, the Software queries public metadata/utility APIs strictly to fulfill your direct action:
- Subtitle search / translation providers (e.g., OpenSubtitles public API)
- Public segment marker lookups (`IntroDB`) for Skip Intro / Credits timing
- Open-Meteo geocoding & weather API (when Live Weather VFX is enabled; disable anytime in Studio → Weather → Off)
- GitHub Releases / Supabase Storage for SHA-256 verified OTA update checks.
