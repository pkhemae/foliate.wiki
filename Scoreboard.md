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

Title and lines are MiniMessage. Available tags: `<player>`, `<online>`, and `<papi:...>` when PlaceholderAPI is installed. At most 15 lines. A board is drawn as soon as it is created, when the player joins, then every `refresh-ticks`. `/foliate reload` applies changes to everyone online: the boards are redrawn at once, and only rebuilt when `refresh-ticks` changed, since rebuilding one makes it flicker. A `<papi>` tag without a placeholder shows as written.

## Add a tag

In `Scoreboards#draw` (`modules/scoreboard/board/`), add a resolver to the list:

```java
Placeholder.unparsed("world", player.getWorld().getName()),
```

`draw` runs on the player's own scheduler, so reading the player there is safe.

## Show a value that another feature owns

`draw` can add a tag for anything it can read, but the scoreboard may not import another feature (see [Architecture](Architecture)): the profile cache, a balance, a rank. Two ways, from the least to the most work:

1. **A placeholder.** Register it from the feature that owns the value, and use it in the scoreboard's lines with `<papi:...>`: nothing in the scoreboard's code changes. The profile does this for the number of joins (`ProfilePlaceholders`, in `modules/profile/placeholder/`, registers `joins`), so `<papi:foliate_joins>` works in `config.yml` as it is. It needs PlaceholderAPI to be installed, since the scoreboard reaches placeholders through it.
2. **A tag of its own.** Add a narrow interface to `contracts`, which the owning module implements, and give it to `ScoreboardModule` in its constructor, which hands it to `Scoreboards` (nothing below the entry point reaches back to it, so the board gets the interface, not the module); then add the tag in `Scoreboards#draw`:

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

   // in Scoreboards#draw
   Placeholder.unparsed("joins", String.valueOf(joinCounts.joins(player.getUniqueId()).orElse(0))),
   ```

   Pass the module that implements the interface in `FoliatePlugin`. It works without PlaceholderAPI, and the interface is how any feature reads another's data (see [Architecture](Architecture)).

## When a board cannot be drawn

Placeholders run other plugins' code, which can fail. A board whose drawing fails is left as it was, and the failure is logged once, with the stack trace that points at the culprit: not again until a board draws again or the plugin reloads, rather than once per player on every refresh. MiniMessage itself turns a tag whose resolver throws an exception into plain text, so what reaches the scoreboard is mostly errors, such as a `NoClassDefFoundError` from a PlaceholderAPI expansion built against another version of its plugin, or a failure of the board library.

## How it stays safe on Folia

Each player's board is created, refreshed and removed only from that player's own scheduler. The join and the quit, which `ScoreboardListener` passes on to `Scoreboards`, already run there; a reload hops to it. The map of boards is the only state shared between threads, with `disable()`.

When only the plugin is disabled, the regions still tick (see [Modules](Modules)), and a refresh or a join on a player's thread can run while `disable()` removes the boards. A `running` flag keeps a board created at that moment from staying behind, and `FastBoardScoreboard` holds FastBoard's own lock while it draws, so that a draw does not interleave with the removal and does nothing on a deleted board.

## Not verified

FastBoard does not officially declare Folia support. It initialises correctly on Folia 26.2, and a connected client in CI gets its board created and refreshed without error; a headless client draws nothing, so the picture itself has not been seen. If it turns out not to work, [scoreboard-library](https://github.com/vytskalt/scoreboard-library) declares Folia support and can replace it behind the `ScoreboardDisplay` interface.
