# MusicHub

**A cross-platform music application for Android and Windows.**

MusicHub brings together a mobile Android edition and a native Windows desktop edition under one product identity. The Windows edition is planned as a Rust application for Windows 10 and Windows 11. This repository is the product documentation and planning source of truth; planned features are not claims of completed implementation.

## Editions

| Edition | Implementation | Target platform | Status |
|---|---|---|---|
| Android | Java and Kotlin | Android 13 and earlier | Existing edition |
| Windows | Rust | Windows 10 and Windows 11 | Product definition and architecture phase |

- [Android edition](docs/ANDROID_VERSION.md)
- [Windows edition](docs/WINDOWS_VERSION.md)

## Product vision

Build a complete, responsive, resource-conscious music environment that combines local music management, online discovery and playback, multi-source music downloads, metadata and lyrics management, playlists, and reliable Windows desktop integration.

MusicHub should remain useful offline for a user's local collection. Online services are modular and must not make local playback dependent on an account, a paid developer subscription, or a single provider.

## Windows feature scope

- Home dashboard with dynamic trending and genre-based discovery.
- First-run country and genre preferences, stored locally and editable later.
- Local library scanning, indexing, artist/album/genre/track views, and separate folder browsing.
- Local and online search, with filters, suggestions, and search history.
- Local playback, supported online streaming, queue management, lyrics, and an expanded player.
- Multi-source music discovery and downloading, including Spotify track-link identification followed by matching against supported download sources. Spotify links identify tracks; they do not imply that Spotify supplies downloadable audio files.
- Audio format and quality selection, optional lyrics/LRC, artwork, and embedded metadata where supported.
- Playlists, favorites, collections, offline access, and cache management.
- Embedded metadata editing, artwork management, safe file operations, import wizard, and duplicate detection.
- Windows system tray, background playback, keyboard/Fn media keys, and Windows media controls.
- Personalization, accessibility feedback, local privacy controls, backups, diagnostics, and installer/update management.

See the [complete feature specification](docs/FEATURES.md), [Windows UX specification](docs/UX_SPECIFICATION.md), and [download architecture](docs/DOWNLOADS_AND_SOURCES.md).

## Architecture direction

The Windows application is intended to use a modular Rust architecture with clear boundaries between the desktop shell, application services, domain models, persistence, local library, playback, online discovery, source adapters, downloads, metadata, lyrics, file operations, and Windows integrations.

The Music Download Engine must remain independently testable and extractable for MusicHub. Video downloading is explicitly outside MusicHub's product scope: a separately reusable Video Download Engine may be developed for a different application. See [Architecture](docs/ARCHITECTURE.md).

## Design principles

- Native-feeling Windows desktop experience with a consistent MusicHub identity.
- English-only initial interface; prepare localization resources for later languages and Arabic right-to-left layout.
- Dark and light themes, configurable accent color, artwork-led presentation, and restrained motion.
- Local-first library, playback, playlists, favorites, and downloads.
- Modular online providers with visible availability and failure behavior.
- Explicit user consent for destructive or externally consequential operations.
- No fabricated metadata, quality labels, or unsupported capabilities.
- No telemetry by default; transparent local data and privacy controls.
- Document planned, implemented, tested, and unavailable features separately.

## Documentation

| Document | Purpose |
|---|---|
| [Android version](docs/ANDROID_VERSION.md) | Existing Android edition and documentation boundaries |
| [Windows version](docs/WINDOWS_VERSION.md) | Windows product requirements and scope |
| [Feature matrix](docs/FEATURES.md) | Full planned feature inventory and status |
| [Architecture](docs/ARCHITECTURE.md) | Rust modules, boundaries, data flow, and extraction strategy |
| [UX specification](docs/UX_SPECIFICATION.md) | Navigation, screens, interactions, and visual behavior |
| [Downloads and sources](docs/DOWNLOADS_AND_SOURCES.md) | Multi-source discovery, download workflow, and engine boundaries |
| [Roadmap](docs/ROADMAP.md) | Phased implementation plan and acceptance gates |

## Development status

The Windows edition is in the planning and UX/product-definition phase. No Windows implementation should be described as complete until it exists, builds, and passes the relevant tests. The Android edition exists; its exact feature inventory and compatibility matrix require verification against the current Android source and builds.

## License

This repository currently contains the [MIT License](LICENSE). The license file is preserved as the repository's existing project license. Third-party services, libraries, codecs, artwork, and media content may have separate terms and rights.

---

**Repository:** [Deep-Black-Stone/MusicHub](https://github.com/Deep-Black-Stone/MusicHub)

*MusicHub — Your music, organized across platforms.*
