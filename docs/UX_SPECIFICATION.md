# ObsiCryptMusics Windows — UX Specification

## 1. Experience principles

- Desktop-first, responsive Windows application for Windows 10 and Windows 11.
- Premium dark, artwork-led visual identity with blur, overlays, and glass-like surfaces.
- Light theme is supported; accent color is user-configurable.
- English-only initial release with localization-ready strings and future Arabic RTL support.
- Clear hierarchy, predictable navigation, restrained animation, and efficient use of screen space.
- Show truthful metadata and explicit loading, empty, unavailable, and error states.

## 2. Application shell

- Hybrid collapsible sidebar for primary navigation.
- Six primary destinations: Home, Library, Downloads, Search, Settings, Player.
- Advanced top bar with contextual page actions and search access.
- In-app notification center for application and task events.
- Customizable user profile area.
- Fixed mini-player at the bottom of the main window.
- Single-instance behavior.
- Tooltips for controls and interactive help for non-obvious workflows.

## 3. Home

- Sections: Trending Now, Pop Hits, and user-preferred genres.
- First-run country and genre selection with priorities and exclusions.
- Preferences are stored locally and editable in Settings.
- Dynamic refresh with caching.
- Core sections remain; additional sections can be customized.
- Artist and album pages with a compact side preview.
- Track cards should expose relevant actions without overcrowding the layout.

## 4. Library

- Music-centric navigation: Artists, Albums, Genres, Tracks.
- Physical folder browsing is a separate view.
- Search, sort, and filter controls should be available where useful.
- Library scan status and manual rescan are discoverable.
- Import wizard previews candidate files and metadata before confirmation.
- Unsupported/protected files display a clear unavailable state.
- Context menus support common playback, queue, playlist, and file-management actions.

## 5. Downloads

- Dedicated page with URL/track input and source candidate results.
- Show candidate source, match details, and available format/quality before starting.
- Manual source mode requires explicit user selection.
- Automatic source mode communicates selected source and fallback behavior.
- Download manager displays queue order, progress, speed, size, ETA when known, and status.
- Task actions: pause, resume, cancel, remove, retry, reorder, and inspect history.
- Filename collision dialog always offers Replace, Rename, and Skip.
- Successful downloads are automatically imported into the Downloads library.
- Metadata/artwork suggestions are presented for approval before embedding.

## 6. Search

- Search local library and online catalog results.
- Advanced filters, suggestions, and search history.
- Visually distinguish local tracks, online results, and downloadable candidates.
- Never imply that a search result is downloadable until a source confirms it.

## 7. Player

### Mini-player
- Fixed at the bottom of the main window.
- Shows artwork, track title, artist, playback progress, and essential controls.
- Provides quick access to the expanded player and queue.

### Expanded player
- Artwork and primary playback controls on the left.
- Lyrics and Queue panel on the right.
- Lyrics highlight by synchronized line.
- Queue supports drag/drop reorder, remove, Play Next, and Add to Queue.
- Background may use a restrained blurred version of the current artwork.
- Basic waveform/spectrum visualization.

## 8. Queue interaction model

- Preserve album/playlist context while allowing temporary additions.
- Play Next inserts immediately after the current item.
- Add to Queue appends to the end.
- Drag-and-drop changes order.
- Removing a queued item must not unexpectedly remove its library file.
- Queue remains intact during normal navigation.

## 9. Settings

Organize settings into clear groups:
- Appearance: Dark/Light, accent color, custom color.
- Discovery: country and genre preferences.
- Library: scan locations, exclusions, monitoring.
- Playback: quality, speed, EQ/effects where supported.
- Online sources: Manual/Automatic selection mode.
- Downloads: destination, quality, collision behavior.
- Cache and offline storage.
- Startup and system tray.
- Backup and data management.
- Privacy and permissions.
- Updates and application information.

## 10. File operations and confirmations

- Confirm Delete, Replace, Move, and Bulk actions.
- Delete to Recycle Bin by default.
- Permanent deletion requires an explicit confirmation.
- Locked/in-use files produce a clear blocking explanation.
- Metadata and artwork writes require user approval when based on online proposals.
- Show progress and per-file failures for batch operations.
- Offer undo where the operation can be safely reversed.

## 11. Drag-and-drop

- Support contextual drag-and-drop throughout the application.
- Dropping a track on the player/queue adds or plays it according to the target area; it must not unexpectedly move or delete files.
- Multiple files opened or dropped from Explorer offer Play Now, Add to Queue, or Import.
- Dropping files into a library import target opens the import preview flow.

## 12. System tray and background behavior

- X hides to tray by default and playback continues.
- User can choose close-to-exit or close-to-tray behavior.
- Tray menu offers core playback and application actions.
- Explicit Exit stops playback.
- Start with Windows is optional; user chooses Main Window or System Tray.
- Supported keyboard/Fn media keys work while ObsiCryptMusics is in the background.
- Windows media controls expose Play/Pause, Previous, Next.

## 13. Feedback and reliability

- Skeleton loading for asynchronous content.
- Contextual empty states and actionable errors.
- In-app notification center rather than noisy playback toasts.
- Branded loading presentation and restrained transitions.
- No fake progress, fabricated metadata, or false success state.
