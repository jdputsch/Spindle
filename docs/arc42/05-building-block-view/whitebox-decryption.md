# Whitebox: Decryption

*(arc42 §5 whitebox — the `DVDDecryptor` and `BluRayDecryptor` building
blocks. Decisions: [ADR-0005](../adr/0005-libdvdcss-for-dvd.md) (libdvdcss
for DVD), [ADR-0006](../adr/0006-makemkv-blu-ray-backend.md) (MakeMKV
primary for Blu-ray, libaacs fallback).)*

Two blocks, two different jobs:

| Block | Library | Role |
|---|---|---|
| `DVDDecryptor` | libdvdcss (GPL-2.0, VideoLAN) | **primary** DVD path: CSS decryption of raw device reads |
| `BluRayDecryptor` | libaacs (LGPL-2.1, VideoLAN) | **fallback** Blu-ray path only; needs the user's key database |

## DVDDecryptor (libdvdcss)

Interface used by `MediaRipper+DVD`:

| Method | Behavior |
|---|---|
| `initializeDevice()` | `dvdcss_open` on the raw block device (`/dev/rdiskN`) — not the mounted volume |
| `getTitleKey(titleNumber:startSector:)` | seek with `DVDCSS_SEEK_KEY` so libdvdcss negotiates the title key |
| `readAndDecryptSectors(startSector:sectorCount:)` | seek (`DVDCSS_SEEK_MPEG`) then read with `DVDCSS_READ_DECRYPT`, 2048-byte sectors (`DVDCSS_BLOCK_SIZE`, shared with the reader). On failure: re-seek with `DVDCSS_SEEK_KEY` and retry once — title keys change between VOB files on some discs |
| `closeDevice()` | releases the raw device; `deinit` calls it too |

The C API is declared with `@_silgen_name` (`dvdcss_open`/`dvdcss_close`/
`dvdcss_seek`/`dvdcss_read`). Errors surface as `DVDError` (`LocalizedError`),
including `.notVideoData(sector:)` — the reader refuses to stage gigabytes of
disc metadata when the first sector isn't video.

Holding the raw device open is why two invariants exist: exactly one process
per drive (INV-1), and `closeDevice()` before the eject request or the eject
fails as busy (INV-4).

## BluRayDecryptor (libaacs)

`aacs_open` (with the key-file path) and `aacs_decrypt_unit` (6144-byte
units), also via `@_silgen_name`. Used only on the fallback path — when
**Use MakeMKV for Blu-ray** is off, or MakeMKV isn't installed — and it
requires a valid `~/.config/aacs/KEYDB.cfg`. For most users the primary
Blu-ray path never touches this block; see ADR-0006 for why.

## Build and packaging

- **Development builds** link Homebrew's `libdvdcss` / `libaacs`;
  `Package.swift` searches `/opt/homebrew/opt` and `/usr/local/opt` and links
  them via `unsafeFlags`. `brew install libdvdcss libaacs` is the documented
  prerequisite.
- **Release builds** bundle both dylibs into
  `Spindle.app/Contents/Frameworks` and rewrite their install names with
  `install_name_tool` (`@executable_path/../Frameworks/...`); each dylib is
  signed, then the app, then the DMG is notarized (`.github/workflows/release.yml`).
  Releases therefore run without Homebrew.

## AACS key database (fallback path only)

`~/.config/aacs/KEYDB.cfg` — community-maintained lists exist; keys can also
be generated from discs you own. Without it the fallback path cannot open a
protected disc.

## Troubleshooting

| Symptom | Fix |
|---|---|
| `could not find library 'dvdcss'` at build time | `brew install libdvdcss libaacs` |
| `dyld: Library not loaded: @rpath/libdvdcss.2.dylib` at run time | use a release build (dylibs bundled); for local dev, Homebrew provides them |
| "Blu-ray device not found or libaacs failed to open device" | fallback path in use: install MakeMKV (primary path), or provide a valid `KEYDB.cfg` |

## Legal

Both libraries come from VideoLAN. The app ships the *mechanism* only — no
AACS keys — and the README's legal notice puts copy-protection compliance on
the user, jurisdiction by jurisdiction. See
[VideoLAN's legal FAQ](https://www.videolan.org/legal.html).
