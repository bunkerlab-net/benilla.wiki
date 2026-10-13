# Connect friends

Use a private network for a small friends-only realm. Everyone needs access to both the login service and the world service. A successful login followed by a failed realm connection usually means the advertised world address is wrong or unreachable.

## Choose a network

A working LAN or private VPN is a prerequisite for the server-address steps below. Those steps configure the game services; they do not establish the underlying network. If everyone is on the same LAN, reserve the server's address in your router's DHCP settings and confirm that each player can reach that address.

For friends in different homes, Tailscale is one documented option:

1. Follow the [official quickstart](https://tailscale.com/docs/how-to/quickstart) to install it on the server and your own client. Sign in and confirm both devices appear in your network.
2. Have each friend install Tailscale and use their own account. Review the service's current plan limits and terms before choosing it.
3. Use [machine sharing](https://tailscale.com/docs/features/sharing) to share only the realm server with the intended friends. Send invitations privately and have each friend accept.
4. Review the access policy before connecting. Use the [official ACL examples](https://tailscale.com/docs/reference/examples/acls) to allow the invited identities to reach only this server's TCP ports `3724` and `8085`. Remove any broader rule that would also permit their access. Preserve your own administration access. Validate the policy with the service's policy tests before saving it.
5. Copy the server's Tailscale IPv4 address from its device details. Use it as `SERVER_ADDRESS` in this guide and restrict the host firewall to the intended private-network traffic.
6. Test both game ports from a friend's device. You do not need an exit node, subnet router, or public web-sharing feature for this connection.

The network administrator must adapt the access policy to the existing network. Do not paste a replacement policy that removes unrelated rules or locks out administration.

If the network requires a relay because direct traffic is blocked, expect different latency. Test from a friend's actual network.

Public port forwarding is an alternative, but it exposes the legacy services to the internet. If you use it, forward only TCP `3724` and `8085` to the server, restrict source addresses where practical, and keep the database and administration ports private. Carrier-grade NAT can prevent inbound forwarding. An ordinary router rule cannot fix upstream carrier-grade NAT.

## Set the server's listening address

Stop both daemons. Change `BindIP` in `realmd.conf` and `mangosd.conf` from `127.0.0.1` to the server's LAN or private-network address.

Binding to `0.0.0.0` listens on every IPv4 interface. Use it only with a firewall that restricts access to the intended network. If binding to a VPN interface, start the VPN before the realm services.

Allow the intended players to reach:

| Service | Default protocol and port | Who needs access |
| --- | --- | --- |
| Login | TCP `3724` | Invited players |
| World | TCP `8085` | Invited players |
| MariaDB | TCP `3306` | Local server only |
| Remote administration and SOAP | Disabled in this guide | Nobody over the player network |

For a private-network installation, you usually do not need router forwarding. Do not expose `3443` or `7878` to solve a login problem. Those are administration services, not game ports. [World service configuration](https://github.com/cmangos/mangos-classic/blob/8ec338a1704e7dcb1c0213eb7ed58f9231ade40f/src/mangosd/mangosd.conf.dist.in) and [login service configuration](https://github.com/cmangos/mangos-classic/blob/8ec338a1704e7dcb1c0213eb7ed58f9231ade40f/src/realmd/realmd.conf.dist.in).

## Set the advertised realm address

On the server, open a local SQL session using the runtime database account. Replace `realmuser` if you chose another account name and enter its password at the prompt:

```sh
mariadb -u realmuser -p classicrealmd
```

In that MariaDB session, inspect the existing realm row:

```sql
SELECT id, name, address, port, realmbuilds
FROM classicrealmd.realmlist;
```

Update the row that matches `RealmID = 1`. Replace `SERVER_ADDRESS` with the host address every player can reach. Do not include a scheme such as `http://`.

```sql
UPDATE classicrealmd.realmlist
SET name = 'Friends', address = 'SERVER_ADDRESS', port = 8085
WHERE id = 1;
```

Use the private-network address when all friends connect through that network. Do not advertise `127.0.0.1`; that would direct each friend back to their own computer. `BindIP` selects where the server listens. The database address selects where clients connect after authentication. They are different settings.

Run `EXIT;` to leave the SQL session. Restart the daemons and verify the row. If you change the world port, change both `WorldServerPort` and the realm row's `port`. If using a different external forwarded port, advertise the externally reachable port and map it to the internal listener. [Realm table schema](https://github.com/cmangos/mangos-classic/blob/8ec338a1704e7dcb1c0213eb7ed58f9231ade40f/sql/base/realmd.sql).

## Prepare one account per friend

Create a separate regular account in the server console for each friend. Give them the account name and a unique initial password through a private channel. These are realm credentials, not Battle.net credentials. Never reuse a real account password.

Share the hostname or private address, login port, realm name, and the agreed client revision. Keep the database password and administrator account private. Avoid storing player passwords in the wiki, screenshots, shell history, or launch scripts.

## Set up each benilla client

Each friend needs the same agreed benilla revision and their own English 1.12.1 game data, build `5875`. A compiled benilla archive must not contain game assets. Start with [Get game assets and start benilla](Assets) for asset availability, version checks, and step-by-step player setup.

If a build archive is available for their operating system and CPU architecture, extract it and follow its run instructions. Otherwise, install the repository's declared Rust toolchain and platform dependencies, then build from source:

```sh
git clone https://github.com/bunkerlab-net/benilla.git
cd benilla
git checkout dd3983a470374944474464f634ea704fc954b2ed
cargo build --locked --release -p benilla --bin benilla --no-default-features
```

On Linux or macOS, run the built client with your own paths:

```sh
WOW_DATA="/path/to/WoW/Data" WOW_HOST="SERVER_ADDRESS:3724" \
  ./target/release/benilla
```

On Windows PowerShell:

```powershell
$env:WOW_DATA = "C:\path\to\WoW\Data"
$env:WOW_HOST = "SERVER_ADDRESS:3724"
.\target\release\benilla.exe
```

For an extracted build archive, run the executable in that archive instead of the `target/release` path. Enter credentials on the login screen. You can also set the host with the login screen's **Realmlist** button. Use the authentication port here, not `8085`.

Player-build settings and addons live in `benilla-config` beside the executable. A compatible 1.12 addon goes in its `AddOns` directory. Modern Retail and Classic Era addons are not automatically compatible. Start without addons for the first connection test. [benilla runtime instructions](https://github.com/bunkerlab-net/benilla/blob/dd3983a470374944474464f634ea704fc954b2ed/README.md) and [player-build conventions](https://github.com/bunkerlab-net/benilla/blob/dd3983a470374944474464f634ea704fc954b2ed/docs/CONTRIBUTING.md).

## Test before the group session

1. Have one friend connect from outside the host's home network.
2. Confirm login, realm selection, character creation, and entry into the world.
3. Meet another player and test party invitations, chat, movement, combat, and trade.
4. Add one companion bot and test follow behavior and a simple fight.
5. Log out and back in. Confirm inventory and character position persist.
6. Restart the realm during a planned test and confirm both players can reconnect.

Record the client and server revisions with the results. This is the point at which the setup becomes tested for your group.

Next: [Back up, update, and troubleshoot](Realm-operations).
