# Get game assets and start benilla

benilla needs the `Data` folder from an English World of Warcraft **1.12.1 installation, build 5875**. The benilla download contains the replacement client, not Blizzard's game files. You need both before you can play.

This page takes a player from finding an existing copy to connecting to a friend's realm. The host handles the [server setup](Realm-installation).

## 1. Find the correct game data

### If you have an old installation or backup

Look on your old computer, external disks, and personal backups for the original World of Warcraft installation. Use a copy you obtained legitimately and are entitled to use. Preserve the original backup and work with a separate copy.

1. Find the folder that contains the original `WoW.exe` or Mac application and its `Data` folder.
2. Check that the installation is English and was patched to **1.12.1, build 5875**. See [Check the version and files](#2-check-the-version-and-files).
3. Copy the complete `Data` folder to the computer that will run benilla. Keep the files together. Do not combine archives from different versions or installations.

benilla reads the MPQ archives directly. You do not need to launch the old Blizzard client, run its updater, or extract the contents of the MPQs. The same data-folder workflow applies on Windows, Linux, and macOS. Choose the benilla executable for the computer you will play on.

### If you only have the original discs

Original installation media are not proof that the installed game is already at 1.12.1. An older installation needs the correct historical patches for its version, language, and platform.

This guide has not verified a currently available official download of that patch chain or tested a disc-to-5875 installation. It therefore does not give a patch-download recipe. If you already kept the original media and matching authentic patches, preserve them and verify the resulting installation before using its data. Do not buy a used box on the assumption that it supplies a ready-to-use 5875 installation.

### If you have neither

As of October 13, 2026, this guide has not found a current official Blizzard download for the original English 1.12.1 build 5875 client. There is no verified download link to give a new player here. Ask [Blizzard Support](https://us.support.blizzard.com/) whether they can supply an authorized legacy copy. If you cannot obtain one, this setup is blocked at the asset step.

Blizzard's [current installation instructions](https://us.support.blizzard.com/en/article/195680) direct players to Battle.net for the supported versions of WoW. Installing **WoW Classic Era** does not provide the original build 5875 installation that benilla expects. Blizzard describes Classic as [using modern code to process the older game's data](https://worldofwarcraft.blizzard.com/en-gb/news/21881587/dev-watercooler-world-of-warcraft-classic).

Private-server repacks, torrents, and archive mirrors may advertise 1.12.1 clients. This guide has not verified their permission to distribute Blizzard's files or the safety and integrity of their downloads, so it does not recommend them. Do not give a download site your Battle.net credentials or install a download manager to obtain game assets.

Owning a copy does not by itself authorize redistribution or private-server use. Blizzard's [legal FAQ](https://www.blizzard.com/en-us/legal/c1ae32ac-7ff9-4ac3-a03b-fc04b8697010/blizzard-legal-faq) restricts unauthorized emulation servers. Check the terms and permissions that apply to your use. Keep Blizzard assets out of public repositories, build artifacts, and shared benilla packages.

## 2. Check the version and files

### Check the original installation's version

Use records from your original installation or backup to confirm **English, 1.12.1, build 5875**. For an original Windows installation, you can inspect the executable's version without running it:

1. Right-click `WoW.exe` and select **Properties**.
2. Open **Details** and inspect the file and product version.
3. Look for version `1.12.1` and build `5875`. If the metadata is missing or disagrees with your records, treat the copy as unverified.

PowerShell can display the same metadata. Replace the example path:

```powershell
(Get-Item "C:\Games\WoW-1.12.1\WoW.exe").VersionInfo |
    Format-List FileVersion, ProductVersion
```

This checks metadata on the executable, not the authenticity or version of every archive. Keep the executable and data from the same original installation. Do not run an unknown executable just to inspect its login screen. A version label shown by benilla also does not authenticate the data you supplied.

If you have only a `Data` folder and no reliable version history or trusted reference hashes, the checks below can identify obvious mismatches but cannot prove it is an unmodified 5875 installation.

### Check the Data folder

Open `Data`. The MPQs should be files directly inside it, not another `Data` folder nested one level deeper. The base archives benilla recognizes are:

```text
dbc.MPQ
speech.MPQ
fonts.MPQ
interface.MPQ
misc.MPQ
sound.MPQ
wmo.MPQ
terrain.MPQ
texture.MPQ
model.MPQ
```

Keep the installation's patch archives, including `patch.MPQ` and `patch-2.MPQ`, with the base archives. Preserve any other original files in the folder. benilla also recognizes single-character patch names such as `patch-3.MPQ` and `speech2.MPQ` when present. These names describe what the loader recognizes; they are not a checksum manifest or permission to add patches from elsewhere.

Start with unmodified data. Custom patches can override the stock interface, models, and other files even when the base archives are correct. Do not delete unfamiliar files from your only backup; compare a working copy with your original records instead.

On Windows, list the files and sizes in PowerShell:

```powershell
Get-ChildItem "C:\Games\WoW-1.12.1\Data" -File -Filter *.MPQ |
    Sort-Object Name | Select-Object Name, Length
```

On Linux or macOS:

```sh
ls -lh "/path/to/WoW-1.12.1/Data/"
```

Empty files, missing base archives, or a folder full of a different game's data need attention before launching. File names and sizes alone do not establish version or integrity. No verified reference hash manifest is supplied here. Hashes you calculate yourself can help check a backup or copy against a trusted original, but cannot establish where an unknown download came from.

The [archive list](https://github.com/bunkerlab-net/benilla/blob/df310cba63a21e322fbf3991422830a7acfe8dba/crates/benilla-formats/src/lib.rs#L344-L359) and [patch-chain loader](https://github.com/bunkerlab-net/benilla/blob/df310cba63a21e322fbf3991422830a7acfe8dba/crates/benilla-formats/src/chain.rs) define this behavior. The loader can open an incomplete set, so reaching the login screen is not a complete asset check.

## 3. Get the benilla player

Ask the realm host for the agreed benilla revision and the corresponding build. The fork's [build and download guide](https://github.com/bunkerlab-net/benilla/blob/master/docs/BUILDS.md) explains GitHub Actions artifacts and checksum verification.

1. Select the artifact for your operating system and processor: Windows amd64, Linux amd64, Linux arm64, or macOS arm64.
2. Check that the job for that platform succeeded. A successful job for another platform is not enough.
3. Download the artifact. GitHub requires sign-in for artifact downloads.
4. Extract the outer artifact ZIP. Verify the archive inside against its adjacent SHA-256 file as described in the build guide, then extract that archive.
5. Put the extracted player folder somewhere writable. On Windows, avoid `Program Files`.

The macOS artifact is for Apple silicon, not Intel Macs. Linux artifacts target Ubuntu 26.04 or a compatible newer environment. Review the [platform requirements](https://github.com/bunkerlab-net/benilla/blob/master/docs/BUILDS.md#platform-requirements) before choosing a build. The Windows and macOS builds are unsigned; follow your device's security policy if it blocks execution.

If there is no suitable artifact, use the [source-build instructions](Realm-friends#set-up-each-benilla-client). A build archive contains no game assets.

## 4. Point benilla at your Data folder

You can leave the data where it is. `WOW_DATA` must name the **Data folder itself**, not its parent and not a single MPQ.

Ask the host for the login address, realm name, and your realm account. Replace `SERVER_ADDRESS` below with the host's address. Use port `3724` unless the host gives you another login port. Join the agreed LAN or private VPN first; see [Connect friends](Realm-friends#choose-a-network).

### Windows

Open PowerShell in the extracted folder containing `benilla.exe`. Replace the example path and server address, then run:

```powershell
$env:WOW_DATA = "C:\Games\WoW-1.12.1\Data"
$env:WOW_HOST = "SERVER_ADDRESS:3724"
.\benilla.exe
```

### Linux

Open a terminal in the extracted folder containing `benilla`. Replace the example path and server address, then run:

```sh
WOW_DATA="$HOME/Games/WoW-1.12.1/Data" \
WOW_HOST="SERVER_ADDRESS:3724" \
./benilla
```

### macOS

Open Terminal in the extracted folder containing `benilla`. Replace the example path and server address, then run:

```sh
WOW_DATA="$HOME/Games/WoW-1.12.1/Data" \
WOW_HOST="SERVER_ADDRESS:3724" \
./benilla
```

These examples apply to the extracted player. If you built from source, use `./target/release/benilla` or `.\target\release\benilla.exe` instead.

Keep the quotation marks when a path contains spaces. Windows environment variables above apply to that PowerShell session; the Linux and macOS assignments apply to that command. Repeat the commands when you open a new session, or save a local launch script without passwords.

As an alternative to `WOW_DATA`, place your own complete `Data` folder beside the player executable. A player build also looks for `WoW/Data` beside the executable. Leave `WOW_DATA` unset to use automatic discovery. An explicitly empty `WOW_DATA` disables discovery. See the [data-folder resolver](https://github.com/bunkerlab-net/benilla/blob/df310cba63a21e322fbf3991422830a7acfe8dba/crates/benilla-formats/src/install.rs).

## 5. Log in and test

1. Start benilla without third-party addons.
2. Use the login screen's **Realmlist** button if you need to change the login address. You do not need to edit the old installation's `realmlist.wtf` for this workflow.
3. Enter the separate realm username and password the host gave you. Do not enter a Battle.net password.
4. Select the agreed realm, create a character, and enter the world.
5. Check that the interface, terrain, character models, and sound load. Walk around and log out, then reconnect.
6. Complete the group's [connection test](Realm-friends#test-before-the-group-session) before the planned session.

The player keeps settings, logs, screenshots, and addons in `benilla-config` beside the executable. After the first successful test, put compatible 1.12 addons in `benilla-config/AddOns`. Modern Classic Era and Retail addons are not automatically compatible.

## Fix common setup problems

- **benilla cannot find the installation:** Check that `WOW_DATA` points to an existing `Data` folder. Remove an empty variable if you intend to use automatic discovery.
- **`no known vanilla MPQs found`:** Check the selected folder and nesting. Do not point at a ZIP, the installation's parent folder, or a modern Classic installation.
- **An error opening an MPQ:** Check the named file for a failed copy, corruption, or the wrong format. Restore it from your own verified backup. Renaming a different file does not convert it.
- **Missing interface, models, or sound:** Recheck the complete base and patch archives. Opening some archives does not mean the installation is complete. Test without addons and custom patches.
- **Login works, but entering the realm fails:** Ask the host to check the advertised world address and world port. The login service normally uses `3724`; the world service normally uses `8085`. This is a separate problem from locating game data.
- **The player cannot start:** Check the artifact's CPU architecture, operating-system requirements, and runtime libraries in the build guide before changing game files.

When reporting a problem, include the benilla commit, operating system, archive names, and exact error. Redact usernames, passwords, and private paths. Do not upload MPQs or extracted Blizzard assets with the report.

## Verification status

Source-checked on October 13, 2026 against benilla commit `df310cba63a21e322fbf3991422830a7acfe8dba`. The data paths, archive handling, player commands, and packaging behavior were checked against source and build documentation. No Blizzard game files were downloaded or supplied, and asset extraction, disc installation, login, and gameplay were not tested for this guide.
