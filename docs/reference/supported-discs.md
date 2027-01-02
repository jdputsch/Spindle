# Supported discs

What Spindle recognizes, and where each kind lands.

| Disc | Recognized by | What happens | Where it lands |
|---|---|---|---|
| **DVD** | `VIDEO_TS` structure | Decrypted with libdvdcss and read at full drive speed; main movie by default, bonus features optional; every audio/subtitle track kept | Rips Folder → routed to Movies or TV Shows |
| **Blu-ray / UHD** | `BDMV` structure | Ripped by MakeMKV (remuxed, not re-encoded) | Same as DVD |
| **HD DVD** | `HVDVD_TS` structure | Ripper support (heuristic structure parsing) | Same as DVD |
| **Audio CD** | cddafs AIFF tracks + `.TOC.plist` | Identified on MusicBrainz; encoded to tagged FLAC with cover art | `Music/Artist/Album (Year)/` |
| **Photo disc** | Mostly photos, on optical media | Every photo copied and verified, filed by the date it was taken; duplicates skipped | Photos folder and/or Apple Photos |
| **Home-video DVD** | Recordable media (or a pressed disc with no copy protection, no region lock, label naming no film) | Every recording ripped and numbered, named by date | `Home Videos/<date label>/` |
| **Data disc** | Anything else | Copied as it is, each file checked; unreadable files listed | `Imported Discs/<disc name>/` |

A disc whose contents Spindle can't classify stays in the drive untouched.
Photo and data discs are recognized only on **optical media** — a USB stick
or camera card is never imported (folders and images can still be brought in
via [Import Media](../how-to/import-folders-and-images.md)).

Per-kind details: [DVDs](dvds.md) · [TV series](tv-series.md) ·
[Music CDs](music-cds.md) · [Photo and data discs](photo-and-data-discs.md).
