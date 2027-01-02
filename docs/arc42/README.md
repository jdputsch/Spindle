# Spindle Architecture (arc42)

Architecture and developer documentation for Spindle, structured after the
[arc42](https://arc42.org) template for architecture communication and
documentation.

> Structure adapted from arc42 template **version 9.1.3** (November 2026) by
> Dr. Peter Hruschka & Dr. Gernot Starke, licensed CC BY-SA 4.0
> (<https://arc42.org/license/>). Section numbering follows the template so
> anyone who knows arc42 can navigate immediately.

## Sections

| # | Section | Status |
|---|---|---|
| 01 | [Introduction and Goals](01-introduction-and-goals.md) — includes the folded §04 *Approach* | seeded |
| 02 | [Architecture Constraints](02-architecture-constraints.md) | seeded |
| 03 | [Context and Scope](03-context-and-scope.md) | seeded (diagram pending) |
| 05 | [Building Block View](05-building-block-view/README.md) — with three whiteboxes | seeded |
| 06 | [Runtime View](06-runtime-view.md) | stub (scenarios listed) |
| 07 | [Deployment View](07-deployment-view.md) | seeded |
| 08 | [Cross-cutting Concepts](08-cross-cutting-concepts.md) | stub (concept list) |
| 09 | [Architecture Decisions](09-architecture-decisions.md) — ADR index | live |
| 10 | [Quality Requirements](10-quality-requirements.md) | seeded (invariant table) |
| 11 | [Risks and Technical Debt](11-risks-and-technical-debt/README.md) — with the settings audit | seeded |
| 12 | [Glossary](12-glossary.md) | seeded |

"Seeded" = real content, still thin; "stub" = scope agreed, content pending.

## Deviations from the template

Recorded so readers don't wonder whether something went missing:

- **§04 Solution Strategy is folded into §01** (*Approach*). Spindle's
  strategy is five decisions, each recorded as an ADR — a standalone §04 would
  be a page of links wearing a section number.
- **§10 omits the formal quality tree** and the ISO 25010 / Q42 vocabulary
  columns; the six system invariants are kept as one flat scenario table.
- **Omitted sections are not renumbered.** Gaps keep the canonical arc42
  numbering intact.
- **A section is one entry**: either `NN-slug.md` or a folder
  `NN-slug/README.md` with unnumbered, descriptively named children (this is
  how §05 and §11 work). Section numbers never appear on child files, so
  inserting a document never renumbers anything.

## Relationship to other guidance

- `CLAUDE.md` (repository root) is the **operational** guide for agents and
  contributors: commands, invariants as guardrails, conventions. It stays
  self-contained until these sections are trusted, then slims to commands +
  guardrails + links (see ADR-0001).
- The decision log lives in [adr/](adr/) (MADR format); §09 is only its index.
- End-user documentation is under `docs/` (Diátaxis) and never mixes in here.

## Maintenance rules

- Add/remove a dependency or external service → §02/§03 **and** an ADR.
- Change a building-block boundary → §05 (and the affected whitebox).
- Add an invariant → §10 **and** the condensed guardrail list in `CLAUDE.md`.
- Any non-obvious, lasting choice → new ADR in the same PR; update the §09
  index.
- A section that is deliberately thin says so — adequacy over completeness.
