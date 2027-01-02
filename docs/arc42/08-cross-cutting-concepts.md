# 08 · Cross-cutting Concepts

*(arc42 §8 — recurring patterns and conventions. Stub: the inventory is
complete; each concept gets a short subsection during full population. Source
material: the conventions in `CLAUDE.md`, which remains the operational
summary.)*

| Concept | Summary (to be expanded) |
|---|---|
| App identity & migration | `AppIdentity` owns app name, bundle ID, data folders; migrates the pre-2.2 `AutoRip2MKV-Mac` identity once at launch |
| Persistence | `SettingsManager` (UserDefaults, single source for settings); `RipHistoryStore` (disc-identity-keyed rip registry); `PendingRoutingQueue` |
| Re-rip semantics | `settingsFingerprint` — adding a key must not re-rip earlier discs unless the key is non-default |
| Error handling | Error enums conform to `LocalizedError` + `errorDescription`; never declare `localizedDescription` on an `Error` |
| Subprocess I/O | Read a stdout `Pipe` to EOF **before** `waitUntilExit()`; unread output goes to `FileHandle.nullDevice` (a full 64 KB pipe blocks the child forever) |
| Logging | `Logger.shared`, colored lines surfaced in the main window's log panel |
| Testing under XCTest | `XCTestConfigurationFilePath` detection suppresses modals/file panels; `DriveDetector.startMonitoring` is inert under tests so suites never see, eject or rip real discs |
| Verified copies & atomic moves | `VerifiedCopy` (SHA-256 while reading, then re-read); cross-volume moves copy under a hidden name and rename into place |
| Script hooks | `ScriptRunner` pre/post-processing scripts; `SPINDLE_*` environment variables |
| Source organization | Large types split across `Type+Area.swift` extensions; delegate-based callbacks; singletons for stores and detectors |
