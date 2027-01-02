---
status: "accepted (retrospective)"
date: 2027-01-01
decision-makers: "jdputsch"
---

# Recognize feature-length TV seasons; name unnamed seasons from episode durations

> Retrospective record. The change (commit `36cce78`, PR #2,
> *classification-improvements*) predates this decision log; reconstructed
> from the commit message, `ContentTypeClassifier.swift`,
> `TVEpisodeSelection`/`TVLibraryFiler` and `FeatureLengthSeasonTests.swift`.

## Context and Problem Statement

A season disc like *Columbo* — two ~95-minute episodes plus their 3:13:52
"play all" join — was misread as a **movie**: its episodes fall outside the
18–65-minute episode band, two titles sit below the minimum episode count,
and the default rip was the play-all join. Separately, season discs whose
labels name the series but not the season always stopped for review, even
when the episodes' own durations say which season it is.

## Decision Drivers

- Feature-length episodes are real TV (miniseries, mystery-of-the-week
  shows) and must rip as episodes, not as one long "movie".
- Misreading a movie as TV would be worse than the status quo.
- Hands-free operation: no review stop the data can resolve by itself.

## Considered Options

- **Widen the episode band only** (65 → 110 minutes): still misses
  below-minimum-count discs, and the play-all join still wins the default
  rip.
- **Accept long-title clusters as TV regardless of the label**: risks
  misfiling movies (long extras, multi-cut films).
- **Treat a "play all" join as a TV signal, and gate TV filing on the label
  naming a real series** *(chosen)* — plus runtime-based season naming.

## Decision Outcome

Chosen option: **play-all-join detection with a label gate, plus TMDB
runtime matching.**

- `ContentTypeClassifier`: a "play all" join — one title equal, within 4 %,
  to the sum of two or more ≥40-minute titles — is a TV signal that works
  below the minimum episode count, with confidence 0.75–0.95 by match
  tightness and part count. `episodeMaxMinutes` rises 65 → 110.
- **A wrong TV verdict still can't misfile a movie**: filing as TV requires
  the disc's label to name a real series.
- `TVEpisodeSelection.select` falls back to a play-all join's parts when the
  episode band holds nothing; an advisory selection accepts two
  similar-length titles on label-probed discs.
- `TVLibraryFiler`: when nothing names the season, the disc's episode
  durations are matched against the series' TMDB episode runtimes (OMDb
  lists none). A contiguous run, in order, within PAL/rounding tolerance,
  names the season and the episodes' absolute numbers, skipping the review
  stop; ambiguous matches still wait. The review guess for such discs is
  pre-set to TV (seriesHint), and it never auto-files.

### Consequences

- Good, because *Columbo*-shaped seasons rip their episodes instead of a
  play-all join, and unnamed seasons often file themselves.
- Good, because the label gate keeps movies safe however confident the
  duration analysis gets.
- Bad, because runtime matching depends on TMDB data quality and on the
  discs' episode order matching the database's — ambiguity surfaces as a
  review stop rather than a wrong name, by design.

### Confirmation

`FeatureLengthSeasonTests` pins the classifier shapes (*COLUMBO*, *Dr. Katz*,
movies with long extras, three feature-length episodes), PAL-speed runtime
matching, ambiguous seasons, missing runtimes and the routing pre-set. The
committing machine's toolchain couldn't run XCTest (CommandLineTools 27.3
ships swift-testing but no XCTest module), so the fixtures were additionally
validated in a standalone harness — see the `36cce78` commit message.

*Update (2027-01-01): Xcode has since been installed; the suite — including
`FeatureLengthSeasonTests` (13 tests, passing) — now runs via `./bin/test`,
which points `swift test` at Xcode's toolchain.*

## More Information

The user-facing behavior is documented in
[TV series](../../reference/tv-series.md) and
[Libraries and routing](../../explanation/libraries-and-routing.md); the
parent decision is
[ADR-0010](0010-classify-discs-by-content.md).
