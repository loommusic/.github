<div align="center">
  <img src="https://raw.githubusercontent.com/loommusic/assets/refs/heads/main/logo.png" alt="Loom Logo" width="80" height="80" />
  <h1>Loom</h1>
  <p><strong>Free, feature-rich multi-source music player with a refined, custom-built UI — available on desktop and mobile.</strong></p>
</div>

---

### About

Loom brings your music sources together in a single, cohesive experience. Built from the ground up with a focus on visual polish, responsiveness, and control, it pairs a centralized backend for your library and metadata with native client-side audio playback.

- **Multi-Source Aggregation** — Search and stream across multiple music providers from one unified interface.
- **Custom-Built UI** — Every client is crafted from scratch for a clean, native look and feel without generic templates.
- **Client-Side Audio Playback** — Direct, low-latency audio decoding and playback handled locally on your device.
- **Synced Lyrics & Library** — Real-time synchronized lyrics, unified playlists, and cross-device account sync.
- **Free & Open** — No paywalls, no bloat.

---

### Ecosystem

| Repository | Description |
| :--- | :--- |
| **[`desktop`](https://github.com/loommusic/desktop)** | Native desktop client with a custom-built UI and local audio playback. |
| **[`android`](https://github.com/loommusic/android)** | Native Android client built from scratch for mobile listening. |
| **[`web`](https://github.com/loommusic/web)** | Web client and installable PWA with home-screen support for iOS and desktop. |
| **[`cli`](https://github.com/loommusic/cli)** | Lightweight terminal music client built for developers and power users. |
| **[`backend`](https://github.com/loommusic/backend)** | Core API managing accounts, playlists, cross-source search, and synced lyrics. |
| **[`assets`](https://github.com/loommusic/assets)** | Official brand assets, vector icons, and design resources. |

---

### Architecture

Loom separates data orchestration from audio playback:

1. **The Backend** handles authentication, playlist management, multi-source search queries, and lyric synchronization.
2. **The Clients** (`desktop`, `android`, `web`, `cli`) communicate with the API for metadata and handle audio streaming and decoding directly on the user's device.
