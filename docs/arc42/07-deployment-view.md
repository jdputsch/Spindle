# 07 · Deployment View

*(arc42 §7 — how Spindle reaches the user's machine and what it needs there.)*

## Shipped artifact

`Spindle.app` in a DMG — Developer ID–signed, hardened runtime, notarized.
Built by `.github/workflows/release.yml` on tag push; the tag name is the
version and is written into `Info.plist` at build time. The workflow rejects
tags that aren't strictly `vX.Y.Z` — the fork's versioning scheme (and any
regex change it needs) is decided in [ADR-0002](adr/0002-fork-versioning-scheme.md).

Development deploys use `deploy.sh` (release build into `~/Applications`,
signed with the local Developer ID identity so TCC removable-volume grants
survive rebuilds).

```mermaid
flowchart LR
    subgraph APP["Spindle.app (DMG · signed · notarized)"]
        BIN[arm64 binary]
        FW["Contents/Frameworks:<br/>libdvdcss.2.dylib · libaacs.0.dylib"]
    end
    BIN --> MKV["/Applications/MakeMKV.app<br/>(user-installed)"]
    BIN --> FF["FFmpeg: app-support copy →<br/>Homebrew → PATH → evermeet.cx"]
    BIN --> AS["Application Support/Spindle:<br/>rip history · tv-series.json · photo-index.json"]
    BIN --> CACHE["Caches/Spindle/encoding:<br/>staging (or a user-set folder)"]
    BIN --> LIBS[Media libraries]
```

## Entitlements & permissions

`Spindle.entitlements` plus the TCC usage strings in `Info.plist`: removable
volumes (disc access), desktop/documents/downloads writes, photo library add
(Apple Photos import only).

## Runtime dependencies, resolved on the user's Mac

| Dependency | Resolution |
|---|---|
| **MakeMKV** | `/Applications/MakeMKV.app`, user-installed; `MakeMKVInstaller` can download the current build and replace an expired one; beta builds expire (~60-day cycle) |
| **FFmpeg** | bundled → `~/Library/Application Support/Spindle/ffmpeg` → Homebrew → `$PATH` (native arm64 preferred) → downloaded from evermeet.cx on first launch |
| **libdvdcss / libaacs** | linked from Homebrew at build time; **release builds bundle the dylibs** into `Contents/Frameworks` (install names rewritten), so releases need no Homebrew |

## On-disk locations

- `~/Library/Application Support/Spindle/` — rip history, `tv-series.json`,
  `photo-index.json`, downloaded FFmpeg.
- `~/Library/Caches/Spindle/encoding/` — staging (or the Staging Folder set
  in Settings); finished files are moved out atomically.
- `~/Library/Preferences/` — UserDefaults (settings), via `SettingsManager`.

## Superseded

The `distribute.sh` script pipeline documented in
[legacy/DISTRIBUTION_GUIDE.md](../legacy/DISTRIBUTION_GUIDE.md) is retired;
the maintainer's release-cutting procedure lives in
[`CONTRIBUTING.md`](../../../CONTRIBUTING.md) at the repository root —
process documentation is not architecture.
