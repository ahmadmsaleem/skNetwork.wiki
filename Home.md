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

![The proxy holds every network variable. Each game server keeps a copy in memory. Writes travel to the proxy, deltas come back to every server.](https://raw.githubusercontent.com/wiki/ahmadmsaleem/skNetwork/resources/img/architecture.png)

## Start here

- [Setup](Setup): install both halves and connect them.

## Guides

- [Network variables](Network-Variables): reading, writing, lists, naming.
- [Atomic changes](Atomic-Changes): counting and spending safely.
- [Sync and events](Sync-and-Events): startup rules and the two events.
- [Script sharing](Script-Sharing): push `.sk` files from the proxy.

## Reference

- [Configuration](Configuration): every option in both configs, plus the commands.
- [Examples](Examples): full scripts you can copy.
- [Limitations](Limitations): what skNetwork can't do.

## Links

- [GitHub](https://github.com/ahmadmsaleem/skNetwork)
