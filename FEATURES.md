# BTG Argus (`Btg-Argus`) — Complete Feature List

## BTG Argus / The Watcher (Windows .NET 11 WPF NVR & Command Station)
- **High-Density Multi-Camera Grid:** Supports 1, 2H, 2V, 4, 6, 8, 9, 10, 13, 14, 16, 25, 32, 36, and up to **128 simultaneous cameras**.
- **Spotlight Layouts:** Dedicated 80%/20% Spotlight + Strip views (`SPOT1` 1+8, `SPOT2` 2+8) for focusing on primary feeds while monitoring surrounding cameras.
- **Multi-Page Wall & Auto-Rotation:** Configure automatic or manual page counts (up to 32 pages) with customizable auto-rotation intervals (3s–3600s) that pause automatically during fullscreen inspection.
- **Cursor-Anchored Digital Zoom & Pan:** Smooth 1.0x–8.0x mouse-wheel digital zoom anchored to the cursor position plus click-drag panning in both grid tiles and fullscreen mode.
- **Display Overlay Controls:** Per-camera brightness overlay adjustment and live timestamp overlay toggle (12-hour or 24-hour format).
- **Motion & Smart AI Auto-Fullscreen:** Automatically switches active motion or AI-detected cameras (Person, Vehicle, Pet) into fullscreen with configurable cycle intervals, hold timers, sensitivity, and optional follow-audio.
- **Commercial Dark Theme:** Obsidian/Steel/Cyan WPF interface with native Windows 10/11 dark titlebar chrome, collapsible left/right sidebars, and borderless window fullscreen (`ESC` to exit, `F5` to refresh stream).
- **24/7 Low-RAM Architecture:** Adaptive resolution/FPS subscription profiles per tile size and periodic background memory trimming for flat RAM usage during continuous operation.

## IP / Network Security Cameras & World Cams
- **35+ Brand Catalog & Auto-Scan:** Automatic LAN WS-Discovery (ONVIF) and brand identification for Reolink, Hikvision, Dahua, Amcrest, TP-Link Tapo, Axis, Uniview, Foscam, and generic RTSP/HTTP cameras.
- **First-Class Reolink Integration:** Native HTTP/HTTPS API support, multi-channel NVR enumeration, HTTP-FLV & RTSP streams, hardware identity tracking (MAC/serial deduplication and automatic IP migration), and friendly OSD camera naming.
- **Adaptive Dual-Streaming:** Automatic switching between Fluent (low-CPU sub-stream in small grid tiles), Balanced, and Clear (full-resolution main stream in spotlight/fullscreen), with manual per-camera overrides.
- **Hardware PTZ & Optics Control:** Pan/Tilt/Zoom directional controls, speed adjustment, save/recall/delete PTZ presets, AI Auto-Track toggle, Spotlight brightness/mode, IR LED control, Day/Night mode, Mirror/Flip, and OSD settings.
- **Active Deterrence:** One-click camera Siren trigger and instant high-resolution JPEG Snapshot capture.
- **World Cam Support:** Add public traffic, road-condition, and weather feeds via direct HLS (`.m3u8`), RTSP, MJPEG, snapshot URLs, or automatic HTML feed extraction.
- **Credential Protection:** Secure password masking and redacted URL logging across RTSP/HTTP camera entries.

## Recording, Storage & Playback Archive
- **Zero-Reencode MP4 Recording:** Captures IP camera RTSP streams directly to segmented `.mp4` files with minimal CPU overhead.
- **AVI MJPEG Recording:** Records TheSpec camera feeds with synchronized PCM audio and optional burned-in timestamps.
- **Structured Date Archives:** Automatically organizes clips into readable date folders (e.g., `November 24, 2026\Front Door - 112426 - 0001.mp4`) with collision preservation.
- **Storage Quota Management:** Configurable maximum disk space (GB) and segment duration (1–30 minutes) with automatic oldest-clip pruning.
- **Integrated Playback & SD/NVR Viewer:** Browse local recordings or remote Reolink SD/NVR clips by calendar date, camera, and event type (Motion, Person, Vehicle, Pet), with timeline scrubbing, event markers, 0.5x–4x speed control, remote download-and-play, and external player launch.

## Audio & Two-Way Talk
- **Low-Latency Audio Mixing:** Multi-camera WaveOut audio playback with master volume slider (0%–150%) and per-tile mute/listen toggles.
- **IMA-ADPCM & PCM Support:** Efficient 16 kHz audio streaming from Windows and Android Spec nodes.
- **Two-Way Audio (Speak Through):** ONVIF RTSP backchannel (`G.711 μ-law`) and Reolink speak-through support directly from camera tiles, control inspector, or fullscreen view.

## The Spec — Windows Service Node (`spec.exe`)
- **Silent Background Service:** Installs to `%ProgramFiles%\BTG Argus\TheSpec\spec.exe` as `TheSpecCameraService` with automatic startup on boot and zero taskbar/tray clutter.
- **Explicit Consent & Security:** Interactive setup for device name, LAN sharing toggle, optional access PIN, microphone permission, remote control permission, and per-camera allow/deny rules.
- **DirectShow Multi-Camera Capture:** Shares multiple local USB/integrated webcams simultaneously with adaptive resolution/FPS/JPEG quality and real-time motion detection.
- **Remote Hardware Controls:** Exposes Focus, Exposure, ISO/Gain, White Balance, Brightness, Contrast, Saturation, Sharpness, Gamma, Backlight Compensation, Zoom, Pan, and Tilt, plus room lighting presets (`Auto`, `DarkRoom`, `BrightRoom`, `NightBoost`).

## The Spec — Android Kiosk Node (`spec-android.apk`)
- **Camera2 LAN Streaming:** Turns spare Android smartphones into dedicated LAN security cameras with front/back camera selection, resolution control, and Torch/Flash LED toggle.
- **Foreground Service & Auto-Discovery:** Responds to UDP LAN discovery probes (`47820`) and streams over TCP (`47821`) with optional PIN authentication and microphone audio.
- **Kiosk Lock & Input Lockout:** Configurable screen/input lockout with selectable unlock corner and long-press duration, plus optional Device Owner silent kiosk mode via `adb`.

## BTG Licensing & Auto-Updates
- **Pure .NET 11 Ed25519 Licensing (`btg-argus`):** Zero-dependency RFC 8032 Ed25519 signature verification against an embedded public key, deterministic SHA-256 Hardware ID (HWID) binding, and 30-day signed offline leases.
- **Background Lease Refresh & Revocation:** Silent 6-hour background lease renewal with immediate lock-out on server HTTP 403 revocation and self-service **Deactivate This PC** slot release.
- **Verified Auto-Updater:** Background startup (+8s) and 4-hour checks against `beardedtechnicalgroup.ca/downloads/Argus/latest.yml`, strict SHA-512/SHA-256 verification, one-click **Install & Restart**, and silent install on exit.
- **Single-File Distribution:** Inno Setup 6 installer (`BTG-Argus-Setup.exe`) bundling `watcher.exe`, `spec.exe`, and `spec-android.apk` with Start Menu & Desktop shortcuts.
