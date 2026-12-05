<div align="center">

<!-- AuraStream Custom Liquid Glass SVG Logo -->
<svg width="110" height="110" viewBox="0 0 120 120" fill="none" xmlns="http://w3.org">
  <defs>
    <linearGradient id="liquidGrad" x1="10" y1="10" x2="110" y2="110" gradientUnits="userSpaceOnUse">
      <stop offset="0%" stop-color="#FA243C" />
      <stop offset="50%" stop-color="#A855F7" />
      <stop offset="100%" stop-color="#06B6D4" />
    </linearGradient>
    <linearGradient id="glassHighlight" x1="20" y1="15" x2="90" y2="105" gradientUnits="userSpaceOnUse">
      <stop offset="0%" stop-color="#FFFFFF" stop-opacity="0.65" />
      <stop offset="50%" stop-color="#FFFFFF" stop-opacity="0.1" />
      <stop offset="100%" stop-color="#FFFFFF" stop-opacity="0.35" />
    </linearGradient>
    <filter id="glow" x="-15%" y="-15%" width="130%" height="130%">
      <feGaussianBlur stdDeviation="6" result="blur" />
      <feComposite in="SourceGraphic" in2="blur" operator="over" />
    </filter>
  </defs>
  <!-- Ambient Glow Backdrop -->
  <rect x="14" y="14" width="92" height="92" rx="26" fill="url(#liquidGrad)" opacity="0.35" filter="url(#glow)" />
  <!-- Liquid Glass Base -->
  <rect x="12" y="12" width="96" height="96" rx="28" fill="url(#liquidGrad)" fill-opacity="0.85" />
  <rect x="12.75" y="12.75" width="94.5" height="94.5" rx="27.25" stroke="url(#glassHighlight)" stroke-width="1.5" />
  <!-- Specular Top Reflection -->
  <path d="M26 20H94C99 20 102 24 102 28C82 36 38 36 18 28C18 24 21 20 26 20Z" fill="#FFFFFF" fill-opacity="0.25" />
  <!-- Soundwave + Play Prism -->
  <rect x="36" y="48" width="6" height="24" rx="3" fill="#FFFFFF" />
  <rect x="47" y="36" width="6" height="48" rx="3" fill="#FFFFFF" />
  <rect x="58" y="42" width="6" height="36" rx="3" fill="#FFFFFF" />
  <path d="M71 44L89 60L71 76V44Z" fill="#FFFFFF" />
</svg>

# AuraStream

**Unified Cross-Platform Music Client for YouTube Music and Apple Music**

