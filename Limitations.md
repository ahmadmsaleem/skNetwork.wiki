# Limitations

What skNetwork can't do, and the rules your scripts have to follow.

Read this before you write anything important. Most of these look fine when you test
alone and only go wrong when two servers act at the same moment.

## The proxy must be running

The proxy holds the real data. Game servers only hold copies.

If the proxy stops, every game server keeps its copy. Reading still works. Writing
doesn't, and each refused write is counted and logged.

Servers reconnect by themselves. The wait starts at 1 second and grows to 30 seconds.

```applescript
on network disconnect:
	broadcast "Lost the proxy. Money is read only for now."
```

## Writes are refused until the first sync

When a server starts, its copy is empty and stays empty until the proxy sends
everything.

An empty copy isn't the same as an empty network. Before the first sync, every
`is not set` check says yes, even for players who already have money elsewhere. So
skNetwork refuses writes during that time rather than let you overwrite good data.

Guard anything that runs early with `network is synced`, or do the work in
`on network sync`. See [Sync and events](Sync-and-Events).

## Reads can be slightly old

Your server answers reads from its own copy. When another server writes, the change
goes to the proxy, comes back to you, and your server applies it on its next tick. A few
milliseconds on one machine, never instant.

So this shows the old number:

```applescript
atomically add 50 to {?coins::%uuid of player%}
send "You now have %{?coins::%uuid of player%}% coins"
```

Use `and wait` and read the proxy's answer instead:

```applescript
atomically add 50 to {?coins::%uuid of player%} and wait
send "You now have %the atomic result% coins"
```

## Never read a value and then change it

This is the most common mistake, and the reason skNetwork exists.

```applescript
# WRONG
if {?coins::%uuid of player%} >= 100:
	remove 100 from {?coins::%uuid of player%}
```

If two servers run this at the same moment, both read 100, both think there's enough,
and both take 100 away. Use [Atomic changes](Atomic-Changes) so the proxy does the check
and the subtraction together.

A plain `remove` has no floor and will go negative. Always add `without going below 0`
when you're spending money.

## What can be changed atomically

`atomically` only works on a single network variable. Not on:

- local variables like `{_x}`, because they never leave the server
- lists like `{?coins::*}`
- normal variables like `{coins}` with no prefix

`add` and `remove` need numbers. The `set ... if it is ...` forms take any type.

## Lists work differently

A list name ending in `::*` can only be deleted over the network:

```applescript
delete {?online::lobby::*}
```

You can't set `{?online::lobby::*}` to something directly. The proxy refuses it.

Normal list use is fine, because Skript turns it into single writes:

```applescript
add player's name to {?online::%network server name%::*}
remove player's name from {?online::%network server name%::*}
```

