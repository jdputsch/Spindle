# Rip a Blu-ray with MakeMKV

Blu-ray (and UHD) copy protection is handled by
[MakeMKV](https://www.makemkv.com/), which must be installed at
`/Applications/MakeMKV.app`. Once it is, insert a Blu-ray and it rips just
like a DVD, with the same naming and output location. Why an external app is
involved at all: [Why Blu-ray needs MakeMKV](../explanation/why-blu-ray-needs-makemkv.md).

## Install MakeMKV

- Download it from [makemkv.com/download](https://www.makemkv.com/download/).
  MakeMKV is free during its beta.
- Or let Spindle help: on **first launch** the app offers to install it.

MakeMKV's free beta builds expire after roughly 60 days — that's normal, and
the next section is the fix.

## When MakeMKV stops working (expired beta)

The app shows a dialog:

- **Download & Install** — downloads the current MakeMKV from makemkv.com and
  replaces the old copy. Then click **Rip Now**.
- **Open Download Page** — opens makemkv.com yourself.
- **Enter Key…** — registers MakeMKV with a key you have (a purchased license
  doesn't expire).

## Give the drive room

MakeMKV needs the drive to itself. Close MakeMKV's own window and **DVD
Player** before inserting a Blu-ray.

## Related settings

- **Use MakeMKV for Blu-ray** (Settings → Advanced, on by default) — off uses
  the built-in libaacs path, which needs your own
  `~/.config/aacs/KEYDB.cfg` key database.
- **Also use MakeMKV for DVDs** (off by default) — DVDs normally use the
  built-in reader; MakeMKV scans the whole disc first, which is slower.

Troubleshooting Blu-ray failures: [Troubleshoot a rip](troubleshoot-rips.md).
