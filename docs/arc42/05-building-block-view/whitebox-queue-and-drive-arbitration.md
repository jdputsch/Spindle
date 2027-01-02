# Whitebox: Queue and Drive Arbitration

*(arc42 §5 whitebox — scope agreed, content pending full population. Covers
the subtlest machinery in the system.)*

- `ConversionQueue`: the `jobs` array behind the concurrent `jobsQueue`
  (reads `sync`, writes `async(flags: .barrier)`); `readingSources` /
  `jobsToStart` drive concurrent phase-1 reads; the serial `encodingQueue`
  runs phase 2, overlapping the next disc's phase 1.
- `DiscReads`: the enumeration lock. `makemkvcon info` opens *every* optical
  drive, so while any read is active MakeMKV opens its disc by device
  (`dev:/dev/rdiskN`) instead; a read starting during an enumeration waits.
- Supersede/rename flow: macOS renames a music CD seconds after mount;
  `supersedeReads` cancels the rip under the old name and blocks the
  duplicate (`renamedMounts`, `supersededJobs`).
- Job completion discipline: exactly one `mediaRipperDidComplete`/`DidFail`
  per job after retries; eject request via `ConversionQueueEjectionDelegate`
  only after the device is released.
- UI coupling: `readingJobIds` / `extractingJobId` so overlapping phases
  reset the right rip's UI.

This whitebox is the anchor for the planned retrospective ADR on
one-reader-per-drive serialization ([§09](../09-architecture-decisions.md)).
