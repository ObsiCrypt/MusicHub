# ObsiCryptMusics Windows — Feature Specification

This document defines the planned Windows edition. It is a product specification, not a claim that the features are already implemented.

## 1. Platform and product shell

- Native Windows desktop application written primarily in Rust.
- Target Windows 10 and Windows 11.
- Six main areas: Home, Library, Downloads, Search, Settings, and Player.
- Hybrid collapsible sidebar, advanced top bar, in-app notification center, and customizable user profile area.
- Single-instance application behavior.
- Responsive desktop layouts and standard Windows DPI support.
- English-only initial interface; resource-based localization architecture for future languages, including Arabic RTL.
- Dark and Light themes, configurable accent color, and custom color picker.
- Premium artwork-led visual style, dark overlays, blur/glass-like panels, balanced contrast, and restrained animations.
- Skeleton loading, branded loading presentation, contextual empty states, comprehensive tooltips, contextual menus, and interactive help.

## 2. Home and discovery

- Home sections: Trending Now, Pop Hits, and genre-based sections.
- Aim for approximately 10–20 relevant tracks per genre when source catalogs provide enough results.
- Trending content refreshes dynamically with caching.
- First-run onboarding asks for preferred countries and genres, including priority and exclusions.
- Save onboarding choices in the local database; allow editing later in Settings.
- Core sections remain available; additional sections can be customized.
- Dedicated artist and album pages plus a compact side preview.
- Adaptive layouts based on window size.
- Display only metadata supplied by a source or verified locally; never invent missing values.

## 3. Library and scanning

- Scan known Windows Music folders and user-added paths.
- Music-centric views: Artists, Albums, Genres, and Tracks.
- Separate physical folder browser; do not force folder hierarchy into the music collection model.
- Background monitoring while ObsiCryptMusics is running and manual rescan.
- Detect added, moved, and deleted files and update the index without deleting originals.
- Configurable scan scope and excluded paths.
- Metadata-based duplicate detection.
- Different-quality copies remain separate physical files, though they may be grouped as the same recording.
- Support a broad practical range of audio extensions according to available decoders.
- Unsupported, protected, malformed, or unavailable files are clearly identified; never silently transform them.
- Library browsing, sorting, filtering, and search.
- Import wizard previews files and metadata, supports filters and exclusions, reviews duplicates, and requires confirmation.
- Import organization is virtual by default; do not automatically move or rename physical files.

## 4. Player and playback

- Local playback and supported online streaming.
- Fixed mini-player at the bottom of the main window.
- Expanded player: artwork on the left, synchronized Lyrics/Queue panel on the right.
- Play/Pause, Previous/Next, seek, shuffle, repeat, and queue controls.
- Hybrid context-aware queue: preserve album/playlist context while allowing temporary additions.
- Play Next inserts immediately after the current track; Add to Queue appends to the end.
- Drag-and-drop queue reordering and item removal.
- Queue and context persist during navigation.
- Synchronized line highlighting for lyrics; no word-by-word karaoke requirement.
- Playback speed from 0.25x to 3x with pitch preservation where supported.
- Advanced equalizer and audio effects where technically feasible.
- No automatic loudness normalization.
- Use the Windows default audio output device only; no in-app output-device selector.
- Stop playback on output-device disconnect and show a clear error if no output device is available.
- Basic waveform/spectrum visualization and animated blurred artwork background.
- No sleep timer.
- No playback notification/toast spam.

## 5. Online discovery and playback

- Search local and online music; online results must not be YouTube-only.
- Built-in source adapters; no arbitrary user-source plugin marketplace or source toggles.
- Two source-selection modes:
  - **Manual:** group candidates and let the user choose. On failure, show the error and let the user switch manually; no silent retry or source switching.
  - **Automatic:** score candidates and select/fallback automatically.
- Scoring considers match accuracy, quality, reliability, and startup speed.
- Stream directly where the source exposes a supported streaming capability.
- Clearly distinguish local, online-only, cached, and unavailable tracks.
- Core local playback/library must not require a paid developer account or provider API key.
- Any optional provider credential must be clearly explained and not presented as universally mandatory.
- Provider capabilities and availability must be reported honestly.

## 6. Music downloads

- Dedicated Downloads page and complete download manager.
- Accept supported music URLs and track-identification inputs, including Spotify track links.
- Spotify links are used to identify a track and discover matching recordings; do not assume Spotify supplies a downloadable audio file.
- Search multiple built-in source adapters and show matching candidate sources.
- Match using available title, artist, album, duration, and identifiers.
- Manual and Automatic source modes follow the policies above.
- Select audio format and quality according to actual source capability.
- Support practical audio extensions exposed by available decoders and source adapters.
- Never upconvert or label lossy audio as lossless; show actual available quality.
- Separate streaming quality from download quality.
- Optional lyrics/LRC retrieval and selection.
- Retrieve available artwork and metadata; show proposals for approval before embedding.
- Correct and configurable filename/title handling.
- Sequential download queue.
- Pause, resume, cancel, remove, manual retry, reorder, and history.
- Show progress, speed, transferred size, total size when known, and ETA when meaningful.
- Resume after restart only where the source/transfer protocol supports it.
- Automatically import successful downloads into the ObsiCryptMusics Downloads library.
- Filename collision policy: Ask Every Time, with Replace, Rename, and Skip.
- Keep failed tasks visible with actionable error information.
- Default destination: a ObsiCryptMusics folder under the user's Downloads directory; configurable.
- Cache is separate from original music and downloaded files.
- Use only sources and content that are accessible and permitted; do not bypass DRM, authentication, paywalls, or access controls.

