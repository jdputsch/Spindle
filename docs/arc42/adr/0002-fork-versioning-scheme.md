---
status: "proposed"
date: 2027-01-01
decision-makers: "jdputsch (fork maintainer)"
---

# Fork versioning scheme

## Context and Problem Statement

This fork releases to its users from `jdputsch/Spindle`; upstream
(`gmoyle/Spindle`) continues releasing from its own repository. Both are
named Spindle, so both can mint the same tag names, and both share a version
history up to the fork point. Facts at the time of writing:

- Upstream's latest tag is **v2.1.0** (Nov 2026); upstream `master` holds the
  *unreleased* 2.2 work (the Spindle rename, photo/TV/music imports).
- The fork branched from upstream `master` @ `8571dcd` (2026-12-06) and adds
  its own commits on top; GUI divergence is expected.
- The only release pipeline is `.github/workflows/release.yml`: tag-driven,
  the tag name becomes the version and is written into `Info.plist` at build
  time. It **rejects any tag not matching `^v[0-9]+\.[0-9]+\.[0-9]+$`** —
  any scheme with a suffix requires loosening that regex.

Which version numbering should the fork tag with, and how do fork versions
map to the upstream versions they absorb?

## Decision Drivers

- No ambiguity between a fork release and an upstream release of the same name.
- The upstream base of a fork release stays readable without archaeology.
- Low ceremony for a solo maintainer.
- Sane SemVer ordering within the fork's own release channel.

## Considered Options

- **A. Share upstream's 2.x numbers.** Fork continues `v2.2.0`, `v2.3.0`, …
  Mapping: version := upstream version at merge base + SemVer bump for fork
  changes. Simplest while closely synced; collides in name with upstream's
  own tags as soon as both projects release, and the two changelogs become
  indistinguishable.
- **B. Suffixed fork line.** `vX.Y.Z-fork.N`, e.g. first release
  `v2.2.0-fork.1`. Mapping: `X.Y.Z` = the upstream version whose changes are
  fully absorbed at the release's merge base (the first one is upstream's
  *unreleased* 2.2 work @ `8571dcd` — the changelog section must say so),
  `N` = fork release count since that base, resetting on a new base.
  No name collisions; lineage is machine-readable from the tag. SemVer
  precedence puts `X.Y.Z-fork.N` *below* bare `X.Y.Z` — low stakes today
  (GitHub sorts releases by date; Spindle has no self-updater), but
  cross-comparing tooling would call a fork release older than upstream's.
  Needs the `release.yml` tag regex loosened in the same commit.
- **C. Independent line.** The fork jumps to its own numbering — e.g. first
  release `v3.0.0` (the MariaDB precedent: MySQL 5.5 → MariaDB 10.0 as a
  divergence signal) — with a lineage table in the changelog ("includes
  upstream vX.Y.Z @ sha"). Clean precedence; pairs naturally with a future
  rebrand (bundle ID `com.gmoyle.spindle`, copyright line, repository name).
  Costs: burning "3.0" while the product is still recognizably Spindle 2.x,
  and upstream reaching 3.x eventually would collide again.

## Decision Outcome

**Deferred.** The scheme is chosen when the first fork release is actually
cut; this record exists so the context and the trade-offs are not lost by
then. Recommendation to future-self, not a decision:

> Start with **B** (suffixed line) while upstream syncing continues; switch
> to **C** (independent line) on a trigger — syncing stops, merge pain
> becomes persistent, persisted formats diverge enough that versions aren't
> comparable across the two projects, or the fork rebrands.

Either way, the adopting commit also: adds a short *Lineage* note to the top
of `CHANGELOG.md` stating the scheme, and adjusts the `release.yml` tag regex
to match. **Do not push any tag before this ADR's status is `accepted`.**

### Consequences

- Good, because deferring costs nothing while no release is imminent, and the
  decision will be made with real release information (has upstream tagged
  2.2.0 by then? how far has the fork diverged?).
- Bad, because a tag pushed in haste before deciding would mint a version
  number this record can't retroactively govern.

### Confirmation

Revisit when a first fork release is planned: update status to `accepted`,
record the decision date, the chosen option and the first tag, and make the
changelog/`release.yml` changes listed above.

## More Information

Fork point and upstream state verified 2027-01-01: `git merge-base HEAD
upstream/master` = `8571dcd` (2026-12-06); upstream tags end at `v2.1.0`;
`release.yml` version validation at the "Get version from tag" step.
