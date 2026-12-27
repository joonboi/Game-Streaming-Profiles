# How GSP identifies games (proposal)

A profile is a list of positions. An app must thus know if its copy of a game keeps the data at the same positions as
the copy that the profile came from. The release decides this: a different region, disc or revision usually moves the
files. The file format does not change the positions, if they count in the uncompressed image. This proposal gives each
layout a GSP layout ID that an app can calculate during the stream. It keeps No-Intro and Redump as references next to
the ID.

## Identity and layout

joonboi's README says: "Matching a game's identity and determining how its read patterns map to a particular file
format are related but separate problems." GSP thus has two IDs:

- The layout ID tells where the data is. It is the key of a profile, and an app calculates it from a few reads. Two
  copies with the same files at the same positions get one layout ID, also when they are two releases. Examples are two
  printings of one release, or a ROM hack that changes the data in its files but does not move them.
- The content ID tells which game it is. It is the SHA-256 of the full uncompressed image, in the coordinates of the
  table in "The image that positions count in". A tool calculates it when it reads the full image: a profiler, RomM
  during a scan, or the script of a contributor. A profile can keep a list of content IDs in `game.refs`, next to the
  Redump and No-Intro names.

Thus every game that GSP supports has a reproducible GSP hash, the content ID. An app that streams does not need it,
because it can find the profile with the layout ID.

## Three kinds of identifiers

| | What it is | Where it comes from | Used for |
|---|---|---|---|
| Layout ID | 24 hex digits, the hash of the position of each file | The file system tables of the image, a few reads | To find the profile; the file name |
| Game | Serial, version, disc number, region, title | The header of the game (SYSTEM.CNF, PARAM.SFO, IP.BIN, the disc header, the XBE or XEX) | Search, statistics, people |
| References | The content ID, and the No-Intro or Redump entry: name and hashes | A hash of the full image, found in the DAT | Identity, links to preservation databases, a check of a dump |

Anyone can reproduce the layout ID from the rules below. It does not depend on a database. Where a game is in their
sets, No-Intro and Redump add names and a check that a dump is a known good dump.

## Why GSP does not use the hash of the file

- A streaming app cannot read a full game to hash it. The layout ID needs only the file system tables. In the survey
  below, this was 2 to 4 MiB of reads at the median for each platform, and 7 MiB at most for PS3.
- Most libraries do not keep files as they are in the DATs. Of the GameCube and 3DS files profiled in December, none had
  an MD5 that is in the DATs, because they are RVZ or decrypted. CHD, RVZ, CSO, NKit and trimmed XISO files all have a
  different hash from the image that they hold.
- Two copies with different hashes can have the same layout. One profile then fits both.

## The image that positions count in

Positions count in the image as the preservation sets define it. A copy that matches Redump or No-Intro is then
already the reference:

| Media | Image | Redump hashes |
|---|---|---|
| CD (PS1, PS2 CD, Saturn, Sega CD, PC Engine CD) | All tracks in sequence in 2,352-byte frames, each with the pregap that its file holds: the contents of one BIN | One for each track. Cut the image at the track lengths |
| GD-ROM (Dreamcast) | The tracks of the GDI in sequence | One for each track |
| DVD, UMD, Blu-ray (PS2, PSP, PS3, Wii, GameCube) | The ISO, 2,048 bytes for each sector | The ISO |
| Xbox, Xbox 360 | The game partition (XDVDFS). A full Redump image has it at 0x18300000, a trimmed XISO at 0 | The full ISO |
| Containers (Switch, 3DS, Wii U, PS Vita) | Each inner file alone: NCA, NCCH partition, file of the title or the package | Not in Redump. No-Intro has some |

A CD game kept as a 2,048-byte ISO uses the positions of its BIN, and it gets the ID of its BIN. A PS1 ISO is always a
CD. A PS2 ISO is a DVD when it has the UDF descriptors (NSR02 or NSR03 in sectors 17 to 31), and a CD when it does not.
On 2026-12-26, all 24 PS2 DVD images of a random sample had them, and their IDs did not change.

The proposed tools read these images from ISO, BIN/CUE, GDI and CHD, and do not unpack them. For a CHD, they decode
only the hunks that they need, and they change positions in the image into positions in the stored file. RVZ needs
more work: its header keeps the game ID uncompressed, but the file table is in compressed groups.

