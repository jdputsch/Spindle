# Why Blu-ray needs MakeMKV

DVDs rip with no setup; Blu-rays ask you to install MakeMKV once. The
difference is the copy protection, and who is allowed to hold the keys.

## Two protections, two stories

**DVDs use CSS**, a 1990s scheme that open-source software has handled for
decades: Spindle links libdvdcss and decrypts in-process while reading
([ADR-0005](../arc42/adr/0005-libdvdcss-for-dvd.md)). Nothing to install,
nothing to configure.

**Blu-rays use AACS and BD+**, modern protection built around *keys*.
Decryption requires keys for each disc generation, and those keys are the
legally sensitive part: Spindle ships none, and there is no open-source
equivalent of libdvdcss that "just works" for AACS.

## So MakeMKV holds the keys

[MakeMKV](https://www.makemkv.com/) is a commercial application that manages
AACS/BD+ keys and licensing itself, and is free to use during its rolling
beta. Spindle drives it in the background (`makemkvcon`), names and files
the results the same way as DVDs, and even handles the beta's quirk — builds
expire after roughly 60 days — by offering to download and install the
current one for you.

## The advanced alternative

There *is* an open-source AACS library — libaacs — but it needs a key
database you must find and maintain yourself
(`~/.config/aacs/KEYDB.cfg`). Spindle keeps that path as an explicit
fallback (**Use MakeMKV for Blu-ray** off, Settings → Advanced) for users who
want it. For almost everyone, MakeMKV is the working answer.

Getting it running: [Rip a Blu-ray with MakeMKV](../how-to/blu-ray-with-makemkv.md).
The full decision record: [ADR-0006](../arc42/adr/0006-makemkv-blu-ray-backend.md).