Deleting a large list is slow. See [Speed](#speed) below.

## Some values cannot travel

A value has to be turned into bytes on one server and read back on another. Not every
Skript type survives that. Item types carrying item meta are one known example.

If a server can't read a value, that variable is missing from its copy and a warning
appears in its console. Other servers aren't affected.

Numbers, text, dates, and true or false all travel fine.

## Every server needs the same versions

All servers must run the same skNetwork jar. The proxy checks this when a server
connects and refuses it with a clear message if the versions differ.

They should also run the same Skript version and the same plugins. If one server has a
plugin the others don't, values from that plugin can't be read anywhere else.

## Cracked servers and offline mode

skNetwork works fine on cracked servers. It never looks at who a player is.

The catch is UUIDs. A premium player's UUID comes from Mojang. A cracked player's UUID
is built from their name, so the two are different.

That matters as soon as you key data the normal way:

```applescript
set {?coins::%uuid of player%} to 100
```

If some servers run in online mode and others don't, the same person counts as two
players with two balances. Use the same mode everywhere. Mixing them is what causes
this, not skNetwork.

Keying by player name avoids it but brings a worse problem: a player who changes their
name loses everything.

## A timeout is not a failure

`atomically ... and wait` has three answers, not two:

| Answer | Meaning |
|---|---|
| succeeded | The proxy applied the change. |
| refused | The proxy did not apply it. Nothing happened. |
| timed out | No answer came back. It may or may not have been applied. |

Only a refusal proves nothing happened. On a timeout you don't know, so don't give the
reward and don't tell the player they weren't charged. The default wait is 5 seconds and
can be changed with `atomic-timeout` in the config.

## "and wait" is a delay

`and wait` stops your trigger and continues it later, exactly like Skript's own `wait`
effect. The normal delay rules apply:

- you can't cancel the event after that line
- it doesn't belong inside a function
- `on death` and similar events are already over by the time it continues

## Nothing is saved on the game server

Network variables never touch a game server's disk. They aren't in `variables.csv` and
they aren't backed up there.

When a game server restarts, its copy is empty until the proxy fills it again. That's
normal and takes a moment.

## The proxy's data

The proxy writes every change to `plugins/skNetwork/network.csv` and reads it back on
restart. If you set `log: none` it keeps nothing, so every restart starts empty and all
network variables are lost. Testing only.

The file grows as you write. The proxy rewrites it now and then to drop old lines,
keeping one backup as `network.csv.bak`.

skNetwork isn't a database. It stores and shares values, that's all. For something like
the top 10 balances, your script has to loop the whole list and work it out.

## Names and prefixes

The prefix in skNetwork's config and the pattern in Skript's `config.sk` have to agree.
If they don't, Skript sends the wrong variables to skNetwork and you get a console
warning.

You can't use `#` as a prefix. It starts a comment in `config.sk`, so the pattern line
would be cut in half and Skript would send skNetwork every variable on the server. When
skNetwork sees a `#` it switches network variables off on that server, keeps writing to
local disk, and tells you to change the prefix.

The prefix is stripped before a name is sent, so two servers using different prefixes
still share the same data.

## Two servers cannot share a name

Every game server needs its own `server-name`. If two share one:

- both get the same pushed scripts
- both write to the same names, so `{?online::lobby::*}` gets entries from both

The proxy warns you when it notices, but it can't fix it.

## Pushed scripts are replaced, not merged

`plugins/Skript/scripts/network/` on a game server belongs to skNetwork. Every push
overwrites it, and any file the proxy no longer has is deleted. Edit the copy on the
proxy instead. See [Script sharing](Script-Sharing).

A single file above 512 KB is skipped, and the whole library stops at 16 MB. Both can be
changed in the proxy config.

## Speed

Reading is free, so read as much as you like.

Writing isn't. Every write is a message to the proxy, and the proxy handles writes one at
a time so they can't conflict. A script that writes in a loop every tick slows the whole
network down, not just its own server.

```applescript
# bad: one message per player per tick
every tick:
	loop all players:
		set {?last::%uuid of loop-player%} to now
```

Deleting a large list is the slowest single thing you can do. The proxy has to check
every variable it holds, and no other write happens while it does. Avoid it on lists with
thousands of entries during busy times.

A large first sync is spread over several ticks so it doesn't freeze the server, but it
still takes time.

## Security

The connection between the game servers and the proxy is plain TCP. No encryption. The
token is sent as normal text.

Anyone who can reach the port and knows the token can read and change every network
variable you have. That's why `bind: 127.0.0.1` is the default: it only allows
connections from the same machine.

If your servers are on different machines, put them on a private network or a VPN. Don't
open port 25580 to the internet.

Anyone who can put files in `plugins/skNetwork/scripts/` on the proxy can run code on
every game server. Treat that folder like console access.

There are no per variable permissions. Any script on any connected server can read and
write any network variable.

## Things skNetwork does not do

- send players between servers
- send chat or messages between servers
- share anything other than variables and `.sk` files
- work without a proxy
- work with variables that have no prefix

## See also

- [Setup](Setup) for installing and configuring both halves.
