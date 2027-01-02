# 10 · Quality Requirements

*(arc42 §10 — kept lean by design: no formal quality tree, no ISO 25010 / Q42
vocabulary columns. The system's real quality requirements are its
invariants; each is a scenario with its enforcement point. See the
[deviations note](README.md#deviations-from-the-template).)*

| ID | Scenario (stimulus) | Expected response | Enforced / tested by |
|---|---|---|---|
| INV-1 | Two drives each start a rip | Both discs read concurrently; exactly one process per drive; MakeMKV opens by device (`dev:/dev/rdiskN`) while another read is active; enumerations wait for active reads | `DiscReads` lock; `MakeMKVBackend.whileNoDiscIsRead`; OS-access-mode retry · [ADR-0003](adr/0003-serialize-drives-two-phase-queue.md) |
| INV-2 | ffmpeg writes a rip | All encoding happens in local staging (`~/Library/Caches/Spindle/encoding/` or the Staging Folder setting); only finished files are moved; cross-volume moves copy under a hidden name then rename | `AppIdentity.stagingDirectory`; `ContentRouter` hidden-name moves · [ADR-0004](adr/0004-stage-locally-move-atomically.md) |
| INV-3 | The app is running | Never poll `mountedVolumeURLs` (each poll triggers a TCC prompt); react only to `NSWorkspace` mount/unmount notifications | `DriveDetector` |
| INV-4 | A disc read finishes | The raw device is closed **before** the eject request, or the eject fails as busy | `DVDDecryptor.closeDevice()` before eject; `ConversionQueueEjectionDelegate` |
| INV-5 | The test suite runs | No modal dialogs, no file panels, no real disc is seen, ejected or ripped | `TestingUtilities` (`XCTestConfigurationFilePath`); inert `DriveDetector.startMonitoring` |
| INV-6 | A settings key is added | Discs ripped earlier are not re-ripped unless the key's value differs from its default | `settingsFingerprint` construction rules |

These are mirrored, condensed, in `CLAUDE.md`'s guardrails so agents hit
them without hunting; this table is the canonical form.
