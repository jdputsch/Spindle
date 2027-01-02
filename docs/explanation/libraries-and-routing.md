# Libraries and routing

Why finished rips move themselves into the right library folder, and why
nothing ever waits for you.

## The problem it solves

A disc doesn't say whether it's a movie or a TV season — but its *titles* do.
One long feature means a movie; several titles of similar length mean a TV
season. With **Sort rips into Movies / TV Shows folders by content** on
(Settings → Output & Routing), each finished rip is classified from its title
lengths and moved into the matching library root:

- one long feature → **movie**, moved to the Movies folder;
- several titles of similar length — or a "play all" join whose parts are
  episode-shaped, even feature-length ones — → **TV season**, with each
  episode named and filed in the TV Shows folder (see
  [TV series](../reference/tv-series.md)). Filing as TV requires the label to
  name a real series, so a movie can't be misfiled by duration analysis;
- unclear → waits under **Review Rips**, pre-set to the app's guess (TV when
  the disc looks like a feature-length season).

## Ripping never waits on you

An unsure rip isn't blocked — it's queued for review, pre-set to the app's
guess, and ripping continues. **Review Rips** appears in the main window when
there's something to decide; **Accept All Guesses** routes everything waiting,
and the queue survives restarts so a rip is never orphaned. A rip Spindle
couldn't identify (listed under its disc label) has a **Name…** button:
search for the film, or type its name, and the rip's folder and files are
renamed to it, with its IMDb id, before you file it as a Movie.

## NAS-safe moves

Library folders can be on a NAS. Files are copied under a hidden name and
renamed once complete, so Plex never sees a partial file. Ripping a disc
again replaces its files in the same library folder instead of creating
"Movie (Year) (2)"; anything else you added to that folder (posters,
subtitles) stays.

## Naming carries the identity

Film folders and files carry the film's IMDb id (or TMDB id), so Plex matches
the *exact* film instead of searching by title and possibly picking another
film with the same name. The rules behind the names are in
[Output naming](../reference/output-naming.md).

## For developers

Classification and routing mechanics are part of the
[building block view](../arc42/05-building-block-view/README.md); the
atomic-move rule is [ADR-0004](../arc42/adr/0004-stage-locally-move-atomically.md).
