# GSP profile format, version 1 (proposal)

A profile tells what a game reads, and in which order, for one layout of the game. It contains only positions and
lengths. It contains no game data, no times, and no data about the player, the device or the emulator. This format
starts from the format in RomM-On-Demand issue 6. It changes that format where the work since then showed a need.

## One file for each layout

A layout is one arrangement of the data of a game. For a disc, it is the position of each file. For a cartridge dump,
it is the set of inner files. Two copies with the same layout have each file at the same position. This is true for
ISO, BIN/CUE, CHD, RVZ and all other formats, so one profile fits all the copies. A different region or disc number
has its own layout. A revision has its own layout when its files moved. Two printings with the same files share one.
[identification.md](identification.md) tells how to calculate the layout ID.

The source repository keeps one file for each layout:

```
profiles/<platform>/<layout id>.json
```

Apps do not read this tree. A workflow makes the published copy from it (refer to "What apps download").

## Example

This is a PS1 game. The launch is a real recording from a PC on 2026-12-26. Two runs read the same data, and they
count as one source. The title and the Redump name come from the DAT, which gives the same image size. The load and
the `next` list at the end only show the shape:

```json
{
  "format": 1,
  "layout": "a46b6334be59d10ebc34a00f",
  "game": {
    "platform": "psx",
    "serial": "SLUS-01144",
    "region": "USA",
    "title": "Bugs Bunny & Taz - Time Busters",
    "refs": {"redump": "Bugs Bunny & Taz - Time Busters (USA) (En,Fr,Es)"}
  },
  "parts": [{"kind": "image", "media": "cd", "size": 678069840}],
  "unit": 65536,
  "sequences": [
    {"type":"launch","source":"pc","seen":1,"reads":[[0,0,1],[0,8,1],[0,-9,8],[0,1,5],[0,391,4],[0,1168,5],[0,-1166,7],[0,5,6],[0,1148,8],[0,-35,10],[0,2949,9],[0,-4160,16],[0,17,9],[0,4540,7],[0,-3362,27]]},
    {"type":"load","id":"a3f1b2","source":"play","seen":3,"key":4,"reads":[[0,5120,4],[0,96,12]]}
  ],
  "next": [["launch", "a3f1b2", 3]]
}
```

The launch reads 123 units of 64 KiB (7.7 MiB) in 15 runs. The file of this game in `profiles/` has no title, no
references and no load, and it is 443 bytes.

## Fields

| Field | Required | Meaning |
|---|---|---|
| `format` | yes | `1`. A reader ignores files with a higher number. Fields that come later are optional, and a reader ignores fields that it does not know |
| `layout` | yes | The GSP layout ID, 24 lowercase hex digits. It is also the file name |
| `game.platform` | yes | A GSP platform folder from `platforms.json` (psx, ps2, psp, ps3, saturn, dreamcast, gc, wii, wiiu, switch, n3ds, xbox, xbox360, ...). [platforms.md](platforms.md) gives the reasons for the list |
| `game.serial` | no | The ID that is in the game: the PlayStation serial, the GameCube/Wii game ID, the Saturn or Dreamcast product number, the Xbox title ID, the Switch title ID |
| `game.version`, `game.disc` | no | The version or revision from the header of the game, and the disc number |
| `game.region` | no | The region of this release, from the DAT or from the header |
| `game.title` | no | For people. Matches never use it |
| `game.refs` | no | Names or hashes in No-Intro, Redump or other databases. `redump` and `nointro` hold one name, or a list when one layout is more than one entry. Refer to [identification.md](identification.md) |
| `parts` | yes | The parts that the positions count in. A disc image has one entry. A format with inner files has more (refer to "Parts") |
| `unit` | yes | Bytes in each unit, a power of two from 4,096 to 1,048,576. The default is 65,536 |
| `sequences` | yes | The recorded reads. The launches come first |
| `next` | no | How frequently one sequence came after another (refer to "next") |
| `linear` | no | Only in the published copy: a score that the workflow calculates from `next` |

