# Rip your first disc

A five-minute walkthrough. Do [Install Spindle](install-spindle.md) first;
a DVD is the easiest first disc because it needs nothing else installed.

## First launch

The first time you launch Spindle it finds FFmpeg (Homebrew's, or it
downloads one), checks whether your Mac supports VideoToolbox hardware
acceleration, and if so offers to enable it. Your choices are remembered.

## The lesson

1. **Launch Spindle** and leave it running.

2. **Insert a DVD.** Spindle notices the disc as soon as macOS mounts it —
   you don't press anything. Watch the **Discs list**: the disc appears, is
   identified by its label, and the read starts. A *Which film is this?*
   window opens only if the lookup isn't sure; pick from the list and click
   **Use Selected**, or ignore it to keep the best guess.

3. **The disc ejects when the read finishes** — usually within minutes.
   Insert the next disc right away: encoding continues in the background
   while the next disc reads. That's the whole rhythm: insert, eject, insert.

4. **When the encode finishes**, the film is filed into your Movies folder
   with Plex-style `Movie (Year)` naming. Watch the **Queue** and **Log**
   panels in the main window if you want to see it happen.

5. **Insert the same disc tomorrow.** It's skipped and ejected — Spindle
   remembers every disc it has ripped. Hold **⌥ Option** while inserting (or
   click **Start Ripping**) to rip it again anyway; see
   [Re-rip a disc](../how-to/re-rip-a-disc.md).

## What just happened?

The two-phase design — read the disc fast, eject early, encode in the
background — is explained in [How a rip works](../explanation/how-a-rip-works.md).

## Where to go next

- **Blu-rays** need MakeMKV once:
  [Rip a Blu-ray with MakeMKV](../how-to/blu-ray-with-makemkv.md).
- **Already-copied discs, folders of photos, disc images**:
  [Import folders and images](../how-to/import-folders-and-images.md).
- **Every control on the screen**: [Main window](../reference/main-window.md).
- **Every setting**: [Settings Guide](../reference/settings.md).
- **Something went wrong**: [Troubleshoot a rip](../how-to/troubleshoot-rips.md).
