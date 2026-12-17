# MusicHub Feature Specification

This is the product feature inventory. It records intended behavior, not proof that a feature has already been implemented. Unless explicitly marked otherwise, the detailed requirements below describe the planned Windows edition.

## 1. Editions and status

| Edition | Stack | Target | Status |
|---|---|---|---|
| Android | Java and Kotlin | Android 13 and earlier | Existing edition; detailed feature verification pending |
| Windows | Rust | Windows 10 and Windows 11 | Planned; implementation has not started |

## 2. Home and discovery

- Home dashboard with **Trending Now**, **Pop Hits**, and genre sections.
- Target approximately 10–20 currently relevant tracks per genre section where catalog data permits.
- Trending content should refresh dynamically, with caching to avoid unnecessary requests.
- First launch asks for preferred countries and genres, including priority and exclusion choices.
- Store discovery preferences in the local database and allow editing in Settings.
- Core home sections remain available; users can customize the order/visibility of additional sections.
- Adaptive layouts for window size and DPI.
- Dedicated artist and album pages, plus a compact side preview.
- Display only metadata supplied by a source or verified locally; never fabricate missing values.
- Clear loading skeletons, contextual empty states, and source-unavailable states.

## 3. Navigation and application shell

- Six core areas: Home, Library, Downloads, Search, Settings, and Player.
- Hybrid collapsible sidebar: persistent primary navigation with compact/collapsed behavior.
- Advanced top bar, in-app notification center, and customizable user profile area.
- Contextual menus throughout the application.
- Responsive desktop layout and standard Windows DPI handling.
- Single-instance behavior.
- Branded loading state and interactive help.
- Tooltips for controls, with contextual explanations for advanced settings.

## 4. Library and file discovery

- Scan known Windows Music folders and user-added folders.
- Music-centric views: Artists, Albums, Genres, and Tracks.
- Keep folder browsing as a separate view; do not force folder hierarchy into the music collection model.
- Background monitoring while MusicHub is running, plus manual rescan.
- Detect new, moved, and deleted files and update the index without deleting originals.
- Exclusion paths and configurable scan scope.
- Duplicate detection based on metadata; same recording at different quality remains as separate physical files while it may be grouped logically.
- Support a broad practical range of audio extensions and identify unsupported/protected files as unavailable rather than silently changing them.
- Library browsing, filtering, sorting, and search.
- Import wizard previews candidate files and metadata, supports filters/exclusions, duplicate review, and explicit confirmation.
- Import organization is virtual by default; scanning/importing must not automatically move or rename physical files.

## 5. Playback and player

- Local playback and supported online streaming.
- Fixed Spotify-style mini-player at the bottom of the main window.
- Expanded player: artwork on the left; synchronized Lyrics/Queue panel on the right.
- Playback controls: play/pause, previous/next, seek, shuffle, repeat, and queue access.
- Queue persists while navigating between pages.
- Hybrid context-aware queue: album/playlist context is preserved; temporary additions can be added without destroying the current context.
- **Play Next** inserts immediately after the current item; **Add to Queue** appends to the end.
- Drag-and-drop queue reordering and item removal.
- Queue context and ordering should survive normal navigation.
- Synchronized line highlighting for lyrics; no word-by-word karaoke requirement.
- Playback speed from 0.25x to 3x with pitch preservation where supported.
- Advanced equalizer and audio effects where technically feasible.
- No automatic loudness normalization.
- Use the Windows default audio output device only; do not add an in-app output-device selector.
- Stop playback on output-device disconnect and show a clear error if no output device is available.
- Basic waveform/spectrum visualization and an animated blurred artwork background, with restrained animation.
- No sleep timer.
- No playback notification/toast spam.

## 6. Online playback and source policy

- Source adapters are built in; no user plugin marketplace or arbitrary user-source toggles.
- Source selection supports two modes:
  - **Manual:** group available sources and let the user choose. If a source fails, show the failure and let the user switch; do not silently retry or switch.
  - **Automatic:** score sources and select/fallback automatically.
