# ObsiCryptMusics Windows — Architecture

## 1. Scope and platform

This architecture describes only the planned Windows edition of ObsiCryptMusics.

- Primary language: Rust.
- Target: Windows 10 and Windows 11.
- Product: native desktop music application.
- Initial UI language: English; localization-ready resources for future languages and Arabic RTL.
- Android remains a separate edition implemented in Java and Kotlin for Android 13 and earlier.

The Windows edition is not a wrapper around another application. Its domain, UI, persistence, and operating-system integration are designed as ObsiCryptMusics components.

## 2. Architectural goals

- Modular, testable, maintainable Rust codebase.
- Local-first library and playback.
- Provider-specific behavior isolated behind source adapters.
- No mandatory paid developer account for core local functionality.
- Explicit, safe file operations.
- Honest source, quality, metadata, and error reporting.
- Independent Music Download module boundaries.
- Predictable performance, memory use, and background behavior.
- No telemetry by default.

## 3. Layered architecture

### Presentation
- Desktop shell, navigation, pages, dialogs, menus, tray UI, and player.
- Presentation state and command dispatch.
- Themes, localization, accessibility, tooltips, responsive layouts.

### Application
- Use cases: scan, search, play, queue, download, import, edit metadata, manage playlists, backup, and restore.
- Preferences and settings.
- Background job orchestration, progress, and notification-center events.
- Confirmation and permission gates.

### Domain
- Track, Artist, Album, Genre, Playlist, Collection, QueueItem, LyricsDocument, DownloadTask, SourceCandidate, LibraryLocation, and MetadataProposal.
- Playback state, source-selection policy, quality policy, and file-operation rules.
- No dependency on UI frameworks or provider response types.

### Infrastructure
- Local database and migrations.
- File-system scanning and monitoring.
- Audio decoding and output.
- Metadata and artwork readers/writers.
- Network clients and source adapters.
- Download transfer, cache, logs, and backup archives.

### Windows platform integration
- Windows 10/11 media controls, system tray, startup registration, Recycle Bin, Explorer context menu, file associations, DPI, and default audio output.
- Capability detection and graceful degradation.

## 4. Proposed Rust workspace tree

The exact crate names may be adjusted during implementation, but boundaries and responsibilities should remain explicit:

| Crate | Responsibility |
|---|---|
| `obsicryptmusics-app` | Composition root, lifecycle, dependency wiring |
| `obsicryptmusics-ui` | Desktop UI and presentation state |
| `obsicryptmusics-domain` | Domain entities, rules, value types |
| `obsicryptmusics-application` | Use cases and orchestration |
| `obsicryptmusics-storage` | Database, migrations, settings, repositories |
| `obsicryptmusics-library` | Scanning, indexing, monitoring, duplicate analysis |
| `obsicryptmusics-audio` | Playback engine, queue integration, output handling |
| `obsicryptmusics-discovery` | Search, catalog normalization, candidate matching |
| `obsicryptmusics-sources` | Provider interfaces and individual adapters |
| `obsicryptmusics-downloads` | Music download tasks, transfer, resume, validation, import handoff |
| `obsicryptmusics-metadata` | Embedded tags, artwork, proposals, safe writing |
| `obsicryptmusics-lyrics` | LRC parsing, versions, offsets, synchronization |
| `obsicryptmusics-playlists` | Playlists, favorites, collections, ordering |
| `obsicryptmusics-cache` | Cache policy, eviction, pinning, storage accounting |
| `obsicryptmusics-windows` | Tray, media keys, Windows media controls, Explorer, startup |
| `obsicryptmusics-backup` | Export, backup scheduling, restore, retention |
| `obsicryptmusics-observability` | Local logs, diagnostics, crash recovery, privacy dashboard |

Do not split crates merely for appearance. Keep clear module interfaces even if some small modules share a crate initially.

## 5. Dependency rules

- UI calls application use cases; it does not directly mutate database tables or media files.
- Application orchestrates domain and infrastructure through interfaces.
- Domain types do not depend on UI frameworks or provider-specific response models.
- Source adapters normalize provider responses and expose capabilities/limitations.
- Download jobs report progress, source, selected format/quality, errors, and resumability.
- Metadata writes require a validated proposal and explicit user-approved command.
- File operations pass through a central service enforcing confirmation, collision, locking, and Recycle Bin rules.
- Persistence changes use migrations and repository interfaces.
- Background jobs publish structured state changes and survive normal page navigation.

## 6. Music discovery and download flow

1. User enters a search query or supported music-track URL.
2. Discovery identifies the track and normalizes available metadata.
3. A Spotify track URL is an identification/discovery input; it is not treated as a direct downloadable audio endpoint.
4. Source adapters search for matching recordings.
5. Matching evaluates available title, artist, album, duration, identifiers, and source reliability.
6. Manual mode presents grouped candidates; Automatic mode scores and selects candidates and may fall back.
7. The download module transfers from a source that exposes an accessible and permitted download capability.
8. The result is validated and assigned a filename.
9. The downloaded file is automatically imported into the Downloads library.
10. Metadata/artwork proposals are presented for approval before embedding.
11. Task result and history remain available to the user.

## 7. Music Download module boundary

The download module must be independently testable and separable from the window layout, navigation, and ObsiCryptMusics database schema.

Its input contract should include normalized track identity, candidate source capabilities, selected format/quality, destination policy, and optional lyric/artwork/metadata requests. Its output should include a validated media artifact, structured metadata, and task result.

Keep source adapters behind interfaces. Make persistence injectable. Avoid UI-specific types in the module's public API.

## 8. Persistence

Use a local database for library index, playlists, favorites, preferences, download history, lyrics references, source settings, and cache metadata. Select the database engine and schema through a documented technical evaluation.

Keep media files separate from database and cache. Use migrations, integrity checks, and a documented backup/restore format.

## 9. Security, privacy, and resilience

- Store credentials only when required; use Windows-protected credential storage where feasible.
- Never commit API keys, cookies, tokens, or personal data.
- Do not log secrets or sensitive full URLs.
- No telemetry by default.
- Make network and local-file access understandable to users.
- Do not bypass DRM, authentication, paywalls, or access controls.
- Do not claim unsupported sources, quality, metadata, or resume capability.
- Handle malformed media, unsupported formats, locked files, database corruption, and network failures with clear recovery paths.

## 10. Testing strategy

- Unit tests: domain rules, matching, quality selection, naming, queue behavior, LRC parsing, metadata validation.
- Integration tests: migrations, scanning, download tasks, import, cache eviction, backup/restore.
- Source-adapter contract tests with fixtures and mock servers.
- UI tests: navigation, dialogs, keyboard shortcuts, accessibility.
- Windows 10 and Windows 11 compatibility tests.
- Performance tests: large libraries, startup, memory, scanning, and long playback.
- No release claim until clean build, tests, packaging, and manual acceptance pass.

## 11. Decisions still open

Evaluate and document the UI framework, audio backend, database engine, HTTP client, codec matrix, installer technology, and crate dependencies. Verify Windows 10/11 compatibility, maintenance health, performance, and dependency terms before selection.
