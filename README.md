<div align="center">
  <img src="assets/icon.svg" alt="Spindle" width="128" height="128">
  <h1>Spindle</h1>
  <p><em>Insert a disc. It lands in your media library.</em></p>
  <p><sub>v2.1.0 - Faster, correct DVD rips (including multi-version discs) and in-app MakeMKV updates</sub></p>
  
  [![Latest Release](https://img.shields.io/github/v/release/jdputsch/Spindle?sort=semver)](https://github.com/jdputsch/Spindle/releases/latest)
  [![Platform](https://img.shields.io/badge/platform-macOS%20(Apple%20Silicon)-blue)](https://github.com/jdputsch/Spindle/releases/latest)
</div>

> 🍴 **Fork**: jdputsch's fork of [gmoyle/Spindle](https://github.com/gmoyle/Spindle), which was built entirely by AI (Warp 2.0 + Claude Code) by a developer with an art degree — [that story is preserved in the legacy docs](docs/legacy/WARP_AI_EXPERIMENT.md).

Spindle (formerly **AutoRip2MKV**) is a native macOS app that imports discs into
your media library automatically. It rips DVDs and Blu-rays to MKV and files them
into Movies and TV Shows folders with each TV episode named, and rips music CDs to
tagged FLAC in your Music folder. Photo discs are filed by date (or added to Apple
Photos), home-made DVDs go to Home Videos, and other data discs are copied as they are.
Importing from folders, USB drives and Apple Photos is next (see the [Roadmap](docs/roadmap.md)). **DVDs rip with no setup** using open-source libdvdcss; **Blu-ray** decryption is handled by [MakeMKV](https://www.makemkv.com/) (see [Rip a Blu-ray with MakeMKV](docs/how-to/blu-ray-with-makemkv.md)).

## Features

- **Hands-free ripping** - Insert a disc and walk away: auto-rip on insert, auto-eject when the read finishes, skip discs already ripped
- **DVD CSS Decryption** - Open-source libdvdcss for Content Scramble System decryption
- **Fast DVD reads** - Titles are read at full drive speed to local storage, the disc ejects, and encoding runs in the background while the next disc reads
- **Multi-version discs** - Follows DVD seamless branching, so discs with several cuts of the movie rip as one clean title
- **Damaged discs** - Unreadable sectors are retried, then skipped (up to a limit) instead of failing the rip
- **TV seasons** - Every episode ripped (not the "play all" title), named from TMDB or OMDb, filed as `TV Shows/Show (Year)/Season 01/Show (Year) - S01E05 - Title.mkv`; disc 2 picks up where disc 1 stopped
- **Music CDs** - Identified on MusicBrainz, ripped to FLAC with tags and cover art, filed as `Music/Artist/Album (Year)/01 - Title.flac`
- **Photo discs** - Each photo copied and verified, filed by the date it was taken in your Photos folder's own layout (decade/year/month folders, or `Photos/2004/2004-07-14/`) and/or added to Apple Photos, photos already anywhere in the library skipped
- **Home videos and data discs** - Camcorder and recorder DVDs ripped into Home Videos, named by date; other data discs copied as they are into Imported Discs
- **Blu-ray Support** - Via MakeMKV (auto-detected once installed); the app helps you install it, and can update an expired build for you
- **DVDs need nothing extra** - No MakeMKV, key database, or other tools required for DVD ripping
- **All tracks captured** - Every audio and subtitle track, tagged with languages from the disc
- **Auto-deinterlace** - Interlaced (NTSC) sources are deinterlaced automatically
- **Plex-ready** - `Movie (Year)` naming, with finished rips sorted into separate Movies and TV Shows library folders
- **Main movie or everything** - Rip only the main feature (default), or bonus features too
- **FFmpeg set up for you** - Downloaded on first launch if it isn't already installed
- **Hardware Acceleration** - Optional VideoToolbox H.264/HEVC encoding
- **Stays awake** - The Mac won't idle-sleep in the middle of a rip
- **Automatic Drive Detection** - Smart optical drive detection and selection
- Native macOS interface built with Swift and AppKit; persistent settings
- Progress tracking and logging with real-time updates
- Automatic DVD/Blu-ray structure analysis and title detection
- Chapter preservation and metadata inclusion
- Multiple video/audio codec support (H.264, H.265, AV1, AAC, AC3, DTS, FLAC)
- Configurable quality settings
- **🤖 100% AI-Generated**: ~24,000 lines of Swift (app and tests) created entirely by AI

## Installation

### 📦 **Recommended: Download Release** (Easiest)

**✨ Just download and run - no building required!**

1. **Download the latest release** from [GitHub Releases](https://github.com/jdputsch/Spindle/releases)
2. **Open the DMG file** and drag Spindle to Applications
3. **Launch it.** The app is signed and notarized by Apple, so it opens normally.
4. **FFmpeg**: on first launch the app downloads FFmpeg if it isn't already installed.
   For hardware-accelerated encoding on Apple Silicon, install a native build with
   `brew install ffmpeg`; the app finds it automatically.
5. **Start ripping!** DVDs need nothing else. For Blu-ray, see [Rip a Blu-ray with MakeMKV](docs/how-to/blu-ray-with-makemkv.md).

> 📋 **Need help with installation?** See the detailed [Installation Guide](docs/tutorials/install-spindle.md) for step-by-step instructions to handle macOS security restrictions.

### 🛠️ **Alternative: Build from Source** (For Developers)

**⚠️ Only needed if you want to modify the code or contribute**

**Requirements:**
- macOS 13.0 or later
- Swift 5.8+ (Command Line Tools are enough to build; running the tests needs full Xcode)
- Homebrew `libdvdcss` and `libaacs`: `brew install libdvdcss libaacs`

**Steps:**
```bash
git clone https://github.com/jdputsch/Spindle.git
cd Spindle
swift build && swift run
```

`./deploy.sh` builds a release copy into `~/Applications` and launches it.

## Using Spindle

With the default settings, ripping is hands-free: launch Spindle, insert a
disc, and it is identified, read at full drive speed, and **ejected within
minutes** — encoding continues in the background while you insert the next
disc. On first launch the app finds or downloads FFmpeg and offers
VideoToolbox hardware acceleration if your Mac supports it.

Finished rips are named with Plex-style `Movie (Year)` naming, classified as
a movie or a TV season, and filed into your Movies or TV Shows folder; rips
the app isn't sure about wait under **Review Rips**, and nothing ever blocks
on your answer. Library folders can be on a NAS — files are copied under a
hidden name and renamed when complete, so a media server never sees a partial
file. Discs you've already ripped are skipped (hold **⌥ Option** while
inserting, or click **Start Ripping**, to force a re-rip).

The workflow is walked through in
[Rip your first disc](docs/tutorials/rip-your-first-disc.md), and the guides
cover everything else:

- **How-to**: [Rip a Blu-ray with MakeMKV](docs/how-to/blu-ray-with-makemkv.md) ·
  [Import folders and images](docs/how-to/import-folders-and-images.md) ·
  [Re-rip a disc](docs/how-to/re-rip-a-disc.md) ·
  [Troubleshoot a rip](docs/how-to/troubleshoot-rips.md)
- **Reference**: [Supported discs](docs/reference/supported-discs.md) ·
  [Main window](docs/reference/main-window.md) ·
  [Settings](docs/reference/settings.md) ·
  [Output naming](docs/reference/output-naming.md)
- **Explanation**: [How a rip works](docs/explanation/how-a-rip-works.md) ·
  [Libraries and routing](docs/explanation/libraries-and-routing.md) ·
  [Why Blu-ray needs MakeMKV](docs/explanation/why-blu-ray-needs-makemkv.md)

> **Blu-ray requires [MakeMKV](https://www.makemkv.com/)** — free during its
> beta; the app helps you install it and can replace an expired build. DVDs
> need nothing else.

## Development

This project is built using Swift Package Manager and native macOS frameworks:

- **Swift**: Primary programming language
- **AppKit**: Native macOS UI framework
- **Cocoa**: macOS development framework

### Project Structure

Key files in `Sources/Spindle/` (see [CLAUDE.md](CLAUDE.md) for the full architecture):

| File | Role |
|------|------|
| `DriveDetector.swift` | Watches for disc mounts and unmounts |
| `MainViewController*.swift` | Main window, skip-already-ripped check, MakeMKV dialogs |
| `ConversionQueue.swift` | Job queue: disc read, then background encode |
| `MediaRipper*.swift` | Per-format importers (DVD, Blu-ray, HD DVD, audio CD, photo and data discs) and FFmpeg encoding |
| `PhotoImport.swift`, `HomeVideo.swift`, `LibraryFiles.swift` | Photo dates, duplicates and Apple Photos; home-video naming; verified copies and safe moves into libraries |
| `DVDStructureParser.swift`, `DVDDecryptor.swift` | DVD IFO parsing and libdvdcss reads |
| `MakeMKVBackend.swift`, `MakeMKVInstaller.swift` | Blu-ray via `makemkvcon`, MakeMKV install/update |
| `ContentRouter.swift`, `ContentTypeClassifier.swift` | Movies / TV Shows routing |
| `RipHistoryStore.swift`, `DiscIdentity.swift` | Which discs have been ripped |

Tests are in `Tests/SpindleTests/`.

### Building

**Note:** Most users should download the pre-built release instead of building from source.

```bash
swift build                 # build
./bin/test                  # run the tests (Xcode's toolchain; CLT alone lacks XCTest)
./deploy.sh                 # release build to ~/Applications, signed, launched
```

## 📚 Documentation

- **[Documentation home](docs/README.md)** - All user guides, organized by need (tutorials, how-to, reference, explanation)
- **[Rip your first disc](docs/tutorials/rip-your-first-disc.md)** - The five-minute walkthrough
- **[Installation Guide](docs/tutorials/install-spindle.md)** - Step-by-step setup instructions for macOS
- **[Settings Guide](docs/reference/settings.md)** - Every setting explained
- **[Architecture](docs/arc42/README.md)** - arc42 architecture documentation and decision records
- **[Changelog](CHANGELOG.md)** - Release history and version changes
- **[Roadmap](docs/roadmap.md)** - Project timeline and planned features

Historical documents from the upstream project are archived in [docs/legacy/](docs/legacy/).

## 🗺️ Roadmap

See our comprehensive [**Roadmap**](docs/roadmap.md) for planned features, enhancements, and long-term project goals including:

- **Enhanced 4K Support**: Ultra HD Blu-ray detection and processing
- **Hands-free automation**: auto-rip on insert, auto-eject, skip already-ripped discs
- **Professional Features**: Metadata management and enterprise tools
- **Cross-Platform Expansion**: Linux and Windows support evaluation
- **AI Development Evolution**: Next-generation code generation experiments

## Contributing

See [CONTRIBUTING.md](CONTRIBUTING.md) for building and testing, the
documentation map, changelog rules and the tag-driven release process. Issues
go to [jdputsch/Spindle](https://github.com/jdputsch/Spindle/issues).

## License

This project is licensed under the MIT License - see the LICENSE file for details.

## Technical Details

Spindle parses DVD IFO structures natively — including seamless branching,
followed VOBU by VOBU the way a DVD player does — decrypts CSS in-process via
libdvdcss, delegates Blu-ray AACS/BD+ to MakeMKV, and encodes with FFmpeg
(multiple codecs, optional VideoToolbox hardware acceleration).

The full architecture — building blocks, runtime scenarios, deployment view
and decision records — is documented in arc42 form under
[docs/arc42/](docs/arc42/README.md).

## Legal Notice

This software is intended for legitimate backup purposes of DVDs you legally own. Users are responsible for complying with all applicable laws regarding DVD copying and CSS circumvention in their jurisdiction.

## Acknowledgments

- **Warp 2.0 Agent Mode** for making this experiment possible
- **Susanne Moyle** for recommending the nostalgic floppy disk design element
- The Swift and macOS development communities
- FFmpeg project for video conversion capabilities
- DVD Forum specifications for DVD structure documentation

## 🎨 App Icon

<div align="center">
  <table>
    <tr>
      <td align="center">
        <img src="assets/icon.svg" alt="Main Icon" width="128" height="128">
        <br><strong>Main Icon</strong>
        <br><em>512×512 Application Icon</em>
      </td>
      <td align="center">
        <img src="assets/icon-simple.svg" alt="Simple Icon" width="64" height="64">
        <br><strong>Simple Icon</strong>
        <br><em>128×128 Favicon & Small UI</em>
      </td>
      <td align="center">
        <img src="assets/logo.png" alt="Logo" width="200" height="60">
        <br><strong>Horizontal Logo</strong>
        <br><em>400×120 Documentation & Web</em>
      </td>
    </tr>
  </table>
  
  <p><em>Professional macOS-style icon featuring a large DVD disc with bright orange floppy disk overlay,<br>representing the classic-to-digital conversion process. Floppy disk design recommended by<br><strong>Susanne Moyle</strong> for nostalgic throwback appeal, with anatomically correct vertical access window.</em></p>
</div>
