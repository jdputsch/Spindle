# Contributing to Spindle

This is a fork of [gmoyle/Spindle](https://github.com/gmoyle/Spindle) that
diverges from upstream — in the GUI first. Upstream merges still land
periodically, so keep commits history-friendly: pure renames and moves in
their own commit, never mixed with content edits.

## Building and testing

[`CLAUDE.md`](CLAUDE.md) is the operational guide for working in this
repository (humans and agents alike): build commands, known gotchas, and the
invariants you must not break. Read it first. The essentials:

- SwiftPM only — `swift build`. The `.xcodeproj` is stale; don't use
  `xcodebuild`.
- The build needs Homebrew's libdvdcss and libaacs:
  `brew install libdvdcss libaacs`.
- Tests need full **Xcode** — XCTest ships with Xcode, not the Command Line
  Tools. Run them with `./bin/test`, which points `swift test` at Xcode's
  toolchain (override the Xcode location with `SWIFT_TEST_DEVELOPER_DIR`).
- Some test suites present UI dialogs; `./run_phase1_tests.sh` runs a
  timeout-protected subset.
- `./deploy.sh` builds a signed release copy into `~/Applications` (it
  refuses to run while a rip is active).
- `swiftlint lint` keeps the custom rules in `.swiftlint.yml` happy.

## Where documentation lives

| You're changing… | Update |
|---|---|
| User-facing behavior | the matching `docs/` quadrant (Diátaxis): tutorials, how-to, reference, explanation |
| Architecture, building blocks, runtime, deployment | `docs/arc42/` — see its [README](docs/arc42/README.md) for the maintenance rules |
| A non-obvious, lasting choice | an ADR in `docs/arc42/adr/` (MADR format), in the same PR; index it in [§09](docs/arc42/09-architecture-decisions.md) |
| Nothing above | probably nothing |

`docs/legacy/` is upstream history, read-only — never edit it.

## Changelog discipline

`CHANGELOG.md` follows [Keep a Changelog](https://keepachangelog.com/en/1.0.0/):
every user-visible change lands under **[Unreleased]** in the matching
category (Added / Changed / Deprecated / Removed / Fixed / Security). Released
sections are history and are never rewritten. Version numbers follow
[Semantic Versioning](https://semver.org/) — but see
[ADR-0002](docs/arc42/adr/0002-fork-versioning-scheme.md) before tagging the
fork's first release.

## Cutting a release

Releases are tag-driven: pushing a tag `vX.Y.Z` triggers
`.github/workflows/release.yml`, which builds the app, bundles the
libdvdcss/libaacs dylibs into `Contents/Frameworks`, signs with the Developer
ID certificate, notarizes, and publishes the DMG. The tag name is the version
and is written into `Info.plist` at build time; the workflow rejects tags
that aren't exactly `vX.Y.Z`.

1. Decide the fork's version scheme if the first release hasn't been tagged
   yet — [ADR-0002](docs/arc42/adr/0002-fork-versioning-scheme.md) is
   currently *proposed*, and says don't tag before it's accepted.
2. Move `[Unreleased]` entries under a `## [X.Y.Z] - YYYY-MM-DD` heading.
3. Commit, tag, push the tag; watch the Release workflow.

Signing secrets (`DEVELOPER_ID_CERT_P12` and friends) live in the repository's
GitHub secrets. Never commit credentials; the old `.env`-based local setup is
preserved in
[docs/legacy/CREDENTIALS_SETUP.md](docs/legacy/CREDENTIALS_SETUP.md), and the
superseded `distribute.sh` pipeline manual in
[docs/legacy/DISTRIBUTION_GUIDE.md](docs/legacy/DISTRIBUTION_GUIDE.md).

## Pull requests

- One logical change per PR, conventional commit messages (`feat:`, `fix:`,
  `docs:` …), matching the existing history.
- Tests for changed behavior; the pure parsers are the cheapest things to
  cover with fixture strings (see `CLAUDE.md` → Testing).
- If your change breaks an invariant from `CLAUDE.md` or the arc42 quality
  scenarios, say so loudly in the PR — that's a design discussion, not a diff.

## Filing issues

Issues go to [jdputsch/Spindle](https://github.com/jdputsch/Spindle/issues)
with your macOS version, the disc, and the log panel's output.
