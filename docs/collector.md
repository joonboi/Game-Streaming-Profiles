# GSP collector: a command-line tool for launch profiles (proposal)

The collector is a command-line program in Rust. A user points it at a ROM folder. The program then:

1. Identifies each game in the platform folders that GSP makes profiles for.
2. Downloads the GSP profiles of those platforms, and finds the games that have no launch profile.
3. Records a launch profile for each of those games in an emulator.
4. Checks the new profiles and prepares them for a pull request, or for an anonymous upload.

The name for now is `gsp-collect`.

## Why a tool for each user

A launch profile made on a PC needs no play session, so it is the fastest way to fill GSP. Today, the profilers need
Linux, Python, bubblewrap, a compiled libretro frontend and a Dolphin build. Few people can run them. Each person also
has different games, and many libraries together cover more games than one library. One program that anyone can run on
their library adds profiles for the games that nobody recorded yet.

## Steps

### 1. Read the library

The user gives one folder. The collector looks at its subfolders and finds the platform of each subfolder from the GSP
platform list, which has the ES-DE and RomM folder names of each GSP platform. It ignores folders of platforms that get
no profiles ([platforms.md](platforms.md)). A `--map name=platform` option covers other folder names.

### 2. Identify each game

The collector calculates the layout ID of each game, as [identification.md](identification.md) defines it. It reads only
the file system tables, as the survey of 2026-12-26 did. It reads ISO, BIN/CUE, GDI, CHD, CSO, RVZ, WIA, GCZ, XISO and
WUA. Identification needs no keys: the file table of an NSP or XCI is not encrypted. To record a Switch game, Eden
needs the console keys of the user. The user gives a key file, which stays on the user's machine. The collector never
includes keys.

`gsp-collect scan` stops after this step and shows how many games of each platform already have a profile. This is
useful alone: a user sees the coverage of their library before anything runs.

### 3. Download the profiles

The collector downloads `v1/index.json` and all buckets of each platform in the library. It does not download only the
buckets for its own games, because then the server can know which games are in the library. The buckets of one platform
are small: all 245 profiles of 2026-12-26 are 48.7 KB of buckets. The estimate for one launch order for each of the
89,139 files in the No-Intro and Redump DATs is 42 to 95 MB in total ([format.md](format.md)).

A CI job in GSP can also publish `v1/pending.json`, with the layout IDs in open pull requests. The collector then skips
those games, so that two people do not record the same game at the same time. This job is not written yet.

### 4. Record the launches

For each game with no launch profile, the collector starts an emulator and records each read of the game image. Each
game runs until two runs agree (95% or more, [format.md](format.md)), or until four runs are complete. Buttons are
pushed from time to time.

A run has a fixed length in game time, so that the runs of two contributors are comparable on PCs of different speeds.
The profilers of 2026-12-26 do not all do this:

| Profiler | Run length now |
|---|---|
| libretro | 120 seconds of game time (PS2: 180) |
| Dolphin | 45 seconds of real time at full speed. That was 168 to 232 seconds of game time at the median, and it depends on the PC |
| Eden (December Switch recordings) | Up to 150 seconds of real time |

The collector counts game time in frames for each emulator, also for Dolphin and Eden.

For a disc with more than one language, the collector gets the languages from the Redump or No-Intro name, when the
disc has one. It records the first language of the region of the release. `--languages` adds the other languages,
which become variants when they read other data ([format.md](format.md)). Play uploads add more variants later. The
work continues after a stop, because the collector keeps its state in a file. `--jobs` sets the number of games that
run at the same time.

### 5. Prepare the contribution

The collector writes each profile at `profiles/<platform>/<layout>.json` in the standard format, and runs the same checks
as the GSP CI. It then gives the user two paths:

- `gsp-collect pr --repo <clone of GSP>`: makes a branch with the new profiles, in batches of one platform, and commits
  them. When the GitHub CLI is installed and signed in, it can open the pull request.
- `gsp-collect upload`: sends the profiles to the intake Worker ([contributing-options.md](contributing-options.md)),
  without a GitHub account. The Worker accepts 50 uploads from one source each day, and it marks them as play sessions.
  Cloudflare also sees all the games that one address sends. This path is thus for a few games. A full library goes in
  a pull request.

## Emulators

The collector has a small libretro frontend, a Rust version of the C++ frontend that the profilers use now. GSP keeps a
manifest (`cores.json`) with the core version and the SHA-256 of each core for each platform and system. The collector
refuses a file with a different hash. With the same core versions, the runs of different people are comparable. The
nightly builds of the libretro buildbot change when they are built again, so the manifest names versioned builds, or
builds that GSP keeps in its own releases.

