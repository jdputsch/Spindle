# DVDs

DVDs need nothing beyond the app. Decryption uses libdvdcss.

- **Main movie by default.** Bonus features are ripped only if **Rip bonus
  features** is on.
- **All tracks.** Every audio and subtitle track is kept and labeled with its
  language from the disc.
- **Multi-version discs.** Some DVDs store several cuts of the movie in
  interleaved pieces ("seamless branching"). The app follows the disc's own
  navigation, as a DVD player does, so you get one clean copy of the movie,
  not every version back to back.
- **Scratched discs.** Unreadable sectors are retried one at a time, then
  skipped (up to a limit per title) so a small scratch doesn't fail the whole
  rip.
- **Interlaced video** (most NTSC DVDs) is deinterlaced automatically.

You can switch DVDs to MakeMKV with **Also use MakeMKV for DVDs**
(Settings → Advanced). It's usually slower, because MakeMKV scans the entire
disc before it starts.

For how a DVD rip flows through the app, see
[How a rip works](../explanation/how-a-rip-works.md).
