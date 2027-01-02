# 08 · Cross-cutting Concepts

*(arc42 §8 — recurring patterns that span building blocks. `CLAUDE.md` keeps
the condensed operational version of these; this section is the canonical
form.)*

### App identity and migration

`AppIdentity` owns the app name, bundle ID and data folders (Application
Support and Caches under `Spindle/`). The app was AutoRip2MKV until v2.2:
`AppIdentity.migrateFromLegacyNameIfNeeded()` runs first in `main.swift`,
copying the old `com.autorip2mkv.mac` defaults and moving
`Application Support/AutoRip2MKV-Mac` once, so already-ripped discs stay
recognized.

### Persistence

`SettingsManager.shared` wraps UserDefaults and is the single source of every
setting (the Settings windows and tests go through the same API).
`RipHistoryStore.shared` is the disc-identity-keyed registry that decides
"already ripped"; `PendingRoutingQueue.shared` persists routing decisions
awaiting review.

### Re-rip semantics — `settingsFingerprint`

The fingerprint of output-affecting settings decides whether a re-inserted
disc is skipped or re-ripped. **Adding a key re-rips every earlier disc
unless the key is only present when non-default** — the one rule that keeps
new settings from silently invalidating a user's library history. CDs pin
the fingerprint to `format: flac` so video settings never re-rip them.

### Error handling

Error enums conform to `LocalizedError` and implement `errorDescription`
(e.g. `DVDError`, `MakeMKVError`). Never declare `var localizedDescription`
on an `Error` type — `error.localizedDescription` never calls it.

### Subprocess I/O

Read a stdout `Pipe` to EOF **before** `waitUntilExit()`, and send output you
don't read to `FileHandle.nullDevice`. An unread pipe fills its 64 KB buffer
and blocks the child forever — a rule that applies to both `makemkvcon` and
`ffmpeg`.

### Logging

`Logger.shared` with categories; lines are colored and surfaced in the main
window's log panel (which must give its text view a width, or Dark Mode
renders it invisible — a fixed bug worth remembering).

### Testing under XCTest

App code detects XCTest via the `XCTestConfigurationFilePath` environment
variable (`TestingUtilities`) to suppress modal dialogs and file panels —
new modal UI must go through those helpers or tests hang (INV-5).
`DriveDetector.startMonitoring` does nothing under XCTest, so suites never
see, eject or rip a real disc. `SettingsTabPreferenceFramework.swift` is the
harness for checking Settings-tab bindings; pure parsers
(`MakeMKVBackend.parseTitleDurations`, `extractBetaKey`, `DiscIdentity`,
`ContentTypeClassifier`) are the cheapest things to test with fixtures.

The suite runs with **Xcode's toolchain**, not the Command Line Tools: XCTest
ships with Xcode, and plain `swift test` under CLT fails to find the XCTest
module. `./bin/test` runs `swift test` with `DEVELOPER_DIR` pointed at Xcode
(`/Applications/Xcode.app/Contents/Developer`; override with
`SWIFT_TEST_DEVELOPER_DIR`), leaving `xcode-select` on CLT for builds.

### Verified copies and atomic moves

`VerifiedCopy` hashes while reading and re-reads to verify. Files move into
their destination only when finished; moves to another volume copy under a
hidden name and rename into place (ADR-0004).

### Script hooks

`ScriptRunner.shared` runs user pre/post-processing scripts around a rip;
both hooks receive `SPINDLE_HOOK`, `SPINDLE_JOB_ID`, `SPINDLE_MEDIA_TYPE`,
`SPINDLE_SOURCE_PATH` and `SPINDLE_OUTPUT_DIR` in their environment (the
`AUTORIP_*` names died with the rename).

### Source organization

Large types are split across `Type+Area.swift` extensions
(`MainViewController+Delegates`, `+QueueTable`, `+FFmpeg`, `+OMDb`,
`+Constraints`; `MediaRipper+DVD/BluRay/HDDVD/AudioCD/…`). Callbacks flow
through delegate protocols (`MediaRipperDelegate`,
`ConversionQueueEjectionDelegate`). Singletons are the stores and detectors
(`SettingsManager`, `Logger`, `RipHistoryStore`, `PendingRoutingQueue`,
`DriveDetector`, `ScriptRunner`).

### Encoder arguments

`videoEncoderArguments(for:)` and `audioEncoderArguments(for:)`
(`MediaRipper+Conversion.swift`) pick VideoToolbox when hardware
acceleration is on and the encode supports it (H.264/HEVC, not lossless,
Apple Silicon), and add `-strict -2` for DTS.
