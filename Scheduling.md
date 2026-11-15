# Scheduling

Folia has no main thread: regions of the world tick in parallel. This page is about how to work with that using the template's `Schedulers`. For how Folia itself works, read the official [Folia overview](https://docs.papermc.io/folia/reference/overview/) and Paper's guide to [supporting Folia](https://docs.papermc.io/paper/dev/folia-support/).

## Choose a context

Everything the plugin schedules goes through `Schedulers`, and `BukkitScheduler` is never used. Pick the context that owns what you touch:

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

In an entity context, `execute` and `executeOrRun` throw `EntityRetiredException` straight away when the entity is already gone, rather than dropping the work silently: catch it where "nobody to tell" is an acceptable outcome.

If you chain on `run` or `supply`, handle the failure: otherwise it vanishes, and whoever waits for a reply waits forever. When the entity a task was bound to is gone, the future fails with `EntityRetiredException` (the cause of a `CompletionException` in chained stages) instead of hanging.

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
try {
    schedulers.sender(sender).executeOrRun(() -> messages.send(sender, key));
} catch (EntityRetiredException gone) {
    // the sender logged out meanwhile: nobody to tell
}
```

## State your modules share

Whatever a module keeps in a field is read by several threads at once. The template uses two patterns:

- **An immutable snapshot replaced as a whole**, for the configuration and the messages: a reload builds a complete new object and publishes it in one step.
- **A concurrent collection of immutable values**, for the profile cache.

## At shutdown

Nothing can be scheduled while the plugin shuts down: global and async tasks are rejected, region and entity tasks are dropped, and a future waiting on one never completes. So what `Module#disable` has left to do, such as saving data, runs synchronously and must not touch the world. See [Modules](Modules).

## Testing

`ManualSchedulers` replaces `Schedulers` in unit tests, and the smoke test checks the real thing on a Folia server. See [Testing](Testing).
