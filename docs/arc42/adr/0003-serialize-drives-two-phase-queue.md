---
status: "accepted (retrospective)"
date: 2027-01-01
decision-makers: "upstream: gmoyle · recorded by jdputsch"
---

# Serialize drive access; read discs concurrently, encode serially

> Retrospective record. Reconstructed from `CLAUDE.md`, `ConversionQueue.swift`,
> `DiscReads.swift`, `MakeMKVBackend.swift` and the 2.1.0 changelog entries; the
> decision was made during upstream development (≈ 2026), not on the date above.

## Context and Problem Statement

Spindle's promise is hands-free batch ripping: insert a disc, walk away, keep
inserting. Three forces shape the queue design:

- **Disc reads are drive-bound and relatively fast** (a DVD reads at full
  drive speed in minutes); **encodes are CPU-bound and slow** (tens of
  minutes). Holding the disc during its encode blocks the drive for no reason.
- **`makemkvcon` finds discs by enumerating every drive** (`info disc:9999`),
  which opens each one. An enumeration while another drive is being read
  contends with that read — the cause of mysterious UHD failures ("Failed to
  open disc", no output), which are drive contention, not licensing.
- macOS itself competes for drives (DVD Player auto-launch; locked Macs refuse
  mount/eject).

How should jobs be scheduled so two drives read two discs at once, discs eject
as early as possible, and no process ever fights over a drive?

## Decision Drivers

- Both drives must be usable concurrently (users with two drives rip twice as
  fast).
- The disc must leave the drive as soon as its content is on local disk.
- Exactly one process per drive, ever (INV-1).
- Encodes must not starve the UI or contend with each other (VideoToolbox
  sessions, log noise, predictable progress).

## Considered Options

- **Fully serial queue** — one job at a time, disc stays in the drive until
  its encode finishes. Simple; wastes the second drive and keeps each disc
  hostage for the full encode.
- **Fully concurrent everything** — reads and encodes all at once. Drive
  contention with `makemkvcon` enumeration; unpredictable CPU load.
- **Two-phase pipeline with drive arbitration** *(chosen)* — phase 1 (extract
  to local staging) runs concurrently, one job per source drive; phase 2
  (encode) runs on a single serial queue; the disc is released for ejection
  the moment phase 1 ends.

## Decision Outcome

Chosen option: **two-phase pipeline with drive arbitration**, implemented in
`ConversionQueue` with `DiscReads` as the arbiter:

- Jobs move `pending → extracting → extracted → converting → completed`
  (`JobStatus`). Phase 1 runs on the concurrent `extractionQueue`
  (`.userInitiated`); `jobsToStart(jobs, reading:)` admits one job per source
  (`readingSources`), so two drives read two discs at once. Phase 2 runs on
  the serial `encodingQueue` (`.utility`) and overlaps the next disc's
  phase 1.
- **`DiscReads`** tracks reads in progress. While another drive is being
  read, a MakeMKV rip opens its own disc **by device** (`dev:/dev/rdiskN`)
  instead of enumerating; a read starting during an enumeration waits for it
  (`waitForEnumeration`); if the `dev:` open fails, the later read waits for
  the earlier one and enumerates.
- DVD jobs signal completion **after the last sector is read, before
  encodes** (see `performRipping` in `MediaRipper.swift`), so the queue can
  eject and start the drive's next job immediately — the device is closed
  before the eject request (INV-4).
- The `jobs` array is guarded by a *concurrent* `DispatchQueue`: reads
  `sync`, writes `async(flags: .barrier)`, including every check-then-set of
  `readingSources`.
- Each job gets a fresh `MediaRipper` (tracked in `activeRippers`), bridged by
  `QueueRipperDelegate` plus a semaphore; the bridge accepts only the first
  `mediaRipperDidComplete`/`mediaRipperDidFail`, and `MediaRipper` reports
  failure exactly once, after retries.

### Consequences

- Good, because both drives stay busy, discs eject in minutes, and encodes
  run predictably in the background.
- Good, because enumeration/read conflicts — the UHD "Failed to open disc"
  class of failure — are designed out rather than retried blindly.
- Bad, because the queue is the most subtle code in the system: barrier
  discipline, superseded/renamed mounts, and UI handlers that must consult
  `readingJobIds`/`extractingJobId` before resetting rip UI.
- Bad, because "eject" now depends on the device-release ordering invariant,
  which is easy to break silently (the eject just fails as busy).

### Confirmation

The invariants are stated in [§10](../10-quality-requirements.md) (INV-1,
INV-4) and mirrored as guardrails in `CLAUDE.md`; the mechanics are documented
in the [queue whitebox](../05-building-block-view/whitebox-queue-and-drive-arbitration.md).

## More Information

Related: [ADR-0004](0004-stage-locally-move-atomically.md) (where phase 1
writes), [ADR-0006](0006-makemkv-blu-ray-backend.md) (why `makemkvcon`'s
enumerate-everything behavior matters at all).
