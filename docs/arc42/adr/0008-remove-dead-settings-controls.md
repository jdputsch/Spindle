---
status: "accepted (retrospective)"
date: 2027-01-01
decision-makers: "upstream: gmoyle · recorded by jdputsch"
---

# Remove settings controls that never affected a rip

> Retrospective record. Reconstructed from the
> [settings audit](../11-risks-and-technical-debt/settings-audit.md),
> `SettingsManager.swift`'s comments and the 2.1.0 changelog entry.

## Context and Problem Statement

An audit of the settings window traced every control to its consumer in the
rip / organize / naming / script pipeline. A large group — the Organization
and Naming tabs, plus bonus-content and retry settings — was **write-only**:
values were saved to UserDefaults and never read by anything that affects a
rip. To a user they looked like working knobs; they did nothing.

What do you do with controls that lie?

## Decision Drivers

- Settings must honestly reflect what affects a rip (and therefore what
  triggers a re-rip via `settingsFingerprint`).
- The hands-free promise means users shouldn't have to fiddle; dead knobs
  actively mislead.
- Smaller settings surface = smaller test and fingerprint surface.

## Considered Options

- **Keep them** — honest-looking, actually lying.
- **Wire them up** — inventing behavior nobody asked for, to justify UI that
  already exists.
- **Remove them** *(chosen)* — delete the controls, their getters and their
  seeded test defaults; keep the one real control in that area (directory
  structure, wired through `OutputOrganizer`).

## Decision Outcome

Chosen option: **remove.** The Settings window went from five tabs to three
(Output & Routing, Encoding, Advanced); the directory-structure controls
survive in the File Storage section, actually consumed. The audit table —
every control, wired or dead — is preserved as the
[settings-audit attachment](../11-risks-and-technical-debt/settings-audit.md),
and five code/test comments still point at it as the rationale.

### Consequences

- Good, because the Settings window now tells the truth about cause and
  effect.
- Good, because removed defaults can't silently drift into
  `settingsFingerprint` semantics.
- Bad, because long-time users lost knobs they believed in — the changelog
  entry had to say so plainly, and did.

### Confirmation

The audit's ✅/❌ table remains the reference for any *new* settings control:
trace the consumer first, add the control second.
