# skNetwork

skNetwork shares Skript variables and scripts between every server on a BungeeCord or
Velocity network. Put a `?` in front of a variable name and it's live everywhere.

```applescript
# on the lobby
set {?coins::%player%} to 100

# on survival, no extra code
send "You have %{?coins::%player%}% coins"
```

Reading costs nothing. Your server answers from its own copy. Only writes go to the
proxy.

It also knows who is on which server, and can reach them from anywhere:

```applescript
send network message "&aYou were paid $50." to network player "Notch"
send network title "&aWelcome back" to network player "Notch"
connect network player player to "survival"
```

It tells you when somebody joins, leaves, or changes server, on every server at once:

```applescript
on network server switch:
	broadcast "%event-networkplayer% went to %the new network server%"
```

![The proxy holds every network variable. Each game server keeps a copy in memory. Writes travel to the proxy, deltas come back to every server.](https://raw.githubusercontent.com/wiki/ahmadmsaleem/skNetwork/resources/img/architecture.png?v=2)

## Start here

- [Setup](Setup): install both halves and connect them.

## Guides

- [Network variables](Network-Variables): reading, writing, lists, naming.
- [Atomic changes](Atomic-Changes): counting and spending safely.
- [Network players](Network-Players): who is where, messages, titles, sounds, moving players, remote commands.
- [Sync and events](Sync-and-Events): startup rules and the six events.
- [Script sharing](Script-Sharing): push `.sk` files from the proxy.

## Reference

- [Syntax reference](Syntax-Reference): every condition, effect, expression and event on one page.
- [Configuration](Configuration): every option in both configs, plus the commands.
- [Examples](Examples): full scripts you can copy.
- [Limitations](Limitations): what skNetwork can't do.

## Links

- [GitHub](https://github.com/ahmadmsaleem/skNetwork)
