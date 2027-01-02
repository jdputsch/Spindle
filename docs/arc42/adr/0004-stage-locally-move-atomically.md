---
status: "accepted (retrospective)"
date: 2027-01-01
decision-makers: "upstream: gmoyle · recorded by jdputsch"
---

# Stage all encoding locally; move finished files atomically

> Retrospective record. Reconstructed from `CLAUDE.md`'s invariants and
> changelog entries (notably the 2.1.0 hidden-name-then-rename behavior for
  NAS moves); the decision predates the fork.

## Context and Problem Statement

Spindle's default output locations live in the user's `~/Documents` — which is
iCloud-synced (in the original maintainer's setup, synced and even viewed from
Windows) — and finished libraries often live on a NAS watched by a media
server. Both environments punish partial files brutally:

- iCloud/Dropbox-style sync uploads and propagates whatever it sees, including
  a half-written MKV.
- Plex/Jellyfin/Emby scanners pick up files as soon as they appear, marking a
  growing file as broken media.
- A crash or cancel mid-encode would otherwise leave garbage that looks like a
  completed rip.

Where may ffmpeg (and file copies) write, and how do finished files reach
their destination?

## Decision Drivers

- Never expose a partial file to a synced folder or a media-server scan
  (INV-2).
- Two concurrent rips (two drives — see
  [ADR-0003](0003-serialize-drives-two-phase-queue.md)) must never write into
  the same paths.
- Re-ripping the same disc must replace its files in place, atomically.

## Considered Options

- **Encode directly into the destination folder.** Fewest moving parts;
  violates every driver above.
- **Encode into a per-rip local staging area, move finished files into
  place.** *(chosen)*

## Decision Outcome

Chosen option: **stage locally, move atomically.**

- ffmpeg (and disc-copy operations) write only under
  `AppIdentity.stagingDirectory` — by default
  `~/Library/Caches/Spindle/encoding/`, or the Staging Folder set in Settings.
- Each rip stages in its own `encoding/rip-<uuid>/` folder (audio CDs:
  `cd-<discid>/` inside it), so two drives and two editions of one film never
  collide.
- Only finished files are moved into the output/library folders.
- Moves to another volume (a NAS) copy each file **under a hidden name and
  rename it into place** when complete, so a media server never sees a
  half-written file even across volumes.
- Disc copies (photo/data discs) use `VerifiedCopy`: SHA-256 while reading,
  then a re-read to verify, before anything is filed.
- A re-rip of the same disc replaces its files in the existing library folder
  and leaves other files (posters, subtitles the user added) alone.

### Consequences

- Good, because synced folders and library scans only ever see complete,
  verified files.
- Good, because concurrent rips are structurally unable to collide.
- Bad, because staging needs local free space proportional to the largest
  rip, and cross-volume moves add a full-copy delay after each encode.
- Bad, because the guarantee is only as good as the staging location: a user
  who points the Staging Folder itself at a synced folder reintroduces the
  problem (documented as a warning in the Settings guide).

### Confirmation

Stated as INV-2 in [§10](../10-quality-requirements.md) with its enforcement
points; the staging layout appears in the
[rip-pipeline whitebox](../05-building-block-view/whitebox-rip-pipeline.md).