- Source scoring considers match accuracy, quality, reliability, and startup speed.
- Stream directly where a source exposes a supported and permitted streaming capability.
- Do not make online playback depend on YouTube search results only.
- Search results for music discovery should not be limited to YouTube.
- Clearly distinguish local, online-only, cached, and unavailable items.
- No mandatory paid developer account or provider API key for the core local player/library. Any optional provider credential must be clearly explained and must not be represented as universally required.
- Provider availability and terms can change; adapters must report capability and failure state honestly.

## 7. Music downloads

- Dedicated Downloads page and full download manager.
- Accept supported music URLs and track-identification inputs, including Spotify track links.
- A Spotify link is an identification/discovery input; Spotify is not assumed to provide the downloadable audio file.
- Search multiple built-in source adapters for matching recordings and show candidate sources.
- Matching should consider title, artist, album, duration, and other available identifiers.
- Manual and Automatic source modes follow the policy above.
- Allow audio format and quality selection based on actual source capability.
- Support the broad practical audio format set exposed by available codecs and source adapters.
- Quality options must reflect the actual source file; never upconvert or label lossy media as lossless.
- Separate streaming quality from download quality.
- Optional lyrics/LRC retrieval and selection.
- Retrieve artwork and available metadata; show proposals for approval before embedding.
- Correct, configurable filename/title handling.
- Sequential download queue.
- Pause, resume, cancel, remove, manual retry, reorder, and history.
- Show progress, speed, transferred size, total size when known, and ETA when meaningful.
- Resume after restart when the source/transfer protocol supports it; report when it does not.
- On successful download, automatically import the file into the MusicHub Downloads library.
- File-name collision policy: **Ask Every Time**, with Replace, Rename, and Skip choices.
- Failed tasks remain visible with actionable error information.
- Default destination: the user's Downloads directory under a MusicHub subfolder; destination is configurable.
- Cache remains separate from original music files and downloaded user-owned files.
- Only download from sources and content for which access and downloading are permitted; do not bypass DRM, authentication, paywalls, or access controls.

## 8. Metadata and artwork

- Edit embedded metadata where the file format and file permissions support it.
- Support common tag fields and artwork where the underlying format permits.
- Never fabricate values or silently write incomplete metadata.
- Unsupported, protected, or locked files must be clearly reported.
- Online metadata/artwork matches are proposals and require user approval before embedding.
- Manual artist/album merge tools.
- Batch metadata editing with preview and confirmation.
- Rename templates based on available metadata.
- Preserve original files if a write operation fails; use safe temporary-write/replace patterns where feasible.

## 9. Lyrics

- Import local LRC files.
- Retrieve available lyric/LRC versions where supported by configured sources.
- Present multiple versions/sources and let the user choose.
- Full lyrics management and local offline access.
- Manual timing offset while preserving original LRC timestamps.
- Synchronized line highlighting in the player.
- Clearly distinguish timed lyrics, plain text lyrics, and unavailable lyrics.

## 10. Playlists, favorites, and collections

- Create, rename, and delete playlists.
- Add/remove tracks; drag-and-drop ordering.
- Sort and search playlist contents.
- Custom playlist artwork/cover.
- No smart playlists and no playlist folders in the initial scope.
- Favorite tracks, albums, artists, and playlists.
- Custom collections.
- Convert a collection/favorites grouping into a playlist.

## 11. Search

- Search local library and online music.
- Online results must not be YouTube-only.
- Advanced filters, suggestions, and search history.
- Clear distinction between local matches, catalog matches, and downloadable candidates.
- Search should not claim availability until the selected source confirms it.

## 12. Settings and personalization

- Dark and Light themes.
- Configurable accent color and custom color picker.
- English-only initial UI.
- Resource-based localization architecture for future languages, including Arabic RTL.
- Onboarding country/genre preferences editable later.
- Configurable scan paths/exclusions, download location, cache limits, and backup settings.
- Background/tray behavior and startup preferences.
- Manual/Automatic online source mode.
- Privacy dashboard and permissions page.
- Advanced data-management controls.

