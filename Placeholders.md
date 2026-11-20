# Placeholders

Foliate works with [PlaceholderAPI](https://github.com/PlaceholderAPI/PlaceholderAPI) in both directions, and only when it is installed.

## Expose a value

Register it in the `PlaceholderRegistry`, which does not depend on any placeholder plugin:

```java
placeholders.register("joins", player -> player == null
        ? null
        : profiles.find(player.getUniqueId()).map(profile -> String.valueOf(profile.joins())).orElse(null));
```

With PlaceholderAPI installed it becomes `%foliate_joins%`. Returning `null` means "no value".

A placeholder can be requested from any thread, including a region that does not own the player. Its function must only read thread-safe state, such as a concurrent cache, and must never touch the world or do I/O.

## Use other plugins' placeholders

In any message or scoreboard line:

```yaml
greeting: "<prefix>Welcome <papi:player_name>, rank <papi:vault_rank>"
```

The value is inserted as text, never parsed as MiniMessage, so a value cannot inject tags. Without PlaceholderAPI the tag is left as written.

Its legacy colour codes are honoured: `&` and `§` codes, and both hexadecimal notations, `&#rrggbb` and `&x&r&r&g&g&b&b`. PlaceholderAPI returns a value as the expansion gives it, without translating anything, and the most common coloured values, rank prefixes from a permissions plugin (`%vault_prefix%`, `%luckperms_prefix%`), are stored with `&` codes. Without this, players would see `&c[Admin]` instead of a red prefix.

The cost is the one every Bukkit plugin pays with `translateAlternateColorCodes('&', ...)`: an `&` followed by a code character is taken as a code, so a value such as `R&D` loses its `D`, which turns what follows light purple. An `&` followed by anything else, as in `Tom & Jerry`, stays as text. `PlaceholderApiHook#toComponent` does the conversion.

Third-party expansions run on whichever thread renders the message, and PlaceholderAPI gives no guarantee that they are safe on Folia away from the player's region. Render a message that may contain `<papi:...>` for a player from that player's own scheduler.

## Built-in placeholders

| Placeholder | Value |
| --- | --- |
| `%foliate_version%` | the plugin version |
| `%foliate_joins%` | how many times the player has joined |
