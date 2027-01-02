# 05 · Building Block View

*(arc42 §5 — structure of the source code. Level 1 below; deep dives are the
three whiteboxes.)*

## Level 1

```mermaid
flowchart TD
    DD[DriveDetector] --> DC["DiscClassifier · HomeVideoDetector · HomeMadeDiscCheck"]
    DC --> CQ[ConversionQueue]
    MVC["MainViewController (+ extensions)<br/>Settings windows"] --> CQ
    CQ --> MR["MediaRipper (+ per-format extensions)"]
    MR --> SP2["Structure parsers<br/>IFO · BDMV/MPLS · HVDVD_TS · CD TOC"]
    MR --> DEC["DVDDecryptor · BluRayDecryptor"]
    MR --> MKV["MakeMKVBackend · MakeMKVInstaller"]
    MR --> FF[FFmpeg encodes]
    MR --> CR["ContentRouter · ContentTypeClassifier"]
    CR --> FIL["Library filers<br/>TVLibraryFiler · HomeVideoFiler · photo filing"]
    CR --> PRQ["PendingRoutingQueue → RoutingReviewWindowController"]
    PRQ --> MVC
    MR --> MP["MetadataProviders · DiscTitleQuery"]
    CQ --> SM["SettingsManager · RipHistoryStore · DiscIdentity · AppIdentity"]
    MVC -.-> SM
```

| # | Building block | Key types/files | Responsibility |
|---|---|---|---|
| 1 | Main window & settings UI | `MainViewController*`, `DetailedSettingsWindowController*`, `AppDelegate` (menu bar, activation) | Rip presentation, discs list, review UI, settings tabs |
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
  family: dispatch, per-format flows, staging layout, after the encodes.
- [whitebox-decryption.md](whitebox-decryption.md) — `DVDDecryptor`
  (libdvdcss) and `BluRayDecryptor` (libaacs fallback): interfaces, build and
  packaging, the AACS key database, legal.
- [whitebox-queue-and-drive-arbitration.md](whitebox-queue-and-drive-arbitration.md) —
  `ConversionQueue`, the `DiscReads` arbiter, the completion bridge, the
  supersede/rename flow and UI coupling.
