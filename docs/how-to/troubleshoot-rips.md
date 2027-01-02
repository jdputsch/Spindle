# Troubleshoot a rip

Symptoms, causes, fixes. When the fix is elsewhere, the link is here.

**A disc isn't detected.** In System Settings → Privacy & Security → Files and
Folders, make sure Spindle can access **Removable Volumes**. Quit DVD Player
if it opened on its own; it holds the drive.

**A disc was skipped.** It's already in the rip history:
[Re-rip a disc](re-rip-a-disc.md).

**Encoding fails right away.** Check the log for which FFmpeg was found.
Install Homebrew's (`brew install ffmpeg`) if the downloaded one won't run.

**A Blu-ray fails with a licensing message.** Use **Download & Install** in
the MakeMKV dialog — see
[Rip a Blu-ray with MakeMKV](blu-ray-with-makemkv.md#when-makemkv-stops-working-expired-beta).

**A Blu-ray fails with "Failed to open disc".** Something else is using the
drive. Close other disc apps and reinsert the disc.

**A TV disc ends up under Review Rips.** Hover over its name for the reason.
Most often disc 2 was inserted before disc 1 of that season, or the disc label
doesn't name the season. Choose TV Show to file it with a best guess. See
[TV series](../reference/tv-series.md).

**Photos didn't go to Apple Photos.** Spindle wasn't allowed to add to it.
Allow Spindle in System Settings → Privacy & Security → Photos; until then,
photos are filed in the Photos folder.

**A home DVD was looked up as a film, or a film went to Home Videos.**
Spindle goes by the disc type: recordable discs are home videos; pressed
discs are films unless they have no copy protection or region lock and their
label names no film. Use **It's a Home Video** in the "Which film is this?"
window, or **Home Video** in Review Rips; otherwise move the files where they
belong.

**A movie ends up under Review Rips.** The app couldn't tell from the title
lengths whether it's a movie or a TV season. Pick one there. If it's listed
under a disc label or a number instead of the film's name, click **Name…**
first. See [Libraries and routing](../explanation/libraries-and-routing.md).

**A disc didn't eject, or a new disc wasn't noticed, while the Mac was
locked.** macOS doesn't allow discs to be mounted or ejected while the Mac is
locked. A disc that finishes reading then ejects as soon as you unlock; a
disc inserted while locked is pushed back out by macOS. To keep feeding discs
without unlocking, turn on **Keep this Mac awake and unlocked while Spindle
is open** in the main window. The Mac then stays unlocked, so use it where
that's safe.

**A rip stopped when the Mac slept.** Older versions let the Mac sleep
mid-rip; current versions prevent idle sleep while a job runs. Closing the
lid still sleeps the Mac.

Still stuck? Open an issue at
<https://github.com/jdputsch/Spindle/issues> with your macOS version, the
disc, and the log.
