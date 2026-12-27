# Platforms

RomM has 552 platforms. GSP proposes profiles for 23 of them (25 RomM folders) and later profiles for 12 more (13 RomM folders). GSP makes no profiles for the other 514. This page gives the reason for each platform.

A profile helps only when two conditions are true:

1. The emulator reads the game image when the game asks for data. It does not copy the full image into memory before the game starts.
2. The image is large. A full download takes more time than a player wants to wait.

Most cartridge platforms fail the first condition. Most computers fail the second. 3DS and Switch game cards pass both, because Azahar and Eden read the card image when the game asks for data.

## Folder names

This proposal gives each GSP platform one folder in `profiles/`. The folder name is the ES-DE system name. Regional ES-DE folders use the folder of their platform. For example, `megacd` and `megacdjp` use `segacd`. The region of a disc is in its profile. When ES-DE has no system for a platform, the folder is the RomM folder name without hyphens, for example `switch2`. The proposed schema allows only lowercase letters and digits in a folder name.

A file `platforms.json` next to `profiles/` can give the RomM and ES-DE folders of each GSP platform. An app then finds the GSP folder of a game from the RomM platform of the game. A script can write this page and that file from the RomM platform table, and stop when RomM adds a platform that is in no list.

Measured size: The median and the largest game in two libraries, December 2026. A blank means the libraries have no games for it.

## Profiled platforms (23)

| Platform | GSP folder | RomM folders | Other ES-DE folders | Media | Measured size | Work so far |
|---|---|---|---|---|---|---|
| PlayStation | `psx` | `psx` |  | CD, up to 700 MB | 274 MB / 2.3 GB | 120 launch profiles |
| PlayStation 2 | `ps2` | `ps2` |  | DVD, up to 8.5 GB, or CD | 1.1 GB / 7.1 GB | 2 launch profiles. The profiler is slow |
| PlayStation 3 | `ps3` | `ps3` |  | Blu-ray, up to 50 GB | 6.5 GB / 43.9 GB | IDs for 249 games. Launches need RPCS3 with the firmware and the disc keys |
| PlayStation Portable | `psp` | `psp` |  | UMD, up to 1.8 GB | 826 MB / 1.7 GB | 22 launch profiles |
| PlayStation Vita | `psvita` | `psvita` |  | Game card, up to 4 GB |  | Not started. Vita3K installs a package before it plays it, but the RomM build of Vita3K mounts the package from the stream, so it reads the files when the game asks. Positions count in each file of the package |
| Sega Saturn | `saturn` | `saturn` | `saturnjp` | CD, up to 700 MB | 272 MB / 1.4 GB | 39 launch profiles |
| Sega Dreamcast | `dreamcast` | `dc` |  | GD-ROM, about 1 GB | 538 MB / 2.4 GB | 8 launch profiles |
| Sega CD and Mega-CD | `segacd` | `segacd`, `segacd32` | `megacd`, `megacdjp` | CD, up to 700 MB | 14 MB / 14 MB | Not started. Next: the libretro profiler with Genesis Plus GX |
| PC Engine CD and TurboGrafx-CD | `pcenginecd` | `turbografx-cd` | `tg-cd` | CD, up to 700 MB |  | Not started. Next: the libretro profiler with Beetle PCE |
| 3DO | `3do` | `3do` |  | CD, up to 700 MB |  | Not started. Next: the libretro profiler with Opera |
| Neo Geo CD | `neogeocd` | `neo-geo-cd` | `neogeocdjp` | CD, up to 700 MB |  | Not started. Next: the libretro profiler with NeoCD |
| PC-FX | `pcfx` | `pc-fx` |  | CD, up to 700 MB |  | Not started. Next: the libretro profiler with Beetle PC-FX |
| Philips CD-i | `cdimono1` | `philips-cd-i` |  | CD, up to 700 MB |  | Not started. Next: the libretro profiler with SAME CDi |
| Amiga CD32 | `amigacd32` | `amiga-cd32` |  | CD, up to 700 MB |  | Not started. Next: the libretro profiler with PUAE |
| Commodore CDTV | `cdtv` | `commodore-cdtv` |  | CD, up to 700 MB |  | Not started. Next: the libretro profiler with PUAE |
| GameCube | `gc` | `ngc` |  | Mini DVD, 1.4 GB | 880 MB / 1.4 GB | 18 launch profiles in disc positions. 500 older profiles use RVZ file positions |
| Wii | `wii` | `wii` |  | DVD, up to 8.5 GB | 1.1 GB / 6.9 GB | 36 launch profiles |
| Wii U | `wiiu` | `wiiu` |  | Disc, 25 GB | 2.9 GB / 17.4 GB | IDs for 54 WUA games. Launches need Cemu |
| Nintendo Switch | `switch` | `switch` |  | Game card, up to 32 GB. Eden reads it when the game asks | 7.5 GB / 30.9 GB | 41 launch recordings from December, made in Eden on a PC. They are not in the GSP format yet |
| Nintendo Switch 2 | `switch2` | `switch-2` |  | Game card, up to 64 GB | 23.9 GB / 30.5 GB | Not started. Eglantine runs these games. It comes from Eden, which reads the card image when the game asks for data. Not tested with Eglantine yet |
| Nintendo 3DS | `n3ds` | `3ds`, `new-nintendo-3ds` |  | Game card, up to 8 GB. Azahar reads it when the game asks | 273 MB / 3.5 GB | 866 launch recordings from December. They need the 3DS layout ID before they can go into the GSP format |
| Xbox | `xbox` | `xbox` |  | DVD, about 7 GB of game data | 2.1 GB / 6.2 GB | IDs for 168 games. Launches need xemu with an Xbox BIOS |
| Xbox 360 | `xbox360` | `xbox360` |  | DVD, up to 7.8 GB | 7.3 GB / 7.3 GB | IDs only. Launches need an Xbox 360 emulator |