### Dreamcast: GDI and CUE copies differ

A GDI leaves out the 150-frame pregap that comes before some tracks. A CUE/BIN copy holds those frames. On 2026-12-26,
one GD-ROM CHD gave a GDI of 1,186,997,952 bytes and a single BIN of 1,188,056,352 bytes. The difference is 450 frames:
the pregaps before tracks 2, 4 and 20. The ID hashes the track lengths, so the two copies of one disc get two IDs, and
their positions after the first gap differ. Data reads are in track 3, where the difference is 150 frames.

A proposal for the fix: for GD-ROMs, count positions by sector address (2,352 bytes for each sector from sector 0), and
hash the start sector of each track in place of its length. A GDI lists the start sectors. For a Redump CUE, they follow
from the track files: the single-density area starts at sector 0, and the high-density area at sector 45,000 (the CUE
marks it with `REM HIGH-DENSITY AREA`). Both copies then give one ID and the same positions. The 8 Dreamcast profiles
of 2026-12-26 use GDI positions until GSP decides this.

## How to calculate the layout ID

The ID is the SHA-256 of a short text, cut to the first 24 hex digits:

```
gsp-layout/1
platform=psx
media=cd
tracks=data:60868,audio:16362,audio:28022
files:
/SLUS_001.48	24	1892352
/SYSTEM.CNF	23	68
```

The rules for the text:

1. The first line is `gsp-layout/1`. When the method changes, the number goes up, and old IDs and new IDs stay
   separate. The second line is `platform=` with the GSP platform folder. The third line is `media=` with the media of
   the part.
2. For a CD or GD-ROM with more than one track, the next line is `tracks=`, with one `type:frames` entry for each track
   in order, separated by commas. The type is `audio` for audio tracks and `data` for all others, because CUE sheets
   and CHD files use different names for the modes (MODE2/2352 and MODE2_RAW). A copy with one track of 2,048-byte
   sectors (an ISO) has no `tracks=` line.
3. The next line is `files:`. After it comes one line for each file: the path, a tab, the first sector, a tab, and the
   size in bytes.
4. Paths start with `/` and use `/` between folders. ISO 9660 names are decoded as Latin-1, and the version suffix
   (`;1`) is removed. Only the primary volume descriptor is used. Folders do not get a line.
5. The file lines are sorted by the path in upper case.
6. The lines are joined with a line feed (`\n`), with no line feed at the end, and the text is encoded as UTF-8.

Some platforms hash structures in place of the file list. Then each structure is one line in the form
`name=<sha-256>`, followed by a tab, `0`, a tab and `0`:

| Platform | What the ID hashes | Reads needed |
|---|---|---|
| PS1, PS2, PSP, PS3, Saturn, Dreamcast | Each file of the ISO 9660 file system, and for CDs the track list | The volume descriptor and the folders: 2 to 4 MiB at the median in 1 MiB requests |
| Xbox, Xbox 360 | `volume=`: the first 36 bytes of the volume descriptor at sector 32 of the partition (they hold the time when the disc was mastered). `root=`: the root folder. `boot=`: the first 4 KiB of default.xbe or default.xex | Three reads. A read of the full tree needed 993 scattered reads for one Xbox game |
| GameCube | `header=`: the first 0x440 bytes. `fst=`: the file table (FST) | Two reads in an ISO. For RVZ, the groups that hold them |
| Wii | `header=`, and one `partition=` line for each partition, with its position, type and the hash of its TMD. The file table is in the encrypted partition, but the TMD is not encrypted and holds the hash of the contents of the partition | A few reads in an ISO |
| Switch | The NCA IDs, which are already content hashes. The file table of an NSP or XCI is not encrypted, so no keys are necessary | The file table of the container |
| Wii U | The files of the base title by path and size (first sector 0), from the file tree of a WUA. The title ID and version come from the folder names | The last 1 MiB of the archive |
| 3DS | The title ID and version, and the hashes of the contents that the container keeps | Not written yet |
| Cartridges (No-Intro platforms) | The SHA-1 of the ROM without a header. The ROM is small enough to hash in full | The full ROM |

