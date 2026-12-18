# ObsiCryptMusics for Windows

**Status:** Product definition and architecture planning. Windows implementation has not started.

## Platform

- Programming language: Rust.
- Operating systems: Windows 10 and Windows 11.
- Native desktop application.
- Initial UI language: English.
- Localization-ready resources for future languages, including Arabic RTL.
- Responsive UI, controlled memory use, efficient startup, and stable background playback.

## Main navigation

1. **Home:** Trending Now, Pop Hits, personalized genres, artists, and albums.
2. **Library:** local music organized by Artists, Albums, Genres, Tracks, plus separate folder browsing.
3. **Downloads:** multi-source music discovery, download queue, task controls, and history.
4. **Search:** local and online music search, filters, suggestions, and history.
5. **Settings:** appearance, library, source selection, downloads, cache, startup, privacy, and data management.
6. **Player:** fixed mini-player and expanded player with artwork, lyrics, queue, and visualizations.

## UX and visual direction

- Premium dark artwork-led interface with overlays, blur, and glass-like panels.
- Light theme also supported.
- Configurable accent color and custom color picker.
- Hybrid collapsible sidebar, advanced top bar, in-app notification center, customizable profile area.
- Responsive layout and standard DPI behavior.
- Restrained animations, skeleton loading, contextual empty states, branded loading, tooltips, and interactive help.
- All user-facing strings must be localization-ready.

## Home and onboarding

- First launch asks for preferred countries and genres, with priority and exclusion options.
- Save choices locally and allow editing in Settings.
- Home includes Trending Now, Pop Hits, and genre sections, aiming for around 10–20 tracks per genre where available.
- Dynamic refresh with caching.
- Core sections remain; additional sections can be customized.
- Dedicated artist/album pages and side preview.
- Never invent metadata.

## Library

- Scan known Windows Music folders and user-added locations.
- Separate Artists, Albums, Genres, Tracks, and physical folder views.
- Background monitoring while running and manual rescan.
- Detect added, moved, and deleted files without deleting originals.
- Configurable exclusions.
- Metadata-based duplicate detection; different-quality files remain separate physical files.
- Broad practical audio-format support according to available decoders.
- Import wizard previews files/metadata, supports filters and exclusions, reviews duplicates, and requires confirmation.
- No automatic physical move/rename during import.

## Player

- Local playback and supported online streaming.
- Fixed bottom mini-player.
- Expanded player with artwork left and Lyrics/Queue right.
- Play/Pause, Previous/Next, seek, shuffle, repeat.
- Hybrid context-aware queue; Play Next inserts after current, Add to Queue appends.
- Drag/drop reorder and removal; preserve queue during navigation.
- Synchronized lyric line highlighting.
- 0.25x–3x speed with pitch preservation where supported.
- Advanced EQ/effects where feasible; no automatic normalization.
- Windows default audio output only; stop on disconnect and report missing output.
- Basic waveform/spectrum and animated blurred artwork background.
- No sleep timer and no playback notification spam.

## Online sources and music downloads

- Search and discover music across built-in sources; not YouTube-only.
- Manual mode groups sources and leaves choice to the user; on failure, user switches manually.
- Automatic mode scores candidates and may fall back.
- Score matching accuracy, quality, reliability, and startup speed.
- Spotify track URLs may identify tracks for matching against other supported sources; they are not treated as direct audio download endpoints.
- Download format and quality reflect actual source capability; no upconversion or false lossless labels.
- Sequential download queue with pause/resume/cancel/remove/retry/reorder/history.
- Show progress, speed, size, and ETA when known.
- Resume after restart only when supported by the source.
- Optional LRC and lyrics; artwork/metadata proposals require approval before embedding.
- Automatically import successful downloads into the Downloads library.
- Filename collisions: Ask Every Time — Replace, Rename, or Skip.
- Default destination is a ObsiCryptMusics folder under Downloads; configurable.
- Core local functionality must not require a paid developer account or API key.

## Metadata, lyrics, playlists, and search

- Edit embedded metadata where supported; clearly report unsupported/protected/locked files.
- Online metadata/artwork proposals require user approval.
- Batch editing, manual artist/album merge, and metadata-based rename templates.
- LRC import and retrieval, multiple versions/sources, user selection, offline access, manual timing offset, and line synchronization.
- Playlists: create, rename, delete, add/remove, drag/drop order, sort, search, custom cover.
- No smart playlists or playlist folders initially.
- Favorites for tracks, albums, artists, playlists; custom collections and conversion to playlists.
- Search local and online music with advanced filters, suggestions, and history.

## File operations and safety

- Rename, delete, move, copy, batch actions, folder creation, tags/artwork, and rename templates.
- Confirm Delete, Replace, Move, and Bulk actions.
- Delete to Recycle Bin by default; permanent deletion requires explicit confirmation.
- Locked/in-use files are not forcibly changed.
- No silent overwrite, metadata write, or physical reorganization.
- Undo/redo where safe; progress and per-file errors.

## Offline, cache, and storage

- Local library, playback, playlists, favorites, and completed downloads work offline.
- Cache online content where supported and permitted; label online-only content.
- Configurable cache maximum and retention; pinned items protected from eviction.
- Manual cache clearing; cache separate from originals and downloads.
- Storage overview, low-storage warnings, database maintenance, and temporary-file cleanup.

## Windows integration

- X hides to system tray by default while playback continues.
- Configurable close-to-exit or close-to-tray behavior.
- Tray menu; explicit Exit stops playback.
- Optional Start with Windows; choose Main Window or System Tray.
- Single instance.
- Keyboard shortcuts and supported Fn media keys while backgrounded.
- Windows media controls: Play/Pause, Previous, Next.
- Optional file associations and Explorer actions: Open with, Add to Library, Play.
- Contextual drag-and-drop; multiple files offer Play Now, Add to Queue, or Import.
- Basic crash recovery and local logs.

## Privacy, backup, installation, and updates

- No telemetry by default; local logs, privacy dashboard, and permissions page.
- Backup/export includes app data/settings; original music excluded by default.
- Daily/weekly/monthly schedule, configurable retention/location, restore preview and confirmation.
- No encryption requirement in initial backup scope.
- Installer .exe or .msi, current-user or all-users.
- In-app GitHub update checker; manual Download and Install only.
- Preserve user data on update.
- Uninstall offers keep/delete app data and never deletes original music files.

## Acceptance

A feature is complete only when implemented, tested, and its supported/unsupported cases are documented. A placeholder or mock UI is not a completed feature. Release requires clean builds, automated and manual tests, Windows 10/11 compatibility, performance checks, and verified installer/update/uninstall behavior.

## Related documents

- [Feature specification](FEATURES.md)
- [Architecture](ARCHITECTURE.md)
- [UX specification](UX_SPECIFICATION.md)
- [Project tree](WINDOWS_PROJECT_TREE.md)
- [Roadmap](ROADMAP.md)