## Later (12)

The format can describe these platforms, but there is no way to record profiles for them yet.

| Platform | Proposed folder | RomM folders | ES-DE folders | Media | Measured size | Why not now |
|---|---|---|---|---|---|---|
| PlayStation 4 | `ps4` | `ps4` | `ps4` | Blu-ray, up to 50 GB, or download |  | No emulator in the RomM apps runs these games |
| PlayStation 5 | `ps5` | `ps5` |  | Ultra HD Blu-ray, up to 100 GB, or download |  | No emulator runs these games |
| Xbox One | `xboxone` | `xboxone` | `xboxone` | Blu-ray, up to 50 GB, or download |  | No emulator runs these games |
| Xbox Series X/S | `seriesxs` | `series-x-s` |  | Ultra HD Blu-ray, up to 100 GB, or download |  | No emulator runs these games |
| Atari Jaguar CD | `atarijaguarcd` | `atari-jaguar-cd` | `atarijaguarcd` | CD, up to 700 MB |  | Few emulators run these games, and no RomM app has one |
| FM Towns | `fmtowns` | `fm-towns` | `fmtowns` | CD, up to 700 MB, or floppy | 0.3 MB / 0.7 MB | Only MAME and Tsugaru run these games, and GSP has no profiler for them |
| Namco System 246 and 256 | `namco2x6` | `namco2x6` |  | DVD or CD |  | These arcade boards are based on the PS2. Emulators for them are new, and GSP has no profiler for them |
| Nuon | `nuon` | `nuon` |  | DVD, up to 8.5 GB | 2 MB / 164 MB | Only one emulator, for Windows, runs these games |
| LaserDisc games | `laserdisc` | `daphne`, `singe` | `laserdisc`, `daphne` | Video files, up to a few GB |  | The game jumps through large video files. GSP has no profiler for Hypseus Singe |
| Amiga CD | `amigacd` | `amiga-cd` |  | CD, up to 700 MB |  | Few games, and the Amiga emulators run them as computer software |
| Namco System 357 and 369 | `namco3xx` | `namco3xx` |  | Hard disk or Blu-ray |  | These arcade boards are based on the PS3. Almost no emulator runs them, and GSP has no PS3 profiler yet |
| DOS | `dos` | `dos` | `dos` | Floppy, hard disk or CD | 18 MB / 720 MB | Most games are a few MB. CD-ROM games are large, but they come zipped together with the rest of the game. Profile the CD images when an app streams them as separate files |

## No profiles

### The emulator loads the full game before it starts (112)

The emulator loads the full game before the first frame. The read order is then the file from start to end, so a profile adds no data. Apps download the file in one piece.

