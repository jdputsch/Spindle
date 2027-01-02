# 01 · Introduction and Goals

*(arc42 §1 Introduction and Goals, with §4 Solution Strategy folded in as
*Approach* — see the [deviations note](README.md#deviations-from-the-template).)*

## What Spindle is

Spindle is a native macOS (13+) disc-to-library importer. Insert a disc —
DVD, Blu-ray/UHD, HD DVD, audio CD, photo disc, data disc, home-made DVD — and
its contents land in the right media library, named and organized, with
nothing to click. Films and TV seasons rip to MKV in Plex/Jellyfin/Emby-ready
layouts, music CDs rip to tagged FLAC with cover art, photos file by date,
home videos name by recording date. Importing from folders, USB drives and
Apple Photos is on the [roadmap](../roadmap.md).

## Quality goals (top)

| Priority | Goal | Refined in |
|---|---|---|
| 1 | **Never lose or corrupt the user's data** — never expose a partial file to a synced folder or media server | INV-1, INV-2 ([§10](10-quality-requirements.md)) |
| 2 | **Unattended operation** — insert → rip → eject with no prompts unless a decision is genuinely needed | §06 scenarios |
| 3 | **Coexist politely with macOS** — no TCC prompt storms, no drive contention with other processes | INV-3, INV-1 |
| 4 | **Maintainable by a tiny team plus AI agents** — extension-file structure, tests that never touch real hardware | §08, INV-5 |

## Stakeholders

- **End users** — own the discs and the libraries; want hands-free correctness.
- **Fork maintainer & contributors** — this fork (diverging from upstream,
  GUI first).
- **AI coding agents** — first-class workers here; served by `CLAUDE.md` and
  the tests-as-harness conventions (§08).
- **The upstream project** — gmoyle/Spindle; source of the pre-fork history
  archived in [legacy](../legacy/README.md).

## Approach *(folded §4 Solution Strategy)*

Five decisions shape everything; four are recorded as retrospective ADRs
(see the [decision index](09-architecture-decisions.md)):

1. **Programmatic AppKit, no SwiftUI, no storyboards.**
   ([ADR-0007](adr/0007-programmatic-appkit.md))
2. **Open-source decryption for DVD** ([ADR-0005](adr/0005-libdvdcss-for-dvd.md));
   **MakeMKV as the Blu-ray backend** with the libaacs path as fallback
   ([ADR-0006](adr/0006-makemkv-blu-ray-backend.md)).
3. **Encode to local staging, then move atomically** — never a partial file
   in an iCloud/NAS-synced destination
   ([ADR-0004](adr/0004-stage-locally-move-atomically.md)).
4. **A two-phase queue**: concurrent disc reads (one process per drive),
   serial background encodes, phase 2 overlapping the next disc's phase 1
   ([ADR-0003](adr/0003-serialize-drives-two-phase-queue.md)).
5. **Content-based classification** decides what a disc *is*; **library-aware
   filing** decides where its content *goes*
   ([ADR-0010](adr/0010-classify-discs-by-content.md)).