GSP can publish test vectors: a small image for each disc reader, with the layout ID that it must give. Another
implementation, for example the Rust library in [collector.md](collector.md), must give the same IDs for them. Twelve
images are ready, and they can come with the tools.

The serial alone is not sufficient. One serial can cover more than one revision, and the same game in other
languages, each with its own layout. The layout alone is not sufficient for people. Thus profiles have both.

## Regions

The region is a property of the release, so the layout includes it. Two regions of a game get two layout IDs and two
profiles, because their files have different sizes and positions. The profile keeps the region in `game.region`. The
region comes from the DAT when the dump is known. If not, it comes from the header:

- PlayStation: the prefix of the serial.
- GameCube and Wii: the fourth letter of the game ID.
- Saturn and Dreamcast: the area codes.
- Xbox: the region flags.

A profile of another region is frequently close: the same engine and the same order, with files of other sizes. With
the two file tables, a tool can move the reads, file by file, from one layout to the other. This is the `similar` idea
in [format.md](format.md), for later.

The region does not give the profile folder. Each platform has one folder, and [platforms.md](platforms.md) gives the
folder names.

## Updates, add-ons and games with more than one file

joonboi's README says that the specification "will need to account for different file formats, compression, regions,
revisions, updates, DLC and multi-file games". This proposal covers them as follows:

- Updates and add-ons do not change the layout ID, which covers the base game only. Their files are more parts of the
  same profile (`kind: "file"`, with an `id` or a `path`). An app uses the reads of the parts that it has. For Switch,
  the NCAs of an update are parts with their NCA IDs. For Wii U, the files of the update title are parts with their
  paths. A launch with an update that reads other data becomes a variant ([format.md](format.md)).
- Games with more than one disc get one profile for each disc, because each disc has its own layout. It is an open
  question if GSP also needs a link between the discs of one game.
- Games with more than one file in one image (CUE with one BIN for each track, GDI) count in the full image, in the
  order of the tracks.

These formats are not covered yet: NSZ and XCZ (compressed NCAs), PS3 games kept as folders, WBFS, WUX, CSO and ZSO. For
NKit, it is not known yet if the conversion moves files.

## How GSP uses No-Intro and Redump

joonboi suggested their hashes for identification. They fit best as references next to the layout ID, for four
reasons:

1. Coverage. Hacks, translations, homebrew, betas without entries, Switch, Wii U and PSN titles are only partly in the
   sets, or not at all. A GSP that depends on the sets cannot include them.
2. The files that people keep. Most files are compressed or converted, so their file hash is not in the DAT. The image
   that they hold can be in the DAT. A CHD of a DVD keeps the SHA-1 of the ISO in its header, which is the Redump hash,
   and an app can read it in 124 bytes. For CDs and RVZ, an app must read the full image.
3. Terms. I did not find a published license from either project for the distribution of its DATs.
   libretro-database has copies, but GSP must not commit DAT files unless the projects agree. A profile needs only the
   name of the entry and the SHA-1 values of the user's own dump. These are facts about that file.
4. Independence. joonboi wants GSP to work without them, and a layout ID does.

A profile can thus contain `game.refs`: `redump` or `nointro` with the name of the entry, and `sha1` with the track or
ROM hashes. When one layout is more than one entry, for example two printings, `redump` and `nointro` hold a list of
names. A tool adds them when it can hash the full image. A workflow can compare them with the current DATs when it
runs. The DATs do not have to be in the repository.

The references add:

- A name, a region and languages that people agree on, for search and for the website.
- A check that a profile came from a good dump. A profile from a bad dump works for that bad dump, but other people
  must not get it by default.
- Groups. Redump and No-Intro tell which releases are the same game, and this helps for `similar`.

## Results on real libraries

On 2026-12-26, a survey script examined two libraries, one of them over ssh with no copies. It read only the file
system tables, in 1 MiB requests. Each platform counts in the library that has more of its games. "Distinct" counts
different layout IDs. "Redump" counts the files with a CHD header SHA-1 that is in the Redump DAT, and the serials that
are in it.