| Platform | RomM folder | ES-DE folder | Measured size | Note |
|---|---|---|---|---|
| 1292 Advanced Programmable Video System | `1292-advanced-programmable-video-system` |  |  |  |
| Advanced Pico Beena | `advanced-pico-beena` |  |  |  |
| AdvanceMAME | `mame-advmame` | `mame-advmame` |  |  |
| Amstrad GX4000 | `amstrad-gx4000` | `gx4000` |  |  |
| APF MP1000/Imagination Machine | `apf` |  | 0.3 MB / 37 MB |  |
| Arcade | `arcade` | `arcade` |  | MAME loads ROM sets in full. A few boards read a hard disk or CD from a CHD when the game asks: GSP can add those later |
| Arcadia 2001 | `arcadia-2001` | `arcadia` | 0.0 MB / 0.0 MB |  |
| Astral 2000 | `astral-2000` |  |  |  |
| Atari 2600 | `atari2600` | `atari2600` | 0.0 MB / 19 MB |  |
| Atari 5200 | `atari5200` | `atari5200` | 0.0 MB / 0.0 MB |  |
| Atari 7800 | `atari7800` | `atari7800` | 0.0 MB / 0.1 MB |  |
| Atari Jaguar | `jaguar` | `atarijaguar` | 1 MB / 12 MB |  |
| Atari Lynx | `lynx` | `atarilynx` | 0.0 MB / 0.4 MB |  |
| Atomiswave | `atomiswave` | `atomiswave` |  |  |
| Bally Astrocade | `astrocade` | `astrocde` | 0.0 MB / 0.0 MB |  |
| Benesse Pocket Challenge V2 | `pocket-challenge-v2` |  |  |  |
| Benesse Pocket Challenge W | `pocket-challenge-w` |  |  |  |
| Casio Loopy | `casio-loopy` |  | 1 MB / 2 MB |  |
| Casio PV-2000 | `casio-pv-2000` |  |  |  |
| ClickStart | `clickstart` |  |  |  |
| ColecoVision | `colecovision` | `colecovision` | 0.0 MB / 0.0 MB |  |
| CreatiVision | `creativision` | `crvision` | 0.0 MB / 0.0 MB |  |
| Ctvboy | `ctvboy` |  |  |  |
| Cybervision | `cybervision` |  |  |  |
| Didj | `didj` |  |  |  |
| Digiblast | `digiblast` |  |  |  |
| Elektor TV Games Computer | `elektor` |  |  |  |
| Entex Adventure Vision | `adventure-vision` |  |  |  |
| Epoch Cassette Vision | `epoch-cassette-vision` |  |  |  |
| Epoch Super Cassette Vision | `epoch-super-cassette-vision` | `scv` | 0.0 MB / 0.1 MB |  |
| Evercade | `evercade` |  |  |  |
| Fairchild Channel F | `fairchild-channel-f` | `channelf` | 0.0 MB / 0.0 MB |  |
| Family Computer | `famicom` | `famicom` |  |  |
| FinalBurn Alpha | `fba` | `fba` |  |  |
| FinalBurn Neo | `fbneo` | `fbneo` | 7 MB / 7 MB |  |
| Gaelco | `gaelco` |  |  |  |
| Gamate | `gamate` | `gamate` | 0.0 MB / 0.3 MB |  |
| Game & Watch | `g-and-w` | `gameandwatch` | 0.0 MB / 0.0 MB |  |
| Game Boy | `gb` | `gb` | 0.1 MB / 3 MB |  |
| Game Boy Advance | `gba` | `gba` | 3 MB / 34 MB |  |
| Game Boy Color | `gbc` | `gbc` | 0.3 MB / 8 MB |  |
| Game Master | `hartung` | `gmaster` | 0.0 MB / 0.0 MB |  |
| Game Pocket Computer | `epoch-game-pocket-computer` |  |  |  |
| Game.com | `game-dot-com` | `gamecom` | 0.4 MB / 0.9 MB |  |
| Gametank | `gametank` |  |  |  |
| Hyper Neo Geo 64 | `hyper-neo-geo-64` |  |  |  |
| Intellivision | `intellivision` | `intellivision` | 0.0 MB / 0.0 MB |  |
| Interton Video 2000 | `interton-video-2000` |  |  |  |
| LeapFrog Explorer | `leapfrog-explorer` |  |  |  |
| Leapster | `leapster` |  | 5 MB / 14 MB |  |
| Leapster Explorer/LeadPad Explorer | `leapster-explorer-slash-leadpad-explorer` |  | 48 MB / 49 MB |  |
| MAME | `mame` | `mame` | 0.0 MB / 2 MB | As for Arcade |
| Mega Duck/Cougar Boy | `mega-duck-slash-cougar-boy` | `megaduck` | 0.0 MB / 0.1 MB |  |
| Microvision | `microvision` |  |  |  |
| NAOMI | `naomi` | `naomi` |  |  |
| NAOMI 2 | `naomi2` | `naomi2` |  |  |
| Neo Geo AES | `neogeoaes` | `neogeo` | 6 MB / 77 MB | The largest sets are about 90 MB, and the emulator loads all of them |
| Neo Geo MVS | `neogeomvs` | `neogeo` | 6 MB / 77 MB | As for Neo Geo AES |
| Neo Geo Pocket | `neo-geo-pocket` | `ngp` | 0.3 MB / 0.9 MB |  |
| Neo Geo Pocket Color | `neo-geo-pocket-color` | `ngpc` | 0.5 MB / 2 MB |  |
| Neo Geo X | `neo-geo-x` |  |  |  |
| Nintendo 64 | `n64` | `n64` | 10 MB / 65 MB | Mupen64Plus loads the full ROM. The largest games are 64 MB |
| Nintendo 64DD | `64dd` | `n64dd` |  | The disk image is 64 MB, and the emulator loads all of it |
| Nintendo DS | `nds` | `nds` | 16 MB / 512 MB | melonDS loads the full ROM. The largest games are 512 MB |
| Nintendo DSi | `nintendo-dsi` |  | 6 MB / 174 MB | As for the DS |
| Nintendo Entertainment System | `nes` | `nes` | 0.1 MB / 29 MB |  |
| Odyssey 2 / Videopac G7000 | `odyssey-2` | `odyssey2` | 0.0 MB / 0.0 MB |  |
| Othello Multivision | `multivision` | `multivision` |  |  |
| Palmtex Super Micro | `palmtex` |  |  |  |
| PC Engine SuperGrafx | `supergrafx` | `supergrafx` | 0.5 MB / 0.6 MB |  |
| PocketStation | `pocketstation` |  |  |  |
| Pokémon mini | `pokemon-mini` | `pokemini` | 0.2 MB / 0.2 MB |  |
| PV-1000 | `casio-pv-1000` | `pv1000` | 0.0 MB / 0.0 MB |  |
| RCA Studio II | `rca-studio-ii` |  | 0.0 MB / 0.0 MB |  |
| Satellaview | `satellaview` | `satellaview` | 0.4 MB / 0.8 MB |  |
| Sega 32X | `sega32` | `sega32x` | 1 MB / 3 MB |  |
| Sega Advanced Pico Beena | `beena` |  |  |  |
| Sega Chihiro | `chihiro` |  |  | The game loads from the GD-ROM into DIMM memory before it starts, as on NAOMI GD-ROM |
| Sega Game Gear | `gamegear` | `gamegear` | 0.1 MB / 0.5 MB |  |
| Sega Master System/Mark III | `sms` | `mastersystem` | 0.1 MB / 4 MB |  |
| Sega Mega Drive/Genesis | `genesis` | `genesis` | 0.5 MB / 10 MB |  |
| Sega Model 2 | `model2` | `model2` |  |  |
| Sega Model 3 | `model3` | `model3` |  |  |
| Sega Naomi GD-ROM | `naomigd` | `naomigd` |  | The real board copies the full GD-ROM into its DIMM memory before the game starts, and the emulator does the same |
| Sega Pico | `sega-pico` |  | 0.5 MB / 3 MB |  |
| Sega SC-3000 | `sc3000` |  |  |  |
| Sega Titan Video | `stv` | `stv` |  |  |
| SG-1000 | `sg1000` | `sg-1000` | 0.0 MB / 0.1 MB |  |
| SHG Black Point | `black-point` |  |  |  |
| Socrates | `socrates` |  |  |  |
| Sufami Turbo | `sufami-turbo` | `sufami` | 0.3 MB / 0.8 MB |  |
| Super A'Can | `super-acan` | `supracan` | 0.9 MB / 2 MB |  |
| Super Famicom | `sfam` | `sfc` |  |  |
| Super Nintendo Entertainment System | `snes` | `snes` | 0.8 MB / 2.5 GB | The emulator loads the full ROM. MSU-1 packs (up to 2.5 GB in these libraries) read their audio files when the game asks. A format with file parts could cover them later |
| Super Vision 8000 | `super-vision-8000` |  |  |  |
| SwanCrystal | `swancrystal` |  |  |  |
| Tele-Spiel ES-2201 | `tele-spiel` |  |  |  |
| Telstar Arcade | `telstar-arcade` |  |  |  |
| Triforce | `triforce` | `triforce` |  | The board copies the GD-ROM into its DIMM memory. Dolphin copies the full disc image into memory in a background thread when the game starts |
| TurboGrafx-16/PC Engine | `tg16` | `pcengine` | 0.2 MB / 2 MB |  |
| V.Smile | `vsmile` | `vsmile` | 4 MB / 8 MB |  |
| VC 4000 | `interton-vc-4000` |  |  |  |
| VC 4000 | `vc-4000` |  |  |  |
| Vectrex | `vectrex` | `vectrex` | 0.0 MB / 0.0 MB |  |
| Versatile | `versatile` |  |  |  |
| VideoBrain | `videobrain` |  |  |  |
| Videopac+ G7400 | `videopac-g7400` |  |  |  |
| Virtual Boy | `virtualboy` | `virtualboy` | 0.3 MB / 7 MB |  |
| Watara/QuickShot Supervision | `supervision` | `supervision` | 0.0 MB / 0.2 MB |  |
| WonderSwan | `wonderswan` | `wonderswan` | 0.1 MB / 11 MB |  |
| WonderSwan Color | `wonderswan-color` | `wonderswancolor` | 0.1 MB / 4 MB |  |
| ZiNc | `zinc` |  |  |  |

