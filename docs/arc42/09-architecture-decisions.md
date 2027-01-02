# 09 · Architecture Decisions

*(arc42 §9 — index of decision records. Full records live in
[adr/](adr/) in MADR format (Markdown Architectural Decision Records, v4.0.0).)*

| ADR | Title | Status | Date |
|---|---|---|---|
| [0001](adr/0001-adopt-arc42-and-diataxis.md) | Adopt arc42 + Diátaxis documentation structure | accepted | 2027-01-01 |
| [0002](adr/0002-fork-versioning-scheme.md) | Fork versioning scheme | **proposed** | 2027-01-01 |
| [0003](adr/0003-serialize-drives-two-phase-queue.md) | Serialize drive access; read discs concurrently, encode serially | accepted (retro) | 2027-01-01 |
| [0004](adr/0004-stage-locally-move-atomically.md) | Stage all encoding locally; move finished files atomically | accepted (retro) | 2027-01-01 |
| [0005](adr/0005-libdvdcss-for-dvd.md) | Decrypt DVDs in-process with libdvdcss | accepted (retro) | 2027-01-01 |
| [0006](adr/0006-makemkv-blu-ray-backend.md) | Drive Blu-ray ripping through MakeMKV; keep libaacs as fallback | accepted (retro) | 2027-01-01 |
| [0007](adr/0007-programmatic-appkit.md) | Programmatic AppKit — no SwiftUI, no storyboards | accepted (retro) | 2027-01-01 |
| [0008](adr/0008-remove-dead-settings-controls.md) | Remove settings controls that never affected a rip | accepted (retro) | 2027-01-01 |
| [0009](adr/0009-rename-to-spindle.md) | Rename AutoRip2MKV to Spindle, with identity migration | accepted (retro) | 2027-01-01 |
| [0010](adr/0010-classify-discs-by-content.md) | Classify discs by their contents, not their labels | accepted (retro) | 2027-01-01 |
| [0011](adr/0011-recognize-feature-length-tv-seasons.md) | Recognize feature-length TV seasons; name unnamed seasons from episode durations | accepted (retro) | 2027-01-01 |

The retrospective seed set is complete; 0011 records the classification
improvements that were merged before this log existed. New decisions land
here as they're made.

## Adding a decision

Copy the MADR minimal template to `adr/NNNN-slug.md` (next free number,
never reuse one), fill it in, add a row above. An ADR lands **in the same PR**
as the change it records. Superseding a decision means a *new* ADR plus a
status edit on the old one — never a rewrite.
