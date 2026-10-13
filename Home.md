# benilla private realm guide

Run a friends-only World of Warcraft 1.12.1 realm with benilla clients, CMaNGOS Classic, and Playerbots. The guide covers the server, companion and world bots, custom progression, friend connections, and recovery.

## Set up your game

Players can start with [Get game assets and start benilla](Assets). It explains the required 1.12.1 data, what is currently available, how to check your files, and how to launch on Windows, Linux, or macOS.

## Set up the realm

1. [Read the architecture and compatibility notes](Private-realm).
2. [Choose hardware and versions](Realm-requirements).
3. [Build and configure the server](Realm-installation).
4. [Enable bots and change game rules](Realm-bots-and-customization).
5. [Connect friends](Realm-friends).
6. [Back up, update, and troubleshoot](Realm-operations).

The guide is source-checked as of October 13, 2026. The proposed deployment has not been built or tested end to end. Each page separates upstream behavior from suggested settings and hardware estimates. Supply your own lawfully obtained English 1.12.1 data, build `5875`. No game assets are included.

## Build client archives

Use the [Build player workflow](https://github.com/bunkerlab-net/benilla/actions/workflows/build.yml) to build Linux amd64 and arm64, macOS arm64, and Windows amd64 archives. Follow the [build and download instructions](https://github.com/bunkerlab-net/benilla/blob/master/docs/BUILDS.md).

Check the result for your platform before downloading an artifact. A successful build does not verify graphics, audio, login, or gameplay. If no suitable artifact is available, use the source-build instructions in [Connect friends](Realm-friends).
