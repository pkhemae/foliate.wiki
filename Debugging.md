# Debugging and trying it by hand

The unit tests and the smoke test cannot show you everything: a command's output, what a player sees, a handler reacting to a real action. This page is how to run the plugin on a real Folia server by hand, look at what it does, and find out why it does not do what you meant.

## Start a server

```bash
./gradlew runFolia
```

builds the plugin, then starts a Folia server in `run/` with it. The plugin's files are in `run/plugins/<YourPlugin>/` (`config.yml`, `messages.yml`, the database), the log is `run/logs/latest.log`, and the world, `server.properties` and the rest are in `run/` as on any server. Delete `run/` to start from scratch.

The first start needs the [Minecraft EULA](https://aka.ms/MinecraftEULA) accepted. Either write `eula=true` in `run/eula.txt`, or pass `-PacceptEula=true` to Gradle (it is what CI does):

```bash
./gradlew runFolia -PacceptEula=true
```

`runFolia` gives the server 2 region threads (`threaded-regions.threads` in `run/config/paper-global.yml`, set from `testServerRegionThreads` in `build.gradle.kts`). Left to itself, Folia takes half the cores, and **below ten cores it ticks every region on one thread**: two players far apart would then never run at the same time, and a mistake about shared state could stay hidden. A real server below ten cores also ticks all its regions on one thread, unless `threaded-regions.threads` is set in its own `config/paper-global.yml`.

The server listens on the default port. To use another one (two servers at once, or a port already taken), create `run/server.properties` with `server-port=25581` before the first start; the server fills in the rest.

## Type commands in the console

The server reads the terminal you started it from, so you can type commands as in any server console. **Wait a few seconds after the "Done" line**: a command typed in the first moments can fail with a `NullPointerException` in the command source (the world is not fully up yet) and works ten seconds later.

```text
foliate info          your plugin's commands run from the console too
list                  who is online
op Alex               make a player an operator
stop                  stop the server (the plugin saves its data)
```

Prefer `stop` to Ctrl+C: it lets the plugin disable cleanly and save its data. A `stop` during `/foliate reload` cuts the reload short: the modules not reloaded yet keep their previous state, and the console says so as information, not as an error.

A subcommand hidden from the console (one whose `isAvailableTo` asks for a player sender) answers "Incorrect argument for command" there: it is hidden, not broken. A subcommand that acts on a player, such as the example menu, says so from the console instead; run it as a player with `execute as <player> run foliate menu`. And do not start the server with its input redirected from `/dev/null` (as CI does for the smoke test): you could not type `stop`. To drive it from a script, give it a pipe you keep open.

## Join with a real client

A normal Minecraft client joins `localhost`. The server checks your account by default (`online-mode=true`), so you need to own the game, as everywhere.

For a throwaway test, `online-mode=false` in `run/server.properties` lets any name join, including a second "player" on the same machine. Use it only on your own machine, never on a server others can reach.

Remember that the server does not know you are an operator until you `op` yourself: a command with the default permission `op` (such as `/foliate info`) answers "unknown command" to a player who is not.

## Edit, reload, restart

| You changed | Do |
| --- | --- |
| `config.yml`, `messages.yml`, menus | Edit the file in `run/plugins/<YourPlugin>/`, then run `/<command> reload`: no restart. A mistake is reported in one line and the previous state is kept. |
| The Java code | Stop the server and start `./gradlew runFolia` again: it rebuilds the jar. A plugin is not hot-swapped. |
| A database script | Never edit a script that has run; add a new one (see [Storage and player data](Storage-and-player-data)). To start over on a test server, delete the database file in `run/plugins/<YourPlugin>/`. |

## Attach a debugger

```bash
./gradlew runFolia --debug-jvm
```

starts the server **suspended**, listening for a debugger on port 5005. Attach from your IDE ("Remote JVM Debug", host `localhost`, port 5005), and the server continues. A breakpoint in a handler stops the thread it runs on. The other regions keep ticking, but a thread stopped for long can make the server's watchdog complain, so keep it short.

## Read a threading error

The mistake Folia punishes is touching something from a thread that does not own it. It looks like this (changing a block from an async task):

```text
[ERROR]: [TickThread] Thread failed main thread check: Cannot modify world asynchronously, context=[thread=Thread[#95,Folia Async Scheduler Thread #3,4,main],class=java.lang.Thread], world=minecraft:overworld, block_pos=BlockPos{x=0, y=100, z=0}
[ERROR]: [YourPlugin] Unhandled exception in scheduled task
java.lang.IllegalStateException: Thread failed main thread check: Cannot modify world asynchronously, ...
    at ...
    at com.example.yourplugin.YourModule.something(YourModule.java:42)
```

How to read it:

1. **The thread name** (`Folia Async Scheduler Thread #3`) is where your code was: async here. `Region Scheduler Thread` is a region, `Server thread` startup or shutdown.
2. **The message** says what you touched (`modify world`, a block position) and why it is refused.
3. **The first line of the stack that is your class** is the culprit. Everything above it is Folia.
4. The fix is to move the work to the context that owns what it touches (see [Folia for Bukkit developers](Folia-for-Bukkit-developers) and [Scheduling](Scheduling)).

`Unhandled exception in scheduled task` comes from the template's `Schedulers`, which logs what `execute`, `runLater` and `runTimer` fail with. Work started with `run` or `supply` gives its failure to the returned future instead: if you do not handle it, it **vanishes**. When a task seems not to run, look there first.

Some failures are logged once rather than every time, so that the console stays readable: a scoreboard that cannot be drawn ("The scoreboard of Alex could not be drawn and is left as it was") is not logged again until a board draws or the plugin reloads, and a database that stops answering logs one line when the saves start failing and one when they succeed again (see [Storage and player data](Storage-and-player-data)). The scoreboard's line carries the stack trace that names the culprit.

Calling `BukkitScheduler` gives a bare `java.lang.UnsupportedOperationException` with a stack trace that ends in `runTask` or `runTaskLater`: use `Schedulers`.

## See what the server is doing

Folia bundles the [spark](https://docs.papermc.io/paper/profiling) profiler: `spark profiler start` in the console, then `spark profiler stop`, gives a report of where the time goes, per thread.

## What the automatic tests add

`./gradlew runFolia -PserverTest=true` starts the same server with the server test jar in place of the plugin jar, lets the plugin check itself and stops: a minute, no human needed. It does not connect a player, so it cannot see what needs one; the CI job that joins with a headless client does, but only runs in CI (see [Testing](Testing)). What you can check by hand here, with a real client, is what players see and do.
