# JOAT by BooByte - Official Releases (v2.5.0)

[![Featured on BooByte VibeHub](https://boobyte.com/badge/joat.svg)](https://boobyte.com/app/joat)

Run a **native Windows 10/11 Desktop OLED Mini-HUD** right on your gaming monitor (no tablet required!) or pair any Android tablet or phone as a **120 Hz pure-black `#000000` OLED PC sensor panel**, **30 Hz Ultra Smooth benchmarking HUD**, **per-app Core Audio studio mixer**, **native BooByte FireFly Ambilight room controller**, **Win11 EcoQoS Game Boost controller**, and **BooByte Ecosystem Command Deck** (`Beam` & `Vox`).

**Zero subscriptions. Local-first. Built by BooByte LLC.**

- **Official Product Page & Interactive Cockpit Demo:** https://boobyte.com/joat
- **BooByte FireFly 0.1 ms Ambilight Studio:** https://boobyte.com/firefly
- **Free OLED & Hardware Calibration Labs:** https://boobyte.com/oled-lab
- **Watch Complete Setup & Feature Manual (8:28):** https://www.youtube.com/watch?v=zZPBvjvsybM
- **Watch Launch Trailer:** https://www.youtube.com/watch?v=KswdXZW4Eww
- **Support, Firewall & Pairing Guide:** https://boobyte.com/support
- **Discover Free & Pro AI-Built Apps on BooByte VibeHub:** https://vibehub.boobyte.com

---

## Latest Release: v2.5.0 (Windows 10/11 + Android)

| Package | Platform | Direct Download | SHA-256 Checksum |
| :--- | :--- | :--- | :--- |
| **Windows 1-Click Installer (Recommended)** | Windows 10/11 x64 | [JoatHost-Setup-2.5.0.exe](https://github.com/BooByteStudio/JOAT-Releases/releases/download/v2.5.0/JoatHost-Setup-2.5.0.exe) | `7fe4d48d3857cd4313992d04950fec7292d784bc83420302575b9c0411b5f2c8` |
| **Windows Portable ZIP** | Windows 10/11 x64 | [Joat.Host-2.5.0-win-x64.zip](https://github.com/BooByteStudio/JOAT-Releases/releases/download/v2.5.0/Joat.Host-2.5.0-win-x64.zip) | `db569c31352ee7ab4ab092126287b200c24f05e6c8c1bca1c4706a893c66e64f` |
| **Windows MSIX Package** | Windows 10/11 x64 | [Joat.Host-2.5.0-win-x64.msix](https://github.com/BooByteStudio/JOAT-Releases/releases/download/v2.5.0/Joat.Host-2.5.0-win-x64.msix) | `624f555f3176325b79d5e1cf5e57c1a2c5c6948aa01f65cda4720bdd071ab180` |
| **Android Companion APK** | Android 10+ (Tablet / Phone) | [JOAT-Android-2.5.0.apk](https://github.com/BooByteStudio/JOAT-Releases/releases/download/v2.5.0/JOAT-Android-2.5.0.apk) | `9dcf5f4490f8b4d86b22efed6dec5d14f3e5b4c17e1b43417fcf2215ad82ee2b` |
| **Full Checksums** | All | [SHA256SUMS.txt](https://github.com/BooByteStudio/JOAT-Releases/releases/download/v2.5.0/SHA256SUMS.txt) | Official release hashes |

---

## Highlights in v2.5.0

- **BooByte Ecosystem Command Deck (Beam & Vox):** Loopback bridge (`127.0.0.1:8590` Beam & `127.0.0.1:8690` Vox) with the built-in **BooByte Ecosystem** Deck profile for 1-tap clipboard beam, peer scans, Whisper dictation toggles, and custom `beam`/`vox` Deck tiles.
- **Automated FireFly CPU/GPU Thermal & Benchmark Auras:** Configure custom CPU/GPU temperature thresholds, sustained sample counts, selectable room aura effects (`amber_alert`, `crimson_heartbeat`, `cyan_sonar`, `gold_victory`, `emerald_success`), cooldowns (`10-600s`), and automatic Emerald pulses when JOAT Benchmarks complete, while keeping manual **FireFly Link** (`Sync Modes`, `Presets`, `5-100% Brightness`, `16 Standby Scenes`, `FireFly Room Lighting` Deck) 100% free.
- **Honest Free Core + JOAT Pro ($14.99 One-Time) with 1-Tap 24-Hour Pro Preview Pass:** Try every Pro feature (30 Hz Ultra Smooth & Benchmark Lab, Card/Glass/Click-Through Mini-HUD, Win11 EcoQoS Game Boost, Spectator Lock, Per-App Audio Mixer, Cloud Relay, and Ecosystem Command Deck) free for 24 hours with zero account and automatic revert to Free Core, plus Windows tray `[PRO]` visibility, Scan-to-Pay QR (`boobyte.com/buy`), and automatic clipboard `JOAT-PRO-...` detection.
- **Standardized Health & Resilient Update Checks:** Unified `GET /api/v1/health`, `GET /api/v2/health`, and `GET /health` responses plus automatic `45s / 5m / 30m` retry backoff on transient startup timeouts.
- **3 Seamless Transports:** Plug-and-play USB (`adb reverse tcp:8490`), automatic multi-NIC / Tailscale LAN discovery (TCP `8490` / UDP `48490`), and optional zero-knowledge end-to-end encrypted cloud failover (`https://relay.boobyte.com`).

---

## Legal, Licenses & Support

- **Open-Source Licenses (MPL-2.0, MIT, Apache-2.0):** https://boobyte.com/licenses
- **Privacy Policy:** https://boobyte.com/privacy
- **Terms of Service:** https://boobyte.com/terms
- **Direct Support:** support@boobyte.com

*BooByte: programming, apps, tech news, and reviews that's scary good!*