## 7. Metadata and artwork

- Edit embedded metadata where file format and permissions support it.
- Support common tag fields and embedded artwork where supported.
- Never fabricate metadata or silently write incomplete values.
- Unsupported, protected, locked, or read-only files are clearly reported.
- Online metadata/artwork matches are proposals requiring user approval before embedding.
- Manual artist/album merge tools.
- Batch metadata editing with preview and confirmation.
- Rename templates based on available metadata.
- Preserve originals if a write fails; use safe temporary-write/replace patterns where feasible.

## 8. Lyrics

- Import local LRC files.
- Retrieve available lyric/LRC versions where supported.
- Present multiple versions/sources and let the user choose.
- Full lyrics management and local offline access.
- Manual timing offset while preserving original timestamps.
- Synchronized line highlighting in the player.
- Distinguish timed lyrics, plain text lyrics, and unavailable lyrics.

## 9. Playlists, favorites, and collections

- Create, rename, and delete playlists.
- Add/remove tracks; drag-and-drop ordering.
- Sort and search playlist contents.
- Custom playlist cover/artwork.
- No smart playlists or playlist folders in the initial scope.
- Favorite tracks, albums, artists, and playlists.
- Custom collections.
- Convert favorite groupings or collections into playlists.

## 10. Search

- Search local library and online music.
- Advanced filters, suggestions, and search history.
- Distinguish local matches, catalog results, and downloadable candidates.
- Do not claim a track is available until the selected source confirms it.

## 11. File management

- Rename, delete, move, copy, batch operations, folder creation, tags/artwork editing, and metadata-based rename templates.
- Confirmation for important actions: Delete, Replace, Move, and Bulk operations.
- Delete to Windows Recycle Bin by default; permanent deletion requires explicit confirmation.
- If a file is locked/in use, block the operation and ask the user to close the application using it.
- No silent overwrite or modification of unsupported/protected files.
- Advanced undo/redo where safe and technically possible.
- Contextual menus with search where useful.
- Show operation progress and per-file errors.

## 12. Cache and offline behavior

- Local library, local playback, playlists, favorites, and completed downloads work offline.
- Cache online content for offline access where supported and permitted.
- Clearly mark online-only content.
- Smart cache management with configurable maximum size and retention.
- Pinned offline content is protected from automatic eviction.
- Manual cache clearing.
- Cache remains separate from original files and downloads.
- Storage overview, low-storage warnings, manual database maintenance, basic optimization, and temporary-file cleanup.

## 13. Windows integration and lifecycle

- X hides to system tray by default while playback continues.
- Setting to choose close-to-exit or close-to-tray behavior.
- Tray menu with core playback and application actions.
- Explicit Exit stops playback.
- Hybrid startup: optional Start with Windows; user chooses Main Window or System Tray. No advanced startup-delay feature.
- Keyboard shortcuts and supported hardware Fn media keys work while the app is in the background.
- Windows media controls: Play/Pause, Previous, Next.
- Optional file associations.
- Explorer integration: Open with ObsiCryptMusics, Add to Library, and Play.
- Contextual drag-and-drop throughout the application.
- Dropped tracks in player/queue areas must not trigger unintended file operations.
- Multiple opened/dropped files offer Play Now, Add to Queue, or Import.
- Explorer drag-and-drop can play files directly.
- Basic crash recovery and local diagnostic logs.

## 14. Backup, privacy, and diagnostics

- Backup/export packages include ObsiCryptMusics data and settings; original music files are excluded by default.
- Daily, weekly, or monthly backup schedule.
- Configurable retention and storage location.
- No encryption requirement in the initial backup scope.
- Restore workflow with preview and confirmation.
- No telemetry by default.
- Local logs, privacy dashboard, and permissions page.
- Basic crash recovery and diagnostics without exposing secrets.

## 15. Settings

- Dark/Light theme and accent customization.
- Country/genre preferences.
- Library scan paths and exclusions.
- Download location and source mode.
- Streaming/download quality settings.
- Cache limits and retention.
- Startup and tray behavior.
- Backup schedule, retention, and destination.
- Privacy, permissions, and data-management controls.
- English initial language with localization-ready resources.

## 16. Installation, updates, and uninstall

- Windows installer as .exe or .msi; final choice is an implementation decision.
- Wizard supports current-user or all-users installation.
- In-app GitHub update checker.
- Manual Download and Install; no silent updates.
- Preserve user data during updates.
- Uninstall offers keep/delete application data.
- Never delete original music files during uninstall.

## 17. Reliability and acceptance

- Skeleton loading, contextual empty states, comprehensive tooltips, interactive help, and branded loading.
- Basic crash recovery, local logs, clear errors, progress, and per-file failure reporting.
- No false success states.
- A feature is complete only when implemented, tested, and its supported/unsupported cases are documented. A mock UI or placeholder does not count.