### Parts

| `kind` | Positions count from | Used for |
|---|---|---|
| `image` | The start of the disc image (refer to the list below) | PS1, PS2, PSP, PS3, Saturn, Dreamcast, Xbox, Xbox 360, GameCube, Wii |
| `file` | The start of one inner file, which `id` (a content hash, for example a Switch NCA ID) or `path` identifies | Switch (the NCAs in an NSP or XCI), 3DS (the partitions of a CIA or CCI), Wii U (the files of a WUA or WUD), PS Vita (the files of a package) |

An image part also has `media`: `cd`, `gd`, `dvd`, `umd`, `bd`, `gc`, `wii`, `xdvd` (Xbox and Xbox 360) or `cart`.
Positions in an image count as follows:

- CD: all the tracks in sequence, in 2,352-byte frames, as one BIN holds them. A CD kept as a 2,048-byte ISO uses the
  same positions. An app adds the 24 bytes of each frame header, or the 16 bytes for mode 1.
- GD-ROM: the track files of the GDI in sequence. Track 3 starts at sector 45,000. A Redump CUE keeps the pregap of
  track 3 in its file, so an app with that copy counts from sector 45,000.
- DVD, UMD and Blu-ray: the 2,048-byte ISO.
- Xbox and Xbox 360: the game partition. A full Redump image has it at 0x18300000, and a trimmed XISO at 0.

A part also has its `size` in bytes. With the size, an app can make sure that its copy is the correct copy before it
downloads data. Trimmed Xbox copies end earlier than full images, so their size is different. For `xdvd`, the profile
keeps the largest size, and an app accepts the profile when its copy holds every read of the profile.

For container formats, inner files are the better address. The same NCA or Wii U file is identical in each dump, but
the container is not. The layout ID covers the base game only. The files of an update or an add-on are more parts of
the same profile, each with its own `id` or `path`. An app uses only the reads of the parts that it has. If a launch
with an update reads other data, that launch becomes a variant (refer to "Variants").

### Sequences and reads

A read is `[part, jump, length]`:

- `part` is the index of the part.
- `jump` is the distance in units from the end of the last read in the same part. It is negative when the game goes
  back. The first read in a part counts its jump from 0.
- `length` is the number of units.

The reads are in the order that the game asked for them. Each unit is in the list only at its first read.

| Field | Meaning |
|---|---|
| `type` | `launch`: from power-on until the game waits for the player. `load`: new data that the game reads later, for example a level or an area |
| `variant` | In a profile with more than one launch: a letter from `a` to `h` that connects each sequence to its launch. Refer to "Variants" |
| `id` | For loads: 6 hex digits, unique in the profile. The ID stays the same after a new merge, so that `next` can use it |
| `source` | `pc` when a profiler made the sequence, `play` when it comes from real sessions, `both` when a merge put both into one sequence |
| `seen` | The number of sources that read this sequence. Two runs on one PC are one source |
| `key` | For loads: the number of units at its start that an app compares to find the load. The default is 4 |

A checker applies these rules:

- The launches come before the loads. A profile has one launch with no variant, or 2 to 8 launches, each with its own
  variant. In a profile with variants, each sequence has the variant of a launch.
- Each read is in its part.
- A launch is 1 GiB or less, and a load is 512 MiB or less.
- A file is 256 KiB of JSON or less. When a merge makes a file larger, it removes the loads with the lowest `seen`.
- No unit occurs two times in one sequence.
- No load ID occurs two times.

The schema refuses fields that it does not list. A time or a device name cannot go into a profile unless the schema
changes first.

### Where a launch ends

The end of a launch is not decided. The libretro profilers record 120 seconds of game time. The Dolphin profiler
records 45 seconds of real time at full speed, which was 168 to 232 seconds of game time at the median. Many CD games
continue to read because they stream music and video: 48 of 120 PS1 games read new data in their last five seconds.
An app follows the launch in order, so the end of a long launch costs little. One proposal is to cut the launch where
the reads stop for a few seconds, and keep the other reads as a load. The launch then matches the time that a player
waits.

