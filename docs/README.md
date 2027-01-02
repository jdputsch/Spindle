# Spindle Documentation

User-facing documentation follows [Diátaxis](https://diataxis.fr/): four
categories by purpose, each a folder directly under this one. Architecture and
developer documentation follows [arc42](arc42/README.md).

| Folder | Purpose | You want it when… |
|---|---|---|
| [tutorials/](tutorials/) | Learning-oriented lessons | You're setting up Spindle or doing something for the first time |
| [how-to/](how-to/) | Task-oriented recipes | You have a specific job to do (rip a Blu-ray, troubleshoot a rip) |
| [reference/](reference/) | Information-oriented, look it up | You need to know what a setting or window does |
| [explanation/](explanation/) | Understanding-oriented, the why | You want to know how the app thinks (why a disc ejects early, how routing decides) |

> **Note.** The quadrants were populated by splitting the upstream v2.1 user
> guide (whose pre-fork snapshot is preserved in [legacy/](legacy/)). Expect
> the interface-related pages to diverge from upstream as the fork's GUI work
> lands.

Also under `docs/`:

- [arc42/](arc42/README.md) — architecture and developer documentation (arc42 template)
- [arc42/adr/](arc42/adr/) — decision records (MADR format)
- [roadmap.md](roadmap.md) — product roadmap
- [legacy/](legacy/) — historical documents from the upstream project, kept read-only for context

Contributor workflow — building, testing, releasing — is in
[CONTRIBUTING.md](../CONTRIBUTING.md) at the repository root; `CLAUDE.md`
holds the operational build/test guidance for working in the repo.
