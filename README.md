# ⚡ AuraOS Tweaks

**AuraOS Tweaks** is a lightweight, no-root Android system utility designed for **realme, OnePlus, OPPO (ColorOS)** and general Android 11–17 devices. It runs system tweaks, refresh rate controls, background app management, and ADB shell tools directly on-device via built-in Wireless Debugging or Shizuku.

---

## ✨ Key Features

- **Peak Refresh Rate Lock & Per-App Hz** — Force maximum refresh rate globally or set automatic per-app rules (realme / OnePlus / OPPO).
- **Floating FPS / GPU / CPU Meter** — Live pass-through overlay showing real-time FPS, GPU load, and CPU usage.
- **Built-in Wireless ADB & Offline Daemon** — Pair once with a 6-digit notification reply and run shell commands offline without needing a PC.
- **Background App Freezer** — Restrict apps from running in the background (`RUN_IN_BACKGROUND` & standby bucket) while keeping them openable anytime.
- **App Manager & Debloater** — Search user & system apps, uninstall or disable bloatware for user 0, and restore anytime.
- **Process Manager** — End background processes cleanly without force-stopping or clearing app data.
- **Special Permissions Hub** — Grant or reset 8 restricted AppOps permissions (Overlay, Restricted Settings, Write Settings, Usage Access, All Files, etc.) in one tap.
- **Built-in ADB Shell Terminal** — Run shell commands with saved history, colorized output, and transcript export.
- **In-App Updater** — Checks this repository for new releases and downloads updates directly inside the app.

---
## 🎮 New in This Update: PYROCORE Game Assistant

- **Full-Screen Game Assistant Hub & Edge Dock** — Manage your games and apps, switch instantly between **Power-saving**, **Balanced**, and **KAIJU** modes, and pull out the floating slide-in Edge Dock anytime inside games.
- **5 Custom Dock Themes (Plus Default)** — Go to **Me → Theme** to preview and apply **Cyberpunk Neon**, **Frosted Glass**, **Retro 8-Bit**, **Tactical Mech**, and **Luxury Gold** — each with unique chassis cutouts, custom button shapes, animated center FPS dials, click reactions, and synthesized PCM mode-switch/KAIJU sounds.
- **Customise Tools Grid** — Open **Tools → Customise** to show or hide individual gaming shortcuts and save your layout automatically.
- **Clear-All Persistent Watcher (No Accessibility)** — Detached shell watcher (`uid=2000`) auto-detects selected games even after clearing Recents, with PID-based fresh-launch detection (no duplicate animation on Recents resume), visible Recents presence, zero permanent notification, and full cleanup + battery-whitelist removal on toggle OFF.
- **High-FPS Screen Recorder & Edge Dock Picker** — Record directly to Gallery (`DCIM/AuraOS_Rec`) with hardware encoder max-FPS detection, `720p / 1080p`, `60 / 90 / 120 FPS`, `Silent / Internal / Mic` audio, live Start/Stop button syncing, and background mic stability.
- **Smart FPS Meter & Stability Fixes** — Fixed duplicate/stuck floating FPS meters (now properly scoped to Edge Dock vs app toggle), removed destructive auto `am kill-all` on KAIJU mode, and added the **KAIJU Boost** Quick Settings tile.

## 📥 Download

Grab the latest APK from the [**Releases**](https://github.com/pingkubro/auraos-tweaks-updates/releases/latest) section.

---

## 📱 Compatibility

- **Package Name:** `com.auraos.tweaks2`
- **Android:** Android 11 – Android 17
- **Access Methods:** Built-in Wireless Debugging (No Root), USB `tcpip 5555`, Shizuku, or Root (`su`)
- **UI & Refresh Rate Tweaks:** Optimized for ColorOS / realme UI / OxygenOS

---

## 👨‍💻 Developer

Built by [**Pingku Bro**](https://github.com/pingkubro)
