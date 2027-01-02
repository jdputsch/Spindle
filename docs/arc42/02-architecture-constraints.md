# 02 · Architecture Constraints

*(arc42 §2 — technical, organizational and legal constraints we don't control.)*

## Technical

- **macOS 13.0+**, Swift 5.8+, **SwiftPM only** — the `.xcodeproj` in the tree
  is stale and unused; `swift build` / `deploy.sh` are the build paths.
- **Programmatic AppKit** — no SwiftUI, no storyboards (inherited upstream
  decision; to be recorded as a retrospective ADR).
- **libdvdcss and libaacs are linked at build time** from Homebrew prefixes
  (`/opt/homebrew/opt`, `/usr/local/opt`) via `unsafeFlags` in
  `Package.swift`; release builds bundle the dylibs into
  `Spindle.app/Contents/Frameworks` (install names rewritten) so releases run
  without Homebrew.
- **FFmpeg is resolved at runtime** (bundled → app support → Homebrew →
  `$PATH` → evermeet.cx download); releases ship without it. See
  [§07 Deployment](07-deployment-view.md).
- **MakeMKV is an external application** the user installs; Spindle drives it
  via `makemkvcon` and can download/replace expired beta builds.

## Platform (macOS)

- **TCC permissions**: removable volumes (disc access), photo library add-only
  (Apple Photos import). Every poll of mounted volumes triggers a prompt —
  hence the events-only rule (INV-3).
- **macOS DVD Player auto-launches on insert** and steals the drive.
- **A locked Mac neither mounts nor ejects discs** (hence the keep-awake
  option).
- **The maintainer's working directories are iCloud-synced** (including this
  repository) — nothing may write partial output into a synced folder (INV-2).
- **Distribution outside the Mac App Store** requires Developer ID signing,
  hardened runtime and notarization.

## Organizational

- Single maintainer plus AI agents; heavy reliance on `CLAUDE.md` as the
  shared operational context.
- Fork of gmoyle/Spindle (branched from upstream `master` @ `8571dcd`,
  Dec 2026); upstream merges still land periodically, so rename-clean commits
  matter (see ADR-0001).

## Legal

- CSS circumvention for DVDs is done by the user's locally linked libdvdcss;
  users are responsible for their jurisdiction (see the README legal notice).
- **No AACS keys ship with the app**; Blu-ray decryption is delegated to
  MakeMKV, which manages its own licensing.
