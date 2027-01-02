---
status: "accepted (retrospective)"
date: 2027-01-01
decision-makers: "upstream: gmoyle · recorded by jdputsch"
---

# Drive Blu-ray ripping through MakeMKV; keep libaacs as fallback

> Retrospective record. Reconstructed from `MakeMKVBackend.swift`, the
> `performRipping` dispatch comment in `MediaRipper.swift`, the README's
> Blu-ray section and the changelog.

## Context and Problem Statement

Blu-ray (and UHD) discs use AACS and BD+. Unlike CSS, there is no
open-source implementation that "just works": libaacs needs a key database
(`~/.config/aacs/KEYDB.cfg`) the user must obtain and maintain, and Spindle
**cannot ship keys** without taking on their legal and logistical burden.
MakeMKV is a commercial application that manages AACS/BD+ keys and licensing
itself, and is free to use during its rolling beta (builds expire roughly
every 60 days unless registered).

## Decision Drivers

- Blu-ray ripping must actually work for a normal user.
- The app must ship no decryption keys.
- Expired MakeMKV beta builds must not strand the user mid-batch.

## Considered Options

- **libaacs as the primary path.** Zero external apps, but requires a
  user-maintained key database — effectively broken for almost everyone.
- **MakeMKV as the primary path** *(chosen)*, libaacs kept as an explicit
  fallback for advanced users.
- **Ship an AACS key database.** Legally untenable; rejected.

## Decision Outcome

Chosen option: **MakeMKV primary, libaacs fallback.**

- `MakeMKVBackend` drives `makemkvcon -r` (robot mode) and parses its
  `PRGV`/`MSG`/`DRV`/`TINFO` lines; it writes MKVs **directly** into the
  rip's staging folder, so Blu-ray jobs have no ffmpeg phase (the queue takes
  them via `directOutputFiles`).
- The dispatch (`performRipping`): with **Use MakeMKV for Blu-ray** on (the
  default) and MakeMKV installed, `performBluRayRippingWithMakeMKV`; if
  MakeMKV is missing, fall back to the libaacs path with a status message
  (it needs the user's `KEYDB.cfg`).
- `MakeMKVInstaller` handles the beta-expiry lifecycle: when MakeMKV reports
  "version is too old", the app can download the current build from
  makemkv.com and replace the expired one (or take a registration key).
- UHD discs ride the same path.

### Consequences

- Good, because Blu-ray/UHD ripping works out of the box for users who
  install MakeMKV, with zero keys shipped.
- Good, because the expiry problem — the classic failure mode of relying on
  MakeMKV — is handled inside the app.
- Bad, because Blu-ray support now depends on an external application the
  user must install, and on MakeMKV's beta/release cadence.
- Bad, because `makemkvcon` opens **every** optical drive when it starts —
  even for `file:` imports, even with `--noscan` — which is the root cause
  that forces the drive arbitration in
  [ADR-0003](0003-serialize-drives-two-phase-queue.md).
- Bad (accepted), because Blu-ray rips are remuxed, never transcoded: output
  is whatever MakeMKV produces.

### Confirmation

The backend's robot-mode parsing and `whileNoDiscIsRead` integration are
covered in the [queue whitebox](../05-building-block-view/whitebox-queue-and-drive-arbitration.md);
the user-facing story lives in the README's Blu-ray section.
