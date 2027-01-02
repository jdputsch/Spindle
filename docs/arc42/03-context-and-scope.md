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

```mermaid
flowchart LR
    User([User]) -->|inserts discs| Drives

    subgraph Mac["User's Mac"]
        SP[Spindle.app]
        Drives[Optical drives · disc images]
        MKV[MakeMKV.app]
        FF[FFmpeg]
        Libs["Media libraries<br/>Movies · TV · Music · Photos · Home Videos · Imported Discs"]
        Photos[Apple Photos]
    end

    subgraph Internet
        MB[MusicBrainz + Cover Art Archive]
        OMDb[OMDb / TMDB]
        EM[evermeet.cx]
    end

    Drives -->|mount/unmount events| SP
    SP -->|makemkvcon -r| MKV
    SP -->|runs encodes| FF
    SP -->|files finished rips| Libs
    SP -->|add-only import| Photos
    SP -->|disc ID + covers| MB
    SP -->|film and series lookups| OMDb
    SP -->|downloads FFmpeg once| EM
```
