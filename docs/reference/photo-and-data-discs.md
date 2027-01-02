# Photo, home-video and data discs

## Photo discs

A CD or DVD that's mostly photos (a burned camera card with a `DCIM` folder,
a Kodak Picture CD, a disc of JPEG, HEIC or RAW files):

1. The first time, Spindle asks where photos go: the **Photos folder**,
   **Apple Photos**, or **both**. Choose **Not Now** to leave the disc alone.
   You can change the answer in Settings → Output & Routing
   (**Photo Discs Go To**).
2. Every photo and camera clip is copied off the disc, and each copy is
   checked against the original. Other files (viewer programs,
   `autorun.inf`) are left on the disc. Then the disc ejects.
3. Photos are filed by the date they were taken (from the camera's EXIF data,
   or the file's date), following the layout your Photos folder already has:
   - If it has decade folders (`2000-2009`, `2010-2019`, and perhaps
     `~ To 1979` for the oldest), each photo goes in `2000-2009/2004/July/`
     and is named by the time it was taken, e.g. `2004-07-Wed-153210.jpg`.
     Two photos from the same second become `…(1).jpg`.
   - Otherwise photos go in `Photos/2004/2004-07-14/` and keep their names
     (`IMG_0001.JPG`). A different photo with the same name gets ` (2)`.

   Photos with no date go in `Photos/Undated/`.

Spindle won't import a photo that's already in the Photos folder, even under
another name or in another folder: before filing, it compares each photo with
every file of the same size in the library (the NAS's recycle bin is
ignored). It also remembers each photo it has imported by its content, so the
same photo on another disc, or twice on one disc, is imported only once.
Apple Photos asks for permission the first time. If you don't allow it, the
photos go to the Photos folder instead, so nothing is lost.

## Home videos

A video DVD on recordable media (DVD-R, DVD+R, DVD±RW, DVD-RAM), the kind a
camcorder or DVD recorder makes, is ripped into the Home Videos folder
instead of being looked up as a film. It's named by the date it was recorded
(from the label if it's a date, otherwise the disc's creation date) and its
label: `Home Videos/2004-07-14 Birthday Party/2004-07-14 Birthday Party.mkv`.
Each recording on the disc gets its own file, numbered ` - 01`, ` - 02`. A
burned copy of a film is treated as a home video too; move it if so.

Some home-made discs report as pressed (DVD-ROM): school and event videos
from a duplication service, or discs burned that way. Films are
copy-protected and region-locked, and these discs are neither, so a pressed
DVD with no copy protection and no region lock whose label names no film is
imported as a home video too. If one is still taken for a film, click
**It's a Home Video** in the "Which film is this?" window: while the disc is
still being read it's ripped again with every recording, otherwise the
finished rip is moved into Home Videos. A rip waiting in Review Rips can be
filed with **Home Video** under "Route as".

## Other data discs

Other data discs are copied as they are into `Imported Discs/<disc name>/`,
keeping their folders. Each file is checked against the disc; any that can't
be read (a scratched disc) are listed in `Unreadable files.txt` in that
folder. Inserting the same disc again updates its folder; a different disc
with the same name gets ` (2)`.
