# AuraStream

**Unified Cross-Platform Music Client for YouTube Music and Apple Music**

AuraStream is a lightweight, unified desktop and web music client designed to merge your **YouTube Music** and **Apple Music** libraries, playlists, and recommendations into a single, seamless listening experience.

---

## Key Features

- **Unified Library & Search:** Search across both YouTube Music and Apple Music catalogues simultaneously from a single search bar.
- **Cross-Platform Playlists:** Create hybrid playlists containing tracks from both services, or sync and transfer existing playlists between platforms.
- **Seamless Playback Engine:** Integrated playback using Apple MusicKit JS and YouTube Music's audio streaming endpoints with gapless transitions and normalised volume.
- **Adaptive Glassmorphic UI:** Clean, Apple Music-inspired interface featuring dynamic album-art colour extraction, synced time-coded lyrics, and a compact mini-player mode.
- **Offline Caching & Local Files:** Support for local FLAC/MP3 files alongside smart caching for uninterrupted listening.

---

## Tech Stack

- **Frontend:** React, TypeScript, Tailwind CSS
- **Desktop Wrapper:** Tauri (Rust) for low memory footprint and native media key integration
- **Integrations:**
  - Apple MusicKit JS v3 (Authentication, Library Access & Playback)
  - YouTube InnerTube / `ytmusicapi` Wrapper (Search, Metadata & Audio Streams)
- **State Management:** Zustand & IndexedDB (Local library indexing)

---

## Architecture Overview

```text
+-------------------------------------------------------+
|                   AuraStream UI                       |
|      (Unified Search | Hybrid Queue | Lyrics)         |
+---------------------------+---------------------------+
                            |
              +-------------+-------------+
              |                           |
              v                           v
+---------------------------+ +---------------------------+
|   Apple Music Adapter     | |  YouTube Music Adapter    |
|   (MusicKit JS SDK)       | |  (InnerTube API Client)   |
+---------------------------+ +---------------------------+
```

---

## Getting Started

### Prerequisites

- **Node.js** (v20 or higher)
- **Rust & Cargo** (required only if building the Tauri desktop app)
- An active **Apple Developer Token** (for MusicKit JS)
- A **YouTube Music** account (OAuth credentials or browser session headers)

### Installation

1. **Clone the repository:**
   ```bash
   git clone https://github.com/your-username/aurastream.git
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

---

## Roadmap

- [x] Unified search and metadata normalisation
- [x] Side-by-side playback queue for Apple Music and YouTube Music tracks
- [ ] Automated playlist deduplication and smart matching
- [ ] Discord Rich Presence and Last.fm scrobbling
- [ ] Equalizer and spatial audio DSP presets

---

## Disclaimer

AuraStream is an independent, open-source client concept and is not affiliated with, endorsed by, or connected to Apple Inc. or Google LLC / YouTube. Users must comply with the respective Terms of Service of Apple Music and YouTube Music.

## License

Distributed under the MIT License.