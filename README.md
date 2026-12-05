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

AuraStream is a lightweight, unified desktop, iOS, Android, and web music client designed to merge your **YouTube Music** and **Apple Music** libraries, playlists, and recommendations into a single, seamless listening experience.

[Download Latest Release](https://github.com) • [Liquid Glass Settings](#liquid-glass-settings) • [Build from Source](#building-from-source) • [How to Release (APK & IPA)](#releasing-to-github-apk-ipa--desktop)

</div>

---

## Key Features

- **Unified Library & Search:** Search across both YouTube Music and Apple Music catalogues simultaneously from a single search bar.
- **Cross-Platform Playlists:** Create hybrid playlists containing tracks from both services, or sync and transfer existing playlists between platforms.
- **Real Liquid Glass UI:** Physically inspired translucent interface featuring real-time WebGL/CSS backdrop refraction, specular edge highlights, fluid album-art mesh gradients, and full user customization controls.
- **Time-Synced Lyrics Engine:** Word-by-word and line-by-line karaoke-style synced lyrics powered by Apple Music time-coded lyrics, LRCLIB, and Musixmatch—complete with tap-to-seek, translation overlays, and smooth spring physics.
- **Seamless Playback Engine:** Integrated playback using Apple MusicKit JS and YouTube Music's audio streaming endpoints with gapless transitions, normalized volume, and native mobile background audio / lock-screen controls.
- **Offline Caching & Local Files:** Support for local FLAC/MP3 files alongside smart caching for uninterrupted listening.

---

## Liquid Glass Settings

AuraStream gives you real-time control over its **Liquid Glass** rendering engine under **Settings → Appearance → Liquid Glass**:

| Setting | Range / Options | Description |
| :--- | :--- | :--- |
| **Refraction & Blur Intensity** | `0px` – `60px` | Adjusts the frost diffusion and optical refraction depth behind floating panels, bottom navigation bars, and the mini-player. |
| **Glass Tint & Opacity** | `5%` – `85%` | Controls surface translucency and dynamic colour bleed from the currently playing album artwork. |
| **Specular Edge Highlights** | `Off` / `Subtle` / `Vibrant` | Renders light-catching rim borders that react dynamically to cursor movement (desktop) or device gyroscope tilt (iOS & Android). |
| **Fluid Background Mesh** | `Static` / `Reactive` / `Beat-Synced` | Animates multi-layered colour orbs in the background based on audio frequency and album palette. |
| **Performance Mode** | `Ultra (WebGL)` / `Balanced` / `Battery Saver` | Automatically reduces shader passes on mobile devices, battery power, or older GPUs. |

---

## Tech Stack

- **Frontend:** React, TypeScript, Tailwind CSS, Framer Motion (spring-physics lyrics & glass transitions)
- **Desktop & Mobile Wrapper:** Tauri v2 (Rust + Swift/Kotlin) for native macOS Vibrancy, Windows Acrylic, iOS AVAudioSession, and Android MediaSession foreground playback
- **Integrations:**
  - Apple MusicKit JS v3 & Native MusicKit (Authentication, Library Access, Time-Coded Lyrics & Playback)
  - YouTube InnerTube / `ytmusicapi` Wrapper (Search, Metadata & Audio Streams)
  - LRCLIB API (Fallback line & syllable-synced `.lrc` lyrics)
- **State Management:** Zustand & IndexedDB (Local library & lyric cache indexing)

---

## Download & Installation

Pre-built installers, APKs, and IPAs are available directly from the **[GitHub Releases](https://github.com)** page:

| Platform | Download Format | Installation Notes |
| :--- | :--- | :--- |
| **Android** (Android 9.0+) | `AuraStream_x.x.x_universal.apk` | Enable **"Install unknown apps"** when prompted by Android to sideload. |
| **iOS / iPadOS** (iOS 16.0+) | `AuraStream_x.x.x_ios.ipa` | Sideload via **AltStore**, **SideStore**, **Sideloadly**, or **TrollStore**. |
| **macOS** (Apple Silicon & Intel) | `AuraStream_x.x.x_universal.dmg` | Supports native macOS window vibrancy. |
| **Windows** (10 / 11 x64) | `AuraStream_x.x.x_x64-setup.exe` / `.msi` | Supports Windows 11 Mica/Acrylic glass. |
| **Linux** (Ubuntu / Fedora / Arch) | `AuraStream_x.x.x_amd64.AppImage` / `.deb` | Wayland & X11 compatible. |

---

## Building from Source

### Prerequisites

- **Node.js** (v20 or higher)
- **Rust & Cargo** (required for Desktop, Android, and iOS Tauri v2 builds)
- **Android Studio / SDK & NDK** (for Android `.apk` builds)
- **macOS with Xcode 15+** (for iOS `.ipa` and macOS `.dmg` builds)
- An active **Apple Developer Token** & **YouTube Music** OAuth credentials

### Setup & Local Development

1. **Clone and install dependencies:**
   ```bash
   git clone https://github.com
   cd aurastream
   npm install
   ```

2. **Configure environment variables:**
   Create a `.env` file in the root directory:
   ```env
   VITE_APPLE_MUSIC_DEVELOPER_TOKEN=your_apple_developer_token_here
   VITE_YTMUSIC_CLIENT_ID=your_google_oauth_client_id
   VITE_YTMUSIC_CLIENT_SECRET=your_google_oauth_client_secret
   ```

3. **Run in development mode:**
   - **Web:** `npm run dev`
   - **Desktop:** `npm run tauri dev`
   - **Android:** `npm run tauri android init && npm run tauri android dev`
   - **iOS (macOS only):** `npm run tauri ios init && npm run tauri ios dev`

---

## Releasing to GitHub (APK, IPA & Desktop)

Follow these steps to compile, sign, and publish downloadable `.apk`, `.ipa`, and desktop installers to your GitHub Releases page:

### 1. Build & Sign the Android `.apk`
1. Generate a release keystore (one-time setup):
   ```bash
   keytool -genkey -v -keystore aurastream-release.jks -keyalg RSA -keysize 2048 -validity 10000 -alias aurastream
   ```
2. Build the release APK:
   ```bash
   npm run tauri android build -- --apk
   ```
3. Sign the generated unsigned APK with `apksigner` (included in Android SDK Build-Tools):
   ```bash
   apksigner sign --ks aurastream-release.jks --out AuraStream_1.0.0_universal.apk src-tauri/gen/android/app/build/outputs/apk/universal/release/app-universal-release-unsigned.apk
   ```

### 2. Build & Export the iOS `.ipa` (Requires macOS + Xcode)
1. Build the iOS archive via Tauri:
   ```bash
   npm run tauri ios build
   ```
2. Open the generated Xcode project (`src-tauri/gen/apple/aurastream.xcodeproj`) or use `xcodebuild` to export an `.ipa`:
   ```bash
   xcodebuild -workspace src-tauri/gen/apple/aurastream.xcworkspace \
     -scheme aurastream_iOS \
     -configuration Release \
     -archivePath build/AuraStream.xcarchive archive

   xcodebuild -exportArchive \
     -archivePath build/AuraStream.xcarchive \
     -exportPath build/ipa \
     -exportOptionsPlist ExportOptions.plist
   ```
   *(Tip: Set `<key>method</key><string>ad-hoc</string>` or `development` in `ExportOptions.plist` for sideloading via AltStore/Sideloadly).*

### 3. Build Desktop Installers (`.dmg`, `.exe`, `.AppImage`)
```bash
npm run tauri build
```
Artifacts are output to `src-tauri/target/release/bundle/`.

### 4. Publish the Release on GitHub
Tag your commit and push it—or upload the artifacts directly via the GitHub CLI (`gh`):
```bash
git tag v1.0.0
git push origin v1.0.0

gh release create v1.0.0 \
