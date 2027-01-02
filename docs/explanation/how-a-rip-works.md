# How a rip works

Why ripping feels the way it does: insert → eject in minutes, encoding
continuing in the background, discs never ripped twice.

## Two phases

A rip is two jobs, not one:

1. **Read** — the disc is read at full drive speed into a local cache folder
   (`~/Library/Caches/Spindle/encoding/`, or your Staging Folder setting).
   This is the only part that needs the disc.
2. **Encode** — FFmpeg converts each title to MKV. This runs on the disc's
   *own* time, in the background, one encode at a time.

The disc **ejects the moment the read finishes**, so you can keep feeding
discs while encodes pile up behind. Encoding never touches the disc, so
there's no reason to hold it hostage.

The full sequence for one disc:

1. **Detect.** The app notices the disc as soon as macOS mounts it — it
   watches mount notifications; it never polls (polling triggers macOS
   security prompts).
2. **Identify.** It looks up the disc's name on OMDb (or TMDB with a key) to
   get the movie's title and year, and checks whether this disc has already
   been ripped.
3. **Read.** The main movie (and bonus features, if you turned them on) is
   read from the disc at full drive speed into the cache.
4. **Eject.** The disc ejects as soon as the read finishes.
5. **Encode.** FFmpeg converts each title to MKV in the background, while the
   next disc reads.
6. **File.** Finished files move into the Rips Folder and then, with content
   routing on, into your Movies or TV Shows library.

## Why encodes run one at a time

Two things read at once, but encodes are serial. Reads are limited by the
drive; encodes are limited by the CPU. Running several encodes concurrently
would just make all of them slow and the machine hot, without emptying the
queue any sooner.

## Two drives

With a second drive connected, both discs are read at the same time, each
into its own place in the cache, and each ejects when it's done. Each drive
reads one disc at a time. Encodes still run one after another. While two
discs are reading, the progress line shows both ("Heat 41% · Aliens 12%"),
the log names the disc each line is about, and each disc has its own
**Cancel** in the Discs list.

## Never a partial file

All encoding happens in the local cache. Only finished files are moved to
your output and library folders — so an iCloud- or network-synced folder
never holds a half-written file, and a media server scanning your library
never sees one either. Moves to another volume copy under a hidden name and
rename when complete.

## Skipped discs

The app keeps a record of each disc it has ripped by a fingerprint of the
disc's *contents* — not just its name, so a different pressing or a renamed
label isn't fooled — in
`~/Library/Application Support/Spindle/rip_history.json`. Forcing a re-rip is
a deliberate act: [Re-rip a disc](../how-to/re-rip-a-disc.md).

## Sleep

The Mac won't idle-sleep while a job is running, because sleep cuts power to
USB drives in the middle of a read.

## For developers

The scheduling machinery behind all of this — the two-phase queue, the
one-reader-per-drive rule, the completion bridge — is documented in the
[queue whitebox](../arc42/05-building-block-view/whitebox-queue-and-drive-arbitration.md)
and [ADR-0003](../arc42/adr/0003-serialize-drives-two-phase-queue.md).
