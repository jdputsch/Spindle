# 12 · Glossary

*(arc42 §12 — seeded from `CLAUDE.md` and the codebase; expand as sections
populate. First place to look when a term in the docs or code is unfamiliar.)*

| Term | Meaning |
|---|---|
| **AACS** | Blu-ray copy protection; handled by MakeMKV, or by libaacs with the user's key database |
| **AppIdentity** | Owns the app name, bundle ID and data folders; migrated the pre-2.2 `AutoRip2MKV-Mac` identity |
| **BDMV** | Blu-ray disc movie structure directory |
| **cell** | DVD unit of playback within a title; cell-exact reads are what make correct rips |
| **CSS** | DVD Content Scramble System; decrypted via libdvdcss on raw `/dev/rdiskN` reads |
| **DiscKind** | What a disc is, decided by `DiscClassifier` from its contents (dvd, bluRay, hddvd, audioCD, photoDisc, dataDisc, …) |
| **DiscReads** | The enumeration lock serializing drive scans against active reads (INV-1) |
| **home video** | A recordable/home-made DVD (or a pressed disc with no CSS, region 0, label matching no film) — ripped whole into Home Videos, never looked up or routed |
| **HVDVD_TS** | HD DVD video structure directory |
| **IFO** | DVD information file (navigation, title/cell layout) parsed by `DVDStructureParser` |
| **makemkvcon robot mode** | MakeMKV's `-r` output protocol: `PRGV` (progress), `MSG` (messages), `DRV` (drives), `TINFO` (title info) lines |
| **PendingEncode** | One queued encode produced by phase 1, consumed by phase 2 |
| **play all** | The disc's title that joins all episodes into one program; skipped when ripping, and the source of the episodes (by its parts) when a disc has no titles in the episode band |
| **PhotoIndex** | Content-hash index of imported photos (`photo-index.json`) for dedup |
| **rip history** | `RipHistoryStore`'s disc-identity-keyed registry deciding "already ripped"; legacy per-folder `rip_complete.json` markers still honored |
| **Rips Folder** | Where films/TV rip before routing (Settings → Output & Routing) |
| **routing** | Classifying a finished rip as movie/TV and moving it into the matching library root; unsure rips wait in Review Rips |
| **settingsFingerprint** | Hash of the settings that affect output; decides whether a re-inserted disc is re-ripped |
| **staging** | Per-rip local working folder (`encoding/rip-<uuid>/`) under the staging directory; only finished files leave it |
| **TCC** | macOS privacy permissions (removable volumes, photo library, folders) |
| **title** | A playable video program on a disc; "main title" ≈ the feature |
| **TVSeriesMemory** | `tv-series.json` — remembers each show's series and which episodes each disc held |
| **VerifiedCopy** | Copy that hashes while reading and re-reads to verify afterwards |
| **VOBU** | Video Object Unit on a DVD; seamless branching is followed VOBU by VOBU via nav-pack DSI pointers |
