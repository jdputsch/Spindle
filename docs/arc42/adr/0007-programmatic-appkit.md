---
status: "accepted (retrospective)"
date: 2027-01-01
decision-makers: "upstream: gmoyle · recorded by jdputsch"
---

# Programmatic AppKit — no SwiftUI, no storyboards

> Retrospective record. Reconstructed from `CLAUDE.md`, the source
> conventions (`MainViewController+Constraints.swift` and the `+Area`
> extension pattern) and the upstream project's history; the decision was
> made when the UI was first built.

## Context and Problem Statement

Spindle is a native macOS 13+ AppKit application whose UI includes a
multi-section main window (discs list, queue, log panel), a tabbed settings
window, several modal choice windows and live progress reporting. A
substantial share of the codebase was written by AI agents, whose
contributions arrive as diffs in pull requests.

How should the UI be constructed?

## Decision Drivers

- Every UI change must be a reviewable, line-based diff (agents write the
  changes; humans review them).
- Full control over AppKit behaviors that bite (tab views, table views,
  window key status, modal suppression under tests).
- No merge-hostile files.

## Considered Options

- **SwiftUI.** Modern and concise; but on the macOS 13 baseline its
  AppKit-interop edges (window controllers, `NSTabView`-style containers,
  panel behaviors) add indirection exactly where this app needs precision.
- **Storyboards / XIBs.** XML under the hood: merge conflicts, opaque diffs,
  and the stale `.xcodeproj` this project already carries is partly that
  story's fault.
- **Programmatic AppKit** *(chosen)* — all UI constructed in Swift code.

## Decision Outcome

Chosen option: **programmatic AppKit.** All windows, views and constraints
are built in code, organized with the `Type+Area.swift` extension convention
(`MainViewController+Constraints`, `+QueueTable`, …). The known AppKit
pitfalls are recorded in `CLAUDE.md` (e.g. an `NSTabViewItem.view` must be
the scroll view itself, or tabs render at zero height).

### Consequences

- Good, because UI changes are ordinary code diffs — reviewable by humans
  and writable by agents.
- Good, because behavior that matters (dialog suppression under XCTest,
  precise tab content) is explicit in code.
- Bad, because layout code is verbose, and there are no previews.
- Bad, because AppKit papercuts (the zero-height-tabs class of bug) must be
  learned and recorded rather than abstracted away.

### Confirmation

The fork's planned GUI divergence proceeds in the same style. Any future
switch (say, SwiftUI for new windows) is a **new** decision requiring a new
ADR and a §02 constraint update — not a silent drift.
