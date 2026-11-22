# Scheduling

Folia has no main thread: the world is cut into **regions** (groups of nearby chunks) that tick in parallel, each on its own thread, and only a region's thread may touch the entities and blocks it owns. This page is about how to work with that using the template's `Schedulers`. New to Folia? Read [Folia for Bukkit developers](Folia-for-Bukkit-developers) first; for the details, the official [Folia overview](https://docs.papermc.io/folia/reference/overview/) and Paper's guide to [supporting Folia](https://docs.papermc.io/paper/dev/folia-support/).

## Choose a context

Everything the plugin schedules goes through `Schedulers`, and `BukkitScheduler` is never used (on Folia it throws `UnsupportedOperationException`). Pick the context that owns what you touch:

| What you touch | Context | Notes |
| --- | --- | --- |
| A player or any entity | `schedulers.entity(entity)` | Follows the entity wherever it goes, and only runs while the entity is loaded. |
| Blocks and chunks at a location | `schedulers.region(location)` | Not for entities: `region(entity.getLocation())` looks right and is a threading bug. |
| Time, weather, game rules | `schedulers.global()` | |
| Files, the network, a database | `schedulers.async()` | Never touches the world. |

## Run work

| Method | Failures | Use it when |
| --- | --- | --- |
| `execute`, `runLater`, `runTimer` | logged for you | fire and forget |
| `run`, `supply` | handed to the returned future, **not logged** | you need the result, or want to chain |

`executeOrRun` runs the work immediately when the caller already owns the context, and schedules it otherwise.

In an entity context, `execute` and `executeOrRun` throw `EntityRetiredException` straight away when the entity is already gone, rather than dropping the work silently; once the plugin is disabled, the server refuses global and async tasks with `IllegalPluginAccessException`.

Which one: to **tell** someone something, use `executeOrDrop`. It is `executeOrRun` for work that has no point once there is nobody to do it for: when the entity is gone or the plugin is disabled, it drops the task and returns `false` instead of throwing, and any other failure still throws. `true` only means the task ran or was accepted: Folia still skips an accepted task if the entity goes, or the plugin is disabled, before it runs. To **know** that the work happened, use `run` and handle the failure of the future.

If you chain on `run` or `supply`, handle the failure: otherwise it vanishes, and whoever waits for a reply waits forever. When the entity a task was bound to is gone, the future fails with `EntityRetiredException` (the cause of a `CompletionException` in chained stages) instead of hanging.

### After a delay

```java
// Five seconds after the player joined, on the region that owns them at that moment.
schedulers.entity(player).runLater(Duration.ofSeconds(5), () -> messages.send(player, "welcome.later"));
```

Delays are given as a `Duration` and become whole ticks (rounded down, never less than one tick). `Ticks.duration(n)` from Adventure gives a delay in ticks. `runLater` returns a `TaskHandle`: `cancel()` it if the work becomes pointless. If the player has left when it comes due, the task is dropped.

`runLater` and `runTimer` never throw `EntityRetiredException`: when the entity is already gone, they return a handle that is already cancelled (`isCancelled()` is true), and the task never runs.

### Repeating work

"Every 30 seconds, for every online player" is **one timer per player**, started on join and cancelled on quit, on the player's own scheduler: it then follows them from region to region and stops by itself when they are removed. Do not run one timer that loops over `getOnlinePlayers()`: it would touch every player from one thread.

```java
private static final Duration PERIOD = Duration.ofSeconds(30);

public void start(Player player) {
    TaskHandle timer = schedulers.entity(player)
            .runTimer(PERIOD, PERIOD, () -> messages.send(player, "ticker.tick"));
    if (timer.isCancelled()) {
        // The player left before the timer could start: nothing to repeat.
        return;
    }
    TaskHandle previous = timers.put(player.getUniqueId(), timer);
    if (previous != null) {
        previous.cancel();
    }
}

public void stop(Player player) {
    TaskHandle timer = timers.remove(player.getUniqueId());
    if (timer != null) {
        timer.cancel();
    }
}
```

This is the heart of a feature's domain class, which keeps `Map<UUID, TaskHandle> timers` in a `ConcurrentHashMap`. Its listener, in the feature's `listener` package, calls `start` from `onJoin` and `stop` from `onQuit`; its module calls `start` for the players already online in `enable()` (a reload or a late start), and has every timer cancelled in `disable()` (see [Laying out a feature](Architecture#laying-out-a-feature)). The scoreboard is a complete one: `Scoreboards` keeps the timers, `ScoreboardListener` calls its `show` and `hide`, and `ScoreboardModule` starts and stops it. To change what the timer does, change the lambda; to run something for **the server** (not per player), use a timer on `schedulers.global()` or `schedulers.async()` instead.

The message `ticker.tick` is a key like any other: add it to `messages.yml`. Two traps. A timer runs until it is cancelled: cancel yours in `disable()` (cancelling needs no scheduler). `onDisable` cancels the plugin's timers when the plugin stops, but `disable()` is also what undoes a module that failed halfway through `enable()` while the plugin runs on. And in unit tests MockBukkit's own scheduler cannot cancel a task, so test timers with `ManualSchedulers`, and do not load the real plugin in a test of something else when it starts timers of its own (see [Testing](Testing)).

Teleport with `schedulers.teleport(entity, location)`: `Entity#teleport` is broken on Folia. It is safe from any thread, and completes with `false` when the teleport is refused or the entity is gone.

## In a command

A command runs on the region of whoever typed it, so it may only touch its own sender directly. Each case below hops to the right context, works there, and comes back to the sender.

**Another player.**

```java
String name = target.getName(); // read before leaving the thread that may read it
schedulers.entity(target)
        .run(() -> target.setFoodLevel(20))
        .whenComplete((done, error) -> {
            if (error == null) {
                reply(sender, "fed", name);
            } else if (cause(error) instanceof EntityRetiredException) {
                reply(sender, "gone", name); // they logged out first
            } else {
                logger.error("feed failed", cause(error));
                reply(sender, "failed");
            }
        });
```

**A block elsewhere.** Do not ask for a block in a chunk that is not loaded: that loads the chunk on the spot, blocking the region, and generates it if nobody ever went there.

```java
schedulers.region(location)
        .supply(() -> location.isChunkLoaded()
                ? Optional.of(location.getBlock().getType())
                : Optional.<Material>empty())
        .whenComplete((type, error) -> /* report to the sender */);
```

**World-wide state.**

```java
schedulers.global().supply(world::getFullTime).whenComplete((time, error) -> /* report */);
```

**A file.**

```java
schedulers.async().run(() -> save(path, text)).whenComplete((done, error) -> /* report */);
```

In these snippets `cause(error)` unwraps a `CompletionException` to the exception inside it, and `reply` is the helper below.

### Coming back to the sender

`schedulers.sender(sender)` is the context a sender expects replies on: its own region for a player, the global region for the console.

```java
// dropped when the sender logged out meanwhile, or the plugin is stopping: nobody to tell
schedulers.sender(sender).executeOrDrop(() -> messages.send(sender, key));
```

## State your modules share

Whatever a module keeps in a field is read by several threads at once. The template uses two patterns:

- **An immutable snapshot replaced as a whole**, for the configuration and the messages: a reload builds a complete new object and publishes it in one step.
- **A concurrent collection of immutable values**, for the profile cache.

## At shutdown

`onDisable` cancels the plugin's timers first, then disables the modules. From then on nothing runs for the plugin:

- the server throws on new global and async tasks, and on new delayed or repeating region and entity ones;
- what it still accepts (`execute` and `run` in a region or entity context) and what was queued before is skipped when its turn comes. The server does it for entity tasks; `FoliaSchedulers` does it for region and global ones, which Folia would still run;
- a future waiting on a skipped task may never complete: do not wait on one in `disable()`.

So what `Module#disable` has left to do, such as saving data, runs synchronously, on the thread that calls it, and must not touch the world. A task already running when the plugin is disabled finishes; when only the plugin is disabled and the regions still tick, it runs alongside `disable()`. See "When the plugin is disabled" in [Modules](Modules).

## Testing

`ManualSchedulers` replaces `Schedulers` in unit tests, and the smoke test checks the real thing on a Folia server. See [Testing](Testing).
