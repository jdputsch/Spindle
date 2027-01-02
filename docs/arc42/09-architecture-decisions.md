# 09 · Architecture Decisions

*(arc42 §9 — index of decision records. Full records live in
[adr/](adr/) in MADR format (Markdown Architectural Decision Records, v4.0.0).)*

| ADR | Title | Status | Date |
|---|---|---|---|
| [0001](adr/0001-adopt-arc42-and-diataxis.md) | Adopt arc42 + Diátaxis documentation structure | accepted | 2027-01-01 |
| [0002](adr/0002-fork-versioning-scheme.md) | Fork versioning scheme | **proposed** | 2027-01-01 |

## Planned retrospective records

To be reconstructed from `CLAUDE.md`, the settings audit and the changelog,
clearly marked as retrospective:

- One reader per drive; two-phase concurrent-extract / serial-convert queue
- Stage locally, move atomically
- Open-source decryption for DVD (libdvdcss)
- MakeMKV as the Blu-ray backend; libaacs as fallback
- Programmatic AppKit, no SwiftUI
- Remove dead settings controls
- Rename AutoRip2MKV → Spindle (+ bundle-ID/data migration)
- Content-based disc classification

## Adding a decision

Copy the MADR minimal template to `adr/NNNN-slug.md` (next free number,
never reuse one), fill it in, add a row above. An ADR lands **in the same PR**
as the change it records. Superseding a decision means a *new* ADR plus a
status edit on the old one — never a rewrite.
