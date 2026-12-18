# ObsiCryptMusics

**Product identity:** ObsiCrypt · **GitHub:** [@ObsiCrypt](https://github.com/ObsiCrypt)

**A cross-platform music application for Android and Windows.**

ObsiCryptMusics consists of an existing Android edition and a planned native Windows desktop edition.

| Edition | Technology | Target |
|---|---|---|
| Android | Java and Kotlin | Android 13 and earlier |
| Windows | Rust | Windows 10 and Windows 11 |

## Product vision

Build a complete, modern, resource-conscious music application for discovering, playing, organizing, and managing music from local and supported online sources. The Windows edition is local-first: users must retain useful library, playback, playlist, favorites, and downloaded-music functionality without an internet connection.

## Windows edition

The Windows application is planned as a native Rust desktop application, not a wrapper around another application. Its six main areas are:

- **Home:** Trending Now, Pop Hits, personalized genres, and artist/album discovery.
- **Library:** local music scanning, Artists, Albums, Genres, Tracks, and a separate folder browser.
- **Downloads:** multi-source music discovery and downloading, download queue, and task history.
- **Search:** local and online music search, filters, suggestions, and history.
- **Settings:** appearance, library, source mode, downloads, cache, startup, privacy, and data management.
- **Player:** mini-player, expanded player, queue, lyrics, and visualizations.

The planned feature set also includes playlists, favorites, collections, embedded metadata editing, artwork, LRC lyrics, safe file operations, offline cache, Windows system-tray behavior, background playback, media keys, Explorer integration, backups, diagnostics, installer, and manual updates.

## Documentation

| Document | Description |
|---|---|
| [Windows version](docs/WINDOWS_VERSION.md) | Complete Windows product scope |
| [Features](docs/FEATURES.md) | Detailed feature inventory and behavior |
| [Architecture](docs/ARCHITECTURE.md) | Rust architecture, modules, data flow, and boundaries |
| [UX specification](docs/UX_SPECIFICATION.md) | Navigation, screens, layout, and interaction rules |
| [Windows project tree](docs/WINDOWS_PROJECT_TREE.md) | Proposed source-code and resource directory structure |
| [Roadmap](docs/ROADMAP.md) | Phased implementation plan and acceptance gates |
| [Android version](docs/ANDROID_VERSION.md) | Android edition reference |

## Design principles

- Windows 10 and Windows 11 support.
- Rust as the primary implementation language for Windows.
- English-only initial interface, with localization-ready resources for future languages including Arabic RTL.
- Dark and Light themes with configurable accent color.
- Local-first operation and modular online source adapters.
- Honest metadata, format, quality, and source availability.
- Explicit confirmation for important or destructive actions.
- No telemetry by default.
- No silent file deletion, overwrite, or metadata modification.

## Development status

The Windows edition is in product definition and architecture planning. Planned features are not claims of implementation. A feature is complete only after implementation, testing, and documented acceptance.

## License

The repository's existing [MIT License](LICENSE) remains in place. Third-party libraries and services may have their own terms.

---

**Repository:** [ObsiCrypt/ObsiCryptMusics](https://github.com/ObsiCrypt/ObsiCryptMusics)

**Project ecosystem:** [ObsiCrypt GitHub Profile](https://github.com/ObsiCrypt) · [DBSARE](https://github.com/ObsiCrypt/DBSARE) · [NetScope](https://github.com/ObsiCrypt/NetScope)

*ObsiCryptMusics — Your music, organized across platforms.*
