# Folia threading

On Folia there is no main thread. Each region of loaded chunks ticks on its own thread, and so do the event handlers and commands that concern it. Three rules follow.

## 1. Touch a thing only from the thread that owns it

Everything goes through `Schedulers`. Pick the context that owns what you touch:

| What you touch | Context | Why |
| --- | --- | --- |
| A player or any entity | `schedulers.entity(entity)` | It follows the entity from region to region, and only runs while the entity is loaded. |
| Blocks and chunks at a location | `schedulers.region(location)` | The location belongs to one region. Not for entities. |
| Time, weather, game rules | `schedulers.global()` | World-wide state belongs to the global region. |
| Files, the network, a database | `schedulers.async()` | Blocking work must never run on a tick thread. |

`BukkitScheduler` must never be used: it does not work on Folia.

### The four cases, in a command

A command runs on the region of whoever typed it. That thread owns the sender and nothing else.

In the snippets below, `reply` is the helper shown further down, and `cause(error)` unwraps a `CompletionException` to the exception inside it.

**Another player.** They may be in a region another thread is ticking right now.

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

**A block elsewhere.** Even reading it must happen on its region. Do not ask for a block in a chunk that is not loaded: that loads the chunk on the spot, blocking the region, and generates it if nobody ever went there.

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

### Coming back to the sender

Reply on the context the sender lives on. `schedulers.sender(sender)` gives it: the sender's own region for a player, the global region for the console.

```java
try {
    schedulers.sender(sender).executeOrRun(() -> messages.send(sender, key));
} catch (EntityRetiredException gone) {
    // the sender logged out meanwhile: nobody to tell
}
```

### `run`/`supply` versus `execute`

| Method | Failures | Use it when |
| --- | --- | --- |
| `execute`, `runLater`, `runTimer` | logged for you | fire and forget |
| `run`, `supply` | handed to the returned future, **not logged** | you need the result or want to chain |

If you chain on `run` or `supply`, handle the failure: otherwise it vanishes and whoever waits for a reply waits forever. When the entity a task was bound to is gone, the future fails with `EntityRetiredException` (as the cause of a `CompletionException` in chained stages) instead of hanging.

Teleport with `schedulers.teleport(entity, location)`: `Entity#teleport` is broken on Folia.

## 2. Shared state must be thread-safe

Anything a module keeps in a field is read by several threads at once. Two patterns cover almost everything:

- **An immutable snapshot replaced as a whole.** The configuration and the messages work this way: a reload builds a complete new object and publishes it in one step, so a reader sees either the old one or the new one.
- **A concurrent collection of immutable values.** The profile cache is a `ConcurrentHashMap` of records.

Never a plain `HashMap` or a mutable object shared between threads.

## 3. Nothing can be scheduled while the plugin shuts down

Region threads are already stopped when `onDisable` runs. The server rejects new global and async tasks and silently drops region and entity ones, and a future waiting on such a task never completes. Whatever is left, such as saving data, has to run synchronously in `Module#disable`, and must not touch the world.

## Why a smoke test

Paper and unit tests run everything on one thread, so they cannot catch a violation of these rules. Only a Folia server can. See [Testing](Testing).
