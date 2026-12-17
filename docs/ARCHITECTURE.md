# MusicHub Architecture Direction

## Product Structure

MusicHub is treated as one product with platform-specific editions:

- **Android:** Existing mobile application.
- **Windows:** Planned desktop application.

The editions may share product concepts and design language while using platform-appropriate implementation choices.

## Architectural Principles

1. **Platform-appropriate UX:** Use interaction patterns that fit each operating system.
2. **Separation of concerns:** Keep playback, library indexing, metadata, downloads, and presentation responsibilities distinct.
3. **Explicit file operations:** Make changes to user files visible and predictable.
4. **Graceful format handling:** Detect unsupported or protected media and report limitations without destructive fallback behavior.
5. **Verifiable status:** Distinguish implemented capabilities from planned capabilities in documentation.

## Decisions Still Open

The Windows technology stack, internal module boundaries, persistence strategy, audio engine, and any synchronization model between editions have not yet been finalized.

These decisions should be recorded before implementation rather than assumed in advance.
