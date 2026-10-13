# Run a private realm with friends

Use CMaNGOS Classic with the current Playerbots module for a private World of Warcraft 1.12.1 realm with companion bots, an optional bot population, and custom progression rates. Run one server for the group. Each person runs benilla and supplies their own game data.

This is a source-checked setup guide, dated October 13, 2026. The server build, database import, benilla login, and multiplayer session described here have not been run as part of this documentation work. Complete the acceptance checks before inviting everyone. Hardware figures are planning estimates, not benchmark results.

## Follow the setup

1. [Choose hardware and versions](Realm-requirements).
2. [Build and configure the server](Realm-installation).
3. [Enable bots and change game rules](Realm-bots-and-customization).
4. [Connect friends](Realm-friends).
5. [Back up, update, and troubleshoot](Realm-operations).

## Understand the components

benilla is the client. It draws the world, loads the interface, and connects through the original 1.12.1 protocol. It does not host the world or run the bot AI. The server owns combat, loot, characters, and progression.

- `realmd` accepts account logins on TCP port `3724` and returns the realm address.
- `mangosd` runs the world and bot AI on TCP port `8085`.
- MariaDB stores accounts, characters, world content, and logs.
- Each benilla client reads an English 1.12.1 installation, build `5875`.

The server can run on the same computer as a player, but that computer must stay on for everyone to play. A separate Linux host avoids interrupting the group when a player closes their laptop. This setup has a central server and is not peer-to-peer.

## Why this server

The benilla README identifies VMaNGOS as its development server and says other 1.12.1 cores, including CMaNGOS, use the same protocol. That supports trying CMaNGOS. It does not establish that every benilla feature has passed an integration test with this exact server version. [Read benilla's server requirements](https://github.com/bunkerlab-net/benilla/blob/dd3983a470374944474464f634ea704fc954b2ed/README.md).

CMaNGOS provides a current Playerbots module for alternate-character companions and an autonomous world population. Enable `BUILD_PLAYERBOTS`, not `BUILD_DEPRECATED_PLAYERBOT`. Its build files fetch the module from the CMaNGOS organization. [See the module integration](https://github.com/cmangos/mangos-classic/blob/8ec338a1704e7dcb1c0213eb7ed58f9231ade40f/src/CMakeLists.txt) and [Playerbots installation instructions](https://github.com/cmangos/playerbots/blob/e748a4c946ded0985dde69e4e6b19c1403249583/README.md).

VMaNGOS also has PartyBot and BattleBot systems. Do not confuse those with its `RandomBot.Enable` setting. That setting's own comments say random bots have no AI until one is assigned. Raising `RandomBot.MaxBots` alone does not create an autonomous leveling population. This guide uses CMaNGOS because its current module documents both companions and world bots. [Check VMaNGOS bot settings](https://github.com/vmangos/core/blob/development/src/mangosd/mangosd.conf.dist.in).

## Compatibility limits

- Keep Warden disabled. benilla does not implement it. CMaNGOS's current anticheat template enables Warden by default, so you must change `Warden.Enable` to `0`.
- Use Classic server and database repositories. Do not mix in Burning Crusade, Wrath, or modern Classic Era assets.
- Bots can need player guidance for dungeon and raid mechanics. A populated world does not guarantee that a bot group can complete every encounter.
- Server-side XP, loot, and existing-item changes usually need no client patch. New visuals, models, spells, or client data can need matching client assets and separate testing.
- Each participant must supply lawfully obtained game data. Do not commit or distribute MPQs, extracted maps, DBC files, FrameXML, or other Blizzard assets with the server guide or client build. Open-source server and client licenses do not grant rights to those assets.

Sources: [CMaNGOS anticheat template](https://github.com/cmangos/mangos-classic/blob/8ec338a1704e7dcb1c0213eb7ed58f9231ade40f/src/game/Anticheat/module/anticheat.conf.dist.in), [Playerbots capabilities](https://github.com/cmangos/playerbots/blob/e748a4c946ded0985dde69e4e6b19c1403249583/README.md), and [benilla's asset policy](https://github.com/bunkerlab-net/benilla/blob/dd3983a470374944474464f634ea704fc954b2ed/docs/METHOD.md).
