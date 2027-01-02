---
status: "accepted"
date: 2027-01-01
decision-makers: "jdputsch (fork maintainer)"
---

# Adopt arc42 + Diátaxis documentation structure

## Context and Problem Statement

This repository is a fork of [gmoyle/Spindle](https://github.com/gmoyle/Spindle)
that is expected to diverge, in the GUI first. At the fork point it carried 39
markdown documents at the repository root: frozen session reports from
upstream's v1.x development, planning docs superseded by the roadmap, live
user guides, architecture notes and two partially duplicated agent-instruction
files (`AGENTS.md`, `CLAUDE.md`). Nothing distinguished history from current
guidance, and a diverging fork makes that mixture worse: upstream's guides
describe a UI the fork is about to change.

How should documentation be organized so that users, contributors, agents and
archaeologists each find their layer — while upstream merges still land
periodically and must not become conflict swamps?

## Decision Drivers

- Findability: user docs vs developer docs vs history are different audiences.
- Preserve upstream's history read-only, without it cluttering daily work.
- Minimize merge friction with upstream while syncing continues.
- Agent tools discover their instruction files at the repository root.
- The maintainer's preferred conventions: **arc42** for developer/architecture
  documentation, **Diátaxis** for user-facing documentation.

## Considered Options

- **Status quo** — flat root dump of 39 files.
- **Single flat `docs/`** — one folder, no internal structure.
- **arc42 + Diátaxis + legacy** (chosen) — `docs/` holds the Diátaxis
  quadrants directly, `docs/arc42/` the architecture documentation, and
  `docs/legacy/` the frozen history; the root is minimized.
- **GitHub wiki** — documentation out of band, unreviewable in PRs.

## Decision Outcome

Chosen option: **"arc42 + Diátaxis + legacy"**, with these structural rules:

1. **Root** = `README.md`, `CHANGELOG.md`, `CLAUDE.md`, `AGENTS.md`
   (a thin pointer to `CLAUDE.md`); a `CONTRIBUTING.md` is added later.
   `CHANGELOG.md` adopts Keep a Changelog's category headings going forward.
2. **User-facing docs** live directly under `docs/` in Diátaxis quadrants:
   `tutorials/`, `how-to/`, `reference/`, `explanation/`.
3. **Developer/architecture docs** live in `docs/arc42/`, following the arc42
   template (v9.1.3, CC BY-SA 4.0, attribution kept in its README).
   A section is one entry — a flat `NN-slug.md` or a folder
   `NN-slug/README.md` with unnumbered children; never numbered child files.
   Omitted sections are not renumbered (§04 is folded into §01; §10 drops the
   formal quality tree).
4. **Decisions** are recorded as MADRs in `docs/arc42/adr/`, indexed by §09.
5. **Legacy** (`docs/legacy/`): filenames unchanged (their internal
   cross-links keep working), content unmaintained, indexed by its README.
   Guides whose content is restructured rather than moved are snapshotted
   there before being rewritten.
6. **Migration mechanics**: a pure `git mv` commit (renames only, 100 %
   similarity so upstream merges resolve as renames), then a separate commit
   for scaffolding and reference fixes.
7. `WARP_AI_EXPERIMENT.md` (upstream's origin story) is legacy; the fork's
   README carries a one-line credit linking to it. `ROADMAP.md` moves to
   `docs/roadmap.md`. Fork versioning is *not* decided here — see ADR-0002.
8. `CLAUDE.md` remains the self-contained operational guide for agents until
   the arc42 sections are trusted; it slims afterwards (commands + guardrails
   + links).

### Consequences

- Good, because every audience has exactly one entry point (`docs/README.md`,
  `docs/arc42/README.md`, `docs/legacy/README.md`, `CLAUDE.md`).
- Good, because history is preserved read-only and cheaply (pure renames).
- Good, because child-document paths are semantic and stable — inserting a
  whitebox never renumbers anything.
- Bad, because the Diátaxis quadrants and most arc42 sections are populated
  in later phases; until then some links point at indexes rather than content.
- Bad, because upstream edits to moved documents now surface as
  rename-side merges; the rename-only commit keeps those mechanical.
- Bad, because maintainer procedures (release cutting, credentials) are
  temporarily homeless until `CONTRIBUTING.md` exists.

### Confirmation

The restructure lands as two commits (rename-only, then scaffold + fixes).
A repository-wide grep for stale root-relative document links is part of the
scaffold commit's verification.
