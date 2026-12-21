# Security Policy — Ghosty XStream

## Supported Releases
| Version | Windows | Android & Smart TV | Status |
| ------- | ------- | ------------------ | ------ |
| v51.x   | Supported | Supported | Active |
| < v51.0 | Deprecated | Deprecated | Please upgrade |

## Verifying Official Downloads
1. Download installers **only** from official GitHub Releases or the official Ghosty XStream in-app Supabase updater.
2. Verify the file's SHA-256 hash against `SHA256SUMS.txt` published with every release.
3. Official Android APKs are signed with the Ghosty XStream release certificate (`SHA-256: 5a6917dfeb1b9eb1ebb8345ca821eceb1c1b8fee90d898eb9e5b2141e698dbb5`).

## Hardening Measures
- Release Windows native executables are compiled with stripped symbols and section garbage collection.
- Release Android APKs are compiled with R8/ProGuard code shrinking, resource shrinking, and zipalign + v2/v3 APK signature verification.
- All cloud communications enforce HTTPS / TLS 1.3 and Row-Level Security (RLS).

## Reporting a Vulnerability
Please report suspected security issues responsibly via GitHub Security Advisories or contact the maintainer directly. Do not publicly disclose unpatched vulnerabilities.
