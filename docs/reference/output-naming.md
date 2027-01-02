# Output naming

How rips are named, and how to correct a name. Films and TV seasons land in
the Rips Folder first, then route into the library (see
[Libraries and routing](../explanation/libraries-and-routing.md)).

## Film naming

Rips are named `Movie (Year)/Movie (Year).mkv`, from a lookup on the disc's
label. Labels can't hold apostrophes, so `OCEANS_ELEVEN_2001` is also searched
as "Ocean's Eleven", and a year on the label picks between a film and its
remake. Packaging words are left out of the search (`16X9`, `LB`, `WIDE`,
`WS`, `NA`, `N_AMERICA`), a sequel's number is kept and also tried as a Roman
numeral (`AMERICAN_PIE2` → "American Pie 2", `MI3` → "Mission: Impossible
III"), and a long label that was cut short is also searched without its last
word (`BILL_AND_TEDS_EXCELLENT_ADVEN`).

## Exact matches in Plex

When Spindle identifies a film, it files it with the film's IMDb id in the
folder and file names (the TMDB id if you use a TMDB key):

```
Movies/Army of Darkness (1993) {imdb-tt0106308}/
  Army of Darkness (1993) {imdb-tt0106308}.mkv
  Army of Darkness (1993) {imdb-tt0106308}.nfo
```

Plex reads the id and matches that exact film, instead of searching by title
and possibly picking another film with the same name. The `.nfo` file does
the same for Kodi, Jellyfin and Emby; Plex ignores it. A film you name by
typing it in the "Which film is this?" window has no id, so Plex searches for
it as before.

If your library already has the film in a folder without the id (ripped by
an older Spindle), the folder and its files get the id when the next disc of
that film is filed, so the film stays in one folder.

Each film folder also gets a `poster.jpg` fetched from OMDb, for Plex
("Use local assets" / "Prefer local metadata"), Jellyfin and Kodi.

## Several editions of one film

Rip the theatrical cut and the director's cut of a film and both land in the
same folder, one file per edition, named so Plex shows them as editions of
one film:

```
Movies/Army of Darkness (1993)/
  Army of Darkness (1993) {edition-Theatrical Cut}.mkv
  Army of Darkness (1993) {edition-Director's Cut}.mkv
```

Spindle reads the edition from the disc label: `DIRECTORS_CUT` or a final
`DC`, `THEATRICAL`, `EXTENDED`, `UNRATED`, `UNCUT`, `ULTIMATE_CUT`,
`FINAL_CUT`, `REDUX`, `IMAX`, `SPECIAL_EDITION` and similar. If the film's
first rip came from a disc whose label named its edition, that file is
tagged too when the second arrives; otherwise it stays untagged, which Plex
treats as the main version. A disc whose label doesn't name its edition is
filed as `Version 2` (then `Version 3`…); rename the file's `{edition-…}`
part to whatever you like. Re-ripping a disc replaces only its own edition.

## Films on more than one disc

The "Which film is this?" window's **This disc is:** menu says which disc of
the film this is:

- **Disc 1 of the film**, **Disc 2 of the film**…: the discs file into one
  folder as `Title (Year) - part1.mkv`, `Title (Year) - part2.mkv`, which
  Plex plays as one film. A film already there from the other disc becomes
  `part1`.
- **A bonus disc (extras only)**: its videos go into the film's
  `Featurettes` folder, which Plex shows as the film's extras, not as another
  version of it.

## The "Which film is this?" window

When the lookup isn't sure (nothing has the label's exact title, or two films
share it and the label has no year), the disc starts ripping anyway under
the best guess, and a window lists the matches with their posters, plus the
disc's own name. Pick one and click **Use Selected**, and the rip's folder
and files are renamed: straight away if the rip has finished, or when it
does. **Use Guess** (or ignoring the window) keeps the best guess. TV season
discs aren't asked; their episodes are named from the series instead.

If the right film isn't listed, type its name in the window's search box and
press Return to search again, or click **Use Typed Name** to name it exactly
as typed. A year at the end becomes `(Year)`: "Something's Gotta Give 2003"
names it `Something's Gotta Give (2003)`.

**Wrong name, or noticed it later?** Double-click a rip in the Discs list
(or right-click it and choose **Which Film Is This…**) to open the same
window for a rip that's reading, encoding or finished. A finished rip is
renamed straight away; one still ripping is renamed when it finishes. The
list shows the new name at once.

## Labels that say nothing

Some discs are labelled only `DVD_VIDEO`, `VIDEO_TS`, a catalog number such
as `23604`, the studio (`SONY`, `WARNER`), `UNDEFINED`, or similar, which
says nothing about the film. Spindle doesn't look those up (it would only
find unrelated titles): the disc rips as `Untitled Disc <date time>` and the
window opens with the search box ready, so you can name it.

When a label finds nothing at all (short labels like `FIGHTCLB` or
`HARRYMET`), the disc rips under the label and the window opens with the
label in the search box, so you can correct it ("Fight Club") and search.
