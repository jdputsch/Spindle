---
status: "accepted (retrospective)"
date: 2027-01-01
decision-makers: "upstream: gmoyle · recorded by jdputsch"
---

# Rename AutoRip2MKV to Spindle, with identity migration

> Retrospective record. Reconstructed from `AppIdentity.swift` and the
> changelog's rename section (upstream's unreleased 2.2 work).

## Context and Problem Statement

The application outgrew its name: what began as a DVD ripper that outputs MKV
became a disc-to-library importer — movies, TV episodes, music CDs, photo,
home-video and data discs. "AutoRip2MKV" described a fraction of it.

A rename on macOS is not just a display string: the bundle ID, data folders
(`Application Support`, `Caches`), UserDefaults domain and DMG all carry the
identity, and users have rip histories and TCC grants tied to all of it.

## Decision Drivers

- A name that matches the product's scope (and the roadmap's).
- Users' rip history and settings must survive the rename.
- No dual identity maintained forever.

## Considered Options

- **Keep the old name** — accurate-ish in 2024, wrong by 2026; constrains
  every future feature conversation.
- **Rename with a one-time migration** *(chosen)*.
- **Rename with a fresh start** — users lose rip history; unacceptable.

## Decision Outcome

Chosen option: **rename with one-time migration.**

- The app, bundle ID (`com.gmoyle.spindle`), data folders, cache folder and
  DMG took the new name.
- `AppIdentity.migrateFromLegacyNameIfNeeded()` runs first in `main.swift`:
  it copies the old `com.autorip2mkv.mac` defaults and moves
  `Application Support/AutoRip2MKV-Mac` once, so already-ripped discs are
  still recognized.
- Pre/post-processing scripts receive `SPINDLE_*` environment variables
  instead of `AUTORIP_*`.
- Legacy per-folder `rip_complete.json` markers are still read, so rips from
  the oldest versions remain known.

### Consequences

- Good, because the name now matches what the app does.
- Good, because identity lives in one place (`AppIdentity`), making any
  future change a one-file change.
- Bad, because the bundle ID changed: macOS re-prompts for removable-volume
  access, and users must grant it again.
- Bad, because existing user scripts keyed to `AUTORIP_*` variables had to
  be updated.

### Confirmation

`AppIdentity` is the single owner of names and folders
([§08](../08-cross-cutting-concepts.md)); this record is why the migration
code must never be deleted while pre-rename installs exist.
