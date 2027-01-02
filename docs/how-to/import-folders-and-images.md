# Import folders and images

**Import Media…** (under Settings in the main window) imports discs you've
already copied, and photos and files from a drive or folder, as if each were
a disc in the drive.

## Steps

1. Choose **Settings ▸ Import Media…** and pick a drive, one or more folders,
   or disc images (`.iso`, `.img`).
2. Spindle looks through them and **asks before importing**, listing what it
   found — check the list, then confirm.
3. Imports are read one at a time. Each shows as a line at the top of the
   window with its own **Cancel**, and appears in the Discs list like a disc.
   Anything imported before is skipped, as a re-inserted disc is.

## What gets imported how

- **Copied discs** — a folder holding `VIDEO_TS` (DVD), `BDMV` (Blu-ray) or
  `HVDVD_TS` (HD DVD) is ripped like the disc. The folder's name is looked up
  as the disc's label would be (`Heat (1995)` finds the film), and the rip is
  named, encoded and filed in Movies or TV Shows. You can choose the
  `VIDEO_TS` folder itself, or its parent.
- **Disc images** (`.iso`, `.img`) — mounted read-only, out of the Finder's
  sight, ripped the same way, and unmounted afterwards. The image's file name
  is its label.
- **Folders of photos** — filed by date like a photo disc, skipping any photo
  already in the library. See
  [Photo and data discs](../reference/photo-and-data-discs.md).
- **Other folders** — copied into `Imported Discs/<folder name>/`.

A folder holding copied discs or images is searched through. Its other
subfolders are imported on their own, and files lying beside the discs are
left alone (the confirmation says how many); choose their folder by itself to
import them.

## MakeMKV interplay

Copied DVD folders and Blu-rays are read with MakeMKV, which must be
installed. MakeMKV opens the optical drives whenever it runs, even to read
files, and that can spoil a disc being ripped — so an import that uses
MakeMKV **waits while a disc is being ripped**, and a disc inserted during
such an import waits for it. Disc images of DVDs are read without MakeMKV
(unless Settings has DVDs ripped with MakeMKV), so they don't wait.
