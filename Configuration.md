skNetwork has two config files, both called `config.yml` and both in
`plugins/skNetwork/`. One is created on the proxy, one on each game server.

## The game server config

```yaml
server-name: ""

proxy:
  host: 127.0.0.1
  port: 25580
  token: "change-me"

prefix: "?"
force-skript-config: true
atomic-timeout: 5s
display-values: true
```

### server-name

The name this server goes by on the network. Scripts read it with
`network server name`.

Give every server its own name. Leave it blank and the name becomes `server-` plus the
port, like `server-25567`, which works but is hard to read in the console.

Two servers sharing a name causes real trouble. See
[Limitations](Limitations#two-servers-cannot-share-a-name).

### proxy

Where to find the proxy half. `host` and `port` must match `bind` and `port` in the
proxy's config, and `token` must match the proxy's `token` exactly.

### prefix

Which variables are shared. With `?`, `{?coins}` goes to the network and `{coins}`
doesn't.

This has to agree with the `pattern` line in `plugins/Skript/config.sk`. skNetwork
writes that line for you unless you turn `force-skript-config` off.

You can't use `#`, it starts a comment in Skript's config file.

The prefix is stripped before a name travels, so two servers using different prefixes
still share the same data.

### force-skript-config

Whether skNetwork writes its database block into `plugins/Skript/config.sk` at startup,
above the catch-all `default` block.

Leave it on unless you want to manage that block by hand. It never touches an existing
skNetwork block, so your edits stay.

### atomic-timeout

How long `atomically ... and wait` waits for the proxy before giving up.

After that the script continues and `the atomic change timed out` is true. The change
may still have been applied, so treat it as unknown rather than failed. See
[Atomic changes](Atomic-Changes#three-answers-not-two).

Takes `500ms`, `5s`, `2m`, and so on.

### display-values

Whether writes carry a readable copy of the value so `/sknetproxy dump` can print it.

The proxy stores raw bytes and has no Skript, so without this it only knows how many
bytes a variable is:

```
coins::123 = <8 bytes, no display>
```

With it on you get the real thing:

```
coins::123 = 100  (long, seq 1041)
```

It costs a little work per write. Turn it off on a server that writes constantly and
whose values nobody looks up. Values above 64 kB are sent without one either way.

## The proxy config

```yaml
bind: 127.0.0.1
port: 25580
token: "change-me"

log: network.csv
flush-interval: 100ms
compact-when: 2.0
no-persist: []
replay-buffer: 10000

scripts:
  enabled: false
  groups:
    hubs:
      - lobby
      - lobby2
  max-file-kb: 512
  max-total-mb: 16

players: true
remote-commands: false

use player UUIDs in variable names: true

debug: false
```

### bind and port

Which address skNetwork listens on. `127.0.0.1` allows connections from the same machine
only, which is the safe default.

The port can't be 25565, your Minecraft listener already uses that.

If your servers are on different machines you have to change `bind`, and you should read
[Limitations](Limitations#security) first. There's no encryption on this connection.

### token

The password game servers use. Change it. skNetwork warns you at startup if you leave it
as `change-me` while listening on more than loopback:

```
bound to 0.0.0.0 with the default token. Anyone who can reach port 25580
can read and write every network variable you have.
```

It also warns when it listens on more than loopback with a token shorter than 16
characters, and whenever `bind` isn't loopback, because the token and every variable
travel unencrypted.

An address that sends a wrong token 5 times is ignored for a minute, and the proxy logs
that once. Loopback is never blocked.

### log

The file every change is written to, inside `plugins/skNetwork/`. The proxy reads it back
at startup, so your data survives a restart.

Set it to `none` to keep nothing. Every restart then starts empty and all network
variables are lost. Testing only.

The format is the same shape as Skript's own `variables.csv`, with a sequence number in
front. The file opens with a notice telling you not to edit it by hand:

```
# === skNetwork's network variable storage ===
# Please do not modify this file manually!
...
# skNetwork v2 seq=1044
1041, coins::a1b2c3, long, 0000000000000064, 100
1043, gone, , ,
```

The last line is a delete.

That is not decoration. The proxy holds the file open and rewrites it whole when it
compacts, so an edit made while the proxy is running is overwritten without ever being
read. Stop the proxy first. The `seq=` number is where sequence numbers resume after a
restart; lower it and the proxy reissues numbers the log has already used.

### flush-interval

How often the log is written to disk. A hard crash loses at most this much.

### compact-when

The log only grows as you write, so old lines pile up. The proxy rewrites it as one line
per live variable once it holds more than this multiple of the live count.

At `2.0`, a log with 5000 live variables is compacted once it passes 10000 lines. It
keeps one backup as `network.csv.bak`.

Raise it to compact less often, lower it to keep the file smaller.

### no-persist

Variable names that are shared with every server but never written to disk.

```yaml
no-persist:
  - "session::*"
  - "otp::*"
```

The patterns are the same shape as `/sknetproxy dump`, so `*` matches anything.

A matching variable behaves like any other network variable while the proxy is running.
Every server gets it, reads are free, atomic changes work. It just never reaches
`network.csv`, so a proxy restart starts it empty. That is the right home for session
tokens, one time codes and API keys, which you do not want sitting in a file that keeps
a deleted value readable until the next compaction.

Empty by default, which means everything is written to disk.

The backends are put right as well as the proxy. When any `no-persist` pattern is set,
the first sync after a proxy restart is a full snapshot rather than a resume, so no
server is left holding a value the proxy has thrown away.

### replay-buffer

How many recent changes to keep in memory for servers that reconnect.

A server that was away briefly gets only what it missed, which is fast. One away longer
than this gets the whole map, which is slower but always correct.

### scripts

Covered in full on [Script sharing](Script-Sharing).

### players

Whether the proxy keeps track of who is on which server, carries messages to them, and
moves them between servers. Everything on [Network players](Network-Players) depends on
it.

Off means the proxy answers nothing about players. `all network servers` is empty on
every server, `send network message` reaches nobody, and `connect network player` does
nothing. Scripts still load.

### remote-commands

Whether one server may run a console command on another with
`execute command ... on network server ...`.

Off by default. Anyone who can write a script on one server would otherwise have
console on every server. The proxy refuses and logs each attempt while it is off, and
logs each command with the server that sent it while it is on. It warns you at startup
when it is on.

### use player UUIDs in variable names

The same option Skript has, and it has to mean the same thing on every game server.

Skript decides whether `{?coins::%player%}` is stored under the player's UUID or their
name. That name reaches the proxy already flattened to text, so the proxy cannot tell
the two apart afterwards. A server set the other way keeps its own separate copy of
every player-keyed variable, and neither side ever sees the other's writes.

Nothing is refused over this. Each server reports its setting when it connects, and a
server that disagrees with the proxy is named in the log:

```
survival has 'use player UUIDs in variable names' set to false in its Skript config,
but this proxy expects true.
```

Set Skript's option the same way on every game server, or change this to match what
they already use. Skript does not rename variables that already exist under the other
spelling, so flipping it on a live network strands the old ones.

### debug

Prints every change the proxy applies, with the sequence number and which server sent it:

```
seq 577525 ADD atest::646069::d from lobby2
refused ADD atest::646069::word from lobby2: {atest::646069::word} holds a string
```

Useful while testing, far too noisy for a live network.

## Statistics

skNetwork sends anonymous usage numbers to bStats: how many servers, how many
variables, which prefix, whether scripts are shared. Opt out for the whole server in
`plugins/bStats/config.yml`, on the proxy and on each game server separately.

## Commands

Each half has its own name so a command always reaches the place you meant. See
[Setup](Setup#why-two-names) for why.

### On a game server

```
/sknet             state, proxy, copy size, latency
/sknet resync      throw the copy away and pull everything again
/sknet reconnect   drop the connection and continue where it stopped
```

```
skNetwork  │  1.2.0  ·  protocol 14
│
│ State      READY
│ Server     lobby
│ Proxy      127.0.0.1:25580  50ms
│ Storage    ?  routing [?].*
│ Mirror     56,182 variables  seq 577,670
│ Applied    56,182 inbound  ·  1 dropped
│
│ /sknet resync      throw the copy away and pull everything
│ /sknet reconnect   drop the connection and resume
│
```

`State` is coloured. Green is READY, yellow is still connecting, red means the proxy is
gone. A red `Storage` line reading `NOT CONFIGURED` means Skript isn't routing anything
to skNetwork on this server.

Extra rows appear only when they matter. `Refused` counts outbound writes the proxy
wouldn't take, and `Waiting` counts atomic changes still without an answer. When the
server isn't connected, `Problem` shows why, with a hint under it for the setting that
usually fixes it. With script sharing on, `Scripts` shows how many pushed scripts the
server holds, the manifest they came from, and how many errors the last load had.

`resync` and `reconnect` differ by one thing. `reconnect` asks the proxy for what was
missed. `resync` throws the local copy away and pulls everything, which is slower but
repairs a copy you think has gone wrong.

Aliases: `/sknetlocal` and `/sknl`.

### On the proxy

```
/sknetproxy                 state, and a row for each connected server
/sknetproxy push            send scripts now
/sknetproxy dump <pattern>  look up variables by name, * is a wildcard
/sknetproxy log             storage size, compaction and flush times
/sknetproxy compact         rewrite the log now
/sknetproxy backup          timestamped copy of the log into backup/
/sknetproxy reload          re-read config.yml
```

```
skNetwork  │  1.2.0  ·  protocol 14
│
│ Variables  56,183  seq 577,670
│ Log        4.1 MB  112,904 line(s) for 56,183 key(s), 2.0x
│ Scripts    14 file(s) at manifest 104
│
│ Backends   3 servers
│   lobby     /127.0.0.1:51420  Skript 2.16.2  seq 577,670  ok
│   lobby2    /127.0.0.1:51422  Skript 2.16.2  seq 577,668  2 behind
│   survival  /127.0.0.1:51424  Skript 2.16.2  seq 577,670  ok
│
│ /sknetproxy push          send scripts now
│ /sknetproxy dump <name>   look up a variable, '*' is a wildcard
│ /sknetproxy log           storage, compaction and backups
│ /sknetproxy reload        re-read config.yml
│
```

Each server gets a row with the address it connected from, its Skript version, how far
through the change log it is, and how much is queued for it if it has fallen behind.
`ok` means it has everything. A server still receiving its first snapshot says `syncing`.

`Backends` turns yellow when nothing is connected.

A server whose `use player UUIDs in variable names` disagrees with the proxy gets a
second line under its row, and keeps it for as long as it stays connected:

```
│   survival  /127.0.0.1:51424  Skript 2.16.2  seq 577,670  ok
│             player UUIDs off here, proxy expects on - two keys for the same player
```

That one is worth acting on. See
[use player UUIDs in variable names](#use-player-uuids-in-variable-names).

`dump` uses the name without the prefix and sorts the results:

```
/sknetproxy dump wt::shared::*

│ Matched    2 for wt::shared::*
│
│   wt::shared::note = hello-from-lobby  string, seq 577,555
│   wt::shared::writes = 1  long, seq 577,554
│
```

It shows the first 40 matches and tells you how many more there were. A value written by
a server with `display-values` off shows as `<8 bytes, no display>`.

Aliases: `/sknetp` and `/sknp`.

### Storage: log, compact and backup

`/sknetproxy log` is everything about the file on disk:

```
│ File       network.csv  4.1 MB
│ Lines      112,904 for 56,183 live key(s)
│ Compacts   at 112,367 line(s)  due on the next write
│ Flushed    3s ago
│ Compacted  2h ago
│
│ /sknetproxy compact   rewrite the log now
│ /sknetproxy backup    timestamped copy in backup/
```

`Lines` against live keys is the ratio `compact-when` acts on. `Compacts` says the line
count that triggers the next rewrite and how far away it is.

`/sknetproxy compact` does that rewrite now rather than waiting for the threshold, and
prints what it saved:

```
│ Compacted  112,904 line(s) -> 56,183
│ File       4.1 MB -> 2.0 MB
```

`/sknetproxy backup` writes a timestamped copy into `plugins/skNetwork/backup/`:

```
│ Backup     backup/network-2026-09-09_16-05-56.csv
│ Size       2.0 MB
│ stop the proxy before copying one of these back over the log
```

Nothing prunes that folder, so old backups stay until you delete them. Two backups in
the same second overwrite each other, since the stamp is only accurate to the second.

### reload

`/sknetproxy reload` re-reads the proxy's `config.yml` and applies what can be applied
without restarting. It tells you which keys moved and which need a restart:

```
│ Reloaded   debug, remote-commands, no-persist
│ Unchanged  port
│ restart the proxy to apply those
│ remote commands are on: a script on any backend now has console on all of them
│ rewrote network.csv from memory against 1 pattern(s), and the .bak with it
```

| Applied by reload | Needs a restart |
|---|---|
| `scripts.groups` | `bind`, `port`, `token` |
| `scripts.max-file-kb`, `scripts.max-total-mb` | `log`, `flush-interval`, `compact-when` |
| `no-persist` | `replay-buffer` |
| `debug` | `scripts.enabled` |
| `players` | `use player UUIDs in variable names` |
| `remote-commands` | |

The ones needing a restart are all owned by something already handed out: an open
socket, a handshake that has passed, an open file.

Two of these do more than flip a switch. Changing `scripts.groups` or the size limits
rescans the library and pushes a new manifest, so each server fetches what it gained and
deletes what it lost. Changing `no-persist` rewrites `network.csv` from memory, and the
`.bak` with it, so a newly matched value is off the disk straight away. Servers keep it
in memory, which is what `no-persist` means.

A reload that cannot read the file changes nothing and says so.

### Permissions

Both need `sknetwork.admin`. On a game server an operator has it already. On the proxy it
has to be granted there, because a proxy doesn't know who is op on a game server. See
[Setup](Setup#permissions).

## See also

- [Setup](Setup) for first time installation.
- [Script sharing](Script-Sharing) for the `scripts` section in full.
- [Network players](Network-Players) for what `players` and `remote-commands` turn on.
