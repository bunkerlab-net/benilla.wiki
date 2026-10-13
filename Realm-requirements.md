# Choose hardware and versions

For a group of two to five friends, start with an x86-64 Linux server with four modern CPU cores, 8 GB of RAM, and 80 GB of SSD space. Start with companion bots only. Add a small world population after you test movement and combat.

## Server sizing estimates

These are starting budgets, not minimum requirements or measured capacities. They include the server and database, but exclude a benilla client on the same machine.

| Intended use | CPU budget | RAM budget | SSD budget |
| --- | --- | --- | --- |
| Two to five players and up to ten companion bots | Two to four modern cores | 4 to 8 GB | 60 to 80 GB |
| Five to ten players and roughly 25 to 100 active bots | Four modern cores | 8 to 16 GB | 80 to 120 GB |
| Roughly 100 to 300 active bots | Four to eight fast cores | 16 GB or more | 100 to 160 GB |
| Several hundred or 1,000 active bots | Benchmark before committing hardware | Start evaluation at 32 GB | Allow room for larger databases and backups |

Bot behavior matters more than a simple player count. Bots spread across continents load more map regions. Pathfinding and crowded combat can cost more CPU than idle characters. Strong per-core performance matters; adding cores does not guarantee proportional capacity.

The Playerbots configuration currently defaults to 1,000 random bots and 200 generated accounts. Change those settings before the first start. The defaults are not a recommendation for a small server. [Inspect the defaults](https://github.com/cmangos/playerbots/blob/e748a4c946ded0985dde69e4e6b19c1403249583/playerbot/aiplayerbot.conf.dist.in).

Leave about 25% RAM free during normal play. If the server starts swapping, or combat delay grows under load, reduce active bots first. Keep map preloading off until measurements justify it. Check both host CPU use and the busiest server thread.

## Build and extraction budget

Compilation needs temporary disk space and more memory than an idle realm. Limit build parallelism on small hosts. Map extraction, especially navigation meshes, can take hours. Keep the original game installation, an extraction working copy, source trees, build directories, and backups in your disk budget.

Use an x86-64 extraction machine for this guide. CMaNGOS contains an ARM extractor restriction, so do not assume that a working ARM client means all server tools work on ARM. Extracted files must match the server tools and client data version. [See the build requirements and extractor condition](https://github.com/cmangos/mangos-classic/blob/8ec338a1704e7dcb1c0213eb7ed58f9231ade40f/CMakeLists.txt).

## Client sizing estimates

benilla is a modern Rust and Bevy application. The 2006 game's original hardware requirements are not a reliable guide for it. The repository does not publish a hardware benchmark that establishes a minimum for this setup.

For each player, budget 8 GB RAM at minimum for initial evaluation, preferably 16 GB, a modern GPU supported by the client's graphics backend, and SSD space for their own game data. Allow another 20 to 40 GB of temporary space if building locally. These estimates do not guarantee a frame rate. Test the player's actual GPU in a city and with a full party before choosing settings.

If you host the realm and play on the same computer, prefer at least 16 GB RAM and reserve CPU and memory for the server. Client rendering and server simulation have different bottlenecks. A slow client does not necessarily mean the server needs more resources.

## Source revisions

The following revisions were inspected for this guide. They are a documentation snapshot, not a certified combination.

| Component | Repository and revision |
| --- | --- |
| Client | [`bunkerlab-net/benilla`, `dd3983a470374944474464f634ea704fc954b2ed`](https://github.com/bunkerlab-net/benilla/commit/dd3983a470374944474464f634ea704fc954b2ed) |
| Server | [`cmangos/mangos-classic`, `8ec338a1704e7dcb1c0213eb7ed58f9231ade40f`](https://github.com/cmangos/mangos-classic/commit/8ec338a1704e7dcb1c0213eb7ed58f9231ade40f) |
| Bots | [`cmangos/playerbots`, `e748a4c946ded0985dde69e4e6b19c1403249583`](https://github.com/cmangos/playerbots/commit/e748a4c946ded0985dde69e4e6b19c1403249583) |
| World database | [`cmangos/classic-db`, `ec4f596146be6467ea93c57397858e329e2db852`](https://github.com/cmangos/classic-db/commit/ec4f596146be6467ea93c57397858e329e2db852) |

Record the revisions you actually build. A later bot module or database can require a later core. Never update one component in a live realm without checking the others.

## Required software

The Linux example uses Ubuntu 24.04 LTS on x86-64, a proposed baseline that has not been built in this documentation run. Install packages from the distribution's official repositories.

The inspected CMaNGOS build requires C++20, CMake 3.16 or later, Boost 1.70 or later, OpenSSL 3 or later, and MySQL-compatible development libraries. Use security-patched packages, not the oldest acceptable versions. MariaDB 10.11 from this baseline is a practical database candidate; validate the import before use. [Read the actual CMake requirements](https://github.com/cmangos/mangos-classic/blob/8ec338a1704e7dcb1c0213eb7ed58f9231ade40f/CMakeLists.txt).

benilla builds on Linux, macOS, and Windows. Use the Rust toolchain declared by its checkout and a C compiler. Linux also needs ALSA and udev development packages and `pkg-config`. Windows needs MSVC build tools. macOS needs Xcode command-line tools. [Read benilla's build prerequisites](https://github.com/bunkerlab-net/benilla/blob/dd3983a470374944474464f634ea704fc954b2ed/README.md).

Next: [Build and configure the server](Realm-installation).
