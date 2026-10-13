# Back up, update, and troubleshoot

Back up the realm before adding bots, editing world data, or upgrading any component. A backup is useful only after you have restored it into a separate test installation.

## Back up the full realm

Preserve all of the following:

- `classicrealmd`, including accounts and the realm address.
- `classiccharacters`, including player and bot progress.
- `classicmangos`, including world content and custom changes.
- `classiclogs`, if you need its records.
- Server configuration, source revisions, local SQL migrations, and service definitions.

Store backups outside the server's disk and restrict access. Account databases and configuration contain sensitive material. Do not put them in a public repository or a client build archive.

The inspected base schema includes MyISAM tables. A database dump with `--single-transaction` alone does not guarantee a consistent backup of nontransactional tables. For a small friends realm, schedule downtime, stop both game daemons, and take a consistent database dump. Keep any other writers stopped too. [Check the database schema](https://github.com/cmangos/mangos-classic/blob/8ec338a1704e7dcb1c0213eb7ed58f9231ade40f/sql/base/realmd.sql).

Example after the daemons have stopped, using a local database administrator account:

```sh
mkdir -p "$HOME/realm-backups"
chmod 700 "$HOME/realm-backups"
umask 077
mariadb-dump -u BACKUP_USER -p --lock-all-tables --databases \
  classicrealmd classiccharacters classicmangos classiclogs \
  > "$HOME/realm-backups/realm-$(date -u +%Y%m%dT%H%M%SZ).sql"
```

Use an account authorized to read and lock the required tables. Enter its password at the prompt. Check the command's exit status and verify the dump is nonempty before restarting the realm. Copy the configurations separately into the protected backup. Encrypt any off-host copy.

Restore a copy into an isolated database instance, point a test realm at it, and verify account login, character inventory, and a bot character. Never run the fresh-install script over the only copy of your live database. For a small group, a reasonable starting policy is a backup after each session, before every change, and seven recent copies plus a few older recovery points. Choose retention based on how much progress the group is willing to lose.

## Keep a version manifest

Save the output of these commands beside each backup:

```sh
git -C "$HOME/realm/src/mangos-classic" rev-parse HEAD
git -C "$HOME/realm/src/mangos-classic/src/modules/PlayerBots" rev-parse HEAD
git -C "$HOME/realm/src/classic-db" rev-parse HEAD
```

Also record the benilla revision, compiler and database versions, and your custom SQL migration revision. Store secrets separately from the manifest.

## Update with a rollback path

1. Announce downtime and back up the live realm.
2. Restore that backup into a separate test realm.
3. Select compatible core, bot, and database revisions. Read their changes and update instructions.
4. Build into a new installation directory. Retain the old binaries and configurations.
5. Apply the required core, content, and bot SQL updates to the test databases. The fresh-install path is not an upgrade procedure.
6. Compare new configuration templates with your existing configuration. Carry over your settings without losing new required keys or version changes.
7. Repeat the friends acceptance test and a bot dungeon test appropriate to your group.
8. Apply the same reviewed changes during downtime. If they fail, restore the matching database backup and old binaries together.

Database changes may not be backward-compatible. Rolling back only the executable can leave the realm unable to start. The database helper has separate update and backup functions. Inspect the chosen revision rather than assuming it migrates every customized database automatically. [Database maintenance implementation](https://github.com/cmangos/classic-db/blob/ec4f596146be6467ea93c57397858e329e2db852/InstallFullDB.sh).

## Run unattended only after testing

For a persistent host, use your operating system's service manager to run `realmd` and `mangosd` as a dedicated unprivileged user. Set their working directory to the installed `bin` directory, use absolute config paths, and start them after MariaDB and any required private network.

Keep the console reachable through an authenticated local administration session. Do not enable public remote administration just to manage a background process. Configure log rotation and monitor free disk space. Verify graceful shutdown, reboot startup, and recovery from a failed database connection before relying on automatic restarts.

## Troubleshoot by symptom

| Symptom | Check first |
| --- | --- |
| Login service unreachable | `WOW_HOST`, port `3724`, daemon status, private-network connection, and firewall |
| Login succeeds but entering the realm fails | `realmlist.address`, advertised port, world daemon status, and TCP `8085` reachability |
| Host can play but friends cannot | Loopback address in the realm table, LAN versus private address, or missing firewall permission |
| Repeated disconnects after login | Warden is disabled in the actual loaded `anticheat.conf`; inspect anticheat logs |
| Database version error | Core, world database, and bot SQL revisions agree; all required migrations finished |
| Missing maps or invalid map version | `DataDir`, directory permissions, client build, and extraction with the matching tools |
| Bots stand still or cannot navigate | `mmaps`, map coverage, `mmap.enabled`, bot commands, and server logs |
| No bot commands | `BUILD_PLAYERBOTS=ON`, installed bot config, and successful bot SQL import |
| First start takes a long time | Bot account or gear generation is still progressing; inspect logs before terminating it |
| Realm uses much more RAM than expected | Default 1,000-bot settings, too many loaded maps, or unnecessary preloading |
| Client is slow while server timing is normal | Client GPU load, resolution, view settings, and addons |
| Client cannot find assets | `WOW_DATA` points to the English build `5875` installation's `Data` directory |

For Linux network diagnosis, inspect listening sockets with `ss -ltnp`. From a friend's Windows computer, `Test-NetConnection SERVER_ADDRESS -Port 3724` and the same test for `8085` can separate a network failure from an application failure. A successful TCP test does not prove that login or gameplay works.

Capture the first relevant error, component revisions, and the steps that reproduce it. Remove passwords, account data, public IP addresses you do not want to disclose, and private paths before sharing logs.

Return to [the private realm guide](Private-realm).
