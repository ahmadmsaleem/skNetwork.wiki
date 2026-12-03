skNetwork is one jar file. The same file goes on your proxy and on every game server.
It works out where it's running and turns on the right half.

## What you need

| | Works with | Recommended |
|---|---|---|
| Java | 21 or newer | 21 or 25 |
| Minecraft | 1.21 to 26.2 | 26.1.2 |
| Skript | 2.16.0 or newer | 2.16.2 |
| Proxy | BungeeCord or Velocity | either |

The proxy doesn't need Skript. Only the game servers do.

Check your Java first. skNetwork is built for Java 21, so it loads on 21 and on every
version after it. On Java 17 or older you get this:

```
UnsupportedClassVersionError: class file version 65.0, this version of the
Java Runtime only recognizes class file versions up to 61.0
```

```
java -version
```

Cracked servers work. skNetwork never looks at who a player is, and it was tested with
`online-mode=false` on a live network. If you mix online mode and cracked servers, read
[Limitations](Limitations#cracked-servers-and-offline-mode) first.

Tested on Minecraft 1.21.11 and 26.1.2, Skript 2.16.2, BungeeCord 26.1 and Velocity
4.1.1, on Java 21 and on Java 25. On an older Skript, skNetwork refuses to start and
says so in the console.

## How it works

The proxy holds the real data. Every game server holds its own copy in memory.

When you read `{?coins::%player%}`, your server answers from that copy. Nothing goes
over the network, so reading is free.

When you write, your server sends the change to the proxy. The proxy decides the new
value and tells every server. That's why two servers can't lose each other's changes.

Variables starting with `?` are network variables. Everything else stays local.

![The proxy holds every network variable. Each game server keeps a copy in memory. Writes travel to the proxy, deltas come back to every server.](https://raw.githubusercontent.com/wiki/ahmadmsaleem/skNetwork/resources/img/architecture.png?v=2)

## Step 1: install on the proxy

Put `skNetwork.jar` into the `plugins` folder of your BungeeCord or Velocity proxy.
Start the proxy once, then stop it. This creates
`plugins/skNetwork/config.yml`. On Velocity the folder is lowercase:
`plugins/sknetwork/config.yml`.

## Step 2: set a password on the proxy

Open `plugins/skNetwork/config.yml` on the proxy:

```yaml
bind: 127.0.0.1
port: 25580
token: "change-me"
```

Change `token` to your own password. Any text works. Every game server has to use the
same one.

`bind: 127.0.0.1` means only programs on the same machine can connect. Keep it that way
if your proxy and game servers share a machine. If they don't, read
[Limitations](Limitations#security) first, because this connection has no encryption.

`port: 25580` is the port skNetwork listens on. It can't be 25565, your Minecraft server
already uses that.

### Proxy and game servers on different machines

Two settings change: where the proxy listens, and where the game servers look for it.

On the proxy:

```yaml
bind: 0.0.0.0
port: 25580
token: "<a long random password>"
```

`0.0.0.0` means "listen on every network card of this machine". You can also put the
proxy machine's own address there, like `192.168.1.10`.

On each game server:

```yaml
proxy:
  host: 192.168.1.10
  port: 25580
  token: "<the same password>"
```

`host` is the address of the proxy machine, as the game server sees it. Never put
`0.0.0.0` here. It only makes sense for `bind`, and on most systems it quietly points
back at the game server itself.

A few things to check:

- `port` is skNetwork's own port, not the Minecraft port players use. Players connect
  to 25565, game servers connect to 25580.
- Open the skNetwork port in the firewall of the proxy machine, but only for your game
  servers. Nobody else needs it.
- On a hosting panel (like Pterodactyl) the panel gives you the ports. Ask for an extra
  port for skNetwork, use it as `port`, and use the address the panel shows as `host`.
- Use a long random token. The proxy warns at startup when it listens on the network
  with a token shorter than 16 characters.

The connection is not encrypted. The proxy says so at startup whenever `bind` is not
`127.0.0.1`. Read [Limitations](Limitations#security) before you do this over the
internet.

If a game server sends the wrong token 5 times in a row, the proxy ignores its address
for a minute and logs that once. Fix the token and wait a minute, or restart the proxy.
Game servers on the same machine as the proxy are never blocked.

## Step 3: install on each game server

Put the same `skNetwork.jar` into the `plugins` folder of every game server. Skript has
to be there already, or skNetwork won't start.

Start each server once, then stop it. This creates `plugins/skNetwork/config.yml` on
that server.

## Step 4: fill in the game server config

Open `plugins/skNetwork/config.yml` on a game server:

```yaml
server-name: "lobby"

proxy:
  host: 127.0.0.1
  port: 25580
  token: "change-me"

prefix: "?"
```

`server-name` is a short name for this server, like `lobby` or `survival`. Give every
server a different one. Your scripts can read it, so one script can behave differently
on each server.

`token` has to match the proxy's. If it doesn't, the proxy refuses the connection and
says so in the console.

Leave `host` and `port` alone if the proxy is on the same machine.

`prefix` decides which variables are shared. With `?`, `{?coins}` is shared and
`{coins}` is not.

Do the same on your other game servers. Only `server-name` should differ.

## Step 5: let skNetwork edit Skript's config

Skript needs to know that `?` variables belong to skNetwork. skNetwork writes this for
you when `force-skript-config` is `true`, which is the default.

It adds this to `plugins/Skript/config.sk`:

```yaml
	network:
		type: skNetwork

		pattern: [?].*
```

The block has to sit above the `default:` block at the bottom of that file. Skript saves
a variable to the first database whose pattern matches, and nowhere else. Below
`default:`, every network variable also gets written to `variables.csv` on that server.
skNetwork places it correctly by itself.

On a brand new server, Skript hasn't created `config.sk` yet when skNetwork starts. It
writes the block after startup instead and tells you in the console. Restart the server
once and it works from then on.

### Two settings that must match on every server

Further up the same `config.sk` are two settings that decide what a variable name
*becomes*:

```yaml
use player UUIDs in variable names: true
case-insensitive variables: true
```

Both are Skript's defaults, so a network built from one server template already agrees
with itself. Leave them alone and there is nothing to do here.

They matter because Skript works the name out before skNetwork sees it, and each server
does that on its own. If one backend disagrees with the others, that backend quietly
writes to different names than everyone else:

| The script line | Server with the default | Server with it off |
|---|---|---|
| `{?coins::%player%}` | `coins::e5240337-a4a2-…` | `coins::Notch` |
| `{?Coins::Notch}` | `coins::notch` | `Coins::Notch` |

Nothing errors. Both servers run, both stay synced, and both read and write happily.
They just stop reading each other's per-player values, so a balance can be 500 on one
server and unset on the next, and the proxy ends up holding the same player twice under
two names. `/sknetproxy dump coins::*` is where you would see it.

Watch for this when you add a server months later, or build one from a different
template. Skript only fills in settings that are missing from an existing `config.sk`
and never rewrites one that is already there, so a backend set up under an older Skript
can keep an old value indefinitely without anyone touching it.

Changing a setting to fix a server does not repair the data. Skript never renames
existing variables and neither does skNetwork, so anything already written under the old
names stays there.

### Doing it by hand

Set `force-skript-config: false` to manage the block yourself. Open
`plugins/Skript/config.sk`, find `databases:`, and add this above the `default:` block:

```yaml
	network:
		type: skNetwork

		pattern: [?].*
```

Match the tabs or spaces the rest of the file uses. If you changed `prefix`, change the
pattern too. For a prefix of `$`, the pattern is `[$].*`.

## Step 6: start everything and check it

Start the game servers first, then the proxy. The order isn't strict, because game
servers keep retrying until the proxy answers.

Type `/sknetproxy` in the proxy console:

```
skNetwork  │  1.2.0  ·  protocol 14
│
│ Variables  0  seq 0
│ Log        87 B  0 line(s) for 0 key(s), 0.0x
│ Scripts    off
│
│ Backends   2 servers
│   lobby     /127.0.0.1:51420  Skript 2.16.2  seq 0  ok
│   survival  /127.0.0.1:51424  Skript 2.16.2  seq 0  ok
│
│ /sknetproxy push          send scripts now
│ /sknetproxy dump <name>   look up a variable, '*' is a wildcard
│ /sknetproxy log           storage, compaction and backups
│ /sknetproxy reload        re-read config.yml
│
```

`Backends` is how many game servers are connected, with a row for each. If it says 0,
check the token and the port.

Type `/sknet` on a game server:

```
skNetwork  │  1.2.0  ·  protocol 14
│
│ State      READY
│ Server     lobby
│ Proxy      127.0.0.1:25580  1ms
│ Storage    ?  routing [?].*
│ Mirror     0 variables  seq 0
│ Applied    0 inbound
│
│ /sknet resync      throw the copy away and pull everything
│ /sknet reconnect   drop the connection and resume
│
```

You want `State` to say `READY` in green and a `Storage` line saying `routing`. Red
`NOT CONFIGURED` means Skript didn't read the block from step 5.

When the server is not connected, `/sknet` adds a `Problem` line with the reason and a
hint under it:

```
│ State      DISCONNECTED  writes are refused
│ Proxy      127.0.0.1:25580
│ Problem    rejected: bad token - check 'proxy.token' in lobby's config.yml ...
│ proxy.token here must match 'token' on the proxy
```

With script sharing on, a `Scripts` line shows how many pushed scripts the server holds,
the manifest they came from, and how many errors the last load had.

## Step 7: try it

Put this on one server:

```applescript
command /setcoins <number>:
	trigger:
		set {?coins::%player%} to arg-1
		send "Set to %arg-1%"
```

And this on another:

```applescript
command /getcoins:
	trigger:
		send "You have %{?coins::%player%} ? 0% coins"
```

Run `/setcoins 100` on the first server, move to the other, and run `/getcoins`. It says
100.

Then try reaching across servers. On any server:

```applescript
command /who:
	trigger:
		send "Servers: %all network servers%"
		send "Players: %all network players%"

command /shout <text>:
	trigger:
		broadcast "&e[%network server name%] %arg-1%" across the network
```

`/who` lists every connected server and everyone online on all of them. `/shout` reaches
every player on every server. [Network players](Network-Players) has the rest.

## Sharing scripts from the proxy

skNetwork can also send `.sk` files from the proxy to your game servers. It's off by
default. Turn it on in the proxy config:

```yaml
scripts:
  enabled: true
  groups:
    hubs:
      - lobby
      - lobby2
```

Restart the proxy. It creates `plugins/skNetwork/scripts/` with a `global` folder inside.
Files in `scripts/global/` go to every server. Files in `scripts/hubs/` go only to
`lobby` and `lobby2`. Put your files in place, run `/sknetproxy push`, and each server
loads them and reports back.

[Script sharing](Script-Sharing) covers groups, errors, and limits in full.

## Commands

The two halves use different names so each one reaches the right place.

On a game server, `/sknet`:

```
/sknet             state, proxy, copy size, latency
/sknet resync      throw the copy away and pull everything again
/sknet reconnect   drop the connection and continue where it stopped
```

On the proxy, `/sknetproxy`:

```
/sknetproxy                 state, and a row for each connected server
/sknetproxy push            send scripts now
/sknetproxy dump <pattern>  look up variables, * matches anything
/sknetproxy log             storage size, compaction and flush times
/sknetproxy compact         rewrite the log now
/sknetproxy backup          timestamped copy of the log into backup/
/sknetproxy reload          re-read config.yml
```

`/sknetproxy dump` uses the name without the prefix, so `{?coins::123}` is `coins::123`.
Use `*` for a whole group, like `/sknetproxy dump coins::*`.

Both have short aliases. `/sknl` and `/sknetlocal` reach the game server, `/sknp` and
`/sknetp` reach the proxy.

### Why two names

A proxy handles any command it recognises before the game server ever sees it. If both
halves answered to `/sknet`, a player in game would always reach the proxy and could
never check the server they're standing on.

## Permissions

Both commands need `sknetwork.admin`.

On a game server, operators have it already. `/sknet` works in game as soon as you're op.

The proxy is different. It has its own permission system and knows nothing about who is
op on a game server. So `/sknetproxy` in game needs the permission granted on the proxy
itself, or you get this:

```
You do not have permission to execute this command!
```

That message comes from the proxy, not your game server.

For BungeeCord, edit the proxy's own `config.yml` (not skNetwork's), add the permission
to a group, and put yourself in that group:

```yaml
permissions:
  admin:
  - sknetwork.admin
  - bungeecord.command.alert

groups:
  YourPlayerName:
  - admin
```

Restart the proxy afterwards. A permissions plugin for BungeeCord or Velocity works too,
and is easier once you have more than one admin.

The proxy console always works, with no setup.

## If something goes wrong

| Problem | What to check |
|---|---|
| `Problem  Connection refused` | Nothing listens there. Is the proxy running? Do `proxy.host` and `proxy.port` point at the proxy's `bind` and `port`? |
| `Problem  unknown host ...` | `proxy.host` is not a name the game server can look up. Use the IP address. |
| `Problem  ... timed out` | Wrong `proxy.host`, or a firewall blocks the port. |
| `Problem  EOFException` | `proxy.port` is probably the Minecraft port, or the proxy is ignoring this address after too many bad tokens. |
| `Problem  rejected: bad token` | `proxy.token` on the game server and `token` on the proxy differ. |
| `backends: 0` on the proxy | The token on both sides, and the port. The game server console prints the reason. |
| `storage: NOT CONFIGURED` | Step 5. Restart the server once if this is its first start. |
| `protocol mismatch` in the console | One machine has an older jar. Use the same jar everywhere. |
| `needs Skript 2.16.0 or newer` in the console | Update Skript on that server. Nothing network related runs until you do. |
| Writes do nothing, console says `not synced` | The server hasn't finished its first sync. See [Limitations](Limitations#writes-are-refused-until-the-first-sync). |
| A value is missing on one server only | That server can't read the type. See [Limitations](Limitations#some-values-cannot-travel). |
| Variables also appear in `variables.csv` | The block from step 5 is below `default:` instead of above it. |

Turn on `debug: true` in the proxy config to see every change it applies, with the
server that sent it.

### What needs a restart

| Where | Setting | How to apply it |
|---|---|---|
| Proxy | `scripts.groups`, `no-persist`, `debug`, `players`, `remote-commands`, the two script size limits | `/sknetproxy reload` |
| Proxy | everything else (`bind`, `port`, `token`, `log`, ...) | restart the proxy |
| Game server | anything in its `config.yml` | restart the game server |

`/sknetproxy reload` tells you which settings changed and which ones still need a
restart.

Start order does not matter. Game servers keep retrying until the proxy answers, and
reconnect by themselves when either side restarts.

## Next

Read [Limitations](Limitations) before you write real scripts. It covers the rules you
have to follow, and the mistakes that look fine until two servers act at once.
