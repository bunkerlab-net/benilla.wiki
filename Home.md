# benilla private realm guide

Run a friends-only World of Warcraft 1.12.1 realm with benilla clients, CMaNGOS Classic, and Playerbots. The guide covers the server, companion and world bots, custom progression, friend connections, and recovery.

## Set up the realm

1. [Read the architecture and compatibility notes](Private-realm).
2. [Choose hardware and versions](Realm-requirements).
3. [Build and configure the server](Realm-installation).
4. [Enable bots and change game rules](Realm-bots-and-customization).
5. [Connect friends](Realm-friends).
6. [Back up, update, and troubleshoot](Realm-operations).

The guide is source-checked as of October 13, 2026. The proposed deployment has not been built or tested end to end. Each page separates upstream behavior from suggested settings and hardware estimates. Supply your own lawfully obtained English 1.12.1 data, build `5875`. No game assets are included.

## Build client archives

A manual player-build workflow is proposed in [draft pull request 1](https://github.com/bunkerlab-net/benilla/pull/1). Its [build instructions](https://github.com/bunkerlab-net/benilla/blob/build/manual-player-artifacts/docs/BUILDS.md) describe Linux amd64 and arm64, macOS arm64, and Windows amd64 archives.

The pull request has not been merged, and those native builds have not been run. GitHub's manual workflow control becomes available after the workflow reaches the default branch. Until then, use the source-build instructions in [Connect friends](Realm-friends).

## Publish these pages

See [Publish the wiki](Publish-the-wiki) for browser and Git instructions. The page filenames are the link targets. Keep them unchanged when importing.
