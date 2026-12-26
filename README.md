# Game Streaming Profiles (GSP)

Game Streaming Profiles is an open, community-driven project aimed at making games load faster when their data is accessed on demand.

Instead of waiting for a game to request data before downloading it, what if we already knew which data it was likely to need next?

GSP grew out of [RomM-On-Demand](https://github.com/joonboi/RomM-On-Demand) and [ThePrismSystem's](https://github.com/ThePrismSystem) research into game read patterns, caching and predictive prefetching. While streaming games was the original motivation, we want GSP to be useful to other emulators, applications and content sources as well.

## How it would work

Games often read the same data in similar patterns when starting up, entering a new area or loading other content. By recording those patterns, an application could anticipate future reads and prepare the necessary data ahead of time.

The idea is to build a shared database that improves as people play their games. When GSP is enabled in a supporting application, it should be able to retrieve compatible profiles and contribute new or improved read patterns automatically during normal gameplay. Manual submissions should also be possible.

## Identifying games

Reliable content identification is essential. We want every supported game to have a reproducible GSP hash, whether or not it already exists in another preservation database.

We also want to support established identifiers from:

- [No-Intro](https://datomatic.no-intro.org/) for cartridge-based and other covered content.
- [Redump](https://redump.org/) for optical disc-based content.

A game can have a GSP hash alongside a No-Intro or Redump identifier, or a GSP hash alone. The goal is to make GSP independent while maintaining compatibility with these established standards.

The identification specification will need to account for different file formats, compression, regions, revisions, updates, DLC and multi-file games. Matching a game's identity and determining how its read patterns map to a particular file format are related but separate problems.

## What we collect

GSP profiles are intended to contain content identifiers and data access patterns, not the content itself.

The project is not intended to distribute game files, firmware, keys or saves. Contributions should not contain credentials, personal identifiers or other private information. Users should be clearly informed about what is collected and have control over profile sharing.

## Getting started

GSP is still in its early stages. Our first goals are to:

- Agree on an open profile format and content identification specification.
- Convert existing launch recordings into the agreed format and begin building the database.
- Develop tools to generate, validate and contribute profiles.
- Integrate GSP into RomM-On-Demand as an initial implementation.
- Explore predictive prefetching for loading sequences beyond a game's startup.

These are starting points for discussion, not finalized specifications.

If you're interested in game preservation, emulation, caching, or on-demand streaming, we'd love to hear your ideas.

The original discussion that led to GSP can be found in [RomM-On-Demand Issue #6](https://github.com/joonboi/RomM-On-Demand/issues/6).
