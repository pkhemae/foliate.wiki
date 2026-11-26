# Modules

A module is a self-contained part of the plugin with a lifecycle. Everything in Foliate is one: the configuration, the messages, the database, the scoreboard, each hook.

```java
public final class GreetingModule implements Module {

    private final MessageService messages;

    public GreetingModule(MessageService messages) {
        this.messages = messages;
    }

    @Override
    public String name() {
        return "greeting"; // shown in logs and in /foliate info
    }

    @Override
    public void enable() {
        // register listeners (see Events), start timers (see Scheduling)
    }

    @Override
    public void reload() {
        // re-read what was loaded at startup
    }

    @Override
    public void disable() {
        // undo enable(); flush data
    }
}
```

Register it in `FoliatePlugin#start`, after the modules it depends on:

```java
modules.register(new GreetingModule(messages));
```

A module takes what it needs in its constructor (the `Plugin` to register listeners with, `Schedulers`, `MessageService`, a supplier of its settings) and never reaches for it elsewhere.

The module class is the feature's entry point, alone in the feature's own package, and only wires it: the logic goes in the feature's concepts, packages named after parts of its domain (`board/` for the scoreboard), and the subcommands, listeners, placeholders, settings and SQL in the `command/`, `listener/`, `placeholder/`, `config/` and `storage/` packages below it. Every feature follows that layout, and its names, and `ArchitectureTest` checks it: see [Laying out a feature](Architecture#laying-out-a-feature).

## What do you want your module to do?

| It should | Read |
| --- | --- |
| React to something a player does or that happens in the world | [Events](Events) |
| Do something every so often, or after a delay | "After a delay" and "Repeating work" in [Scheduling](Scheduling) |
| Add a subcommand: write it in the module's `command` package and have the module implement `SubcommandProvider` | [Commands](Commands) |
| Have settings an administrator can change | [Configuration](Configuration) |
| Say something to players, in a text an administrator can change or translate | [Messages](Messages) |
| Keep data per player, or any data, in a database | [Storage and player data](Storage-and-player-data) |
| Be checked on a real server | [Testing](Testing) |

## The rules of the lifecycle

| Method | Runs on | Notes |
| --- | --- | --- |
| `enable()` | the server startup thread | Throwing leaves this module off without affecting the others; `disable()` is then called to undo a partial start. |
| `reload()` | the thread that asked, never a tick thread | May do blocking I/O. A failed reload must leave the previous state in place. A wait must be interruptible: see below. |
| `disable()` | whichever thread disables the plugin: the shutdown thread when the server stops | Nothing scheduled from now on runs. Do what is left synchronously (blocking to save data is fine), and do not touch the world. |

Modules are enabled in registration order and disabled in reverse.

## When the plugin is disabled

`onDisable` cancels the plugin's timers first, then disables the modules. Whether the regions still tick then depends on why the plugin is disabled:

- **The server stops.** The regions have stopped ticking: nothing of yours runs alongside `disable()`.
- **Only the plugin is disabled**, by Paper's `/reload`, a plugin manager, or after a failed start. The regions tick on. No new event or task reaches the plugin, but one already under way on a region thread may still be running while `disable()` runs, and `disable()` may itself be called from a tick thread.

So the state a module shares with its events and tasks stays thread-safe until the end, and `disable()` must not leave behind what such code could still add. The scoreboard is the example: a join handled on a player's thread while the module is disabled could add a board after `disable()` has removed them all, so `Scoreboards`, which holds the boards, keeps a `running` flag, and whichever of the two comes last removes that board.

## A reload cut short by a shutdown

When the plugin is disabled during `/foliate reload`, the thread running the reload is interrupted, and the shutdown waits for the module being reloaded to return. A module whose `reload()` waits, for a region or anything else, waits interruptibly and, once interrupted, gives up at once: it keeps its previous state, throws, and leaves the interrupt status set. On Folia, a reload that waited for a region without giving up would hold the server's stop until its own timeout, since the regions have stopped:

```java
try {
    swap.get(10, TimeUnit.SECONDS); // a CompletableFuture from schedulers.global().run(...)
} catch (InterruptedException e) {
    // The plugin is being disabled: keep the previous state and the interrupt status.
    Thread.currentThread().interrupt();
    throw e;
}
```

`Menus#reload`, in `hooks/zmenu/menu/`, is the complete version, which also makes sure that a swap starting after the reload gave up never happens. The modules after the interrupted one are not reloaded: they keep their state, are reported as failed, and the console says, as information, that the reload was stopped by the shutdown. A reload asked for once the shutdown has begun is refused, and `/foliate reload` sends no reply once the plugin is disabled.

## Required modules

A module that returns `true` from `required()` stops the plugin when it fails to enable, or when it declines to run (below): the plugin cannot work without it, whatever the reason. The configuration and the messages are required.

Each module has its own `name()`: the logs, the reload report and `/foliate info` tell them apart by it, and registering a second module with the same name fails at startup.

## Declining to run

A module that has nothing to do in the current setup throws `ModuleSkippedException` from `enable()`. It is logged as information, not as an error:

```java
if (!enabled.getAsBoolean()) { // a supplier of the setting, given to the module by FoliatePlugin
    throw new ModuleSkippedException("the greeting is turned off in config.yml");
}
```

## Reporting failures

Throw a **checked** exception with a message an administrator can act on for a problem you anticipated, such as an invalid file: only its message is logged and shown. Anything unchecked is treated as a bug and logged with its stack trace.
