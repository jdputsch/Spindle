# 03 · Context and Scope

*(arc42 §3 — system scope, external systems and interfaces.)*

## In scope

Recognizing and importing: DVDs (incl. multi-version/seamless-branching
discs), Blu-rays and UHD, HD DVDs, audio CDs, photo discs, data discs,
home-made DVDs; imported sources (folders, disc images) via Import Media;
naming, filing and routing into media libraries.

## Out of scope

Burning discs; transcoding arbitrary files; managing media servers
(Plex/Jellyfin/Emby themselves); metadata editing.

## External systems

| System | Interface | Notes |
|---|---|---|
| Optical drives / disc images | `NSWorkspace` mount/unmount events; `diskutil`; raw reads on `/dev/rdiskN` | Events only, never polling (INV-3) |
| [MakeMKV](https://www.makemkv.com/) | `makemkvcon -r` robot mode (`PRGV`/`MSG`/`DRV`/`TINFO` lines) | Blu-ray/UHD backend; beta builds expire; app can fetch updates |
| MusicBrainz + Cover Art Archive | disc-ID lookup, cover fetch | Audio CD identification |
| OMDb / TMDB | REST, user-supplied TMDB key | Film/series metadata; drives Plex-accurate naming |
| evermeet.cx | HTTP download | FFmpeg when none is found locally |
| Apple Photos | PhotoKit, add-only | Photo-disc destination when chosen |
| User's media libraries | folder conventions only (Plex/Jellyfin/Emby naming) | Movies, TV Shows, Music, Photos, Home Videos, Imported Discs roots |

## Context diagram

*Pending — a Mermaid context diagram lands with the section's full
population.*
