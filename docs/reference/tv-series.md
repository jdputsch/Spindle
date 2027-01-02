# TV series

A disc with several titles of about the same length is a TV season disc — and
so is one with fewer, feature-length episodes (a season like *Columbo*: two
~95-minute episodes plus their "play all" join). Spindle:

1. **Picks the episodes**: every title of episode length — up to about 110
   minutes, so feature-length episodes and double-length pilots count. The
   "play all" title (all the episodes joined) is normally skipped; if no title
   is in the episode band, its parts are used as the episodes. Extras such as
   featurettes are ripped only with bonus features on.
2. **Finds the show** from the disc label: `THE_OFFICE_S2_D3`,
   `SEINFELD_SEASON_3_DISC_1` and `FIREFLY_D1` all work. It looks the show up
   on [TMDB](https://www.themoviedb.org) if you've added a TMDB key,
   otherwise on OMDb.
3. **Numbers the episodes** in disc order. Disc 1 starts at episode 1; disc 2
   starts after the last episode of disc 1, because Spindle remembers each
   show's discs. When the label names the series but not the season, the
   disc's episode durations are matched against the series' TMDB episode
   runtimes: a contiguous run, in order, names the season and the episodes'
   absolute numbers — no review stop. An ambiguous match still waits.
4. **Files them** in the TV Shows folder as
   `Show (Year)/Season 01/Show (Year) - S01E05 - Title.mkv`. Extras go in
   `Show (Year)/Featurettes/`.

A movie can't be misfiled as TV by any of this: filing as TV requires the
disc's label to name a real series.

When Spindle isn't sure, nothing is renamed and the rip waits under
**Review Rips**, with the guess pre-set to TV when the disc looks like a
feature-length season (one click files it). Hover over the disc name there to
see why: the show wasn't found, disc 2 was inserted before disc 1, or the
runtime match was ambiguous. Choosing **TV Show** files the episodes with
Spindle's best guess (season 1, continuing after the last disc it knows);
choosing **Movie** moves the folder unchanged.

## Adding a TMDB key (best results)

Create a free account at themoviedb.org, open Settings → API, and paste the
API key (or the read access token) into **TMDB API Key** in
Settings → Output & Routing. TMDB lists episodes in the order the discs use,
and its episode runtimes are what let Spindle name a season the label
doesn't. OMDb, used without a key, lists them in broadcast order (which
differs for some shows — Firefly's DVDs start with "Serenity"; OMDb starts
with "The Train Job") and carries no runtimes.
