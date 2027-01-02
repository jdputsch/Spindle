# Re-rip a disc

How to rip a disc that Spindle has already ripped — it's in the
[rip history](#why-a-disc-gets-skipped), so with **Skip discs already ripped**
on, it's ejected without ripping.

## Force a re-rip

Do one of these while the disc is in the drive:

- **Hold ⌥ Option while inserting it.**
- Or click **Start Ripping** in the main window.

## When a disc re-rips on its own

Spindle re-rips without being asked in these cases:

- **A setting that affects the output changed** since the disc was ripped
  (codec, quality, bonus features…). Changing video settings doesn't re-rip
  your music CDs.
- **The folder the rip went to no longer exists** — a deleted rip is ripped
  again. A folder on a disconnected drive or NAS still counts as ripped.

And it's *not* re-ripped when its rip is still waiting under **Review Rips** —
it's skipped there instead, so nothing is ripped twice.

## Why a disc gets skipped

Spindle keeps a record of each disc it has ripped, by a fingerprint of the
disc's *contents* (not just its name), in
`~/Library/Application Support/Spindle/rip_history.json`. The reasoning
behind content-fingerprint skip-checks is in
[How a rip works](../explanation/how-a-rip-works.md).
