# MusicHub Architecture Direction

## Product Structure

MusicHub is one product with platform-specific editions:

- **Android:** Existing mobile application, implemented using Java and Kotlin, targeting Android 13 and earlier.
- **Windows:** Planned desktop application, to be implemented in Rust for Windows 10 and Windows 11.

The editions share product concepts and design language while using platform-appropriate implementation choices. The codebases and platform integrations are independent unless a shared component is deliberately designed later.

## Architectural Principles

1. **Platform-appropriate UX:** Use interaction patterns that fit each operating system.
2. **Separation of concerns:** Keep playback, library indexing, metadata, downloads, and presentation responsibilities distinct.
3. **Explicit file operations:** Make changes to user files visible and predictable.
4. **Graceful format handling:** Detect unsupported or protected media and report limitations without destructive fallback behavior.
5. **Verifiable status:** Distinguish implemented capabilities from planned capabilities in documentation.

## Decisions Still Open

The Windows module boundaries, persistence strategy, audio engine, packaging approach, and any synchronization model between editions have not yet been finalized.

These decisions should be recorded before implementation rather than assumed in advance.