### The games are small (184)

The games are on floppy disks, tapes or small cards, or they are small programs. A full game downloads in a few seconds.

| Platform | RomM folder | ES-DE folder | Measured size | Note |
|---|---|---|---|---|
| 8-Bit Productions Commander X16 | `commander-x16` |  |  |  |
| Aamber Pegasus | `pegasus` |  |  |  |
| ABC 80 | `abc-80` |  |  |  |
| Acorn Archimedes | `acorn-archimedes` | `archimedes` | 0.3 MB / 297 MB |  |
| Acorn Electron | `acorn-electron` | `electron` |  |  |
| Alice 32/90 | `alice-3290` |  |  |  |
| Altair 680 | `altair-680` |  |  |  |
| Altair 8800 | `altair-8800` |  |  |  |
| Amiga | `amiga` | `amiga` | 0.6 MB / 16 MB |  |
| Amstrad CPC | `acpc` | `amstradcpc` | 12 MB / 29 MB |  |
| Amstrad PCW | `amstrad-pcw` |  |  |  |
| Apogee BK-01 | `bk-01` |  |  |  |
| Apple I | `apple` |  | 0.7 MB / 6 MB |  |
| Apple II | `appleii` | `apple2` | 0.1 MB / 5 MB |  |
| Apple IIGS | `apple-iigs` | `apple2gs` | 0.8 MB / 0.9 MB |  |
| Apple III | `appleiii` |  |  |  |
| Apple Lisa | `apple-lisa` |  |  |  |
| Arduboy | `arduboy` | `arduboy` | 0.0 MB / 0.1 MB |  |
| Atari 8-bit | `atari8bit` |  |  |  |
| Atari 800 | `atari800` | `atari800` | 0.0 MB / 0.1 MB |  |
| Atari ST/STE | `atari-st` | `atarist` | 0.2 MB / 3 MB |  |
| Atari XEGS | `atari-xegs` | `atarixe` |  |  |
| Atom | `atom` |  | 0.0 MB / 0.0 MB |  |
| BBC Microcomputer System | `bbcmicro` | `bbcmicro` |  |  |
| BGR Computers Excalibur 64 | `excalibur-64` |  |  |  |
| Bit Corporation BIT 90 | `bit-90` |  |  |  |
| Call-A-Computer time-shared mainframe computer system | `call-a-computer` |  |  |  |
| Cambridge Computer Z88 | `z88` |  |  |  |
| Camputers Lynx | `camputers-lynx` |  |  |  |
| Casio CFX-9850 | `casio-cfx-9850` |  |  |  |
| Casio FP-1000 & FP-1100 | `casio-fp-1000` |  |  |  |
| Casio PB-1000 | `casio-pb-1000` |  |  |  |
| Casio Programmable Calculator | `casio-programmable-calculator` |  |  |  |
| CDC Cyber 70 | `cdccyber70` |  |  |  |
| Coleco Adam | `colecoadam` | `adam` |  |  |
| Commodore 128 | `c128` |  |  |  |
| Commodore 16 | `c16` |  |  |  |
| Commodore C64/128/MAX | `c64` | `c64` | 0.1 MB / 1 MB |  |
| Commodore PET | `cpet` |  |  |  |
| Commodore Plus/4 | `c-plus-4` | `plus4` | 0.0 MB / 0.1 MB |  |
| Commodore VIC-20 | `vic-20` | `vic20` | 0.0 MB / 0.0 MB |  |
| Compal 80 | `compal-80` |  |  |  |
| Compucolor I | `compucolor-i` |  |  |  |
| Compucolor II | `compucolor-ii` |  |  |  |
| Compucorp Programmable Calculator | `compucorp-programmable-calculator` |  |  |  |
| COSMAC | `fred-cosmac` |  |  |  |
| CP/M | `cpm` |  |  |  |
| DEC GT40 | `gt40` |  |  |  |
| DICE | `dice` |  |  |  |
| Dragon 32/64 | `dragon-32-slash-64` | `dragon32` |  |  |
| e-Reader / Card-e Reader | `e-reader-slash-card-e-reader` |  |  |  |
| ECD Micromind | `ecd-micromind` |  |  |  |
| EDSAC | `edsac` |  |  |  |
| EG2000 Colour Genie | `colour-genie` |  |  |  |
| Elektronika BK | `bk` |  |  |  |
| Enterprise | `enterprise` |  |  |  |
| Exidy Sorcerer | `exidy-sorcerer` |  |  |  |
| EXL 100 | `exelvision` |  |  |  |
| Family Computer Disk System | `fds` | `fds` | 0.0 MB / 0.2 MB |  |
| Ferranti Nimrod Computer | `nimrod` |  |  |  |
| FM-7 | `fm-7` | `fm7` | 0.1 MB / 15 MB |  |
| Galaksija | `galaksija` |  |  |  |
| GP32 | `gp32` |  | 6 MB / 27 MB |  |
| Heath/Zenith H8/H89 | `heathzenith` |  |  |  |
| Heathkit H11 | `heathkit-h11` |  |  |  |
| Hector HRX | `hrx` |  |  |  |
| Hitachi S1 | `hitachi-s1` |  | 10 MB / 15 MB |  |
| HP 2100 | `hp2100` |  |  |  |
| HP 3000 | `hp3000` |  |  |  |
| HP 9800 | `hp-9800` |  |  |  |
| HP Programmable Calculator | `hp-programmable-calculator` |  |  |  |
| IBM 5100 | `ibm-5100` |  |  |  |
| IBM PCjr | `pc-jr` |  |  |  |
| Ideal-Computer | `ideal-computer` |  |  |  |
| Imlac PDS-1 | `imlac-pds1` |  |  |  |
| Intel 8008 | `intel-8008` |  |  |  |
| Intel 8080 | `intel-8080` |  |  |  |
| Intel 8086 / 8088 | `intel-8086` |  |  |  |
| Interact Model One | `interact-model-one` |  |  |  |
| Jolt | `jolt` |  |  |  |
| Jupiter Ace | `jupiter-ace` |  |  |  |
| KIM-1 | `kim-1` |  |  |  |
| Laser 200 | `laser200` |  |  |  |
| Legacy Computer | `legacy-computer` |  |  |  |
| LowRes NX | `lowresnx` | `lowresnx` |  |  |
| Luxor ABC 800 | `abc-800` |  | 53 MB / 53 MB |  |
| Mainframe | `mainframe` |  |  |  |
| Matsushita/Panasonic JR | `matsushitapanasonic-jr` |  |  |  |
| Mattel Aquarius | `aquarius` |  |  |  |
| Memotech MTX | `memotech-mtx` |  |  |  |
| Memotech MTX512 | `mtx512` |  |  |  |
| Meritum | `meritum` |  |  |  |
| MGT SAM Coupé | `sam-coupe` | `samcoupe` |  |  |
| Microbee | `microbee` |  |  |  |
| Microcomputer | `microcomputer` |  |  |  |
| Microsoft MSX2+ | `msx2plus` |  |  |  |
| Microtan 65 | `microtan-65` |  |  |  |
| MOS Technology 6502 | `mos-technology-6502` |  |  |  |
| Motorola 6800 | `motorola-6800` |  |  |  |
| Motorola 68k | `motorola-68k` |  |  |  |
| MSX | `msx` | `msx` |  |  |
| MSX Turbo R | `msx-turbo` | `msxturbor` |  |  |
| MSX2 | `msx2` | `msx2` | 0.1 MB / 0.6 MB |  |
| Nascom | `nascom` |  |  |  |
| NEC PC-6000 Series | `nec-pc-6000-series` |  |  |  |
| NewBrain | `newbrain` |  |  |  |
| North Star | `northstar` |  |  |  |
| Noval 760 | `noval-760` |  |  |  |
| Ohio Scientific | `ohio-scientific` |  |  |  |
| Orao | `orao` |  |  |  |
| Oric 1 / Atmos | `oric` | `oric` |  |  |
| Oric Atmos | `atmos` | `oric` |  |  |
| P2000T | `p2000t` |  |  |  |
| PC Booter | `pc-booter` | `pc` |  |  |
| PC-6001 | `pc-6001` |  |  |  |
| PC-8000 | `pc-8000` |  |  |  |
| PC-8800 Series | `pc-8800-series` | `pc88` | 112 MB / 112 MB |  |
| PC-9800 Series | `pc-9800-series` | `pc98` | 0.7 MB / 4 MB |  |
| PDP-1 | `pdp1` |  |  |  |
| PDP-10 | `pdp10` |  |  |  |
| PDP-11 | `pdp11` |  |  |  |
| PDP-7 | `pdp-7` |  |  |  |
| PDP-8 | `pdp-8` |  |  |  |
| Philips VG 5000 | `philips-vg-5000` |  |  |  |
| Pico-8 | `pico` | `pico8` |  |  |
| PLATO | `plato` |  |  |  |
| Pokitto | `pokitto` |  |  |  |
| Poly-88 | `poly-88` |  |  |  |
| PSP Minis | `psp-minis` |  |  | Small downloads: a PSP Mini is 100 MB or less |
| Research Machines 380Z | `research-machines-380z` |  |  |  |
| Rx78 | `rx78` |  |  |  |
| SC/MP | `scmp` |  |  |  |
| SDS Sigma 7 | `sdssigma7` |  |  |  |
| Sega Dreamcast VMU | `vmu` |  | 0.0 MB / 0.0 MB |  |
| Segaai | `segaai` |  |  |  |
| Sharp MZ-2200 | `sharp-mz-2200` |  | 2 MB / 4 MB |  |
| Sharp MZ-80B/2000/2500 | `sharp-mz-80b20002500` |  |  |  |
| Sharp MZ-80K/700/800/1500 | `sharp-mz-80k7008001500` |  |  |  |
| Sharp X1 | `x1` | `x1` | 11 MB / 22 MB |  |
| Sharp X68000 | `sharp-x68000` | `x68000` | 45 MB / 45 MB |  |
| Signetics 2650 | `signetics-2650` |  |  |  |
| Sinclair QL | `sinclair-ql` |  |  |  |
| Sinclair ZX81 | `zx81` | `zx81` |  |  |
| SMC-777 | `smc-777` |  |  |  |
| Sol-20 | `sol-20` |  |  |  |
| Sord M5 | `sord-m5` |  |  |  |
| Spectravideo | `spectravideo` | `spectravideo` |  |  |
| SRI-500/1000 | `sri-5001000` |  |  |  |
| SWTPC 6800 | `swtpc-6800` |  |  |  |
| Tatung Einstein | `tatung-einstein` |  |  |  |
| Tektronix 4050 | `tektronix-4050` |  |  |  |
| Terminal | `terminal` |  |  |  |
| Texas Instruments TI-82 | `ti-82` |  |  |  |
| Texas Instruments TI-83 | `ti-83` |  |  |  |
| Texas Instruments TI-99 | `ti-99` | `ti99` | 3 MB / 4 MB |  |
| Thomson MO/TO | `thomson-to` | `moto` |  |  |
| Thomson MO5 | `thomson-mo5` | `moto` |  |  |
| TI Programmable Calculator | `ti-programmable-calculator` |  |  |  |
| TI-99/4A | `ti-994a` | `ti99` | 3 MB / 4 MB |  |
| TIC-80 | `tic-80` | `tic80` |  |  |
| Tiki 100 | `tiki-100` |  |  |  |
| TIM | `tim` |  |  |  |
| Timex Sinclair 2068 | `timex-sinclair-2068` |  |  |  |
| Tomy Tutor | `tomy-tutor` |  |  |  |
| Tomy Tutor / Pyuta / Grandstand Tutor | `tomy-tutor-slash-pyuta-slash-grandstand-tutor` |  |  |  |
| Triton | `triton` |  |  |  |
| TRS-80 | `trs-80` | `trs-80` |  |  |
| TRS-80 Color Computer | `trs-80-color-computer` | `coco` |  |  |
| TRS-80 MC-10 | `trs-80-mc-10` |  |  |  |
| TRS-80 Model 100 | `trs-80-model-100` |  |  |  |
| Tvc | `tvc` |  |  |  |
| Uzebox | `uzebox` | `uzebox` |  |  |
| Vector-06C | `06c` |  |  |  |
| Vircon32 | `vircon32` | `vircon32` |  |  |
| Visual Memory Unit / Visual Memory System | `visual-memory-unit-slash-visual-memory-system` |  |  |  |
| Wang 2200 | `wang2200` |  |  |  |
| WASM-4 | `wasm-4` | `wasm4` |  |  |
| Xerox Alto | `xerox-alto` |  |  |  |
| Zeebo | `zeebo` |  | 9 MB / 60 MB |  |
| Zilog Z80 | `z80` |  |  |  |
| Zilog Z8000 | `zilog-z8000` |  |  |  |
| ZX Spectrum | `zxs` | `zxspectrum` | 0.1 MB / 0.2 MB |  |
| ZX Spectrum Next | `zx-spectrum-next` | `zxnext` |  |  |
| ZX80 | `zx80` |  |  |  |

