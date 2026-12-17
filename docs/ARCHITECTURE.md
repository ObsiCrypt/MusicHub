# MusicHub Architecture

## 1. Product topology

MusicHub is one product identity with two platform-specific applications:

- **Android:** existing mobile edition implemented in Java and Kotlin, targeting Android 13 and earlier.
- **Windows:** planned native desktop edition implemented primarily in Rust for Windows 10 and Windows 11.

The editions share product concepts and visual identity, not a requirement to share a codebase. Platform-specific code, UI, persistence, and operating-system integrations remain independent unless a shared component is deliberately justified.

## 2. Architectural objectives

1. Keep the Windows application modular, testable, and maintainable.
2. Keep local playback and local-library workflows useful without network access.
3. Separate provider-specific behavior from application/domain logic.
4. Make file operations explicit, recoverable where possible, and non-destructive by default.
5. Avoid mandatory paid API accounts or a single-provider dependency for core local features.
6. Expose truthful capability, source, quality, and error information.
7. Keep the Music Download Engine independently testable and reusable.
8. Keep video downloading out of MusicHub; a separate Video Download Engine belongs to a future independent application.
9. Prefer Rust for the Windows application core and performance-sensitive modules; select UI and platform libraries after compatibility and maintenance evaluation.
10. Keep secrets, tokens, and provider credentials out of source control and logs.

## 3. Proposed logical layers

### Presentation layer
- Windows desktop shell, navigation, pages, dialogs, menus, tray UI, and player surfaces.
- View models / presentation state and user-command dispatch.
- Theme, localization resources, accessibility labels, tooltips, and responsive layouts.

### Application layer
- Use cases and orchestration: scan library, search, play, enqueue, download, import, edit metadata, manage playlists, backup, and restore.
- User preference and settings services.
- Job/progress coordination and notification-center events.
- Permission/confirmation gates for important operations.

### Domain layer
- Track, Artist, Album, Genre, Playlist, Collection, QueueItem, LyricsDocument, DownloadTask, SourceCandidate, LibraryLocation, and MetadataProposal.
- Playback state, source selection policy, quality policy, and file-operation rules.
- Domain validation independent of UI and provider SDKs.

### Infrastructure layer
- Local database and migrations.
- File-system scanning and monitoring.
- Audio decoding/output integration.
- Metadata and artwork readers/writers.
- HTTP/network clients and source adapters.
- Download transfer engine, cache, logs, backup archives, and Windows shell integration.

### Platform integration layer
- Windows 10/11 media controls, system tray, startup registration, notifications only where explicitly enabled, Recycle Bin, Explorer context menu, file associations, DPI, and default audio output device.
- OS capability detection with graceful degradation.

## 4. Suggested Rust workspace boundaries

The final crate names may change during implementation, but responsibilities should remain separated:

| Component | Responsibility |
|---|---|
| `musichub-app` | Application composition, lifecycle, dependency wiring |
| `musichub-ui` | Windows desktop UI and presentation state |
| `musichub-domain` | Domain entities, rules, and value types |
| `musichub-application` | Use cases and orchestration |
| `musichub-storage` | Database, migrations, settings, and repositories |
| `musichub-library` | Scanning, indexing, monitoring, and duplicate analysis |
| `musichub-audio` | Playback engine, queue integration, output-device handling |
| `musichub-discovery` | Search, catalog normalization, and candidate matching |
| `musichub-sources` | Provider interfaces and individual source adapters |
| `musichub-downloads` | Music download jobs, transfer, resume, validation, and import handoff |
| `musichub-metadata` | Embedded tags, artwork, metadata proposals, and safe writing |
| `musichub-lyrics` | LRC parsing, versions, offsets, and synchronization |
| `musichub-playlists` | Playlists, favorites, collections, and ordering |
| `musichub-cache` | Cache policy, eviction, pinning, and storage accounting |
| `musichub-windows` | Tray, media keys, Windows media controls, Explorer, installer/startup hooks |
| `musichub-backup` | Export, backup scheduling, restore, and retention |
| `musichub-observability` | Local logs, diagnostics, crash recovery, and privacy dashboard |

