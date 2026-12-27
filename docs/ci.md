# CI for the GSP repository (proposal)

This proposal gives GSP five GitHub Actions workflows. They check the profiles and the code, publish the buckets, and
take in uploads. A working version of each workflow, with its tests, passes actionlint and zizmor. This branch does not
include it. It can come in a pull request after the maintainers agree on the format and the layout below.

## Repository layout

The workflows use these paths at the top of the repository:

| Path | Contents |
|---|---|
| `profiles/` | One JSON file for each layout, in one folder for each platform ([format.md](format.md), [platforms.md](platforms.md)) |
| `schema/` | The JSON schema of a profile |
| `tools/` | A Python package that checks, formats and merges profiles, calculates layout IDs and makes the buckets, with its tests and the test vectors |
| `intake/` | The upload Worker for Cloudflare, its D1 table and its tests ([contributing-options.md](contributing-options.md)) |
| `profilers/` | The programs that record launch profiles on a PC |
| `platforms.json` | The GSP platforms, with their RomM and ES-DE folder names |

## Workflows

| Workflow | When | What it does | Rights |
|---|---|---|---|
| `check.yml` | Each pull request and each push to main | Checks the schema, the rules and the format of each profile. Makes the buckets and lists their sizes in the run summary. Runs the tests of the tools on Python 3.11 to 3.13 with chdman and ffmpeg. Compiles the libretro frontend. Tests the upload Worker | Read only |
| `publish.yml` | A push to main that changes profiles, tools or the schema | Makes the buckets, attests their provenance, and deploys them to GitHub Pages | Pages and attestations |
| `intake.yml` | Each day, or when started manually | Collects uploads from the D1 table of the Worker, merges them by the rules in [contributing-options.md](contributing-options.md), and opens a pull request | Read only for the job. A GitHub App token with contents and pull requests for the pull request |
| `dats.yml` | Each week, or when started manually | Compares the Redump or No-Intro reference of each profile with the current DATs from libretro-database, and does not keep the DATs | Read only |
| `lint.yml` | Each pull request and each push to main | actionlint and zizmor | Read only |

The DAT check must not run before GSP answers the question about the Redump and No-Intro DATs in
[identification.md](identification.md).

## Rules for the workflows

- Each action is pinned to a full commit, with the version in a comment, so that Renovate can update it.
- Python packages are pinned with hashes in a requirements file, and the install uses `--require-hashes`.
- The default token has no rights (`permissions: {}` at the top). Each job asks for the rights that it needs, with a
  comment.
- No workflow uses `pull_request_target`, so code from a fork never runs with secrets. A pull request from a fork gets
  the same checks as a pull request from a branch, with a read-only token.
- Checkout never keeps the token (`persist-credentials: false`).
- The intake job runs in an environment with the name `intake`, which holds the Cloudflare and GitHub App secrets. An
  environment can require a reviewer, or limit the branches that can use it.
- Values from outside (the contents of uploads, IDs) never go into a `run:` block through `${{ }}`. Files or environment
  variables carry them. SQL gets its values as bound parameters.
- The checks that branch protection requires run on each pull request, with no path filter. A required check that does
  not run stays pending and blocks the merge.

The working version passes actionlint 1.7.12 and zizmor 1.33.1 with no findings at the regular level.

## The intake workflow

1. It looks at the intake pull requests of earlier runs. When one was merged or closed, it deletes its uploads from D1.
   While one is open, the run stops, so only one intake pull request is open at a time.
2. It reads the new uploads in pages of 500.
3. It merges them with the tools and checks the result.
4. It opens the pull request with the GitHub App token, and marks the uploads that it used with the number of the pull
   request. It deletes the uploads that it dropped.
5. It deletes each upload older than 30 days. This step runs also when an earlier step failed.

## Tests

The working version has 79 tests for the tools, which take about 9 seconds in total, and 6 tests for the Worker. They
cover these areas:

- Disc images. The tests make small disc images: an ISO 9660 file system, the same data as raw mode 2 CD frames with an
  audio track, and a GD-ROM as a GDI. chdman then makes CHD files from them. The CHD reader must give the same bytes as
  the image, also with audio and FLAC hunks. An ISO packed with `createcd` must give the same data as the ISO, and the
  CUE/BIN, GDI, ISO and CHD copies of one disc must give one layout ID. A CD game kept as a 2,048-byte ISO must get the
  ID of its BIN, and the UDF descriptors must tell a PS2 DVD from a CD. The tests also make Wii discs and Wii U
  archives, with all the parts that identification reads.
- Test vectors. There is one small image for each disc reader: PS1 as ISO and as BIN, PS2, PSP, PS3, Saturn,
  Dreamcast, GameCube, Wii, Xbox, Xbox 360 and Wii U. Each image has the layout ID that it must give. GSP publishes
  them, so that another implementation can check its IDs ([identification.md](identification.md)).
- Profiles: the run encoding, each rule of the checker, the agreement measure, the load IDs, the format, the merge with
  variants and the linear score. The checker must accept each platform in `platforms.json` and no other, and each
  platform must have a folder in `profiles/`.
- Buckets: the index hashes, the size limit and the refused files. Two builds must be the same, byte for byte.
- Intake: the source and agreement rules, uploads that wait, discarded uploads, uploads that read the full image,
  uploads of another size, a new variant next to a PC launch, a layout that fails, and the text that people wrote about
  a game.
- References: a check against a small DAT, also for a layout with more than one entry.
- The command line, as the workflows use it.
- The Worker, with the Node test runner. It must keep only the fields of the format and never the address, and it must
  refuse wrong values. One network must keep one source value for a period, and the daily limit must hold for each
  source.

The profilers need emulators and games, so CI only compiles the frontend. A real run tests them: the results of the
first run are in [results-2026-12-26.md](results-2026-12-26.md). The profilers also have 7 tests of their own. They need
bubblewrap, so they run on the PC that makes profiles. These tests make sure that no copy of the emulator stays after a
run or after the profiler stops, and that settings reach Dolphin after the defaults. They also check the measures that
compare two runs, and the export of profiles.

## Setup in GSP

After the code is in the repository:

1. In Settings, Pages: set the source to "GitHub Actions".
2. For intake, later: make a Cloudflare account that holds only the GSP Worker and its D1 database, because a
   Cloudflare token cannot be limited to one database. Deploy the Worker. Install a GitHub App on the repository. Make
   the `intake` environment, with `CF_API_TOKEN` and `INTAKE_APP_KEY` as secrets and `CF_ACCOUNT_ID`, `D1_DATABASE_ID`
   and `INTAKE_APP_ID` as variables.
3. Set branch protection on main, with `profiles`, `tools`, `worker`, `actionlint` and `zizmor` as required checks. The
   `tools` job passes only when the tests pass on each Python version.
4. Install Renovate, for the pinned actions and Python packages.
