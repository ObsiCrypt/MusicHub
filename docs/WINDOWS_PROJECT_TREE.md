# MusicHub Windows — Proposed Project Tree

This is the proposed source and resource layout for the native Rust Windows edition. It is an architectural target, not a claim that these files already exist. Adjust exact crate boundaries after technical evaluation while preserving the separation of responsibilities.

```text
MusicHub/
├── Cargo.toml
├── Cargo.lock
├── rust-toolchain.toml
├── .cargo/
│   └── config.toml
├── .github/
│   └── workflows/
│       ├── ci.yml
│       └── windows-release.yml
├── assets/
│   ├── branding/
│   ├── icons/
│   ├── fonts/
│   └── artwork-placeholders/
├── resources/
│   ├── themes/
│   │   ├── dark/
│   │   └── light/
│   ├── localization/
│   │   └── en/
│   └── help/
├── crates/
│   ├── musichub-app/
│   │   └── src/
│   │       ├── main.rs
│   │       ├── bootstrap.rs
│   │       ├── lifecycle.rs
│   │       └── state.rs
│   ├── musichub-ui/
│   │   └── src/
│   │       ├── app.rs
│   │       ├── navigation/
│   │       ├── pages/
│   │       │   ├── home/
│   │       │   ├── library/
│   │       │   ├── downloads/
│   │       │   ├── search/
│   │       │   ├── settings/
│   │       │   └── player/
│   │       ├── components/
│   │       ├── dialogs/
│   │       ├── menus/
│   │       ├── view_models/
│   │       └── theme/
│   ├── musichub-domain/
│   │   └── src/
│   │       ├── entities/
│   │       ├── value_objects/
│   │       ├── events/
│   │       ├── errors.rs
│   │       └── policies/
│   ├── musichub-application/
│   │   └── src/
│   │       ├── use_cases/
│   │       ├── commands/
│   │       ├── queries/
│   │       ├── services/
│   │       └── ports/
│   ├── musichub-storage/
│   │   └── src/
│   │       ├── database/
│   │       ├── migrations/
│   │       ├── repositories/
│   │       └── settings/
│   ├── musichub-library/
│   │   └── src/
│   │       ├── scanner/
│   │       ├── indexer/
│   │       ├── monitor/
│   │       ├── duplicates/
│   │       └── import/
│   ├── musichub-audio/
│   │   └── src/
│   │       ├── playback/
│   │       ├── queue/
│   │       ├── decoding/
│   │       └── output/
│   ├── musichub-discovery/
│   │   └── src/
│   │       ├── search/
│   │       ├── catalog/
│   │       ├── matching/
│   │       └── ranking/
│   ├── musichub-sources/
│   │   └── src/
│   │       ├── traits.rs
│   │       ├── registry.rs
│   │       └── adapters/
│   ├── musichub-downloads/
│   │   └── src/
│   │       ├── manager/
│   │       ├── queue/
│   │       ├── transfer/
│   │       ├── validation/
│   │       ├── naming/
│   │       └── import_handoff/
│   ├── musichub-metadata/
│   │   └── src/
│   │       ├── readers/
│   │       ├── writers/
│   │       ├── artwork/
│   │       ├── proposals/
│   │       └── rename_templates/
│   ├── musichub-lyrics/
│   │   └── src/
│   │       ├── lrc/
│   │       ├── sources/
│   │       ├── synchronization/
│   │       └── library/
│   ├── musichub-playlists/
│   │   └── src/
│   │       ├── playlists/
│   │       ├── favorites/
│   │       └── collections/
│   ├── musichub-cache/
│   │   └── src/
│   │       ├── policy.rs
│   │       ├── eviction.rs
│   │       └── storage.rs
│   ├── musichub-windows/
│   │   └── src/
│   │       ├── tray/
│   │       ├── media_controls/
│   │       ├── media_keys/
│   │       ├── explorer/
│   │       ├── file_associations/
│   │       ├── startup/
│   │       └── recycle_bin/
│   ├── musichub-backup/
│   │   └── src/
│   │       ├── export/
│   │       ├── restore/
│   │       └── scheduler/
│   └── musichub-observability/
│       └── src/
│           ├── logging/
│           ├── diagnostics/
│           ├── crash_recovery/
│           └── privacy/
├── installer/
│   ├── resources/
│   └── scripts/
├── tests/
│   ├── integration/
│   ├── fixtures/
│   └── acceptance/
├── docs/
│   ├── WINDOWS_VERSION.md
│   ├── FEATURES.md
│   ├── ARCHITECTURE.md
│   ├── UX_SPECIFICATION.md
│   ├── WINDOWS_PROJECT_TREE.md
│   └── ROADMAP.md
├── README.md
└── LICENSE
```

## Boundary notes

- `musichub-app` is the composition root; it wires dependencies and owns application lifecycle.
- `musichub-ui` calls application use cases and renders state; it must not directly manipulate persistence or files.
- `musichub-domain` remains independent of UI frameworks and provider-specific models.
- `musichub-sources` isolates provider adapters and normalizes capabilities/results.
- `musichub-downloads` owns music download orchestration and must not depend on UI pages.
- `musichub-library` owns local scanning/indexing/import; `musichub-metadata` owns tag and artwork operations.
- `musichub-windows` contains operating-system integration only.
- The workspace may initially combine small crates if that reduces complexity, but public module contracts and dependency direction must remain clear.
- Exact library choices and crate splits are finalized after compatibility, maintenance, and performance evaluation.