Do not create artificial crate boundaries where they add complexity without isolation value. The separation of responsibilities is mandatory; the exact workspace topology is an implementation decision.

## 5. Core module contracts

- UI calls application use cases; it must not directly mutate database tables or media files.
- Domain types must not depend on UI frameworks or provider-specific response models.
- Source adapters normalize provider results into common domain types and report capabilities and limitations.
- Download jobs report progress, source identity, selected format/quality, errors, and resumability truthfully.
- Metadata writing operates on a validated proposal and an explicit user-approved command.
- File operations use a central service that enforces confirmation, collision, locking, and Recycle Bin rules.
- Persistence changes use migrations and repository interfaces.
- Background tasks publish structured state changes; UI navigation must not cancel valid jobs unexpectedly.

## 6. Music discovery and download data flow

1. User enters a query or supported track URL.
2. The discovery layer identifies the track and normalizes available metadata.
3. For a Spotify track URL, MusicHub uses the URL as an identification/discovery input; it does not assume Spotify provides a downloadable audio file.
4. The matching layer searches configured source adapters for candidate recordings.
5. Candidates are scored using match accuracy, source reliability, available quality, and startup/transfer characteristics.
6. Manual mode presents grouped candidates and lets the user choose; Automatic mode selects and may fall back according to policy.
7. The download engine transfers only from a source that exposes a permitted, accessible download capability.
8. The result is validated, named, and imported into the Downloads library.
9. Metadata/artwork proposals are shown for approval before embedding.
10. The user can inspect the task history and resulting file.

Provider-specific code must not leak into the domain or UI. If an adapter becomes unavailable, other adapters and local-library workflows must remain operational.

## 7. Music Download Engine extraction boundary

The Music Download Engine is a first-class, isolated module set. Its public contract should accept normalized track identity, candidate source capabilities, user-selected quality/format, destination policy, and optional lyric/artwork/metadata requests. It should return a validated media artifact plus structured metadata and task results.

It must not depend on MusicHub's window layout, navigation, or database schema. Keep adapters behind interfaces, and make persistence injectable so the engine can later be extracted into a standalone library/service or another application.

**The Video Download Engine is not part of MusicHub.** Do not add video pages, video task types, subtitle workflows, or video-only dependencies to the MusicHub product. A separate future application may reuse an independently designed Video Download Engine.

## 8. Persistence and local data

Use a local database for application state, including library index, playlists, favorites, preferences, download history, lyrics references, source settings, and cache metadata. The specific database engine and schema must be selected and documented before implementation.

Keep user media files separate from the database and cache. Do not silently move or rename originals during scanning. Use migrations, integrity checks, and a documented backup/restore format.

## 9. Security, privacy, and failure handling

- Store credentials only when genuinely required; use Windows-protected credential storage where feasible.
- Never commit API keys, cookies, tokens, or personal data.
- Do not log secrets or full sensitive URLs.
- No telemetry by default.
- Make network access, local file access, and source capabilities visible to the user.
- Do not bypass DRM, authentication, paywalls, or technical access controls.
- Do not claim a source, quality, metadata field, or resume capability that has not been verified.
- Treat malformed media, unsupported formats, locked files, corrupt database state, and network failures as expected conditions with clear recovery paths.

## 10. Testing strategy

- Unit tests for domain rules, matching, quality selection, naming, queue behavior, LRC parsing, and metadata validation.
- Integration tests for database migrations, scanning, download jobs, import, cache eviction, and backups.
- Adapter contract tests using fixtures and mock servers.
- UI tests for navigation, dialogs, keyboard shortcuts, and accessibility.
- Windows 10 and Windows 11 compatibility testing.
- Performance tests for large libraries, startup, memory use, scanning, and playback stability.
- No release claim until build, test, packaging, and manual acceptance checks pass.

## 11. Decisions intentionally left open

The exact UI framework, audio backend, database engine, HTTP client, supported codec matrix, installer technology, and crate dependencies must be selected through a documented technical evaluation. Do not silently lock these choices before checking Windows 10/11 support, maintenance health, licensing compatibility, and performance.