| Platform | Emulator |
|---|---|
| PS1 | PCSX ReARMed |
| PS2 | LRPS2 |
| PSP | PPSSPP |
| Saturn | Beetle Saturn |
| Dreamcast | Flycast |
| Sega CD | Genesis Plus GX |
| PC Engine CD | Beetle PCE |
| 3DO | Opera |
| Neo Geo CD | NeoCD |
| PC-FX | Beetle PC-FX |
| CD-i | SAME CDi |
| Amiga CD32, CDTV | PUAE |
| GameCube, Wii | Dolphin, with a read log |
| Switch | Eden, as for the December recordings. The user gives the console keys |
| Switch 2 | Eglantine. Not tried yet |
| Wii U, Xbox, Xbox 360, PS3, PS Vita | Identification only, until a profiler exists |

### How the collector records reads

There are three methods:

- In-process capture (Linux). The frontend catches the `read` and `mmap` calls of the core for the game file. This is
  what the current frontend does, and it works with each core.
- The libretro VFS interface (all systems). The frontend gives the core its file functions. A core that uses this
  interface for the game image sends each read through the frontend, on Linux, Windows and macOS. Each core must be
  examined to find if it uses the interface for its disc reads.
- A read log in Dolphin. Dolphin needs a small change that writes the position and the length of each disc read. Dolphin
  gives disc positions for each format, so RVZ then needs no conversion to ISO. The change can go to Dolphin if a person
  writes it and Dolphin accepts it. If not, GSP keeps a build with it.

With the VFS interface, the frontend can also give the core a virtual BIN or ISO that it reads from a CHD. The positions
are then Redump positions, and the collector does not have to unpack the image. With in-process capture, the collector
unpacks a CHD to a scratch folder, as the profilers do now.

The first version can be for Linux only, with in-process capture. Windows and macOS come with the VFS interface and the
Dolphin read log.

## BIOS, firmware and keys

The collector never downloads a BIOS, firmware, keys or games. The user gives a BIOS folder, and the collector finds the
files by MD5, as the current profilers do for PS1, Saturn and Dreamcast. PS1, PS2, Saturn, Dreamcast, Sega CD, PC Engine
CD, 3DO, Neo Geo CD, CD-i, PC-FX, CD32 and CDTV games need a BIOS. For PS1 and Dreamcast, a real BIOS gives the correct
reads, and a built-in replacement BIOS can read other data. If a BIOS is missing, the collector does not record that
platform, and it tells the user why.

A BIOS of another version can read other data. The collector accepts only the BIOS files whose MD5 is in the GSP list
for the platform. The version of the BIOS is then fixed without a field in the profile. The PS2 profiler takes any PS2
BIOS from a path now, so GSP needs such a list for PS2 too.

## Safety

The collector runs emulator code that it downloaded. It checks each file against the GSP manifest before it runs it. On
Linux, each emulator runs in bubblewrap, with no network and with the library read-only. Each run has its own temporary
folder, which the collector deletes after the run. The emulator runs in its own process namespace, so it stops when the
run stops. On 2026-12-26, a Dolphin profiler without this left 36 copies of Dolphin that did not stop
([results-2026-12-26.md](results-2026-12-26.md)). Windows and macOS have no such sandbox in the collector yet. Until
they do, the collector runs on them only the cores whose hash is in the manifest.

## Privacy

The output contains only the fields of the format. It contains no file names, no paths, no times and no system data.

A pull request is public, under the GitHub account of the contributor, and it shows which games that person has. The
collector tells the user this before it prepares a pull request, and it gives the anonymous upload as the other path.

## Trust

Profiles from the collector have `"source": "pc"` and `seen: 1`. Two runs that agree on one PC are still one source.
The CI checks them as it checks all pull requests. A second contributor who records the same game adds agreement. A
wrong profile costs bandwidth only: it cannot cause damage to the data of a player.

## Why Rust

- One program for Linux, Windows and macOS, without Python.
- The layout ID must be the same in each implementation. One Rust library can calculate it for the collector and for the
  apps, through a C interface (Android through the NDK). The test vectors ([identification.md](identification.md)) are
  small images with their layout IDs, one for each disc reader. The Python tools check them in CI, and the Rust library
  and the apps can check the same files.
- Existing crates read CHD (`chd`) and the GameCube and Wii formats (`nod`).

## Commands

```sh
gsp-collect scan ~/roms                                    # identify, compare with GSP, show what is missing
gsp-collect record ~/roms --bios ~/bios --jobs 4           # record launches for the missing games
gsp-collect pr --repo ~/src/Game-Streaming-Profiles        # or: gsp-collect upload
```

## Order of work

1. The Rust library for the layout ID, checked against the test vectors.
2. `scan`: identification and comparison with GSP.
3. `record` on Linux, with the libretro frontend and in-process capture.
4. `pr` and `upload`.
5. The Dolphin read log, then Windows and macOS through the VFS interface.

## Open questions

- Do profiles from the emulator of the collector match the reads of the emulator in the app? This needs a test, for
  example PCSX ReARMed on a PC against the PS1 emulator of an Android app, on the same games.
- Can a read log go into Dolphin, or does GSP keep its own build?
- What is the name of the tool?