The end matters less for the merge. A session that stops early still agrees with a longer launch, because the
agreement counts the share of the shorter launch (refer to "Agreement").

### Agreement

Two launches agree when the longer one holds 95% or more of the units of the shorter one. A launch of less than 16
units agrees only with a launch of the same units.

This measure suits real sessions. A player who starts the game early has read only the first part of the launch. In
the PS1 recordings, a session that stopped at 30 seconds had read a median of 49% of the 120-second launch, and only
32 of 120 games had read 95%. If agreement were the share of all units that two launches have in common, most real
sessions would agree with no launch.

### Loads that follow each other: `next`

`next` lists `[from, to, count]`: after sequence `from` ended, sequence `to` was the next load in `count` sessions.
`from` and `to` are the launch or the `id` of a load. The launch is `launch`, or `launch:<variant>` in a profile with
variants. The list keeps only the order. It never keeps durations. One upload adds 4 or less to each count, so one
session cannot set the score.

The "linear games" idea needs only this field. A game is linear when almost always the same load comes after each
load. For example, the menu of a racing game goes to the track list, and a game with levels goes from level 2 to level
3. The workflow that publishes profiles calculates one `linear` score for each profile from `next`: for each sequence
with a next load, the share of its sessions that went to its most usual next load, weighted by its number of
sessions. Each variant has its own launch name in `next`, so more languages do not lower the score.

When a load is complete and the connection is idle, an app can then get the data of the next load at low priority. It
does this when the share is high, for example 80% over three or more sessions, up to a limit that it sets for cache
space and data. The data is already in the profile as a sequence. `next` adds 22 bytes of JSON for each pair.

Apps do not use `next` for prefetch yet. `next` is in the format so that GSP can collect the data without times. The
GSP maintainers decide when apps can use it.

### Variants: languages and other differences in the launch

Many discs hold more than one language. The game reads the system language, or asks the player, and then reads the
files of that language. On 2026-12-26, a test ran 12 multi-language Wii games in Dolphin, with the system language set
to English, French, German or Spanish. In 8 games, the two runs of each language agreed, and all languages read about
the same amount of data. This table compares those runs with the English runs. "Shared" is the share of all units
that two launches have in common. "Agreement" is the share of the shorter launch that the other launch also read.
"Noise" is the shared share of two runs in the same language.

| Game | Other languages | Launch (MiB) | Shared with English | Agreement with English | Noise | Only in the other language (MiB) | Only in English (MiB) | First difference (MiB into the launch) | Blocks |
|---|---|---|---|---|---|---|---|---|---|
| Another Code R (Europe) | Fr, De | 23.3 | 0.57, 0.56 | 0.73, 0.72 | 1.00 | 6.5, 6.7 | 6.4, 6.5 | 4.2 | 8 |
| Asterix at the Olympic Games (Europe) | Fr, De | 36.7 | 0.86, 0.85 | 0.93, 0.92 | 1.00 | 2.8, 3.1 | 2.8, 2.9 | 5.6 | 2 to 3 |
| Cocoto Kart Racer 2 (Europe) | Fr, De | 59.6 | 0.98, 0.97 | 0.99, 0.99 | 0.99 to 1.00 | 0.7, 0.9 | 0.7, 0.9 | 2.1 | 2 to 3 |
| Disney-Pixar Toy Story 3 (USA) | Fr | 43.6 | 0.84 | 0.92 | 0.98 | 4.0 | 3.5 | 9.2 | 12 |
| Donkey Kong Country Returns (USA) | Fr | 41.8 | 0.97 | 0.99 | 0.97 to 0.98 | 0.5 | 0.6 | 6.6 | 2 |
| Kirby's Return to Dream Land (USA) | Fr, Es | 39.8 | 0.92, 0.91 | 0.96, 0.96 | 0.99 to 1.00 | 1.4, 1.7 | 1.9, 2.1 | 8.8 | 4 to 5 |
| Mario Kart Wii (USA) | Fr, Es | 19.1 | 0.97, 0.95 | 0.99, 0.98 | 1.00 | 0.4, 0.4 | 0.2, 0.4 | 3.2 to 3.3 | 2 to 3 |
| Need for Speed: Hot Pursuit (USA) | Fr, Es | 34.7 | 0.97, 0.97 | 0.99, 0.99 | 0.98 to 0.99 | 0.6, 0.6 | 0.5, 0.5 | 3.9 | 2 |

