# Whitebox: Rip Pipeline

*(arc42 §5 whitebox — scope agreed, content pending full population.)*

Covers the `MediaRipper` family and its per-format extensions:

- `performRipping` dispatch by media type; DVD (built-in reader, cell-exact
  reads, seamless-branching walks), Blu-ray/UHD (MakeMKV), HD DVD, audio CD,
  photo/data discs (verified copies), home videos (direct-to-library writes).
- Staging: each rip stages in its own `encoding/rip-<uuid>/` folder so two
  drives and two editions never collide.
- The `PendingEncode` lifecycle: what phase 1 produces, what phase 2
  (`performEncodes`) consumes, `directOutputFiles` for MakeMKV.
- Post-encode routing (`routeAfterEncodes`) and the rip-registry write.

Anchors: the queue whitebox for how rips are scheduled, and the planned
retrospective ADR on stage-then-move (see
[§09](../09-architecture-decisions.md)).
