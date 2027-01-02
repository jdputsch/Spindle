---
status: "accepted (retrospective)"
date: 2027-01-01
decision-makers: "upstream: gmoyle · recorded by jdputsch"
---

# Decrypt DVDs in-process with libdvdcss

> Retrospective record. Reconstructed from `DVDDecryptor.swift`, the
> historical integration guide (now the
> [decryption whitebox](../05-building-block-view/whitebox-decryption.md)),
> `release.yml` and the changelog.

## Context and Problem Statement

Commercial DVDs are CSS-encrypted. Spindle wants DVD ripping to work **with
zero setup** — the headline "insert a disc, it lands in your library" must
hold for the most common disc type without the user installing anything.

## Decision Drivers

- Zero-setup DVD ripping (no external app required).
- Read at full drive speed, cell-exact, from the raw device.
- Battle-tested CSS implementation; no hand-rolled cryptography.

## Considered Options

- **Require MakeMKV for DVDs as well.** Works, but adds an install step and
  MakeMKV scans the whole disc first (up to ~15 minutes on complex discs)
  before reading.
- **Link libdvdcss (VideoLAN) and call it in-process** *(chosen)*.
- **Implement CSS decryption from scratch.** Legally and technically reckless;
  rejected without discussion.

## Decision Outcome

Chosen option: **libdvdcss, linked and called in-process.**

- `DVDDecryptor` wraps the libdvdcss C API via `@_silgen_name`
  (`dvdcss_open`/`dvdcss_seek`/`dvdcss_read`/`dvdcss_close`) and opens the raw
  block device (`/dev/rdiskN`) — not the mounted volume.
- Title keys are negotiated by seeking with `DVDCSS_SEEK_KEY`; sectors are
  read with `DVDCSS_READ_DECRYPT`. If a read fails mid-title (keys change
  between VOB files on some discs), the key is renegotiated and the read
  retried once.
- Build: `Package.swift` locates Homebrew's `libdvdcss` (`/opt/homebrew/opt`,
  `/usr/local/opt`) and links it via `unsafeFlags`. Release builds bundle the
  dylib into `Spindle.app/Contents/Frameworks` with rewritten install names,
  so releases run without Homebrew.
- **Also use MakeMKV for DVDs** remains a setting, but off by default for the
  whole-disc-scan cost above.

### Consequences

- Good, because DVDs rip with nothing installed, at full drive speed, reading
  only the title's own cells.
- Bad, because the build requires Homebrew libraries (and `unsafeFlags`, which
  pins the package away from certain tooling).
- Bad, because CSS circumvention legality varies by jurisdiction; the app
  ships the mechanism and the README's legal notice puts compliance on the
  user.

### Confirmation

The whitebox documents the interface; INV-4 (`closeDevice()` before eject)
exists because this block holds the raw device open during phase 1.

## More Information

Sibling decision: [ADR-0006](0006-makemkv-blu-ray-backend.md) — the same
question for Blu-ray, answered differently.
