# Placeholders

Foliate works with [PlaceholderAPI](https://github.com/PlaceholderAPI/PlaceholderAPI) in both directions, and only when it is installed.

## Expose a value

Register it in the `PlaceholderRegistry`, which does not depend on any placeholder plugin. `FoliatePlugin` creates one registry, with a `Logger`, and gives it to the modules that need it. A feature's placeholders are one class, `<Feature>Placeholders`, in its `placeholder` package (`ArchitectureTest` checks the name and the place). The profile's, `modules/profile/placeholder/ProfilePlaceholders.java`, is given what it reads through its constructor, a function rather than the module, and registers its placeholders:

```java
public final class ProfilePlaceholders {

    private final Function<UUID, Optional<PlayerProfile>> profiles;

    public ProfilePlaceholders(Function<UUID, Optional<PlayerProfile>> profiles) {
        this.profiles = profiles;
    }

    /** Registers the placeholders, and gives what unregisters them. */
    public PlaceholderRegistry.Registration register(PlaceholderRegistry registry) {
        return registry.register("joins", player -> player == null
                ? null
                : profiles.apply(player.getUniqueId()).map(profile -> String.valueOf(profile.joins())).orElse(null));
    }
}
```

The module registers them in `enable()`, keeps what `register` returns, and calls its `unregister()` in `disable()`, as `ProfileModule` does:

```java
private volatile PlaceholderRegistry.@Nullable Registration joinsPlaceholder;

@Override
public void enable() {
    joinsPlaceholder = new ProfilePlaceholders(this::find).register(placeholders);
}

@Override
public void disable() {
    PlaceholderRegistry.Registration joins = joinsPlaceholder;
    if (joins != null) {
        joins.unregister();
        joinsPlaceholder = null;
    }
}
```

With PlaceholderAPI installed it becomes `%foliate_joins%`. Returning `null` means "no value".

- Names are case-insensitive, and each can be registered once: `register` throws `IllegalArgumentException` for a name already taken, rather than let two parts of the plugin replace each other's value.
- `unregister()` removes this registration and no other: calling it twice does nothing, and it leaves alone a placeholder that another module registered later under the same name.
- A value function that throws gives no value. The failure is logged once, with its stack trace, and again only after the placeholder has worked in between; it never reaches PlaceholderAPI, which would print it at every request.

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
