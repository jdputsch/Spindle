# 05 · Building Block View

*(arc42 §5 — structure of the source code. Level 1 below; deep dives are the
three whiteboxes. A level-1 Mermaid diagram lands with full population.)*

## Level 1

| # | Building block | Key files | Responsibility |
|---|---|---|---|
| 1 | Main window & settings UI | `MainViewController*`, `DetailedSettingsWindowController*` | Rip presentation, discs list, review UI, settings tabs |
| 2 | Disc intake | `DriveDetector`, `DiscClassifier`, `HomeVideoDetector`, `HomeMadeDiscCheck` | Detect mounts; decide what the disc *is* (`DiscKind`); catch home videos |
| 3 | Queue | `ConversionQueue` (+ ejection/ripper delegates), `PendingRoutingQueue`, `RoutingReviewWindowController` | Two-phase jobs: concurrent reads, serial encodes; pending routing decisions |
| 4 | Ripper core | `MediaRipper` + `MediaRipper+*.swift` | Per-format import: DVD, Blu-ray/UHD, HD DVD, audio CD, photo/data discs; FFmpeg encode args |
| 5 | Structure parsers | `DVDStructureParser`, `BluRayStructureParser`/`BluRayIndexParser`, `HDDVDStructureParser`, `AudioCDTOC` | Read disc structures (IFO, BDMV/MPLS, HVDVD_TS, `.TOC.plist`) into titles/tracks |
| 6 | Decryption | `DVDDecryptor` (libdvdcss), `BluRayDecryptor` (libaacs) | CSS decryption of raw DVD reads; AACS fallback path |
| 7 | MakeMKV backend | `MakeMKVBackend`, `MakeMKVInstaller` | Drive `makemkvcon`; parse robot output; install/update MakeMKV |
| 8 | Routing & filing | `ContentRouter`, `ContentTypeClassifier`, `TVLibraryFiler`/`TVEpisodePlanner`, `HomeVideoFiler`, `LibraryFiles`, `PhotoLibraryNaming`/`PhotoIndex`, `ApplePhotosImporter` | Movie/TV classification; per-library naming and moves |
| 9 | Metadata | `MetadataProviders`, OMDb/TMDB/MusicBrainz providers, `DiscTitleQuery` | Turn disc labels into titles; episode planning |
| 10 | Persistence & settings | `SettingsManager`, `RipHistoryStore`, `DiscIdentity`, `AppIdentity`, `ScriptRunner`, `Logger` | UserDefaults; rip registry; app identity & migration; pre/post hooks |

## Whiteboxes

- [whitebox-rip-pipeline.md](whitebox-rip-pipeline.md) — the `MediaRipper`
  family: per-format flows, staging layout, encode lifecycle *(stub)*.
- [whitebox-decryption.md](whitebox-decryption.md) — the decryption blocks
  (from the historical integration guide; to be restructured).
- [whitebox-queue-and-drive-arbitration.md](whitebox-queue-and-drive-arbitration.md) —
  the queue, the `DiscReads` lock and two-drive behavior *(stub)*.