[![GitHub Release](https://shields.io)](https://github.com)
[![Platforms](https://shields.io)](#download--installation)
[![License](https://shields.io)](#license)

AuraStream is a lightweight, unified desktop, Android, and web music client designed to merge your **YouTube Music** and **Apple Music** libraries, playlists, and recommendations into a single, seamless listening experience.

[Download Latest Release](https://github.com) • [Features](#key-features) • [Liquid Glass Settings](#liquid-glass-settings) • [Build from Source](#building-from-source)

</div>

---

## Key Features

- **Unified Library & Search:** Search across both YouTube Music and Apple Music catalogues simultaneously from a single search bar.
- **Cross-Platform Playlists:** Create hybrid playlists containing tracks from both services, or sync and transfer existing playlists between platforms.
- **Real Liquid Glass UI:** Physically inspired translucent interface featuring real-time WebGL/CSS backdrop refraction, specular edge highlights, fluid album-art mesh gradients, and full user customization controls.
- **Time-Synced Lyrics Engine:** Word-by-word and line-by-line karaoke-style synced lyrics powered by Apple Music time-coded lyrics, LRCLIB, and Musixmatch—complete with tap-to-seek, translation overlays, and smooth spring physics.
- **Seamless Playback Engine:** Integrated playback using Apple MusicKit JS and YouTube Music's audio streaming endpoints with gapless transitions, normalized volume, and native Android background audio / lock-screen media controls.
- **Offline Caching & Local Files:** Support for local FLAC/MP3 files alongside smart caching for uninterrupted listening.

---

## Liquid Glass Settings

AuraStream gives you real-time control over its **Liquid Glass** rendering engine under **Settings → Appearance → Liquid Glass**:

| Setting | Range / Options | Description |
| :--- | :--- | :--- |
| **Refraction & Blur Intensity** | `0px` – `60px` | Adjusts the frost diffusion and optical refraction depth behind floating panels, bottom navigation bars, and the mini-player. |
| **Glass Tint & Opacity** | `5%` – `85%` | Controls surface translucency and dynamic colour bleed from the currently playing album artwork. |
| **Specular Edge Highlights** | `Off` / `Subtle` / `Vibrant` | Renders light-catching rim borders that react dynamically to cursor movement (desktop) or device gyroscope tilt (Android). |
| **Fluid Background Mesh** | `Static` / `Reactive` / `Beat-Synced` | Animates multi-layered colour orbs in the background based on audio frequency and album palette. |
| **Performance Mode** | `Ultra (WebGL)` / `Balanced` / `Battery Saver` | Automatically reduces shader passes on mobile devices, battery power, or older GPUs. |

---

## Tech Stack

- **Frontend:** React, TypeScript, Tailwind CSS, Framer Motion (spring-physics lyrics & glass transitions)
- **Desktop & Mobile Wrapper:** Tauri v2 (Rust + Kotlin/JNI) for native macOS Vibrancy, Windows Acrylic, Android MediaSession / foreground playback service, low memory footprint, and media key integration
- **Integrations:**
  - Apple MusicKit JS v3 (Authentication, Library Access, Time-Coded Lyrics & Playback)
  - YouTube InnerTube / `ytmusicapi` Wrapper (Search, Metadata & Audio Streams)
  - LRCLIB API (Fallback line & syllable-synced `.lrc` lyrics)
- **State Management:** Zustand & IndexedDB (Local library & lyric cache indexing)

---

## Architecture Overview

```text
+-------------------------------------------------------------------+

|                           AuraStream UI                           |
|   (Unified Search | Liquid Glass Engine | Time-Synced Lyrics)     |
+-----------------+-------------------------------+-----------------+

                  |                               |
                  v                               v
+---------------------------------+ +-------------------------------+

|      Apple Music Adapter        | |     YouTube Music Adapter     |
| (MusicKit JS + TTML Lyrics)     | |  (InnerTube API + LRCLIB)     |
+---------------------------------+ +-------------------------------+

                  |                               |
                  +---------------+---------------+
                                  |
                                  v
+-------------------------------------------------------------------+

|                      Tauri v2 Native Bridge                       |
|  (Desktop Window Effects | Android MediaSession & Audio Focus)    |
+-------------------------------------------------------------------+
```

---

## Download & Installation

Pre-built binaries and APKs are available directly from the **[GitHub Releases](https://github.com)** page:

| Platform | Download Format | Notes |
| :--- | :--- | :--- |
| **Android** (Android 9.0+) | `AuraStream_x.x.x_universal.apk` | Supports background playback, lock-screen controls & gyroscope glass highlights |
| **macOS** (Apple Silicon & Intel) | `AuraStream_x.x.x_universal.dmg` | Supports native macOS window vibrancy |
| **Windows** (10 / 11 x64) | `AuraStream_x.x.x_x64-setup.exe` / `.msi` | Supports Windows 11 Mica/Acrylic glass |
| **Linux** (Ubuntu / Fedora / Arch) | `AuraStream_x.x.x_amd64.AppImage` / `.deb` | Wayland & X11 compatible |

> **Android Sideload Note:** When installing the `.apk` from GitHub Releases, enable **"Install unknown apps"** for your browser or file manager when prompted by Android.

> **Repo Setup Note:** Replace `your-username` in the GitHub links above with your actual GitHub username or organization name before publishing.

---

## Building from Source

### Prerequisites

- **Node.js** (v20 or higher)
- **Rust & Cargo** (required for Desktop & Android Tauri builds)
- **Android Studio / Android SDK & NDK** (required only if building the Android `.apk` / `.aab`)
- An active **Apple Developer Token** (for MusicKit JS)
- A **YouTube Music** account (OAuth credentials or browser session headers)

### Setup Steps

1. **Clone the repository:**
   ```bash
   git clone https://github.com
   cd aurastream
   ```

2. **Install dependencies:**
   ```bash
   npm install
   ```

3. **Configure environment variables:**
   Create a `.env` file in the root directory and add your API credentials:
   ```env
   VITE_APPLE_MUSIC_DEVELOPER_TOKEN=your_apple_developer_token_here
   VITE_YTMUSIC_CLIENT_ID=your_google_oauth_client_id
   VITE_YTMUSIC_CLIENT_SECRET=your_google_oauth_client_secret
   ```

4. **Run the development server:**
   - **Web Mode:**
     ```bash
     npm run dev
     ```
   - **Desktop Mode (Tauri):**
     ```bash
     npm run tauri dev
     ```
   - **Android Mode (Emulator or USB-connected device):**
     ```bash
     npm run tauri android init
     npm run tauri android dev
     ```

5. **Build distributable installers / APKs:**
   - **Desktop (`.dmg`, `.exe`, `.AppImage`):**
     ```bash
     npm run tauri build
     ```
   - **Android (`.apk` / `.aab`):**
     ```bash
     npm run tauri android build -- --apk
     ```

---

## Roadmap

- [x] Unified search and metadata normalisation
- [x] Side-by-side playback queue for Apple Music and YouTube Music tracks
- [x] Real-time Liquid Glass UI with customizable refraction & tint settings
- [x] Time-synced karaoke lyrics with tap-to-seek
- [x] Android APK support with native background playback & lock-screen media controls
- [ ] Android Auto integration
- [ ] Automated playlist deduplication and smart matching
