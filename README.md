# 🎬 DSG PlayIT

<p align="center">
  <img src="https://raw.githubusercontent.com/abhijit-108/DSG-PLayIT/main/app_logo.png" alt="DSG PlayIT Logo" width="100" height="100" />
</p>

<p align="center">
  <strong>Fast, minimal, hardware-accelerated offline video player for Android with MX Player Pro-style gestures. Built with Jetpack Compose & AndroidX Media3 ExoPlayer.</strong>
</p>

<p align="center">
  <img src="https://img.shields.io/badge/Version-v3.0.0-9D4EDD?style=for-the-badge" alt="Version" />
  <img src="https://img.shields.io/badge/Platform-Android-3DDC84?style=for-the-badge&logo=android&logoColor=white" alt="Platform" />
  <img src="https://img.shields.io/badge/Kotlin-2.3.20-7F52FF?style=for-the-badge&logo=kotlin&logoColor=white" alt="Kotlin" />
  <img src="https://img.shields.io/badge/Compose-Material_3-4285F4?style=for-the-badge&logo=jetpackcompose&logoColor=white" alt="Compose" />
  <img src="https://img.shields.io/badge/Media3-ExoPlayer-FF007F?style=for-the-badge" alt="Media3" />
</p>

---

## ✨ Features

- **Gesture Controls**: Edge swipe for volume/brightness, horizontal scrub seeking, double-tap skip, and hold for 2x speed.
- **Hardware Playback**: AndroidX Media3 ExoPlayer with broad format & codec support (HEVC, AV1, VP9, MKV, MP4).
- **Audio & Subtitles**: Multi-track audio and embedded/external subtitle switching with clean language tags.
- **Folder Library & Privacy**: Auto-scanning, folder hiding, video info chips, and instant cached thumbnail loading.
- **Modern Glassmorphic UI**: Translucent controls, 3dp precision seekbar, AMOLED Pure Black mode, and adaptive splash screen.
- **Aspect Ratio HUD**: One-tap toggle between Fit, Crop/Zoom, and Stretch with on-screen indicator.
- **Picture-in-Picture**: Seamless floating mini-player for multitasking.
- **In-App Updater**: Direct GitHub update checks with changelog preview and APK downloads.

---

## 🛠️ Tech Stack

- **Media Engine**: AndroidX Media3 ExoPlayer (HW-accelerated H.265/HEVC, VP9, AV1)
- **Thumbnail Pipeline**: Coil Video Frame Decoder + WebP disk cache
- **Target OS**: Android 8.0 (API 26) – Android 16 (API 36)

---

## 📥 Download

Download the latest APK directly from the repository:

- 📦 **[Download latest app-debug.apk](https://raw.githubusercontent.com/abhijit-108/DSG-PLayIT/main/app-debug.apk)**
- 🏷️ **[GitHub Releases](https://github.com/abhijit-108/DSG-PLayIT/releases)**

---

## 📋 Changelog

### `v 4.0.2`
- **Live Video Scrubbing Preview**: Added real-time main-player frame preview (`CLOSEST_SYNC` during drag, `EXACT` on release) for both the seek bar and horizontal swipe-to-seek.
- **Screen Lock Controls**: Added a **Lock** quick-action pill in the player overlay to disable accidental taps/gestures with a tap-to-unlock floating pill.
- **Cumulative Double-Tap Seek**: Rapid consecutive double-taps on the same side now accumulate (`+10s`, `+20s`, `+30s` / `-10s`, `-20s`).
- **External Subtitle Picker**: Added a **Load File** option in the subtitle selector to load sidecar `.srt`, `.vtt`, `.ass`/`.ssa`, and `.ttml` subtitle files.
- **Brightness & Seekbar Polish**: Initialized vertical brightness swipes from the current system screen brightness and used tabular numerals (`tnum`) on seek-bar timestamps to prevent width jitter.

### `v 4.0.1`
- **Adaptive Launcher Icons & Branding**: Updated app logo, adaptive foreground/round launcher icons, and splash/window background colors.
- **Dynamic Theme & System Bars**: Added Light, Dark, and AMOLED Pure Black themes with matching status and navigation bar icons.
- **Adaptive Tablet Grid & Compact List**: Added 2-column grid layout on tablet/wide screens and a Compact Video List toggle in Settings.
- **Gesture HUD Stability**: Fixed volume and brightness HUD percentage jitter using tabular numerals (`tnum`).
- **Player Overlays & Playback Reliability**: Added a toggleable top-right live Time & Battery HUD overlay, playback error banner, and HW/SW decoder fallback.

### `v 3.0.0`
- **Folder Privacy & Hiding**: Added the ability to hide folders from the media library to keep your library clean and private videos tucked away.
- **Adaptive Splash Screen**: Fixed cold launch splash screen defaulting to a blinding white screen in dark mode; splash background now seamlessly adapts to system Dark and Light themes.
- **Gesture Control Fixes & Polishing**: Resolved gesture detection and touch conflict issues, delivering ultra-fluid and reliable controls for volume, brightness, and seek scrubbing.

### `v 2.1.6`
- **Video Card Redesign**: File size in a dedicated chip badge, larger thumbnails, and high-contrast date & time on a separate line.
- **Aspect Ratio HUD Indicator**: Top-right on-screen popup showing applied mode (*Fit to Screen, Crop / Zoom, Stretch*) with saved preferences.
- **Streamlined Player Controls**: Removed redundant 10s skip buttons in favor of double-tap gestures; widened button spacing with glassmorphic borders.
- **Compact Video Info Dialog**: 2-column specs grid fitting all details without scrolling, and clean relative file path (starts after `emulated/0/`).
- **Fixed Progress Bar Scrubbing**: Responsive instant tapping & fluid dragging with a 40dp touch target and gesture isolation.

### `v 2.1.5`
- **Settings & Preferences**: Minimal grouped settings for Playback, Gestures, and AMOLED Pure Black mode.
- **In-App GitHub Updater**: Direct update checking, changelog preview popup with dismissible 'Later' option, and live APK download progress.
- **Clean UI**: Removed search buttons for a distraction-free home and folder screen.

### `v 2.0.1`
- **Slimline Seek Bar**: Precision 3dp seekbar with live buffer caching indicator and glowing micro-thumb.
- **Vertical Gesture HUDs**: Capsule volume and brightness sliders aligned to the screen edges.

### `v 2.0.0`
- **Track Sanitization**: Cleaned audio and subtitle language tags.
- **Picture-in-Picture (PiP)**: Background floating player support.
- **Brand Identity**: Updated app logo and purple neon theme.
