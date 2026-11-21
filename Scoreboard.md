# Scoreboard

Bukkit's scoreboard API does not work on Folia, so the scoreboard is drawn with packets through [FastBoard](https://github.com/MrMicky-FR/FastBoard), bundled in the plugin.

## Configure it

In `config.yml`:

```yaml
scoreboard:
  enabled: true
  # Ticks between two refreshes (20 ticks = 1 second).
  refresh-ticks: 20
  title: <aqua><bold>Foliate
  lines:
  - ''
  - '<gray>Player: <white><player>'
  - '<gray>Online: <white><online>'
  - ''
```

Title and lines are MiniMessage. Available tags: `<player>`, `<online>`, and `<papi:...>` when PlaceholderAPI is installed. At most 15 lines. `/foliate reload` applies changes to everyone online: the boards are redrawn at once, and only rebuilt when `refresh-ticks` changed, since rebuilding one makes it flicker. A `<papi>` tag without a placeholder shows as written.

## Add a tag

In `ScoreboardModule#draw`, add a resolver to the list:

```java
Placeholder.unparsed("world", player.getWorld().getName()),
```

`draw` runs on the player's own scheduler, so reading the player there is safe.

## Show a value that another feature owns

`draw` can add a tag for anything it can read, but the scoreboard may not import another feature (see [Architecture](Architecture)): the profile cache, a balance, a rank. Two ways, from the least to the most work:

1. **A placeholder.** Register it from the feature that owns the value, and use it in the scoreboard's lines with `<papi:...>`: nothing in `ScoreboardModule` changes. `ProfileModule` does this for the number of joins (`placeholders.register("joins", ...)`), so `<papi:foliate_joins>` works in `config.yml` as it is. It needs PlaceholderAPI to be installed, since the scoreboard reaches placeholders through it.
2. **A tag of its own.** Add a narrow interface to `contracts`, which the owning module implements, and give it to `ScoreboardModule` in its constructor; then add the tag in `draw`:

   ```java
   // contracts/profile/JoinCounts.java
   public interface JoinCounts {
       /** The joins of an online player, from the cache; empty when not loaded. Never blocks. */
       OptionalInt joins(UUID id);
   }

   // ProfileModule implements JoinCounts
   @Override
   public OptionalInt joins(UUID id) {
       return find(id).map(profile -> OptionalInt.of(profile.joins())).orElseGet(OptionalInt::empty);
   }

   // in ScoreboardModule#draw
   Placeholder.unparsed("joins", String.valueOf(joinCounts.joins(player.getUniqueId()).orElse(0))),
   ```

   Pass the module that implements the interface in `FoliatePlugin`. It works without PlaceholderAPI, and the interface is how any feature reads another's data (see [Architecture](Architecture)).

## How it stays safe on Folia

Each player's board is created, refreshed and removed only from that player's own scheduler. Join and quit events already run there; a reload hops to it. The map of boards is the only state shared between threads.

## Not verified

FastBoard does not officially declare Folia support. It initialises correctly on Folia 26.2, and a connected client in CI gets its board created and refreshed without error; a headless client draws nothing, so the picture itself has not been seen. If it turns out not to work, [scoreboard-library](https://github.com/vytskalt/scoreboard-library) declares Folia support and can replace it behind the `ScoreboardDisplay` interface.
