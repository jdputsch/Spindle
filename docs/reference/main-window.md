# Main window

Reference for every control in the main window. Every *setting* (the
Settings window) is in the [Settings Guide](settings.md).

## Window controls

- **Menu bar**: a normal app menu plus an Edit menu (Undo/Redo, Cut/Copy/
  Paste, Select All), so typing and pasting into text fields — search boxes,
  the TMDB API key field — behaves as expected.
- **Source**: the drive dropdown lists optical drives (**Refresh** rescans);
  **Browse** picks a disc folder or image instead.
- **Discs list**: every disc in a drive and every rip this session: the
  disc's label, the name it's ripped as, its status (in drive, queued,
  reading, encoding, done) and progress. A rip that's queued, reading or
  encoding has a **Cancel** button; right-click a rip to retry it or show it
  in Finder.
- Where films and TV seasons are written before routing is **Rips Folder** in
  Settings → Output & Routing.
- **Settings…**: the Settings window (see the
  [Settings Guide](settings.md)).
- **Review Rips**: appears when rips are waiting for a Movie or TV decision.
- **Start Ripping**: rip the current disc now, even if it was ripped before.
  While a rip runs, it cancels.
- **Queue**: each job shows its phase (reading, then encoding) and progress.
  Right-click a job to **Cancel**, **Retry**, **Reveal in Finder**, or
  **Remove from List**.
- **Log**: live status and errors. **Hide Log** collapses it.

## Main window options

These options are on the main window itself, not in Settings.

| Option | Default | What it does |
|--------|---------|--------------|
| **Output** (Browse) | Your Plex movie library if one is found | Where rips are written before routing |
| **Auto-rip inserted discs** | On | Start ripping as soon as a disc is detected |
| **Auto-eject after ripping** | On | Eject when the disc read finishes; encoding continues in the background |
| **Skip discs already ripped** | On | Skip and eject a disc already ripped with the current settings. Hold **⌥ Option** while inserting to rip it anyway |
| **Keep this Mac awake and unlocked while Spindle is open** | Off | macOS won't mount or eject discs while the Mac is locked. With this on, the display stays on and the Mac never locks by itself, so you can keep inserting discs without unlocking. Anyone at the Mac can use it meanwhile; locking it yourself still locks it |

A disc is ripped again, even with skipping on, if you deleted the folder its
rip was recorded in. A folder on a drive or NAS that isn't connected still
counts as ripped. See [Re-rip a disc](../how-to/re-rip-a-disc.md).
