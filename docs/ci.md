# CI for the GSP repository (proposal)

The workflows in `.github/workflows/` are for the layout of the GSP repository, with `profiles/`, `schema/`, `tools/`,
`intake/` and `profilers/` at the top.

| Workflow | When | What it does | Rights |
|---|---|---|---|
| `check.yml` | Each pull request and each push to main | Checks the schema, the rules and the format of each profile. Makes the buckets and lists their sizes in the run summary. Runs the tests of the tools on Python 3.11 to 3.13 with chdman and ffmpeg. Compiles the libretro frontend. Tests the upload Worker | Read only |
| `publish.yml` | A push to main that changes profiles, tools or the schema | Makes the buckets, attests their provenance, and deploys them to GitHub Pages | Pages and attestations |
| `intake.yml` | Each day, or when started manually | Collects uploads from the D1 table of the Worker, merges them by the rules in [contributing-options.md](contributing-options.md), and opens a pull request | Read only for the job. A GitHub App token with contents and pull requests for the pull request |
| `dats.yml` | Each week, or when started manually | Compares the Redump or No-Intro reference of each profile with the current DATs from libretro-database, and does not keep the DATs | Read only |
| `lint.yml` | Each pull request and each push to main | actionlint and zizmor | Read only |

`dats.yml` is written and passes the linters, but it has not run yet. The question in draft 02 about Redump and
No-Intro comes before it runs.

## Rules for the workflows

- Each action is pinned to a full commit, with the version in a comment, so that Renovate can update it.
- Python packages are pinned with hashes in `.github/requirements.txt`, and the install uses `--require-hashes`.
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

The workflows pass actionlint 1.7.12 and zizmor 1.33.1 with no findings at the regular level.

## The intake workflow

1. It looks at the intake pull requests of earlier runs. When one was merged or closed, it deletes its uploads from D1.
   While one is open, the run stops, so only one intake pull request is open at a time.
2. It reads the new uploads in pages of 500.
3. It merges them (`python -m gsp intake`) and checks the result.
4. It opens the pull request with the GitHub App token, and marks the uploads that it used with the number of the pull
   request. It deletes the uploads that it dropped.
5. It deletes each upload older than 30 days. This step runs also when an earlier step failed.

## Tests

`tools/tests/` has 79 tests, about 9 seconds in total. `intake/` has 6 more tests, for the Worker:

- `test_media.py` makes small disc images in the test: an ISO 9660 file system, the same data as raw mode 2 CD frames
  with an audio track, and a GD-ROM as a GDI. chdman then makes CHD files from them. The test makes sure that the CHD
  reader gives the same bytes as the image, with audio and FLAC hunks. It also makes sure that an ISO packed with
  `createcd` gives the same data as the ISO, and that CUE/BIN, GDI, ISO and CHD of one disc give one layout ID. A CD
  game kept as a 2,048-byte ISO gets the ID of its BIN, and the UDF descriptors tell a PS2 DVD from a CD. The tests
  also make Wii discs and Wii U archives, with all the parts that identification reads.
- `test_vectors.py` compares the published test vectors (`tools/tests/vectors/`) with the fixtures and the reference
  code. There is one small image for each disc reader: PS1 as ISO and as BIN, PS2, PSP, PS3, Saturn, Dreamcast, GameCube,
  Wii, Xbox, Xbox 360 and Wii U. Another implementation reads the same images and must give the same IDs.
- `test_profile.py` covers the run encoding, each rule of the checker, the agreement measure, the load IDs, the format,
  the merge with variants and the linear score. It also makes sure that the checker accepts each platform in
  `platforms.json` and no other, and that each platform has a folder in `profiles/`.
- `test_dist.py` makes buckets and checks the index hashes, the size limit and the refused files. It also makes sure
  that two builds are the same, byte for byte.
- `test_intake.py` covers the source and agreement rules, uploads that wait, discarded uploads, uploads that read the
  full image, uploads of another size, a new variant next to a PC launch, a layout that fails, and the text that people
  wrote about a game.
- `test_refs.py` reads a small DAT and checks references against it, also for a layout with more than one entry.
- `test_cli.py` runs `python -m gsp` as the workflows do.
- `intake/worker.test.mjs` (the Node test runner) makes sure that the Worker keeps only the fields of the format and
  never the address, and that it refuses wrong values. It also makes sure that one network keeps one source value for
  a period, and that the daily limit holds for each source.

The profilers need emulators and games, so CI only compiles the frontend. A real run tests them: the results of the
first run are in [results-2026-12-26.md](results-2026-12-26.md). `profilers/tests/` has 7 tests. Three of them run the
sandbox of the Dolphin profiler with a stand-in for Dolphin. They make sure that no copy of the stand-in stays after a
run or after the profiler stops, and that `--config` settings reach Dolphin after the defaults. They need bwrap, so
they run on the machine that makes profiles. Three test the measures of `compare_runs.py`, and one tests the export of
profiles.

## How to install it in GSP

1. Copy these paths to the root of the GSP repository: `.github/`, `schema/`, `tools/`, `intake/`, `profilers/`,
   `profiles/`, `docs/`, `platforms.json` and `CONTRIBUTING.md`. Keep the README and the LICENSE of GSP.
2. In Settings, Pages: set the source to "GitHub Actions".
3. For intake, later: make a Cloudflare account that holds only the GSP Worker and its D1 database, because a
   Cloudflare token cannot be limited to one database. Deploy the Worker in `intake/worker.js`. Install a GitHub App on
   the repository. Make the `intake` environment, with `CF_API_TOKEN` and `INTAKE_APP_KEY` as secrets and
   `CF_ACCOUNT_ID`, `D1_DATABASE_ID` and `INTAKE_APP_ID` as variables.
4. Set branch protection on main, with `profiles`, `tools`, `worker`, `actionlint` and `zizmor` as required checks. The
   `tools` job passes only when the tests pass on each Python version.
5. Install Renovate, for the pinned actions and Python packages.
