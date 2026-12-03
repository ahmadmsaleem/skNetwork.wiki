Every piece of syntax skNetwork adds, on one page. Square brackets are optional words,
`(a|b)` means either. Each entry links to the page that explains it.

## Variables

Any variable whose name starts with the prefix, `?` by default, is a network variable.
There is no syntax to learn. See [Network variables](Network-Variables).

```applescript
set {?coins::%player%} to 100
delete {?online::lobby::*}
```

## Types

`networkplayer` is somebody on the network, wherever they are. Anything below that says
`%networkplayers%` accepts a name, a UUID, or a real player:

```applescript
send network message "hi" to network player "Notch"
send network message "hi" to network player player
send network message "hi" to network player "069a79f4-44e9-4726-a5be-fca90e38aaf5"
```

See [Network players](Network-Players#the-networkplayer-type) for what a UUID can and
cannot be resolved to.

## Conditions

| Syntax | Meaning |
|---|---|
| `network is synced` | This server has finished its first sync and accepts writes. |
| `network (is not\|isn't) synced` | The opposite. |
| `[the] atomic change (succeeded\|was accepted)` | The proxy applied the last `and wait` change. |
| `[the] atomic change (failed\|was refused)` | It did not, or nobody answered. |
| `[the] atomic change (timed out\|went unanswered)` | No reply came back in time. |
| `[the] atomic change (was answered\|did not time out)` | A reply came back, either way. |
| `network server[s] %strings% (is\|are) online` | Those servers are connected and synced. |
| `network server[s] %strings% (isn't\|is not\|aren't\|are not) online` | The opposite. |
| `network player[s] %networkplayers% (is\|are) online` | Those players are online somewhere on the network. |
| `network player[s] %networkplayers% (isn't\|is not\|aren't\|are not) online` | The opposite. |

[Sync and events](Sync-and-Events) covers the first two, [Atomic changes](Atomic-Changes)
the middle four, [Network players](Network-Players#which-servers-are-up) the rest.

## Effects

### Atomic changes

| Syntax | Meaning |
|---|---|
| `atomically add %number% to %variable% [and wait]` | The proxy does the sum. |
| `atomically (remove\|subtract) %number% from %variable% [and wait]` | The proxy does the subtraction. |
| `atomically (remove\|subtract\|take) %number% from %variable% without going below %number% [and wait]` | Refused if the result would fall below the floor. |
| `atomically set %variable% to %object% if it( is\|'s) not set [and wait]` | Only the first server to try wins. |
| `atomically set %variable% to %object% if it( is\|'s) %object% [and wait]` | Only if the current value matches. |

See [Atomic changes](Atomic-Changes).

### Reaching a player anywhere

| Syntax | Meaning |
|---|---|
| `send network message %objects% to network player[s] %networkplayers%` | A message to a player on any server. |
| `broadcast %objects% (across\|to) [the] network` | A message to everyone on every server, and every console. |
| `send network action[ ]bar %objects% to network player[s] %networkplayers%` | An action bar to a player on any server. |
| `send network action[ ]bar %objects% (across\|to) [the] [whole] network` | An action bar to everyone. |
| `send network title %objects% [with subtitle %objects%] to network player[s] %networkplayers% [for %timespan%] [with fade in %timespan%] [and fade out %timespan%]` | A title to a player on any server. |
| `send network title %objects% [with subtitle %objects%] (across\|to) [the] network [for %timespan%] [with fade in %timespan%] [and fade out %timespan%]` | A title to everyone. |
| `play network sound %string% [(at\|with) volume %number%] [(and\|at\|with) pitch %number%] to network player[s] %networkplayers%` | A sound at that player's own location. |
| `play network sound %string% [(at\|with) volume %number%] [(and\|at\|with) pitch %number%] (across\|to) [the] network` | The same for everyone. |
| `set network tab[ ]list header of network player[s] %networkplayers% to %objects%` | Only the header changes. |
| `set network tab[ ]list footer of network player[s] %networkplayers% to %objects%` | Only the footer changes. |
| `set network tab[ ]list header to %objects% and footer to %objects% of network player[s] %networkplayers%` | Both at once. |
| `set network tab[ ]list header to %objects% (across\|to) [the] network` | The header for everyone. |
| `set network tab[ ]list footer to %objects% (across\|to) [the] network` | The footer for everyone. |
| `set network tab[ ]list header to %objects% and footer to %objects% (across\|to) [the] network` | Both, for everyone. |
| `(connect\|send) network player[s] %networkplayers% to [server] %string%` | Move a player to another server. |

Each of these has a targeted form and a network wide form, and they are not
interchangeable. A targeted form whose players all turn out to be offline reaches
nobody. It never falls back to everybody. See
[Network players](Network-Players#targeted-is-not-the-same-as-network-wide).

### Running a command elsewhere

| Syntax | Meaning |
|---|---|
| `execute [console] command %string% on network server[s] %strings%` | Run a console command there. Needs `remote-commands`. |
| `execute [console] command %string% on [the] [whole] network` | Run it on every server. Needs `remote-commands`. |

## Expressions

### This server

| Syntax | Type | Meaning |
|---|---|---|
| `network server name` | text | The name this server goes by, from `server-name`. |
| `name of th(e\|is) network server` | text | The same. |

### Atomic changes

| Syntax | Type | Meaning |
|---|---|---|
| `[the] atomic result` | any | The value the proxy holds after the last `and wait` change. |
| `[the] atomic (error\|refusal reason)` | text | Why the proxy refused, or that nobody answered. |

### Servers

| Syntax | Type | Meaning |
|---|---|---|
| `[all [[of] the]\|the] network servers` | texts | Every server connected to the proxy. |
| `[the] (message of the day\|motd) of network server %string%` | text | That server's MOTD. |
| `[the] version of network server %string%` | text | That server's Minecraft version. |
| `[the] (max[imum] player count\|[max[imum]] player limit) of network server %string%` | number | That server's player limit. |
| `[all [[of] the]\|the] whitelisted players of network server %string%` | texts | Names on that server's whitelist. |

### Players

| Syntax | Type | Meaning |
|---|---|---|
| `network player[s] %networkplayers%` | networkplayers | Somebody on the network, from a name, a UUID or a real player. |
| `[all [[of] the]\|the] network players` | networkplayers | Everyone online on the network. |
| `[all [[of] the]\|the] network players (on\|of) [server[s]] %strings%` | networkplayers | Everyone on those servers. |
| `network server of [network] [player[s]] %networkplayers%` | text | Which server holds that player. |
| `%networkplayers%'[s] network server` | text | The same. |
| `[the] name[s] of network player[s] %networkplayers%` | text | Their name. |
| `[the] (uuid[s]\|unique id[s]) of network player[s] %networkplayers%` | text | Their UUID, if this server can work it out. |
| `[the] ping of network player[s] %networkplayers%` | number | Their ping in milliseconds. |
| `[the] (ip\|address\|ip address) of network player[s] %networkplayers%` | text | Their address. |
| `[the] display name of network player[s] %networkplayers%` | text | Their display name on the server holding them. |
| `[the] locale of network player[s] %networkplayers%` | text | Their client language, like `en_us`. |
| `[the] play[ ]time of network player[s] %networkplayers%` | timespan | Their playtime on the server holding them. |

See [Network players](Network-Players#details-about-a-player).

### The server list ping

| Syntax | Type | Meaning |
|---|---|---|
| `[the] network (motd\|message of the day)` | text | What the proxy answers server list pings with. |
| `[the] network max[imum] players` | number | The player limit shown in the server list. |
| `[the] network player count` | number | The count shown in the server list. |

All three can be set and reset. See
[Network players](Network-Players#the-server-list-ping).

### Inside events

| Syntax | Type | Meaning |
|---|---|---|
| `[the] changed [network] variable` | text | Inside `on network variable change`: the name, without prefix. |
| `[the] new value` | any | Inside the same event: the value now, unset for a delete. |
| `[the] (old\|previous) value` | any | Inside the same event: the value before. |
| `event-networkplayer` | networkplayer | Inside the three player events: who it is about. |
| `[the] (previous\|old\|past) network server` | text | Inside the same: the server they left. Unset for a join. |
| `[the] (new\|current) network server` | text | Inside the same: the server they are on. Unset for a quit. |

## Events

| Syntax | Fires when |
|---|---|
| `on network sync[ed]` | This server's copy is filled in and writes are accepted. Again after every reconnect. |
| `on network disconnect[ed]` | This server loses the proxy. |
| `on network variable change [of %string%]` | A network variable changes anywhere, including here. `*` in the name is a wildcard. |
| `on network player join[ed]` | Somebody joins the network. Fires on every server. |
| `on network player (quit\|leave\|disconnect)[ed]` | Somebody leaves the network altogether. Fires on every server. |
| `on network server switch[ed]` | Somebody moves from one server to another. Fires on every server. |

All six are on [Sync and events](Sync-and-Events).

## Commands

| Command | Where | Does |
|---|---|---|
| `/sknet` | game server | State, proxy, copy size, latency, and why it isn't connected. |
| `/sknet resync` | game server | Throw the copy away and pull everything again. |
| `/sknet reconnect` | game server | Drop the connection and resume where it stopped. |
| `/sknetproxy` | proxy | State, and a row for each connected server. |
| `/sknetproxy push` | proxy | Send scripts now. |
| `/sknetproxy dump <pattern>` | proxy | Look up variables by name, `*` is a wildcard. |
| `/sknetproxy log` | proxy | Storage size, compaction and flush times. |
| `/sknetproxy compact` | proxy | Rewrite the log now. |
| `/sknetproxy backup` | proxy | Timestamped copy of the log into `backup/`. |
| `/sknetproxy reload` | proxy | Re-read `config.yml` and apply what can be applied. |

Aliases: `/sknetlocal` and `/sknl` for the game server, `/sknetp` and `/sknp` for the
proxy. Both need `sknetwork.admin`. Details on [Configuration](Configuration#commands).

## Added in 1.0.0

If you are coming from 0.3.x, these are the changes to the syntax:

| | |
|---|---|
| New type | `networkplayer` |
| New conditions | `network player ... is online` |
| New effects | `send network title`, `play network sound`, `set network tab list header/footer` |
| New expressions | `network player`, `name of`, `uuid of`, `ping of`, `ip of`, `display name of`, `locale of`, `playtime of`, `network motd`, `network max players`, `network player count` |
| New events | `on network player join`, `on network player quit`, `on network server switch`, with `event-networkplayer` and the two server expressions |
| New commands | `/sknetproxy log`, `compact`, `backup`, `reload` |

Three existing pieces changed type, which is the only thing that can break a 0.3.x
script:

| Syntax | Was | Now |
|---|---|---|
| `all network players` | texts | networkplayers |
| `network players on %strings%` | texts | networkplayers |
| `network server of ...` | took `%strings%` | takes `%networkplayers%` |

They still print as names, so `send "%all network players%"` is unchanged. What changes
is storing the result: `set {?online::*} to all network players` now stores player
objects rather than names. See
[Network players](Network-Players#upgrading-from-03x).