The results:

- In 6 of the 8 games, the language changes the launch more than the noise does. In Donkey Kong Country Returns and
  Need for Speed: Hot Pursuit, the difference is the same size as the noise. There, the language changes little or
  nothing.
- The change is a swap. The game reads about the same amount of data, but from other positions. The rest of the launch
  stays the same.
- In those 6 games, the data of the language is 1% to 29% of the launch. In 3 of them, it is 4.3% or less.
- The first difference comes after 2.1 to 9.2 MiB of the launch. Before that point, all languages read the same units.
- The reads of the language come in 2 to 12 blocks between shared reads. They are not one block at the end.
- The units that two other languages read in place of English almost never match (overlap 0.01 to 0.13). Each language
  reads its own data, so one read of such a unit identifies the language.
- In 3 games (Another Code R, Asterix, Toy Story 3), two languages agree at 0.72 to 0.93. That is less than 0.95, so
  the merge keeps the languages apart. In the other 5 games, the languages agree at 0.96 to 0.99 and share one launch.
  There, the data of the other language is 4.3% of the launch or less.
- A run in the other language, cut at a quarter of its length, agreed with the English launch at 0.82 to 0.95. In the
  5 games that share one launch, it agreed at 0.93 to 0.95, so some of these short sessions fail the rule although the
  full launches agree. Two such sessions can make a variant that holds only the start of a launch.
- In Asterix, the cut runs agreed with the English launch at 0.95, although the full runs do not. A short session can
  thus join the variant of another language. While that variant has one source, two such sessions can put their
  language units into the start of its launch. More sessions in the language of the variant put its own units back.

The other 4 games give no result. Disaster: Day of Crisis and Ghostbusters read less than 7 MiB, with no difference
between the languages. They probably stopped at a screen before the game reads language data. Everyone Sing and Go
West! A Lucky Luke Adventure did not agree with themselves (shared 0.72 to 0.92). The Spanish runs of Toy Story 3 and
Donkey Kong Country Returns read a different amount of data than the English runs (25.4 and 47.4 MiB, against 43.6
and 41.8 MiB), so they are not in the table. `profilers/compare_runs.py` makes the comparison.

The region stays in the layout, because two regions have different files. The language cannot be in the layout,
because all languages of a release are on the same disc. GSP thus keeps the different launches of a layout in one
profile, as variants:

- A profile with variants has one launch for each variant, 8 at most. Each launch has a `variant` letter, and each
  load has the letter of the launch of its session.
- The first launch is the default launch: the launch with the highest `seen`. Readers that use only the first
  sequence continue to work.
- Variants have no names. GSP finds them from the reads alone. It never asks an app for a setting, and a profile never
  names one. A variant can be a language, an update that reads other data, or another difference.
- Load IDs are unique in the profile, so `next` needs no variant field.

How an app uses variants:

1. It follows the default launch.
2. When the game reads a unit that is in the launch of another variant and not in the current launch, the app changes
   to that variant for the rest of the session. One read is enough, because two languages almost never read the same
   language data.
3. For a load, the app compares the key with the loads of the variant of the session. A load thus needs no longer key.
4. A wrong default costs the language data of the default that the app gets before the change. In the test, the
   English data that another language did not read was 0.2 to 6.5 MiB for each launch. The app gets only part of it
   before the first read of the other language.

