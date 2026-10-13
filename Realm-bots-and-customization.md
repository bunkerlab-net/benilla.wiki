# Enable bots and change game rules

Start with one companion bot and stock game rules. Test that it follows and fights before enabling a world population. Change one group of settings at a time so you can identify a regression.

## Use alternate characters as companions

The current Playerbots module supports your alternate characters as bots. The server runs their AI; you do not need a second benilla process for each bot.

1. Create an alternate character on your player account. Use a compatible faction and a useful class for your group.
2. Log that character into the world once, then log out.
3. Log into your main character.
4. Enter `.bot help` to inspect this build's command syntax.
5. Add the alternate character with `.bot add CHARACTER_NAME`.
6. Invite the bot to your party if the command did not group it for you.
7. Whisper `help` to the bot and inspect its available commands. Test its follow and stay behavior, then a simple fight.
8. When finished, use `.bot remove CHARACTER_NAME`. Check `.bot help` if your revision uses a different alias.

The inspected command implementation registers `add`, `login`, `remove`, `logout`, and `rm`. Character ownership, security, and availability checks can prevent a login. Do not enable unrestricted control of other players' characters to bypass those checks. [Playerbots command implementation](https://github.com/cmangos/playerbots/blob/e748a4c946ded0985dde69e4e6b19c1403249583/playerbot/PlayerbotMgr.cpp).

Use the [command reference linked by the module](https://github.com/cmangos/playerbots/blob/e748a4c946ded0985dde69e4e6b19c1403249583/README.md#how-to-use) for role and strategy commands. Addons are optional. Start with chat commands so an addon compatibility problem cannot hide a server problem.

Do not assume that a bot auto-levels, auto-gears, or completes every quest exactly as a player would. These behaviors depend on configuration and the command used. Test a tank, healer, and damage role before relying on a dungeon group. Complicated encounters can require direct commands and positioning.

## Add a small world population

Stop `mangosd`, back up the databases, and edit existing keys in `aiplayerbot.conf`:

```ini
AiPlayerbot.Enabled = 1
AiPlayerbot.RandomBotAutologin = 1
AiPlayerbot.RandomBotLoginAtStartup = 1
AiPlayerbot.RandomBotAutoCreate = 1
AiPlayerbot.RandomBotAccountCount = 5
AiPlayerbot.MinRandomBots = 25
AiPlayerbot.MaxRandomBots = 25
AiPlayerbot.RandomBotMinLevel = 1
AiPlayerbot.RandomBotMaxLevel = 60
AiPlayerbot.RandomBotMaps = 0,1
AiPlayerbot.RandomBotJoinBG = 0
AiPlayerbot.RandomBotAutoJoinBG = 0
AiPlayerbot.DeleteRandomBotAccounts = 0
```

This is a conservative example to validate, not an upstream performance preset. The account count controls generated accounts; it is not the active bot count. Character-generation rules can produce a different pool size than expected. Check the startup log before increasing either value.

The first launch can spend time generating characters and gear. Wait for it to finish. Map IDs `0` and `1` cover the original continents; the shared upstream template also mentions expansion maps, which this Classic realm does not use. Keep destructive reset settings at `0`.

After a stable session, increase the population in small steps and repeat the crowded-combat test. If you only want companions, leave random creation and autologin disabled. [Classic bot configuration](https://github.com/cmangos/playerbots/blob/e748a4c946ded0985dde69e4e6b19c1403249583/playerbot/aiplayerbot.conf.dist.in).

## Adjust XP, money, and loot

The server controls these rates. Edit the existing keys in `mangosd.conf`. For example:

```ini
Rate.XP.Kill = 2
Rate.XP.Quest = 2
Rate.XP.Explore = 2
Rate.Pet.XP.Kill = 2
Rate.Drop.Money = 2
Rate.Drop.Item.Uncommon = 1.5
Rate.Drop.Item.Rare = 1.5
Rate.Drop.Item.Epic = 1
Rate.Reputation.Gain = 2
```

These are suggested house rules. A value of `1` preserves the default multiplier. Restart `mangosd` after changes unless the current server help explicitly supports reloading those settings.

Loot rates affect the applicable loot logic. They do not mean every enemy drops exactly twice as many items. Guaranteed drops, grouped entries, referenced loot, and quest conditions can behave differently. Test a known creature and inspect the relevant loot table before editing rare-item probabilities. `Rate.Drop.Item.Referenced` and `Rate.Drop.Item.Quest` are separate controls.

Other existing settings include `StartPlayerLevel`, `StartPlayerMoney`, `MaxPlayerLevel`, `Rate.Mining.Amount`, `Rate.Mining.Next`, and skill-gain settings. Keep `MaxPlayerLevel` at `60` for a conventional 1.12.1 realm. Starting values affect new characters, not necessarily existing ones. Read each setting's comment for its unit and scope. [CMaNGOS rate and gameplay settings](https://github.com/cmangos/mangos-classic/blob/8ec338a1704e7dcb1c0213eb7ed58f9231ade40f/src/mangosd/mangosd.conf.dist.in).

## Give an existing item to a character

Log in with your separate administrator account. Use a disposable test character first. Commands can act on a selected character, so confirm your target before executing them.

```text
.help lookup item
.lookup item Linen Cloth
.help additem
.additem ITEM_ID COUNT
```

Replace `ITEM_ID` with the item entry returned by the lookup and `COUNT` with the quantity. Adding an item puts an existing item in a character's inventory. It does not create a ground spawn or a new item definition. Administrator permission is required for `additem` in the inspected core. [Command definitions](https://github.com/cmangos/mangos-classic/blob/8ec338a1704e7dcb1c0213eb7ed58f9231ade40f/src/game/Chat/Chat.cpp).

Use `.help levelup` before changing a character's level. A level increment and an absolute target level are different operations; follow the installed command's syntax. Use the regular player account for normal gameplay tests. `.gm off` disables GM mode but does not remove the account's administrator command permissions.

## Spawn creatures and objects

Inventory items, creatures, and world objects use different commands and database records. Inspect the installed command help before changing the world:

```text
.help lookup creature
.help npc add
.help lookup object
.help gobject add
```

Look up an existing template and move to the intended location. Replace `CREATURE_ENTRY` or `OBJECT_ENTRY` with the template entry returned by the matching lookup:

```text
.npc add CREATURE_ENTRY
.gobject add OBJECT_ENTRY
```

Run only the command for the type you intend to spawn. Record the new spawn's GUID and location. Before removing your test spawn, inspect the inverse command:

```text
.help npc delete
.help gobject delete
```

For creatures, confirm that you selected your new test creature. For objects, use the individual spawn GUID required by the installed help, not the template entry. These are source-checked command names, not commands tested on a running realm. A template entry identifies the kind of creature or object; a spawn GUID identifies that individual placement.

Some spawn commands persist changes to the world database. Test restart persistence and record the corresponding deletion procedure before adding many spawns. Do not bulk-edit the world through unreviewed commands.

## Change drop tables or create custom content

For a per-creature loot change, inspect the creature's loot reference and the corresponding loot-template rows in the installed Classic database. Preserve quest conditions, reference entries, and group semantics. Use a version-controlled SQL migration with a matching rollback. Apply it first to a backup restored into a test realm.

Creating a new item template is a separate task from `.additem`. New visuals or client data can require a compatible client patch, while an existing item's server-side stats may not. Do not promise a database-only solution for new spells, models, or maps. Keep copyrighted assets out of migration repositories and build archives.

Next: [Connect friends](Realm-friends).
