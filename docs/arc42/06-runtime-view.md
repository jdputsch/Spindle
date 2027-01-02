# 06 · Runtime View

*(arc42 §6 — how building blocks interact at runtime. The mechanics behind
scenarios 1–3 live in the
[queue whitebox](05-building-block-view/whitebox-queue-and-drive-arbitration.md);
the decisions behind them are
[ADR-0003](adr/0003-serialize-drives-two-phase-queue.md) and
[ADR-0004](adr/0004-stage-locally-move-atomically.md).)*

## 6.1 Happy-path DVD rip

```mermaid
sequenceDiagram
    participant Drive
    participant DD as DriveDetector
    participant MVC as MainViewController
    participant CQ as ConversionQueue
    participant MR as MediaRipper (DVD)
    participant FF as ffmpeg

    Drive->>DD: mount notification (NSWorkspace)
    DD->>MVC: volume mounted
    MVC->>MVC: classify (DiscKind.dvd) + skip-check (⌥ forces re-rip)
    MVC->>CQ: addJob — disc identity captured while disc is mounted
    CQ->>MR: fresh MediaRipper; phase 1 on extractionQueue
    MR->>Drive: read + decrypt the title's cells to staging (rip-uuid/)
    Note over MR,Drive: full drive speed; unreadable sectors retried, then zero-filled
    MR->>CQ: mediaRipperDidComplete (after last sector, before encodes)
    CQ->>Drive: eject request (device already closed)
    Note over CQ: drive freed; this drive's next job may start
    CQ->>FF: phase 2 on the serial encodingQueue: pendingEncodes one at a time
    FF-->>CQ: finished MKV in staging
    CQ->>CQ: move file into the output dir; route; write rip-history
    Note over CQ: phase 2 overlaps the next disc's phase 1
```

## 6.2 Two drives at once (drive arbitration)

```mermaid
sequenceDiagram
    participant A as Drive A (reading)
    participant CQ as ConversionQueue
    participant DR as DiscReads
    participant B as Drive B (new disc)
    participant MKV as makemkvcon

    Note over A: Drive A's read is active (DR.begin(A))
    CQ->>DR: othersReading(than: B)?
    DR-->>CQ: yes — A is reading
    CQ->>MKV: open B by device: dev:/dev/rdiskN
    Note over MKV: no info disc:9999 enumeration while a read is active —<br/>it would open drive A too
    MKV->>B: rip concurrently
    B-->>CQ: read done → eject; encodes queue behind A's
```

The two inverse cases: a **read starting during an enumeration** waits for it
(`waitForEnumeration`); a **`dev:` open that fails** makes the later read
wait for the earlier one and fall back to enumeration.

## 6.3 Music CD renamed mid-rip (supersede)

```mermaid
sequenceDiagram
    participant macOS
    participant DD as DriveDetector
    participant MVC as MainViewController
    participant CQ as ConversionQueue

    macOS->>DD: "Audio CD" mounts
    DD->>MVC: disc (audio CD) → rip queued
    macOS->>DD: renames the volume to the album seconds later
    DD->>MVC: reports the renamed volume as a new disc
    MVC->>CQ: supersedeReads(onDevice:renamedTo:)
    CQ->>CQ: cancel the job under the old name (supersededJobs)
    MVC->>MVC: block the duplicate (renamedMounts)
    CQ->>CQ: rip re-queues under the album name (its own staging folder)
```

Pre-2.1 both rips failed (Passenger, *All the Little Lights* was the
discovery case); the supersede flow is the fix.

## 6.4 Import Media (folders and disc images)

Imported sources are presented *as discs* (`MediaImport.swift`,
`ImportSources`). MakeMKV opens them as `file:` specs — but makemkvcon opens
every optical drive on start regardless, so the import waits while any disc
is being read (`whileNoDiscIsRead` + the enumeration lock). A folder gets no
device at all (`findRawDVDDevice`); a mounted image gets only its own device;
an "eject" ends the import (`finishImport`) without ever touching hardware.

## 6.5 Blu-ray with an expired MakeMKV

`makemkvcon` reports "version is too old" → the licensing dialog offers:
buy a key, fetch and register the current free beta key, or enter a key. The
app can download the current build from makemkv.com and replace the expired
one (`MakeMKVInstaller`); queued rips surface the same dialog instead of
silently failing.

## 6.6 Failure paths

- **Unreadable sector** — retried one at a time, then zero-filled, up to a
  per-title cap; the rip survives damaged discs.
- **Cancel mid-read** — the job's `MediaRipper` is cancelled via
  `activeRippers`; the raw device is closed before the (now pointless) eject
  so the drive isn't left busy.
- **Eject on a locked Mac** — macOS refuses; the eject is retried as soon as
  the Mac unlocks (the keep-awake option exists because locked Macs neither
  mount nor eject).
- **Failure reporting** — exactly once per job, after retries, through the
  single-completion bridge.
