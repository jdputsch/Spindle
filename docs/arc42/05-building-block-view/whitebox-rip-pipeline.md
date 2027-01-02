# Whitebox: Rip Pipeline

*(arc42 §5 whitebox — the `MediaRipper` family: one rip, end to end.
Anchored by [ADR-0003](../adr/0003-serialize-drives-two-phase-queue.md),
[ADR-0004](../adr/0004-stage-locally-move-atomically.md),
[ADR-0005](../adr/0005-libdvdcss-for-dvd.md) and
[ADR-0006](../adr/0006-makemkv-blu-ray-backend.md).)*

Every job gets a **fresh `MediaRipper`** (tracked by the queue in
`activeRippers[jobId]`) whose `performRipping` dispatches on the disc kind.
`withRetries` wraps the risky paths; it reports failure **exactly once, after
retries** — the queue's bridge relies on that.

## Dispatch (`MediaRipper.performRipping`)

| Disc kind | Handler | Retries | Completes |
|---|---|---|---|
| `dvd`, `ultraHDDVD` | `performDVDRipping` | yes (5 s delay) | **early** — after the last sector is read, before encodes, so the disc can eject |
| `bluray`, `bluray4K` | `performBluRayRippingWithMakeMKV` (default) / `performBluRayRipping` (libaacs fallback, with a status message when MakeMKV is missing) | libaacs path only | synchronously |
| `hddvd` | `performHDDVDRippingWorkflow` | yes | synchronously |
| `audioCD` | `performAudioCDRipping` | **no** — a retry would queue every track's encode twice | synchronously |
| `photoDisc` / `dataDisc` | `performPhotoDiscImport` / `performDataDiscImport` | — | via `postEjectWork` (phase 2) |
| `unknown` | throws `unsupportedMediaType` | — | — |

## DVD

1. `DVDStructureParser` reads the IFOs into titles with a `cellLayout`:
   reads start at the **physical sector of the title's first VOB** (not the
   IFO table's offset) and cover only the title's own cells.
2. Season discs: `TVEpisodeSelection.select` picks episodes and drops the
   "play all" title (and titles with identical cells).
3. `DVDDecryptor` reads the raw device at full drive speed into a staging
   `.vob` per title. Unreadable sectors are retried one at a time, then
   zero-filled, up to `maxSkippedSectorsPerTitle`. Interleaved cells
   (seamless branching) are walked **VOBU by VOBU** through each nav pack's
   DSI `NEXT_VOBU` pointer — never merged — and `dvdEncodeArguments` adds
   `-dts_delta_threshold 1` to close the timestamp jumps at branch points.
4. Each title becomes a `PendingEncode`; `mediaRipperDidComplete` fires once
   every title is on local disk (the early completion above).
5. Alternative: with **Also use MakeMKV for DVDs** (off by default),
   `MediaRipper+DVDMakeMKV.swift` stages titles via `makemkvcon` instead.

## Blu-ray / UHD

`MakeMKVBackend` drives `makemkvcon -r` and writes MKVs **directly** into the
rip's staging folder — no ffmpeg phase. The queue receives the files via
`directOutputFiles`. After that, `routeAfterEncodes` treats them like any
finished rip.

## Audio CD

`AudioCDTOC` parses cddafs's `.TOC.plist` (its block numbers include the
150-sector lead-in; the struct stores LBAs without it) and computes the
MusicBrainz disc ID. The album is resolved **before queueing**
(`MainViewController.lookupAlbum`, `MusicBrainzProvider`; a near match is
accepted only if every track length is within 3 s). Phase 1 copies each AIFF
track into `encoding/rip-<uuid>/cd-<discid>/` and fetches the cover; each
track is a `PendingEncode` to FLAC **whose output path is already the final
`Music/Artist/Album (Year)/` location** — there is no routing step. The
`settingsFingerprint` for CDs is just `format: flac`, so video settings
changes never re-rip CDs.

## Photo / data discs (copy-only)

Phase 1 copies everything to staging with `VerifiedCopy` (SHA-256 while
reading, then a re-read) and sets `postEjectWork`, which phase 2
(`performEncodes`) runs to file the files: `LibraryFiles.placeFile` /
`fileFolder`. Photos are filed by EXIF date in the library's own layout
(`PhotoLibraryNaming`: decade folders if the root has them, else
`year/date/`), deduped by hash through `PhotoIndex` and against every
same-size file already in the library (`PhotoLibraryContents`). Apple Photos
imports go through PhotoKit add-only (`ApplePhotosImporter`, injectable in
tests). These record a history `location` and write no `rip_complete.json`.

## Home videos

`configuration.homeVideo` makes the DVD ripper write **straight into**
`Home Videos/<date label>/`, rip every recording
(`HomeVideoDetector.titlesToRip`) and skip lookup and routing entirely.

## Staging layout

```
<stagingDirectory>/encoding/          ← AppIdentity.stagingDirectory
  rip-<uuid>/                         ← one folder per rip (never shared)
    cd-<discid>/                      ← audio CDs, inside their rip folder
```

One folder per rip is what lets two drives and two editions of one film run
at once (ADR-0004).

## After the encodes

`routeAfterEncodes` (DVDs) and the queue's phase 2 move finished files from
staging into the output dir; `ContentRouter` then moves the folder into the
Movies/TV root (or queues it in `PendingRoutingQueue` for review), with
`MovieNFO` and `MoviePoster` sidecars written alongside. The queue's
`writeRipCompleteMarker` records the rip in the registry; `ContentRouter.recentMoves`
maps a staging path to its routed path so the record shows the final location.