## 13. Windows integration and lifecycle

- X button hides to system tray by default; playback continues.
- Setting to choose close behavior (exit or minimize to tray).
- Tray menu with core playback and application actions.
- Exit explicitly stops playback.
- Hybrid startup: optional Start with Windows; user chooses Main Window or System Tray. No advanced startup-delay feature.
- Support keyboard shortcuts and hardware media keys, including supported Fn media-key combinations while the app is in the background.
- Windows media controls: Play/Pause, Previous, Next.
- Optional file associations.
- Explorer integration: Open with MusicHub, Add to Library, and Play.
- Drag-and-drop files into semantically appropriate areas; dropping tracks into the player/queue should not unexpectedly perform file-management operations.
- Dropping multiple files offers Play Now, Add to Queue, or Import.
- Explorer drag-and-drop into the app can play directly.
- Basic crash recovery and local diagnostic logs.

## 14. File management and safety

- Rename, delete, move, copy, batch operations, folder creation, tag/artwork editing, and rename templates.
- Important-action confirmations for Delete, Replace, Move, and Bulk operations.
- Delete to Windows Recycle Bin by default; permanent deletion only through an explicit confirmed choice.
- If a file is locked/in use, block the operation and ask the user to close the application using it.
- Do not silently overwrite or modify unsupported/protected files.
- Advanced undo/redo where safe and technically possible.
- Contextual menus with search where useful.
- File-operation progress and per-file errors.

## 15. Cache, offline use, and storage

- Local library, local playback, playlists, favorites, and completed downloads work offline.
- Cache online content for offline access where the source and content rights permit it.
- Mark online-only content clearly.
- Smart cache management with configurable maximum size and retention.
- Pinned offline content is protected from automatic eviction.
- Manual cache clearing.
- Cache is separate from originals and downloaded files.
- Storage overview and low-storage warnings.
- Manual database maintenance, basic optimization, and temporary-file cleanup.

## 16. Backup, privacy, and diagnostics

- Backup/export packages include MusicHub data and settings; original music files are excluded by default.
- Daily, weekly, or monthly backup schedule.
- Configurable retention and storage location.
- No backup encryption requirement in the initial scope.
- Restore workflow with preview and confirmation.
- No telemetry by default.
- Local logs and a privacy dashboard.
- Permissions page showing relevant access.
- Basic crash recovery and diagnostic information without exposing secrets.

## 17. Installation, updates, and uninstall

- Windows installer in .exe or .msi form; final packaging choice remains an implementation decision.
- Installation wizard supports current-user or all-users installation.
- In-app GitHub update checker.
- Updates are manual: user chooses Download and Install; no silent updates.
- Preserve MusicHub data during updates.
- Uninstall offers keep/delete application data.
- Never delete original music files during uninstall.

## 18. Loading, help, and reliability

- Skeleton loading states.
- Contextual empty states and actionable error messages.
- Comprehensive tooltips.
- Interactive help.
- Branded loading presentation.
- Restrained, purposeful animations.
- Basic crash recovery.
- Clear progress and per-file failure reporting.
- No false success states.

## 19. Explicit exclusions and boundaries

- Video downloading and subtitle workflows are not MusicHub features; they belong to a separate future application.
- No sleep timer in the initial Windows scope.
- No smart playlists or playlist folders in the initial scope.
- No arbitrary user-defined online-source plugins.
- No in-app audio-output device selector.
- No silent source switching in Manual mode.
- No telemetry by default.
- No silent file deletion, metadata modification, or overwrite.
- No DRM, paywall, authentication, or access-control circumvention.

## 20. Acceptance principle

A feature is complete only when it is implemented, tested, and its supported/unsupported cases are documented. A UI placeholder, mock result, or unverified provider response does not count as a working feature.
