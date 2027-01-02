# 11 · Risks and Technical Debt

*(arc42 §11 — known problems, risks and debt.)*

| Risk / debt | Impact | Notes |
|---|---|---|
| Legacy `DVDRipper` | Confusion | Never used to rip; kept because `MainViewController`'s `DVDRipperDelegate` methods are what many UI tests call |
| `DetailedSettingsWindowControllerNew` | Confusion | Test-only stub; the live settings window is `DetailedSettingsWindowController` |
| `HDDVDStructureParser` heuristics | Wrong title selection possible | Largely heuristic; HD DVD media is rare, which both lowers the risk and the testing pressure |
| Stale distribution scripts | Misleading procedures | The `scripts/distribute.sh` pipeline is superseded by `release.yml` + `deploy.sh`; its manual is [legacy](../../legacy/DISTRIBUTION_GUIDE.md) |
| Disabled CI workflows | Nothing runs tests on push | Only `release.yml` is active; `ci.yml` and friends are `*.disabled` |
| Settings window debt | — | Audited in [settings-audit.md](settings-audit.md): controls that never affected a rip were removed; the audit documents the rationale |
