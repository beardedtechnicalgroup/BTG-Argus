# BTG Argus (`Btg-Argus`)

[![Platform](https://img.shields.io/badge/Platform-Windows%2010%2F11%20%2B%20Android-0EA5E9?style=flat-square)](https://beardedtechnicalgroup.ca)
[![Runtime](https://img.shields.io/badge/.NET-11.0%20WPF-38BDF8?style=flat-square)](https://dotnet.microsoft.com)
[![Version](https://img.shields.io/badge/Version-1.0.0-16A34A?style=flat-square)](https://beardedtechnicalgroup.ca/downloads/Argus/latest.yml)
[![Licensing](https://img.shields.io/badge/Licensing-BTG%20Ed25519%20Offline%20Lease-1E293B?style=flat-square)](https://beardedtechnicalgroup.ca)

**BTG Argus** (`Btg-Argus`) is a lightweight, low-CPU/low-RAM local network camera, audio, and NVR command suite built by **Bearded Technical Group**. It unifies dedicated IP security cameras, public World Cams, silent Windows **Spec** webcam service nodes, and repurposed Android **Spec** kiosk phones inside one high-density viewing and recording station supporting up to **128 simultaneous cameras**.

---

## Screenshot Gallery

| Main Multi-Camera NVR Grid | Spotlight Layout & Live Hardware Controls |
| :---: | :---: |
| ![BTG Argus Main Grid](screenshots/01-watcher-main-grid.png) | ![Spotlight Layout and Camera Controls](screenshots/04-layout-and-controls.png) |

| Add Security Camera (35+ Brands & LAN Scan) | Recording Playback & SD/NVR Archive |
| :---: | :---: |
| ![Add Security Camera Dialog](screenshots/02-add-network-camera.png) | ![Playback Archive Window](screenshots/03-playback-archive.png) |

| BTG Ed25519 License Activation |
| :---: |
| ![BTG Argus License Activation](screenshots/05-license-activation.png) |

---

## Architecture Overview

BTG Argus consists of three coordinated components communicating over the lightweight binary **Spec LAN Protocol** ([PROTOCOL.md](PROTOCOL.md)) alongside standard IP security camera protocols:

1. **BTG Argus / The Watcher (`watcher.exe` — Windows .NET 11 WPF Command & NVR Station)**
   - High-density camera wall supporting **1 to 128 camera layouts**, 80%/20% Spotlight + Strip views, multi-page grids, and configurable page auto-rotation.
   - Combines **TheSpec** nodes (Windows + Android) with **IP / Network Security Cameras**:
     - First-class **Reolink** HTTP/HTTPS API, NVR multi-channel discovery, HTTP-FLV & RTSP dual-streaming, PTZ/Presets/Auto-Track, Spotlight/IR/Day-Night, Siren, Two-Way Talk, and Smart AI (Person/Vehicle/Pet) alerts.
     - **ONVIF** WS-Discovery auto-scan, PTZ, and Imaging controls across **35+ camera brands** (Hikvision, Dahua, Amcrest, TP-Link Tapo, Axis, Uniview, Foscam, and more).
     - Generic **RTSP** (H.264/H.265 over TCP/UDP), **HTTP MJPEG**, and **World Cam** (HLS/RTSP/Snapshot public traffic & weather feeds).
   - Built-in zero-reencode MP4 segment recording, AVI MJPEG recording with burned-in timestamps, disk quota enforcement, and an integrated **Playback & Camera SD/NVR Archive** viewer.
2. **The Spec — Windows Service (`spec.exe`)**
   - Self-installing Windows System Service (`TheSpecCameraService`) that runs silently in the background with no taskbar window or tray icon.
   - Explicit per-camera allow/deny permissions, optional access PIN, microphone audio streaming (IMA-ADPCM/PCM), motion detection, and remote DirectShow hardware camera controls.
3. **The Spec — Android Kiosk App (`spec-android.apk`)**
   - Repurposes spare Android phones into dedicated LAN security cameras with Camera2 streaming, microphone audio, torch/LED control, and configurable Kiosk Lock + Input Lockout.

See [FEATURES.md](FEATURES.md) for the complete categorized feature breakdown.

---

## Installation

### Single-File Windows Installer (Recommended)
1. Download and run **`BTG-Argus-Setup.exe`**.
2. The installer deploys **BTG Argus** (`watcher.exe`) to `%ProgramFiles%\Bearded Technical Group\BTG Argus\` (or per-user AppData when installed non-elevated), creates Start Menu & Desktop shortcuts, and bundles both **Spec** camera node installers inside `{app}\Nodes\`:
   - `Nodes\spec.exe` — Windows Service camera node installer
   - `Nodes\spec-android.apk` — Android Kiosk camera app
3. Launch **BTG Argus** and enter your BTG license key to activate.

### Setting Up Spec Camera Nodes
- **Windows PC Node (`spec.exe`):** Run `spec.exe` (self-elevates as Administrator) to configure device name, sharing permission, optional PIN, audio/control permissions, and per-camera allow/deny. Installs as an auto-start Windows Service (`spec.exe --uninstall` to remove).
- **Android Phone Node (`spec-android.apk`):** Install onto an Android device, select the active camera and microphone options, configure Kiosk Lock + unlock corner/hold duration, and tap **START SHARING & ENGAGE LOCK**. Optional silent full kiosk:
  ```bash
  adb shell dpm set-device-owner com.theroommateprotocol.spec/.kiosk.SpecDeviceAdminReceiver
  ```

---

## BTG Licensing & Automatic Updates

- **Cryptographic Licensing (`btg-argus`):**
  - Activates online against `https://license.beardedtechnicalgroup.ca/api/activate` with deterministic Hardware ID (HWID) binding.
  - Verifies signed offline leases locally using a pure-managed RFC 8032 **Ed25519** verifier embedded directly in the application binary (stored at `%APPDATA%\BeardedTechnicalGroup\btg-argus\license.dat`).
  - Performs silent background lease refreshes every 6 hours while continuing seamlessly offline during transient outages; supports one-click **Deactivate This PC** in **Tools → License & Updates** to free your license slot.
- **Automatic IIS Updates:**
  - Checks `https://beardedtechnicalgroup.ca/downloads/Argus/latest.yml` 8 seconds after startup, every 4 hours, or manually via **Tools → License & Updates**.
  - Downloads newer installers to `%LOCALAPPDATA%\BTG_Argus\updates`, strictly verifies **SHA-512** (or SHA-256) integrity, and supports one-click **Install & Restart** (`/SILENT`) as well as seamless silent installation on quit (`/VERYSILENT`).

---

## Building From Source

### Prerequisites
- [.NET 11 SDK](https://dotnet.microsoft.com/) (Windows x64)
- [Inno Setup 6](https://jrsoftware.org/isinfo.php) (`C:\Program Files (x86)\Inno Setup 6\ISCC.exe`)

### Build & Package
Run the unified build script from the repository root:

```powershell
powershell -ExecutionPolicy Bypass -File .\build-installers.ps1
```

This runs the full unit test suite, publishes self-contained single-file `dist\spec.exe` and `dist\watcher.exe`, compiles `dist\BTG-Argus-Setup.exe`, generates `dist\latest.yml` with SHA-512 verification hashes, and stages `dist\web.config`.

To deploy a built release to the BTG IIS update server:

```powershell
powershell -ExecutionPolicy Bypass -File .\installer\deploy-update.ps1
```

---

**Bearded Technical Group** — [beardedtechnicalgroup.ca](https://beardedtechnicalgroup.ca)
