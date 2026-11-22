# Folia for Bukkit developers

If you know Bukkit or Paper, this is the page to read first. It says what is different, the rules that follow, and where the template shows each one done right. The official [Folia overview](https://docs.papermc.io/folia/reference/overview/) and Paper's guide to [supporting Folia](https://docs.papermc.io/paper/dev/folia-support/) go further; this page is what you need to start.

## What is different

On Paper everything runs on one **main thread**: you can read or change any entity or block from any event, command or task that runs on it. Folia has no main thread. The loaded world is cut into **regions**, roughly groups of nearby chunks, and **each region ticks on its own thread, at the same time as the others**. A region *owns* the entities and blocks inside it, and only the thread of that region may read or change them. Regions merge and split as players move, so an entity can change owner from one tick to the next.

Three consequences shape every plugin:

1. **Code runs in parallel.** An event about a player in one region and an event about a player in another run at the same time, on different threads, and so do two commands. Anything your plugin keeps in a field is read and written by several threads at once.
2. **You may only touch what your thread owns.** Handling an event about a block, you may change that block. You may not change a player somewhere else, and you may not touch the world from a task that does not run on a region.
3. **There is also a global region** (time, weather, game rules, and the console's commands) and **async threads** (no world access at all, for files, the network and the database).

The template hides the mechanics behind `Schedulers`: you say which context owns what you touch, and the work runs there. [Scheduling](Scheduling) shows how.

## The rules

| Rule | Why | Instead |
| --- | --- | --- |
| Never use `BukkitScheduler`. | It does not exist on Folia: calling it throws `UnsupportedOperationException`. | `Schedulers` (see [Scheduling](Scheduling)) |
| Touch an entity only from its own scheduler. | Another thread may be changing it at that moment. | `schedulers.entity(entity)` |
| Touch blocks and chunks only from the region that owns them. | Same. | `schedulers.region(location)`. Not `region(entity.getLocation())` for an entity. |
| Never block a tick thread: no file, no network, no database, no `Future#get`. | It stalls every entity and block of the region, and the rest of the server notices. | `schedulers.async()`, and for the database the storage threads (see [Storage and player data](Storage-and-player-data)) |
| Make shared state thread-safe. | Events and commands run in parallel. | An immutable snapshot replaced as a whole, or a concurrent collection of immutable values |
| Teleport with `schedulers.teleport`. | A teleport can cross regions, and `Entity#teleport` is broken on Folia. | `schedulers.teleport(entity, location)` |
| Do not use the Bukkit scoreboard API. | It is not supported on Folia. | Packets, see [Scoreboard](Scoreboard) |
| Do nothing to the world in `onDisable`. | Nothing scheduled runs any more. When the server stops, the regions have stopped ticking too; when only the plugin is disabled (Paper's `/reload`, a plugin manager, a failed start), they tick on, and a task or event of yours already under way may still be running. | Save data, synchronously, and keep shared state thread-safe until the end; see [Modules](Modules) |
| Do not wait for a reply on a thread that the reply needs. | The console's commands run on the global region: `future.get()` there on work scheduled on the global region never ends. | Reply from the scheduler of whoever asked, see "Coming back to the sender" in [Scheduling](Scheduling) |

`ArchitectureTest` and the smoke test catch almost none of these rules: a threading mistake only shows on a real server, when that code runs. The code review has to catch the rest, and [Debugging](Debugging) shows what the mistake looks like.

## What it looks like when you break one

Changing a block from an async task:

```java
schedulers.async().run(() -> world.getBlockAt(0, 100, 0).setType(Material.STONE));
```

On a Folia server this is the log:

```text
[ERROR]: [TickThread] Thread failed main thread check: Cannot modify world asynchronously, context=[thread=Thread[#95,Folia Async Scheduler Thread #3,4,main],class=java.lang.Thread], world=minecraft:overworld, block_pos=BlockPos{x=0, y=100, z=0}
[ERROR]: [YourPlugin] Unhandled exception in scheduled task
java.lang.IllegalStateException: Thread failed main thread check: Cannot modify world asynchronously, ...
```

The thread name tells you where you were (`Folia Async Scheduler Thread`), the message tells you what you touched, and the stack trace under it lists your classes. The fix is to run the work on the owner:

```java
schedulers.region(location).run(() -> location.getBlock().setType(Material.STONE));
```

[Debugging](Debugging) shows how to find and read these.

## What is safe from any thread

The template reads very little off the owning thread, and it knows exactly what:

- the **name and the unique id** of a player (`ProfileCommand` reads them for a player named in a command), and the list of online players;
- **your own thread-safe state**: a concurrent map, an immutable snapshot, the profile cache;
- **`Schedulers`** itself: all its methods may be called from any thread.

Everything else goes through a scheduler first, including sending a message to a player: the template always hops to the player's scheduler before replying, which is safe by construction.

## EntityRetiredException

A player can log out between the moment you schedule work for them and the moment it would run. The entity's scheduler then has nobody to run it for, and says so with `EntityRetiredException`: thrown straight away by `execute` and `executeOrRun`, and delivered to the returned future by `run` and `supply`. It is not a bug, it is the normal outcome "that player is gone": use `executeOrDrop`, which drops the work instead, where nobody-to-tell is acceptable, and handle it in the future when someone waits for the result. [Scheduling](Scheduling) has both patterns.

## Where to see it done

| You want to | Look at |
| --- | --- |
| Handle an event | [Events](Events) |
| Act on another player from a command | "In a command" in [Scheduling](Scheduling) |
| Run something every few seconds for every online player | "Repeating work" in [Scheduling](Scheduling) |
| Keep data per player | [Storage and player data](Storage-and-player-data) |
| Check you got it right on a real server | [Testing](Testing) and [Debugging](Debugging) |
