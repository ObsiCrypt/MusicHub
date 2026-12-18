# ObsiCryptMusics Windows — Roadmap

This roadmap is dependency-oriented and does not promise release dates. Windows implementation has not started. A task is complete only after implementation and verification.

## Stage 1 — Product definition

- [x] Define Windows 10/11 target and Rust implementation.
- [x] Define six main areas: Home, Library, Downloads, Search, Settings, Player.
- [x] Record the complete agreed feature inventory.
- [x] Define UX, navigation, themes, player, queue, and interaction behavior.
- [x] Define layered architecture and proposed Rust workspace.
- [x] Define the source-selection and music-download behavior.
- [ ] Review and verify the existing Android edition's feature inventory.
- [ ] Approve final Windows visual references and screen designs.

## Stage 2 — Technical foundation

- [ ] Evaluate Rust desktop UI frameworks for Windows 10/11.
- [ ] Evaluate audio playback/output libraries and codec support.
- [ ] Select local database and migration strategy.
- [ ] Select metadata/tagging and artwork libraries.
- [ ] Select network client and download-transfer infrastructure.
- [ ] Finalize crate boundaries and public interfaces.
- [ ] Set up formatting, linting, tests, CI, logging, and release builds.
- [ ] Implement application shell, navigation, themes, and localization resources.

## Stage 3 — Local-first core

- [ ] Implement database and migrations.
- [ ] Implement library scanner, folder selection, exclusions, and indexing.
- [ ] Implement background monitoring and manual rescan.
- [ ] Implement Artists, Albums, Genres, Tracks, and separate Folders views.
- [ ] Implement metadata reading and unsupported/protected-file reporting.
- [ ] Implement local playback and Windows default output integration.
- [ ] Implement mini-player, expanded player, and playback controls.
- [ ] Implement queue context, Play Next, Add to Queue, reorder, and persistence.
- [ ] Implement playlists, favorites, and collections.
- [ ] Implement import wizard and safe file operations.

## Stage 4 — Discovery and online playback

- [ ] Define normalized catalog and track-identity models.
- [ ] Define source-adapter capability contracts.
- [ ] Implement local/online search, filters, suggestions, and history.
- [ ] Implement country/genre onboarding and Home discovery.
- [ ] Implement artist and album pages.
- [ ] Implement Manual and Automatic source-selection policies.
- [ ] Implement supported online playback and clear failure states.
- [ ] Implement cache and offline indicators.

## Stage 5 — Music downloads

- [ ] Define an independently testable Music Download module.
- [ ] Implement supported track URL parsing and identification, including Spotify links.
- [ ] Implement multi-source candidate discovery and matching.
- [ ] Implement match scoring and Manual/Automatic selection.
- [ ] Implement format and quality selection based on real source capability.
- [ ] Implement sequential queue, progress, pause/resume/cancel/retry/reorder/history.
- [ ] Implement truthful resume behavior and filename collision prompts.
- [ ] Implement metadata/artwork proposals and optional LRC handling.
- [ ] Automatically import successful downloads into the Downloads library.
- [ ] Test module boundaries independently from UI and database.
- [ ] Document source capabilities and known limitations.

## Stage 6 — Complete desktop experience

- [ ] Complete Settings, profile, notification center, help, and tooltips.
- [ ] Complete dark/light themes and custom accent color.
- [ ] Complete lyrics management, version selection, offsets, and line sync.
- [ ] Implement EQ/effects where feasible and basic visualizations.
- [ ] Implement tray behavior, startup, single-instance behavior, and background playback.
- [ ] Implement keyboard shortcuts, Fn media keys, and Windows media controls.
- [ ] Implement Explorer integration, file associations, and contextual drag/drop.
- [ ] Implement cache management, storage overview, and warnings.
- [ ] Implement privacy dashboard, permissions, logs, and crash recovery.
- [ ] Implement backup/export/restore and scheduled retention.

## Stage 7 — Release engineering

- [ ] Select and implement .exe or .msi installer.
- [ ] Support current-user and all-users installation.
- [ ] Implement GitHub update checking and user-initiated download/install.
- [ ] Verify data preservation on update.
- [ ] Verify uninstall choices and protection of original music files.
- [ ] Test Windows 10 and Windows 11 compatibility.
- [ ] Test performance, memory use, large libraries, and long playback.
- [ ] Complete security, privacy, accessibility, and failure-mode review.
- [ ] Publish release documentation and known limitations.
- [ ] Declare stable only after all acceptance gates pass.

## Release discipline

- No feature is complete based only on a mock UI or placeholder.
- Do not advertise unsupported source, codec, quality, resume, or metadata behavior.
- Do not silently remove an agreed requirement; document and review deviations.
