skNetwork knows who is on every server, and can reach them from any other. Every game
server tells the proxy about itself, the proxy hands the whole picture to every server,
and your scripts read it from memory like any other network variable.

All of this is on by default. It can be turned off with `players: false` in the proxy
config, see [Configuration](Configuration#players).

## What each server reports

When a server syncs, and again one tick after every join and quit, it sends the proxy:

- its name, the same `server-name` that `network server name` returns
- its message of the day and Minecraft version
- its player limit
- the names of everyone online
- the names on its whitelist

Every five seconds it also sends the ping, address, display name, locale and playtime
of its own players, but only for the ones where something actually moved. See
[Details about a player](#details-about-a-player).

The proxy keeps the latest report from each server and sends the full set to every
server whenever any of it changes. A server that disconnects is removed straight away,
so a crash takes its players out of the list instead of leaving them there.

Reads answer from your server's own copy. Nothing goes over the network when a script
asks.

![Sequence diagram: Notch joins lobby, lobby sends SERVER_INFO a tick later, the proxy sends NETWORK_STATE to every server, and when lobby crashes the proxy sends a NETWORK_STATE without it.](https://raw.githubusercontent.com/wiki/ahmadmsaleem/skNetwork/resources/img/network-state.png?v=2)

## The networkplayer type

`network player` turns a name, a UUID, or a real player into somebody skNetwork can
look up and reach.

```applescript
set {_a} to network player "Notch"
set {_b} to network player player
set {_c} to network player "069a79f4-44e9-4726-a5be-fca90e38aaf5"
```

Every expression and effect on this page takes one, so these all work:

```applescript
send network message "&aHello." to network player "Notch"
send network message "&aHello." to network player player
send network message "&aHello." to network players all network players
```

Text that could not be a Minecraft name is not a player. Written as a literal,
`network player "hello world"` is a script error, so a typo shows up when the script
loads rather than at three in the morning. Coming from a variable it gives nothing, and
an effect aimed at nobody reaches nobody.

Names longer than Minecraft's own 16 characters are allowed, because Geyser and
Floodgate put a prefix in front of a Bedrock gamertag. A space is what marks text out as
not a name.

### What a UUID resolves to

The proxy tracks players by name, so a UUID has to be turned into a name before it can
be used. Your server does that from what it already knows: whoever is online here right
now, then its own player cache.

That covers a player who is on this server, and one who has been here before. It does
not cover somebody this server has never seen, even if another server is holding them
at that moment. For those, `network player "<uuid>"` finds nobody, and every expression
on this page is unset for them.

Use the name when you have it. Reach for the UUID form when a UUID is what your script
happens to be holding.

## Which servers are up

```applescript
send "Online: %all network servers%"
```

```applescript
if network server "survival" is online:
	send "Survival is up."
else:
	send "&cSurvival is down."
```

A server counts as online once it has finished its first sync. One that is still
starting up is not listed, because nothing sent to it would arrive yet.

Both forms take lists:

```applescript
if network servers "lobby" and "lobby2" are online:
	send "Both hubs are up."
```

Names are exact. `"Survival"` and `"survival"` are two different servers.

## Who is online

```applescript
send "%size of all network players% players on the network"
send "On the hubs: %network players on "lobby" and "lobby2"%"
```

```applescript
loop all network players:
	send "- %loop-value%"
```

An unknown server name gives an empty list, not an error.

To ask about one person rather than list everybody:

```applescript
if network player "Notch" is online:
	send "Notch is somewhere on the network."
```

This replaces the `{?online::%network server name%::*}` list you may have built by hand
in earlier versions. That list needed an `on network sync` block to survive a crash.
This one doesn't, because the proxy rebuilds it from what each server reports.

## Where a player is

```applescript
command /find <text>:
	trigger:
		set {_where} to network server of network player arg-1
		if {_where} is set:
			send "%arg-1% is on %{_where}%."
		else:
			send "%arg-1% is not online."
```

`network player arg-1`'s `network server` means the same thing. Player names are matched
without caring about case, so `"notch"` finds `Notch`.

While a player is moving between two servers, both may list them for a moment. The
answer is then the server that saw them most recently, which is the one they are
arriving on.

## Details about a player

```applescript
set {_who} to network player "Notch"
send "ping     %ping of network player {_who}%ms"
send "address  %ip of network player {_who}%"
send "name     %display name of network player {_who}%"
send "language %locale of network player {_who}%"
send "played   %playtime of network player {_who}%"
```

The server holding that player reports these, the proxy passes them on, and every other
server reads its own copy. Nothing waits on the wire.

`name of` and `uuid of` work the same way:

```applescript
send "%name of network player {_who}% is %uuid of network player {_who}%"
```

The proxy sends names, so a UUID is filled in from this server's own knowledge of that
player and is unset for somebody it has never seen.

A few things are worth knowing before you build on these.

Only what changed is sent, and a ping has to move by at least 5 milliseconds to count as
changed, so a ping is at most a few seconds old and moves in steps. Every player is sent
in full once a minute regardless, so nothing drifts for long.

Playtime is the count on the server holding them, and it is a baseline that every other
server counts up from on its own, so it stays accurate between reports.

Nothing is set for somebody nobody is holding. After a proxy restart there is a short
gap where a player is listed but their details are not filled in yet.

## Sending a message anywhere

```applescript
send network message "&aYou were paid $50." to network player "Notch"
```

The proxy finds which server holds that player and passes the message there. It is
rendered on the server the player is on, so colours, hover text and clickable parts
made with Skript's text syntax all survive the trip.

A player nobody is holding is skipped. Nothing waits for them to come online.

![Sequence diagram: survival sends PLAYER_ACTION with the message as JSON, the proxy looks up which server holds Notch and sends PLAYER_DELIVERY to lobby, which renders it. A player nobody holds is dropped.](https://raw.githubusercontent.com/wiki/ahmadmsaleem/skNetwork/resources/img/network-message.png?v=2)

```applescript
broadcast "&e%player% just won the event!" across the network
```

Every player on every server sees a broadcast, and every server prints it to its
console. `to the network` works as well as `across the network`.

Action bars work the same way:

```applescript
send network action bar "&cThe event starts in 10 seconds" to network players "Notch" and "eult"
send network action bar "&aServer restart in 5 minutes" to the whole network
```

### Titles

```applescript
send network title "&aWelcome back" with subtitle "&7You were away a while" to network player "Notch"
```

Leave the times out for Minecraft's own defaults, or set any of them:

```applescript
send network title "&cRestarting" across the network for 5 seconds with fade in 1 second and fade out 1 second
```

The subtitle is optional, so a title on its own is fine.

### Sounds

```applescript
play network sound "entity.player.levelup" to network player "Notch"
play network sound "block.note_block.pling" with volume 0.5 and pitch 2 across the network
```

The sound plays at that player's own location, so it follows them rather than coming
from a fixed point. Names are the ones `play sound` takes, so a resource pack sound
works if that player's server has the pack.

### Tab list header and footer

```applescript
set network tab list header of network player "Notch" to "&aMy Network"
set network tab list footer of network player "Notch" to "&7play.example.com"
set network tab list header to "&aMy Network" and footer to "&7play.example.com" across the network
```

Only the part you name changes, so setting a footer leaves the header alone. The server
holding that player may set its own afterwards, which replaces yours.

### Targeted is not the same as network wide

Every effect above comes in two shapes, and they behave differently when nobody matches.

```applescript
send network message "&aHi" to network player {_who}   # targeted
broadcast "&aHi" across the network                    # network wide
```

If `{_who}` is unset, offline, or a UUID this server cannot resolve, the targeted form
reaches nobody. It does not fall back to everybody. That matters most when the text is
private:

```applescript
# only the intended player sees this, whoever {_who} turns out to be
send network message "&aYour code is %{_code}%" to network player {_who}
```

Check first when it matters whether it arrived:

```applescript
if network player {_who} is online:
	send network message "&aYour code is %{_code}%" to network player {_who}
else:
	send "&cThey are not online."
```

## Moving a player

```applescript
connect network player player to "survival"
```

This is the one thing the proxy has to do itself. Nothing happens if the player isn't
on the network, or the server name isn't one the proxy has configured. Check first:

```applescript
command /survival:
	trigger:
		if network server "survival" is not online:
			send "&cSurvival is down right now."
			stop
		if network server of network player player is "survival":
			send "&eYou are already there."
			stop
		connect network player player to "survival"
```

`send network player ... to ...` means the same as `connect`. The server name has to be
the one the proxy knows, which is the name in the proxy's own server list, not
necessarily skNetwork's `server-name`. Keep the two the same and there is nothing to
think about.

## The server list ping

The proxy answers server list pings, so a script can decide what everyone looking at
your network in their server list sees.

```applescript
on network sync:
	set network motd to "&aMy Network &7| &fnow with skyblock"
	set network max players to 500

every 10 seconds:
	set network player count to size of all network players
```

Setting one sends it to the proxy, which answers every ping from then on without asking
any server. Reading comes from this server's own copy, so it costs nothing.

```applescript
send "The motd is %network motd%"
```

Reset one and the proxy answers that part of the ping exactly as it would without
skNetwork, from its own config:

```applescript
reset network motd
reset network max players
reset network player count
```

A value set here outlives a proxy restart. The proxy keeps them in
`plugins/skNetwork/ping.properties` and reads them back when it starts. Deleting that
file has the same effect as resetting all three.

`&` colour codes work in the motd. A `&` that isn't a colour code is left alone, so
`"Tom & Jerry"` shows as written.

`network player count` only changes the number in the server list. It has nothing to do
with `all network players`, which is always the real list.

## Running a command on another server

```applescript
execute command "save-all" on network server "survival"
execute command "whitelist reload" on the network
```

The command runs on that server's console. `on the network` runs it everywhere,
including the server the script is on.

This is off by default. Anyone who can write a script on one server would otherwise
have console on every server, so the proxy refuses until you set
`remote-commands: true` in its config. A refused command shows up in the proxy's log:

```
lobby tried to run 'op eult' on another server, but 'remote-commands' is off
in the proxy config.
```

With it on, every command is logged on the proxy with the server that sent it. Read
[Limitations](Limitations#security) before turning it on.

## When a server loses the proxy

Its copy of the network picture is cleared. `all network servers` is empty,
`network server ... is online` is false for everything, and messages can't be sent. It
all comes back with the next sync.

## Timing

The player list on the proxy changes one tick after a join or quit, plus the trip to
the proxy and back. A script that runs `network players` inside `on join` sees the
list from before that player arrived.

A message sent to a player who logs off, or switches server, in the same instant is
dropped. There is no queue and no retry.

Player details lag the player list. Someone who has just joined is listed before their
ping and locale arrive, which takes up to five seconds.

## Upgrading from 0.3.x

Three expressions changed type in 1.0.0, so that they hand back players rather than
text:

| Syntax | Was | Now |
|---|---|---|
| `all network players` | texts | networkplayers |
| `network players on %strings%` | texts | networkplayers |
| `network server of ...` | took `%strings%` | takes `%networkplayers%` |

Printing is unchanged, because a network player prints as their name:

```applescript
send "%all network players%"                    # same output as before
send "On the hubs: %network players on "lobby"%"  # same output as before
```

Two things do change. Storing the result now stores player objects:

```applescript
set {?online::*} to all network players   # stores players, not names
```

Write the names if that is what you meant:

```applescript
set {?online::*} to names of network players (all network players)
```

And `network server of "%player%"` now wants a player rather than text. The string still
converts, so old scripts keep working, but the clearer form is:

```applescript
set {_where} to network server of network player player
```

## See also

- [Syntax reference](Syntax-Reference) for every pattern on one page.
- [Sync and events](Sync-and-Events#on-network-player-join) for the join, quit and switch events.
- [Configuration](Configuration#players) for the `players` and `remote-commands` keys.
- [Examples](Examples#a-hub-command) for these in full scripts.
