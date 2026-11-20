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

Title and lines are MiniMessage. Available tags: `<player>`, `<online>`, and `<papi:...>` when PlaceholderAPI is installed. At most 15 lines. `/foliate reload` applies changes to everyone online.

## Add a tag

In `ScoreboardModule#draw`, add a resolver to the list:

```java
Placeholder.unparsed("world", player.getWorld().getName()),
```

`draw` runs on the player's own scheduler, so reading the player there is safe.

## How it stays safe on Folia

Each player's board is created, refreshed and removed only from that player's own scheduler. Join and quit events already run there; a reload hops to it. The map of boards is the only state shared between threads.

## Not verified

FastBoard does not officially declare Folia support. It initialises correctly on Folia 26.2, and a connected client in CI gets its board created and refreshed without error; a headless client draws nothing, so the picture itself has not been seen. If it turns out not to work, [scoreboard-library](https://github.com/vytskalt/scoreboard-library) declares Folia support and can replace it behind the `ScoreboardDisplay` interface.