### A native program runs the games (154)

The games are apps or folders of files. A native program or a game engine runs them. No emulator reads a disc or card image.

| Platform | RomM folder | ES-DE folder | Measured size | Note |
|---|---|---|---|---|
| Abuse | `abuse` |  |  |  |
| Amazon Fire TV | `amazon-fire-tv` |  |  |  |
| Android | `android` | `android` |  |  |
| Atari VCS | `atari-vcs` |  |  |  |
| Bada | `bada` |  |  |  |
| Bennugd | `bennugd` |  |  |  |
| BeOS | `beos` |  |  |  |
| BlackBerry OS | `blackberry` |  |  |  |
| BREW | `brew` |  |  |  |
| Browser (Flash/HTML5) | `browser` | `flash` |  |  |
| Bstone | `bstone` |  |  |  |
| Bsyndrome | `bsyndrome` |  |  |  |
| Bubble | `bubble` |  |  |  |
| Cannonball | `cannonball` |  |  |  |
| Catacomb | `catacomb` |  |  |  |
| Cavestory | `cavestory` |  |  |  |
| Cdogs | `cdogs` |  |  |  |
| Cgenius | `cgenius` |  |  |  |
| Corsixth | `corsixth` |  |  |  |
| Danger OS | `danger-os` |  |  |  |
| Daydream | `daydream` |  |  |  |
| Devilutionx | `devilutionx` |  |  |  |
| Dinothawr | `dinothawr` |  |  |  |
| DoJa | `doja` |  |  |  |
| Doom | `doom` | `doom` |  |  |
| Doom3 | `doom3` |  |  |  |
| Dxx Rebirth | `dxx-rebirth` |  |  |  |
| EasyRPG | `rpg-maker` | `easyrpg` | 274 MB / 1.2 GB |  |
| Ecwolf | `ecwolf` |  |  |  |
| Eduke32 | `eduke32` |  |  |  |
| Etlegacy | `etlegacy` |  |  |  |
| ExEn | `exen` |  |  |  |
| Fallout1 Ce | `fallout1-ce` |  |  |  |
| Fallout2 Ce | `fallout2-ce` |  |  |  |
| Feature phone | `mobile-custom` |  |  |  |
| Freebox | `freebox` |  |  |  |
| Fury | `fury` |  |  |  |
| Future Pinball | `fpinball` | `fpinball` |  |  |
| GameStick | `gamestick` |  |  |  |
| Gear VR | `gear-vr` |  |  |  |
| Gemrb | `gemrb` |  |  |  |
| Gizmondo | `gizmondo` |  | 26 MB / 108 MB |  |
| Glulx | `glulx` |  |  |  |
| GNEX | `gnex` |  |  |  |
| GP2X | `gp2x` |  | 234 MB / 234 MB |  |
| GP2X Wiz | `gp2x-wiz` |  |  |  |
| GVM | `gvm` |  |  |  |
| Halflife | `halflife` |  |  |  |
| Hcl | `hcl` |  |  |  |
| Hugo | `hugo` |  |  |  |
| Hurrican | `hurrican` |  |  |  |
| iiRcade | `iircade` |  |  |  |
| Ikemen | `ikemen` |  |  |  |
| iOS | `ios` |  |  |  |
| iPad | `ipad` |  |  |  |
| iPod Classic | `ipod-classic` |  |  |  |
| J2ME | `j2me` | `j2me` | 0.2 MB / 2 MB |  |
| Jazz2 | `jazz2` |  |  |  |
| Jkdf2 | `jkdf2` |  |  |  |
| Jknight | `jknight` |  |  |  |
| KaiOS | `kaios` |  |  |  |
| Kindle Classic | `kindle` |  |  |  |
| Legacy Mobile Device | `mobile` |  |  |  |
| Linux | `linux` |  |  |  |
| Love | `love` |  |  |  |
| Lutro | `lutro` | `lutro` |  |  |
| Mac | `mac` | `macintosh` | 6 MB / 723 MB |  |
| Maemo | `maemo` |  |  |  |
| MeeGo | `meego` |  |  |  |
| Meta Quest 2 | `meta-quest-2` |  |  |  |
| Meta Quest 3 | `meta-quest-3` |  |  |  |
| Mohaa | `mohaa` |  |  |  |
| Mophun | `mophun` |  |  |  |
| Mrboom | `mrboom` |  |  |  |
| MRE | `mre` |  |  |  |
| MUGEN | `mugen` | `mugen` |  |  |
| N-Gage | `ngage` | `ngage` | 20 MB / 20 MB |  |
| N-Gage (service) | `ngage2` |  |  |  |
| Newton | `newton` |  |  |  |
| Oculus Go | `oculus-go` |  |  |  |
| Oculus Quest | `oculus-quest` |  |  |  |
| Oculus Rift | `oculus-rift` |  |  |  |
| Oculus VR | `oculus-vr` |  |  |  |
| Odcommander | `odcommander` |  |  |  |
| OpenBOR | `openbor` | `openbor` |  |  |
| Openjazz | `openjazz` |  |  |  |
| Openlara | `openlara` |  |  |  |
| OS/2 | `os2` |  |  |  |
| Ouya | `ouya` |  |  |  |
| Palm OS | `palm-os` | `palm` | 0.1 MB / 27 MB |  |
| Pandora | `pandora` |  |  |  |
| PC Win3.xx | `win3x` | `windows3x` | 214 MB / 1.2 GB | As for Windows |
| PC Win9X | `win9x` | `windows9x` |  | As for Windows |
| Pebble | `pebble` |  |  |  |
| Pinball | `pinball` |  |  |  |
| Pinballfx | `pinballfx` |  |  |  |
| Pinballfx2 | `pinballfx2` |  |  |  |
| Pinballfx3 | `pinballfx3` |  |  |  |
| Pinballm | `pinballm` |  |  |  |
| Playdate | `playdate` |  |  |  |
| Ports | `ports` | `ports` |  |  |
| Powerbomberman | `powerbomberman` |  |  |  |
| Pygame | `pygame` |  |  |  |
| Pyxel | `pyxel` |  |  |  |
| Quake | `quake` | `quake` |  |  |
| Quake2 | `quake2` |  |  |  |
| Quake3 | `quake3` |  |  |  |
| Raze | `raze` |  |  |  |
| Reminiscence | `reminiscence` |  |  |  |
| Roku | `roku` |  |  |  |
| Rott | `rott` |  |  |  |
| Rtcw | `rtcw` |  |  |  |
| ScummVM | `scummvm` | `scummvm` |  |  |
| Sdlpop | `sdlpop` |  |  |  |
| Sega Lindbergh | `lindbergh` |  |  |  |
| Sharp Zaurus | `sharp-zaurus` |  |  |  |
| SK-VM | `sk-vm` |  |  |  |
| Solarus | `solarus` | `solarus` |  |  |
| Sonic Mania | `sonic-mania` |  |  |  |
| Sonic3 Air | `sonic3-air` |  |  |  |
| Sonicretro | `sonicretro` |  |  |  |
| Sony PlayStation Mobile | `playstation-mobile` |  |  |  |
| Steam | `steam` | `steam` |  |  |
| SteamVR | `steam-vr` |  |  |  |
| Superbroswar | `superbroswar` |  |  |  |
| Symbian | `symbian` | `symbian` | 0.3 MB / 3 MB |  |
| TADS | `tads` |  |  |  |
| Tapwave Zodiac | `zod` |  |  |  |
| TeknoParrot | `teknoparrot` | `pcarcade` |  |  |
| Theforceengine | `theforceengine` |  |  |  |
| Thextech | `thextech` |  |  |  |
| Tizen | `tizen` |  |  |  |
| Traider | `traider` |  |  |  |
| tvOS | `tvos` |  |  |  |
| Type X | `type-x` | `type-x` |  |  |
| Type X 55 | `taito-x-55` |  |  |  |
| Tyrian | `tyrian` |  |  |  |
| Uqm | `uqm` |  |  |  |
| visionOS | `visionos` |  |  |  |
| Visual Pinball | `visual-pinball` | `vpinball` |  |  |
| watchOS | `watchos` |  |  |  |
| webOS | `webos` |  |  |  |
| Windows | `win` | `windows` | 418 MB / 42.7 GB | The games are folders, often large, that run natively or in Winlator. A profile would need a file-level format and a new profiler |
| Windows Apps | `windows-apps` |  |  |  |
| Windows Mixed Reality | `windows-mixed-reality` |  |  |  |
| Windows Mobile | `windows-mobile` |  | 0.5 MB / 57 MB |  |
| Windows Phone | `winphone` |  |  |  |
| WIPI | `wipi` |  |  |  |
| Xrick | `xrick` |  |  |  |
| Z-Machine | `z-machine` | `zmachine` |  |  |
| Zaccariapinball | `zaccariapinball` |  |  |  |
| Zelda Classic | `zelda-classic` |  |  |  |
| Zodiac | `zodiac` |  |  |  |
| Zune | `zune` |  |  |  |