| Platform | Files | Layout ID | Distinct | Read per game (median, most) | CHD SHA-1 in Redump | Serial in Redump |
|---|---|---|---|---|---|---|
| PS1 | 1,429 CHD | 1,427 | 1,422 | 5 MiB, 66 | 0 of 1,429 (CD) | 1,341 |
| PS2 | 1,427 CHD, 8 BIN | 1,426 | 1,419 | 3 MiB, 5 | 0 of 1,427 (made with createcd) | 1,409 |
| PS3 | 249 ISO | 249 | 249 | 2 MiB, 7 | | 234 |
| PSP | 654 ISO, 23 CHD | 677 | 652 | 2 MiB, 4 | 23 of 23 (createdvd) | 661 |
| Saturn | 249 CHD | 249 | 248 | 2 MiB, 3 | 0 (CD) | 128 |
| Dreamcast | 8 CHD | 8 | 8 | 2.5 MiB, 3 | 0 (GD-ROM) | 5 |
| Xbox | 168 ISO and XISO | 168 | 167 | 4 MiB, 5 | | |
| Xbox 360 | 1 ISO | 1 | 1 | 4 MiB | | |
| Wii U | 54 WUA | 54 | 53 | 1 MiB | | |
| GameCube, Wii | 1,794 RVZ, 1 ISO | 1 | | 1 MiB (serial only) | | |

PS1 needs more than the other platforms because its folders are far apart (refer to the results below). The PS1 median
is 5 MiB in 1 MiB requests.

The results:

- The same game in two formats gets one ID. 22 PSP layouts have more than one copy: 21 games kept as ISO and as CHD,
  and one game kept as two ISOs and a CHD. A trimmed XISO of Knights of the Old Republic and the full Redump image also
  have the same ID. These are most of the PSP and Xbox repeats.
- The one Saturn repeat is two printings of one release, marked "(5S)" and "(6S)" in their names. The files did not
  move, so one profile fits both. A revision gets a new layout only when its files move.
- The 5 PS1 repeats are ROM hacks and fan patches that keep each file at its position: a Symphony of the Night "QoL"
  patch, a Castlevania Chronicles patch, a soundtrack swap for Digimon Rumble Arena, a standalone version of Grand
  Theft Auto: London 1969, and a Lunar patch. For streams, this is correct, because the game reads the same positions.
  The content ID and the references tell the hack from the original.
- The header SHA-1 of a CHD is the Redump hash only for DVD images packed with `createdvd`. PS2 DVDs packed with
  `createcd` (all PS2 DVDs of the second library) and all CD images have a different hash. To find their Redump entry,
  a tool must read the full image or look up the serial.
- Serials find most games in Redump (94 to 98% for PS1, PS2, PS3 and PSP). But one serial can have more than one entry
  (revisions, languages), so a serial is a hint and not a match.
- The folders of PS1 discs are frequently far apart, and each folder then costs a full 1 MiB request. Of 1,427 games,
  321 needed more than 10 MiB and 102 needed more than 20 MiB. With 64 KiB requests, those 102 needed 2.9 MiB at the
  median (16 MiB at most), not 28.5, and got the same IDs.
- Wii U: the one repeat is Devil's Third, kept two times, one time with its update in the archive. The update does not
  change the ID of the base title, so one profile can serve both.
- The PS2 repeats are copies of the same disc with different names (Odin Sphere, Bolt, Rise to Honor and four more).
  The layout ID finds them without a hash of the files.
- Failures: the reader stopped on 2 PS1 CHDs (not examined yet). 1 PS2 CHD keeps its data with CD FLAC, which the reader
  cannot decode yet. 8 PS2 BIN files are not games (shader and patch files in a game folder). RVZ needs a read of its
  compressed groups before it has a layout ID.

## Open questions

- Does the layout ID include each file, or only the structures that give the positions of the files (as for Xbox now)?
  Each file is exact, but needs more reads for large trees. The structures need few reads, but a rebuilt image that
  kept the volume descriptor and moved files gets a wrong match.
- For Wii, is the TMD sufficient? Or must apps decrypt the file table of the partition? For this, they need the common
  key, which emulators have.
- Can GSP keep a copy of the Redump and No-Intro DATs, or only download them for a check? It is a good idea to ask both
  projects.
- For Dreamcast, does GSP count positions by sector address, as proposed above?
