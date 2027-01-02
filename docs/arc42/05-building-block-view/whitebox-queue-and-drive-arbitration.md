# Whitebox: Queue and Drive Arbitration

*(arc42 §5 whitebox — `ConversionQueue` + `DiscReads`: the scheduling and
arbitration machinery. The subtlest code in the system; anchored by
[ADR-0003](../adr/0003-serialize-drives-two-phase-queue.md) and invariants
[INV-1 / INV-4](../10-quality-requirements.md).)*

Every rip goes through `ConversionQueue.addJob` — no code path rips directly.

## Job model

`ConversionJob` carries `sourcePath`, `outputDirectory`, `configuration`,
`mediaType`, `discTitle`, `priority` (`low / normal / high / urgent`),
`progress`, and an `estimatedDuration` predicted from media type and codec.
The **`discIdentity` is computed when the job is added**, while the disc is
still mounted — after the rip finishes the disc has been ejected and can no
longer be fingerprinted.

Status lifecycle: `pending → extracting → extracted → converting →
completed | failed(Error) | cancelled`.

## State and threading

- The `jobs` array is guarded by a **concurrent** `DispatchQueue`
  (`com.gmoyle.spindle.conversionQueue`): reads via `sync`, every write via
  `async(flags: .barrier)` — including any check-then-set of
  `readingSources`.
- **Phase 1 (`.extracting`)** runs on the concurrent `extractionQueue`
  (`.userInitiated`). `jobsToStart(jobs, reading:)` admits one job per
  *source* (`readingSources`), so two drives read two discs at once. Each
  job's `MediaRipper` is tracked in `activeRippers[jobId]`.
- **Phase 2 (`.converting`)** runs on the serial `encodingQueue`
  (`.utility`): `performEncodes` runs the job's `pendingEncodes` one at a
  time, moves each finished file from staging into the output dir, runs
  `postEjectWork`, then `writeRipCompleteMarker` updates the registry and
  breadcrumb. Phase 2 of one job **overlaps** phase 1 of the next.
- When phase 1 ends, the queue asks for an eject via
  `ConversionQueueEjectionDelegate` (the device is already closed — INV-4),
  frees the source from `readingSources`, and starts that drive's next job.

## The bridge

Each job's `MediaRipper` is connected through `QueueRipperDelegate` (private,
`ConversionQueue.swift`) plus a `DispatchSemaphore`. The bridge accepts only
the **first** `mediaRipperDidComplete` or `mediaRipperDidFail`, and
`MediaRipper` reports failure exactly once, after `withRetries` — so a
job's outcome is decided exactly once even when delegates fire redundantly.

## Drive arbitration (`DiscReads`)

`DiscReads` is the INV-1 arbiter: the set of sources being read, plus a
separate enumeration lock.

- `begin(source)` / `end(source)` bracket a read; `othersReading(than:)` and
  `earlierReading(than:)` query it.
- `makemkvcon` finds discs by enumerating every drive (`info disc:9999`),
  which opens them all. So: while another drive is being read, a MakeMKV rip
  opens **its own** disc by device — `dev:/dev/rdiskN` (`deviceSpec`) —
  instead of enumerating.
- A read starting while an enumeration is in progress **waits** for it
  (`waitForEnumeration`); if a `dev:` open fails, the later read waits for
  the earlier one and falls back to enumeration.
- `MakeMKVBackend.whileNoDiscIsRead` wraps every `makemkvcon` invocation
  (including `file:` imports — makemkvcon opens every optical drive on
  start, even with `--noscan`) so it only runs while no disc is being read,
  holding the enumeration lock.

## Supersede / rename flow

macOS renames a music CD from "Audio CD" to its album seconds after
mounting. `DriveDetector` reports the renamed volume as a new disc;
`MainViewController.supersedeReads(onDevice:renamedTo:)`
(`MainViewController+Remount.swift`) quietly cancels the rip under the old
name (`supersededJobs`) and blocks the duplicate (`renamedMounts`). Each CD
rip stages in its own folder, so the replacement can't collide with the
cancelled read.

## UI coupling

Because phase 2 of one job overlaps phase 1 of the next, UI handlers must
check `MainViewController.readingJobIds` (`extractingJobId` is its first)
before resetting the rip UI — otherwise a finishing encode erases the line
of the disc currently being read. Per-mount lookups are kept in
`discLookups`, recalled by `ripConfiguration(for:mountPoint:)`.