How the merge makes variants (`tools/gsp/profile.py`, `combine`):

1. A session goes into the variant whose launch agrees best with its launch (0.95 or more).
2. A session that agrees with no variant waits in the upload store. When a session from a second source agrees with
   it, the two become a new variant. A variant with one source thus never goes into the repository.
3. One source counts one time in each variant and each load, also when it sent many sessions. Its sessions cannot make
   a variant the default.
4. The merged launch keeps each unit that at least half of the sessions read, of the sessions that got that far. A
   session that stopped early thus does not remove the end of a longer launch. A unit that the published launch does
   not have also needs two sources.
5. The loads of a session go into the variant of its launch. A new load needs two sources. A load from one source is
   dropped with its upload. This limit matters little until apps send loads.

This rule also separates a variant from a non-linear game. A variant shows in the launch, before the player makes a
choice. Non-linear play changes the loads after the launch, in one variant, and `next` counts these changes.

In the test, three variants made the JSON of a profile 2.3 to 2.8 times larger, but gzip finds the shared runs. Four
profiles with three languages each were 1.38 times the compressed size of the same four profiles with one language.

### Room for later

These fields are not in version 1. Each one is optional, so version 1 readers continue to work:

- `hot`: units that almost every session reads at some time. An app can keep them in its cache.
- `cold`: large ranges that no session read, for example padding, unused video files and other languages. An app that
  reads ahead in order can skip them.
- `similar`: other layouts of the same game with almost the same files, for example another revision. With the two file
  tables, a tool can move the reads of a profile, file by file, to a layout that has no profile yet.
- Positions for each file of a disc image (part `kind: "file"` with a `path`). One profile can then cover rebuilt or
  trimmed dumps, where files moved but did not change.

## What apps download

Apps never need the full database. From the source tree, the publication workflow makes:

```
v1/index.json                          platforms, how many hex digits each bucket uses, a checksum per bucket
v1/<platform>/<first hex digits>.json.gz   every profile whose layout ID starts with those digits
```

An app calculates the layout ID of the game that starts, and downloads that one bucket. The workflow selects the
number of hex digits for each platform, so that each bucket stays below about 32 KB compressed. Because of this, the
server knows only the few dozen games that a request can be for. It does not know which game it is. Profiles that fail
their checks never go into a bucket.

## Size

The 245 PC launch profiles of 2026-12-26 are 48.7 KB of buckets, and 55.3 KB with the index. At the median, a file in
`profiles/` is 491 bytes for PS1, 473 for Saturn, 588 for PSP, 646 for Wii and 694 for GameCube.

An estimate for all games: one launch order for each of the 89,139 files in the No-Intro and Redump DATs is 42 to 95
MB. The estimate is for a packed binary format, and plain JSON with gzip is 18% to 60% larger. Three platforms are
measured from the recordings of 2026-12-19, at 64 KiB units: GameCube 156 bytes for each game, 3DS 191 and Switch
1,950 (half of that at 256 KiB units). The other seven platform groups are guesses from those three. Switch is about
half of the total. One bucket is a few kilobytes.

## Changes from the version in issue 6

- The layout ID moved from `parts[0].id` to `layout`, and it is the file name.
- `game.id` is now `game.serial`. `game.refs` is new, for No-Intro and Redump.
- Platform names are the ES-DE system names, for example `gc` and not `gamecube` (refer to [platforms.md](platforms.md)).
- Parts have a `kind`, so disc images and inner files (Switch, 3DS, Wii U) use the same format.
- The default unit is 64 KiB, not 128 KiB. All recordings until now use 64 KiB. Switch profiles can use 256 KiB, which
  makes them half the size.
- `next` is new, for loads that follow each other. It has no times. Load IDs have 6 hex digits.
- `variant` is new, for launches that read other data, for example in another language. A profile has one launch for
  each variant. Version 1 is not frozen yet, so the version 1 schema and checker accept variants from the start.
