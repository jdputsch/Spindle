# 06 · Runtime View

*(arc42 §6 — how building blocks interact at runtime. Stub: the scenarios
below are agreed; Mermaid sequence diagrams land with full population.)*

Scenarios to document:

1. **Happy-path DVD rip** — mount → classify → skip-check → queue (phase 1:
   read to staging at full drive speed) → eject → phase 2 (encode) → route →
   registry write. Shows the two-phase overlap with the next disc.
2. **Two drives simultaneously** — both phase-1 reads running; MakeMKV opens
   by device while the other drive is busy; the enumeration lock; per-job
   cancel.
3. **Music CD rename supersede** — macOS renames the volume mid-read; the
   first rip is cancelled quietly and re-queued under the album name.
4. **Import Media** — folders and disc images presented as discs; `file:`
   MakeMKV specs; imports never touch a device; enumeration-lock interplay.
5. **Blu-ray with an expired MakeMKV** — licensing dialog, registration-key
   path, in-app download/replace of the expired build.
6. **Failure paths** — unreadable sectors (retry → zero-fill → cap), cancel
   mid-read (device release before eject), locked-Mac eject retry.

Related: the queue whitebox
([§05](05-building-block-view/whitebox-queue-and-drive-arbitration.md))
holds the mechanics behind scenarios 1–3.
