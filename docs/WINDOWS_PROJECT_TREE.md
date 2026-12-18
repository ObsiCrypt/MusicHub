# ObsiCryptMusics Windows — Proposed Project Tree

This is the proposed source and resource layout for the native Rust Windows edition. It is an architectural target, not a claim that these files already exist. Adjust exact crate boundaries after technical evaluation while preserving the separation of responsibilities.

```text
ObsiCryptMusics/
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
│   ├── obsicryptmusics-app/
│   │   └── src/
│   │       ├── main.rs
│   │       ├── bootstrap.rs
│   │       ├── lifecycle.rs
│   │       └── state.rs
│   ├── obsicryptmusics-ui/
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
│   ├── obsicryptmusics-domain/
│   │   └── src/
│   │       ├── entities/
│   │       ├── value_objects/
│   │       ├── events/
│   │       ├── errors.rs
│   │       └── policies/
│   ├── obsicryptmusics-application/
│   │   └── src/
│   │       ├── use_cases/
│   │       ├── commands/
│   │       ├── queries/
│   │       ├── services/
│   │       └── ports/
│   ├── obsicryptmusics-storage/
│   │   └── src/
│   │       ├── database/
│   │       ├── migrations/
│   │       ├── repositories/
│   │       └── settings/
│   ├── obsicryptmusics-library/
│   │   └── src/
│   │       ├── scanner/
│   │       ├── indexer/
│   │       ├── monitor/
│   │       ├── duplicates/
│   │       └── import/
│   ├── obsicryptmusics-audio/
│   │   └── src/
│   │       ├── playback/
│   │       ├── queue/
│   │       ├── decoding/
│   │       └── output/
│   ├── obsicryptmusics-discovery/
│   │   └── src/
│   │       ├── search/
│   │       ├── catalog/
│   │       ├── matching/
│   │       └── ranking/
│   ├── obsicryptmusics-sources/
│   │   └── src/
│   │       ├── traits.rs
│   │       ├── registry.rs
│   │       └── adapters/
│   ├── obsicryptmusics-downloads/
│   │   └── src/
│   │       ├── manager/
│   │       ├── queue/
│   │       ├── transfer/
│   │       ├── validation/
│   │       ├── naming/
│   │       └── import_handoff/
│   ├── obsicryptmusics-metadata/
│   │   └── src/
│   │       ├── readers/
│   │       ├── writers/
│   │       ├── artwork/
│   │       ├── proposals/
│   │       └── rename_templates/
│   ├── obsicryptmusics-lyrics/
│   │   └── src/
│   │       ├── lrc/
│   │       ├── sources/
│   │       ├── synchronization/
│   │       └── library/
│   ├── obsicryptmusics-playlists/
│   │   └── src/
│   │       ├── playlists/
│   │       ├── favorites/
│   │       └── collections/
│   ├── obsicryptmusics-cache/
│   │   └── src/
│   │       ├── policy.rs
│   │       ├── eviction.rs
│   │       └── storage.rs
│   ├── obsicryptmusics-windows/
│   │   └── src/
│   │       ├── tray/
│   │       ├── media_controls/
│   │       ├── media_keys/
│   │       ├── explorer/
│   │       ├── file_associations/
│   │       ├── startup/
│   │       └── recycle_bin/
│   ├── obsicryptmusics-backup/
│   │   └── src/
│   │       ├── export/
│   │       ├── restore/
│   │       └── scheduler/
│   └── obsicryptmusics-observability/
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

- `obsicryptmusics-app` is the composition root; it wires dependencies and owns application lifecycle.
- `obsicryptmusics-ui` calls application use cases and renders state; it must not directly manipulate persistence or files.
- `obsicryptmusics-domain` remains independent of UI frameworks and provider-specific models.
- `obsicryptmusics-sources` isolates provider adapters and normalizes capabilities/results.
- `obsicryptmusics-downloads` owns music download orchestration and must not depend on UI pages.
- `obsicryptmusics-library` owns local scanning/indexing/import; `obsicryptmusics-metadata` owns tag and artwork operations.
- `obsicryptmusics-windows` contains operating-system integration only.
- The workspace may initially combine small crates if that reduces complexity, but public module contracts and dependency direction must remain clear.
- Exact library choices and crate splits are finalized after compatibility, maintenance, and performance evaluation.
