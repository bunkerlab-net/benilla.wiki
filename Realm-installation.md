# Build and configure the server

Use a fresh Linux installation or a dedicated account. This procedure creates a new realm. Do not use the full database installation option on an existing realm with characters you want to keep.

The commands are a source-derived recipe, not an executed deployment. Substitute your own paths and secrets where instructed. Run the server as a regular user. Use administrator privileges only for package installation and database administration.

## 1. Install dependencies

On the proposed Ubuntu 24.04 x86-64 baseline:

```sh
sudo apt update
sudo apt install build-essential cmake git pkg-config \
  libboost-all-dev libssl-dev zlib1g-dev libbz2-dev \
  libmariadb-dev libmariadb-dev-compat mariadb-server mariadb-client \
  autoconf automake libtool
```

Confirm that MariaDB is running and bound to localhost. Do not expose its port to players. Use the distribution's supported database administration procedure. The database installer can use an administrator account, but the game server must use its own limited account.

The upstream installation guide includes package lists for several systems. Some examples target older distributions. Resolve package names against your distribution and the [current CMake requirements](https://github.com/cmangos/mangos-classic/blob/8ec338a1704e7dcb1c0213eb7ed58f9231ade40f/CMakeLists.txt), rather than copying an old compiler or OpenSSL version. [Upstream installation guide](https://github.com/cmangos/issues/wiki/Installation-Instructions).

## 2. Get the source

```sh
mkdir -p "$HOME/realm/src" "$HOME/realm/run/data" "$HOME/realm/run/logs"
cd "$HOME/realm/src"
git clone https://github.com/cmangos/mangos-classic.git
git clone https://github.com/cmangos/classic-db.git
git clone https://github.com/cmangos/playerbots.git

git -C mangos-classic checkout 8ec338a1704e7dcb1c0213eb7ed58f9231ade40f
git -C classic-db checkout ec4f596146be6467ea93c57397858e329e2db852
git -C playerbots checkout e748a4c946ded0985dde69e4e6b19c1403249583
```

These pins make the documentation's inputs explicit. They still need a build and gameplay test. Keep any fixes on your own branch and record the resulting revision.

## 3. Build the core and bots

The core normally fetches the bot repository's `master` branch during configuration. Supply the pinned local checkout so a later configuration cannot silently select a new bot version. The database installer expects the module at `src/modules/PlayerBots`, so put the pinned checkout there first.

```sh
mkdir -p "$HOME/realm/src/mangos-classic/src/modules"
mv "$HOME/realm/src/playerbots" \
  "$HOME/realm/src/mangos-classic/src/modules/PlayerBots"

cmake -S "$HOME/realm/src/mangos-classic" -B "$HOME/realm/build" \
  -DCMAKE_BUILD_TYPE=Release \
  -DCMAKE_INSTALL_PREFIX="$HOME/realm/run" \
  -DBUILD_EXTRACTORS=ON \
  -DBUILD_PLAYERBOTS=ON \
  -DBUILD_DEPRECATED_PLAYERBOT=OFF \
  -DFETCHCONTENT_SOURCE_DIR_PLAYERBOTS="$HOME/realm/src/mangos-classic/src/modules/PlayerBots"

cmake --build "$HOME/realm/build" --parallel 2
cmake --install "$HOME/realm/build"
```

Increase parallelism only if the build host has enough RAM. Confirm that the configure output enables Playerbots and that installation produces `mangosd`, `realmd`, extraction tools, and `aiplayerbot.conf.dist`. If a current CMake version rejects the upstream FetchContent call, use a supported CMake version or an upstream fix. Do not bypass a failed configuration.

Sources: [core module fetch](https://github.com/cmangos/mangos-classic/blob/8ec338a1704e7dcb1c0213eb7ed58f9231ade40f/src/CMakeLists.txt), [build options](https://github.com/cmangos/mangos-classic/blob/8ec338a1704e7dcb1c0213eb7ed58f9231ade40f/cmake/options.cmake), and [bot configuration installation](https://github.com/cmangos/playerbots/blob/e748a4c946ded0985dde69e4e6b19c1403249583/CMakeLists.txt).

## 4. Extract your own game data

1. Make a private working copy of your lawfully obtained English WoW 1.12.1 installation, build `5875`. Keep the original unchanged.
2. Copy the installed extraction tools from `~/realm/run/bin/tools` into that working copy's root, beside its `Data` directory.
3. Run `bash ./ExtractResources.sh` from the working copy. Select maps, DBC data, collision maps, and navigation meshes. Generate `mmaps` for usable bot pathfinding.
4. Copy the resulting `dbc`, `maps`, `vmaps`, and `mmaps` directories into `~/realm/run/data`. Keep any additional generated data the tool or server requires, such as `Cameras` or `CreatureModels`.
5. Check the extraction log for errors. Do not mix output from another expansion or an unrelated server build.

The `Data` directory name is case-sensitive on Linux. Run the compiled tools on the operating system they were built for. Allow the extraction to finish before starting the realm. Do not upload the working installation or extracted output to GitHub. [Upstream extraction procedure](https://github.com/cmangos/issues/wiki/Installation-Instructions#extract-files-from-the-client).

## 5. Create the databases

```sh
cd "$HOME/realm/src/classic-db"
umask 077
bash ./InstallFullDB.sh
```

On first use, the script creates `InstallFullDB.config`. Exit and restrict its permissions before adding a password:

```sh
chmod 600 "$HOME/realm/src/classic-db/InstallFullDB.config"
```

Keep `umask 077` in the shell when running the installer again, because it can rewrite the configuration. Edit the generated configuration file. Set:

- `CORE_PATH` to the absolute path of `~/realm/src/mangos-classic`.
- `MYSQL_HOST` to `localhost`.
- `MYSQL_USERNAME` to a dedicated realm database account.
- `MYSQL_PASSWORD` to a unique password. Do not retain `mangos`.
- `MYSQL_USERIP` to `localhost`.
- `PLAYERBOTS_DB` to `YES`.

Keep the default database names unless you have a reason to change them: `classicmangos`, `classiccharacters`, `classicrealmd`, and `classiclogs`. The Playerbots installer adds its required tables and data to the relevant databases; its menu label does not mean you should invent a fifth connection string.

On a default Ubuntu installation, MariaDB root commonly uses Unix-socket authentication. Keep that authentication unchanged. Create a temporary installer account through the local administrator connection:

```sh
sudo env MYSQL_HISTFILE=/dev/null mariadb
```

In that SQL session, replace `TEMPORARY_INSTALLER_PASSWORD` with a unique random password. Use a password without a single quote or backslash for this SQL example. Do not reuse the runtime database password.

```sql
CREATE USER 'realm_installer'@'localhost'
  IDENTIFIED BY 'TEMPORARY_INSTALLER_PASSWORD';
GRANT CREATE USER ON *.* TO 'realm_installer'@'localhost';
GRANT ALL PRIVILEGES ON classicmangos.*
  TO 'realm_installer'@'localhost' WITH GRANT OPTION;
GRANT ALL PRIVILEGES ON classiccharacters.*
  TO 'realm_installer'@'localhost' WITH GRANT OPTION;
GRANT ALL PRIVILEGES ON classicrealmd.*
  TO 'realm_installer'@'localhost' WITH GRANT OPTION;
GRANT ALL PRIVILEGES ON classiclogs.*
  TO 'realm_installer'@'localhost' WITH GRANT OPTION;
EXIT;
```

These grants cover the four named databases and let the installer create the runtime account. `CREATE USER` is a global privilege, so remove this temporary account as soon as installation finishes. If you changed the database names, change the grants too. Do not use this temporary account in the server configuration.

Run `bash ./InstallFullDB.sh` again as your regular Linux user. In its settings menu, choose the option to set root access. Despite the prompt's wording, enter `realm_installer` as the administrator username and its temporary password. Keep the normal connection settings pointed at your runtime account.

Select **Full installation**, followed by the full default installation option. Read the deletion warning. Continue only on the fresh databases prepared for this realm. Running the script as your regular Linux user keeps its generated files owned by that user.

After installation, or if you abandon a failed attempt, remove the temporary account:

```sh
sudo env MYSQL_HISTFILE=/dev/null mariadb
```

```sql
DROP USER 'realm_installer'@'localhost';
EXIT;
```

The installer invokes the supplied administrator username rather than requiring an account literally named `root`. This privilege recipe follows its inspected create-user, grant, and database-creation statements. It has not been executed in this documentation run.

Check that the import, core updates, and bot SQL complete without errors. The script imports the Classic bot SQL from the module directory. Do not import TBC or Wrath SQL. Restrict the runtime account to this realm's databases and localhost. Keep schema-changing privileges only where the update procedure requires them.

Protect the configuration file:

```sh
chmod 600 "$HOME/realm/src/classic-db/InstallFullDB.config"
```

The exact current installer behavior is in [InstallFullDB.sh](https://github.com/cmangos/classic-db/blob/ec4f596146be6467ea93c57397858e329e2db852/InstallFullDB.sh). Its full-install path is destructive. Use its update path for later upgrades.

## 6. Configure the daemons

```sh
cd "$HOME/realm/run/etc"
cp mangosd.conf.dist mangosd.conf
cp realmd.conf.dist realmd.conf
cp anticheat.conf.dist anticheat.conf
cp aiplayerbot.conf.dist aiplayerbot.conf
chmod 600 ./*.conf
```

Edit the existing keys. Do not paste a second copy of a key at the end of the file. Retain the generated `ConfVersion` values.

In `mangosd.conf`, use absolute paths and the database account you created:

```ini
RealmID = 1
DataDir = "/home/YOUR_USER/realm/run/data"
LogsDir = "/home/YOUR_USER/realm/run/logs"
LoginDatabaseInfo = "localhost;3306;realmuser;YOUR_DB_PASSWORD;classicrealmd"
WorldDatabaseInfo = "localhost;3306;realmuser;YOUR_DB_PASSWORD;classicmangos"
CharacterDatabaseInfo = "localhost;3306;realmuser;YOUR_DB_PASSWORD;classiccharacters"
LogsDatabaseInfo = "localhost;3306;realmuser;YOUR_DB_PASSWORD;classiclogs"
WorldServerPort = 8085
BindIP = "127.0.0.1"
mmap.enabled = 1
mmap.preload = 0
Ra.Enable = 0
SOAP.Enabled = 0
```

Replace `YOUR_USER`, `realmuser`, and `YOUR_DB_PASSWORD`. Use `localhost` for these database connections to match the runtime account's `localhost` host on Linux. Do not substitute `127.0.0.1`, which uses TCP and does not match that socket-only account. The semicolons delimit connection fields. Use a database password compatible with that format.

In `realmd.conf`:

```ini
LoginDatabaseInfo = "localhost;3306;realmuser;YOUR_DB_PASSWORD;classicrealmd"
RealmServerPort = 3724
BindIP = "127.0.0.1"
StrictVersionCheck = 0
```

In `anticheat.conf`, disable the client checks benilla does not implement:

```ini
Warden.Enable = 0
```

Leave the other anticheat settings at their documented defaults for the initial test. If they cause false positives, inspect the log and adjust only the relevant check. Do not copy VMaNGOS's differently named Warden keys into CMaNGOS.

In `aiplayerbot.conf`, prevent automatic bulk creation on the first start:

```ini
AiPlayerbot.Enabled = 1
AiPlayerbot.RandomBotAutologin = 0
AiPlayerbot.RandomBotAutoCreate = 0
AiPlayerbot.BotAutologin = 0
AiPlayerbot.MinRandomBots = 0
AiPlayerbot.MaxRandomBots = 0
```

Sources: [world configuration](https://github.com/cmangos/mangos-classic/blob/8ec338a1704e7dcb1c0213eb7ed58f9231ade40f/src/mangosd/mangosd.conf.dist.in), [login configuration](https://github.com/cmangos/mangos-classic/blob/8ec338a1704e7dcb1c0213eb7ed58f9231ade40f/src/realmd/realmd.conf.dist.in), and [Warden configuration](https://github.com/cmangos/mangos-classic/blob/8ec338a1704e7dcb1c0213eb7ed58f9231ade40f/src/game/Anticheat/module/anticheat.conf.dist.in).

## 7. Start locally and create accounts

Start each daemon in a separate terminal. Keep both terminals open during this first test.

```sh
cd "$HOME/realm/run/bin"
./realmd -c ../etc/realmd.conf
```

```sh
cd "$HOME/realm/run/bin"
./mangosd -c ../etc/mangosd.conf
```

Check for missing data, schema version errors, and rejected config files before proceeding. In the `mangosd` console, use `help account` to check the available commands. Create a regular player account and a separate administrator account:

```text
account create PLAYER_ACCOUNT UNIQUE_PASSWORD
account create ADMIN_ACCOUNT DIFFERENT_UNIQUE_PASSWORD
account set gmlevel ADMIN_ACCOUNT 3
```

Replace the uppercase placeholders. Enter commands directly into the server console, not into a shell script that stores passwords. Console commands have no leading dot. In-game commands use a leading dot. Do not give every friend administrator permissions. [CMaNGOS command registration](https://github.com/cmangos/mangos-classic/blob/8ec338a1704e7dcb1c0213eb7ed58f9231ade40f/src/game/Chat/Chat.cpp).

Launch benilla on the server computer with `WOW_HOST=127.0.0.1:3724`, or perform the first client test after configuring private network access. Create a character, enter the world, log out, and log back in. Confirm that the character persists.

Next: [Enable bots and change game rules](Realm-bots-and-customization).
