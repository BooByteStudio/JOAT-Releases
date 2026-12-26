# JOAT by BooByte - Official Releases (v2.3.0)

[![Featured on BooByte VibeHub](https://boobyte.com/badge/joat.svg)](https://boobyte.com/app/joat)

Run a **native Windows 10/11 Desktop OLED Mini-HUD** right on your gaming monitor (no tablet required!) or pair any Android tablet or phone as a **120 Hz pure-black `#000000` OLED PC sensor panel**, **30 Hz Ultra Smooth benchmarking HUD**, **per-app Core Audio studio mixer**, **Win11 EcoQoS Game Boost controller**, and **context-aware macro deck**.

**Zero subscriptions. Local-first. Built by BooByte LLC.**

- **Official Product Page & Interactive Cockpit Demo:** https://boobyte.com/joat
- **Free OLED & Ambilight Calibration Studio:** https://boobyte.com/oled-lab
- **Watch Complete Setup & Feature Manual (8:28):** https://www.youtube.com/watch?v=zZPBvjvsybM
- **Watch Launch Trailer:** https://www.youtube.com/watch?v=KswdXZW4Eww
- **Support, Firewall & Pairing Guide:** https://boobyte.com/support
- **Discover Free & Pro AI-Built Apps on BooByte VibeHub:** https://vibehub.boobyte.com

---

## Latest Release: v2.3.0 (Windows 10/11 + Android)

| Package | Platform | Direct Download | SHA-256 Checksum |
| :--- | :--- | :--- | :--- |
| **Windows 1-Click Installer (Recommended)** | Windows 10/11 x64 | [JoatHost-Setup-2.3.0.exe](https://github.com/BooByteStudio/JOAT-Releases/releases/download/v2.3.0/JoatHost-Setup-2.3.0.exe) | `51336aeefecbe8c0ffa65941f5c7d5d28b154798a16ce339a9eeb5d2a4ef9ebf` |
| **Windows Portable ZIP** | Windows 10/11 x64 | [Joat.Host-2.3.0-win-x64.zip](https://github.com/BooByteStudio/JOAT-Releases/releases/download/v2.3.0/Joat.Host-2.3.0-win-x64.zip) | `5832035361aafa74db12bacf7f0a148bc6564f4700f71eb0d8d91c1b0f2a90a6` |
| **Windows MSIX Package** | Windows 10/11 x64 | [Joat.Host-2.3.0-win-x64.msix](https://github.com/BooByteStudio/JOAT-Releases/releases/download/v2.3.0/Joat.Host-2.3.0-win-x64.msix) | `6ec52623c9fe99bce14c1a2dabed3cc6416b1ceb2e2b721a5e4eea6bd0bb4e2d` |
| **Android Companion APK** | Android 10+ (Tablet / Phone) | [JOAT-Android-2.3.0.apk](https://github.com/BooByteStudio/JOAT-Releases/releases/download/v2.3.0/JOAT-Android-2.3.0.apk) | `91c4bc9a773e07cfad468f4492370d00be01c343041f80afbdba83ecc039e0ee` |
| **Full Checksums** | All | [SHA256SUMS.txt](https://github.com/BooByteStudio/JOAT-Releases/releases/download/v2.3.0/SHA256SUMS.txt) | Official release hashes |

---

## Highlights in v2.3.0

- **Native Windows Desktop OLED Mini-HUD (No Tablet Needed!):** Borderless 30 Hz double-buffered GDI+ overlay launchable straight from the JOAT Host tray on any Windows 10/11 PC. Supports Pure `#000000` OLED and Translucent Glass themes, Horizontal Bar vs Compact Vertical Card layouts, Always on Top, Click-Through Lock, multi-monitor drag with corner snapping, dual-GPU + CPU + RAM + FPS/1% Low telemetry, and a live frametime sparkline.
- **Ultra-Low-Latency 7-17 ms Wi-Fi Streaming (30 Hz Ultra Smooth):** Rebuilt WebSocket transport with a priority `pong` mailbox + latest-frame-wins backpressure coalescing on Windows and burst coalescing + median-5 RTT smoothing on Android, eliminating 30 Hz latency spikes.
- **GPU-Isolated 120 Hz SmoothVuMeter & OLED Contrast Polish:** Studio ballistics + peak-hold cap VU meters animate smoothly at 60-120 Hz without rebuilding mixer sliders, alongside high-contrast selected OLED pills, unclipped multi-device audio switching, and tap-to-wake Standby Clock across all 7 tabs.
- **Host Reliability & Security Hardening:** Bounded 1s/2s ETW per-PID FPS takeover, deterministic WASAPI capture shutdown, zero-leak GDI+/COM disposal, and RFC 4648 canonical base64url ECDSA license verification.
- **3 Seamless Transports:** Plug-and-play USB (`adb reverse tcp:8490`), automatic multi-NIC / Tailscale LAN discovery (TCP `8490` / UDP `48490`), and optional zero-knowledge end-to-end encrypted cloud failover (`https://relay.boobyte.com`).
- **Honest Pricing:** Generous Free Core tier, plus an optional **$14.99 one-time JOAT Pro (v2.x)** unlock with offline ECDSA key verification and zero recurring subscriptions.

---

## Legal, Licenses & Support

- **Open-Source Licenses (MPL-2.0, MIT, Apache-2.0):** https://boobyte.com/licenses
- **Privacy Policy:** https://boobyte.com/privacy
- **Terms of Service:** https://boobyte.com/terms
- **Direct Support:** support@boobyte.com

*BooByte: programming, apps, tech news, and reviews that's scary good!*
