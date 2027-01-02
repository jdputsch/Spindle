---
status: "accepted (retrospective)"
date: 2027-01-01
decision-makers: "upstream: gmoyle · recorded by jdputsch"
---

# Classify discs by their contents, not their labels

> Retrospective record. Reconstructed from `DiscClassifier.swift`,
> `CLAUDE.md`'s detection section and the changelog.

## Context and Problem Statement

Everything downstream — ripper, filing, routing — depends on knowing *what a
disc is*: DVD, Blu-ray/UHD, HD DVD, audio CD, photo disc, data disc, home
video. Disc labels are unreliable for this: two different discs can both be
labelled `CDROM`; generic labels (`DVD_VIDEO`, `VIDEO_TS`) say nothing; a
school DVD from a duplication service reports as *pressed* like a commercial
film disc.

## Decision Drivers

- Correct behavior differs per kind (a photo disc must be copied, not
  decrypted; a data disc mustn't be looked up as a film).
- Hands-free operation: no per-disc prompting to ask what was inserted.
- The same physical media in a different context must not be imported (a
  USB stick is not a photo disc).

## Considered Options

- **Label-based classification** — defeated by generic and duplicate
  labels.
- **Prompt the user per disc** — breaks the insert-and-walk-away promise.
- **Content-based classification** *(chosen)* — one classifier decides from
  the volume's contents.

## Decision Outcome

Chosen option: **content-based classification**, in
`DiscClassifier.classify(volumeAt:)`:

- Video structures (`VIDEO_TS`, `BDMV`, `HVDVD_TS`) and audio CDs (cddafs
  AIFF tracks, `.TOC.plist`) are recognized on any volume.
- Photo and data discs count **only on optical media** (per `diskutil`), so
  a USB stick or camera card is never imported.
- Only `.unknown` is left in the drive untouched.
- Home videos: recordable media is one; a *pressed* DVD with no CSS, region
  mask 0, and a label that names no film is another
  (`HomeMadeDiscCheck`); the user can override either way (**It's a Home
  Video** / **Home Video** under "Route as").

### Consequences

- Good, because two discs with the same label are told apart by content, so
  data-disc folders don't collide.
- Good, because the hands-free flow survives without asking questions.
- Bad, because heuristics can misfile (pressed home videos that look like
  films) — hence the manual overrides, and the changelog entry explaining
  the rule of thumb.
- Bad, because the classifier is now a single point of truth: a regression
  there misroutes *everything*, so its behavior is pinned by tests.

### Confirmation

The classification rules are restated in
[Supported discs](../../reference/supported-discs.md) for users, and in
[§05](../05-building-block-view/README.md) for developers.