### A cloud service runs the games (11)

The game runs on a server. No game file comes to the device.

| Platform | RomM folder | ES-DE folder | Measured size | Note |
|---|---|---|---|---|
| AirConsole | `airconsole` |  |  |  |
| Antstream | `antstream` |  |  |  |
| Blacknut | `blacknut` |  |  |  |
| G-cluster | `g-cluster` |  |  |  |
| Gloud | `gloud` |  |  |  |
| Google Stadia | `stadia` |  |  |  |
| Luna | `luna` |  |  |  |
| OnLive Game System | `onlive-game-system` |  |  |  |
| PlayStation Now | `playstation-now` |  |  |  |
| Plex Arcade | `plex-arcade` |  |  |  |
| Xbox Cloud Gaming | `xboxcloudgaming` |  |  |  |

### No games to stream (53)

No emulator runs the games, or the platform has no released games, or it is not a game platform.

| Platform | RomM folder | ES-DE folder | Measured size | Note |
|---|---|---|---|---|
| Action Max | `action-max` |  |  |  |
| Amazon Alexa | `amazon-alexa` |  |  |  |
| Analogue electronics | `analogueelectronics` |  |  |  |
| Apple Pippin | `apple-pippin` |  |  |  |
| Apple Pippin | `pippin` |  |  |  |
| AY-3-8500 | `ay-3-8500` |  |  |  |
| AY-3-8603 | `ay-3-8603` |  |  |  |
| AY-3-8605 | `ay-3-8605` |  |  |  |
| AY-3-8606 | `ay-3-8606` |  |  |  |
| AY-3-8607 | `ay-3-8607` |  |  |  |
| AY-3-8610 | `ay-3-8610` |  |  |  |
| AY-3-8710 | `ay-3-8710` |  |  |  |
| AY-3-8760 | `ay-3-8760` |  |  |  |
| Blu-ray Player | `blu-ray-player` |  |  |  |
| Champion 2711 | `champion-2711` |  |  |  |
| Dedicated console | `dedicated-console` |  |  |  |
| Dedicated handheld | `dedicated-handheld` |  |  |  |
| Donner Model 30 | `donner30` |  |  |  |
| DVD Player | `dvd-player` |  |  |  |
| Game Wave | `game-wave` |  |  |  |
| GIMINI | `gimini` |  |  |  |
| Gong | `gong` |  |  |  |
| Handheld Electronic LCD | `handheld-electronic-lcd` | `lcdgames` |  |  |
| HD DVD Player | `hd-dvd-player` |  |  |  |
| HyperScan | `hyperscan` |  |  |  |
| Intellivision Amico | `intellivision-amico` |  |  | Never released |
| Karaoke | `karaoke` |  |  |  |
| LaserActive | `laseractive` |  |  |  |
| LeapTV | `leaptv` |  |  |  |
| Magnavox Odyssey | `odyssey` |  |  |  |
| OOParts | `ooparts` |  |  |  |
| Panasonic Jungle | `panasonic-jungle` |  |  | Never released |
| Panasonic M2 | `panasonic-m2` |  |  |  |
| PC-50X Family | `pc-50x-family` |  |  |  |
| Photo CD | `photocd` |  |  |  |
| Playdia | `playdia` |  |  |  |
| PlayStation VR | `psvr` |  |  |  |
| PlayStation VR2 | `psvr2` |  |  |  |
| Plug & Play | `plug-and-play` |  |  |  |
| Polymega | `polymega` |  |  | It plays the discs of other platforms. Their profiles apply |
| R-Zone | `r-zone` |  |  |  |
| SD-200/270/290 | `sd-200270290` |  |  |  |
| Sega Hikaru | `hikaru` |  |  |  |
| Super NES CD-ROM System | `super-nes-cd-rom-system` |  |  | Never released |
| Sure Shot HD | `sure-shot-hd` |  |  |  |
| Terebikko / See 'n Say Video Phone | `terebikko-slash-see-n-say-video-phone` |  |  |  |
| Tomahawk F1 | `tomahawk-f1` |  |  |  |
| V.Flash | `vflash` |  |  |  |
| Vgmplay | `vgmplay` |  |  |  |
| Virtual Console | `vc` |  |  | A store of games for other platforms |
| VIS | `tandy-vis` |  |  |  |
| VIS | `vis` |  |  |  |
| XaviXPORT | `xavixport` |  |  |  |

## Folder structure

The proposal is to start the GSP repository with an empty folder for each profiled platform:

```
profiles/
  3do/
  amigacd32/
  cdimono1/
  cdtv/
  dreamcast/
  gc/
  n3ds/
  neogeocd/
  pcenginecd/
  pcfx/
  ps2/
  ps3/
  psp/
  psvita/
  psx/
  saturn/
  segacd/
  switch/
  switch2/
  wii/
  wiiu/
  xbox/
  xbox360/
```

A folder for a later platform comes with its first profiles. The published buckets use the same names: `v1/<folder>/`.
