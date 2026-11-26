# Testing

There are several kinds of test, because none can do the others' job:

| Kind | Where it runs | It sees | It cannot see |
| --- | --- | --- | --- |
| [Unit tests](#unit-tests) | on your machine, one thread, a fake server (MockBukkit) | logic: configuration, messages, commands, modules | threading, a real server |
| [The smoke test](#the-smoke-test) | a real Folia server, no player | the right thread for each context, the plugin starting, commands registered, no error logged | anything that needs a player |
| [A connected client](#with-a-connected-client) | CI only: a real, headless Minecraft client joins a real server | join, quit, rejoin, a typed command, what each module did for the player | what the screen shows, clicks in a menu |
| [MySQL and MariaDB](#on-mysql-and-mariadb) | CI only | the profile storage on real database servers | the whole plugin on them |

By hand, [Debugging](Debugging) covers the rest.

## Unit tests

```bash
./gradlew build
```

runs them with JUnit and [MockBukkit](https://github.com/MockBukkit/MockBukkit), a fake server. They are fast and cover logic: configuration, messages, commands, modules.

They run everything on **one thread**, so they prove nothing about thread safety.

### Testing something that schedules

Code that schedules depends on the `Schedulers` interface. In tests, give it `ManualSchedulers` from the test sources: nothing runs until the test says so. This is the test of a module that tells a player something when they break a block (the whole example is on the [Events](Events) page):

```java
ManualSchedulers schedulers = new ManualSchedulers();
TallyModule tally = new TallyModule(plugin, schedulers, messages);
tally.enable();

server.getPluginManager().callEvent(new BlockBreakEvent(block, player));
schedulers.tick(1); // runs what the handler scheduled

assertEquals("Blocks broken: 1", plain(player.nextComponentMessage()));
```

| Method | Use |
| --- | --- |
| `tick(n)` | advance time by `n` ticks, running what comes due |
| `contextsUsed()` | which kind of context each task was given to: the only way to check the right one was chosen |
| `retire(entity)` | make an entity count as gone, like a player who is disconnecting |
| `pendingTasks()` | how many tasks are still scheduled |

MockBukkit's own schedulers cannot cancel a task, which is why timers need this fake. **A timer started by something that MockBukkit runs for real makes unrelated tests fail** with "Already mocking": it cannot cancel it when the test ends. So test a module's timers in its own test with `ManualSchedulers`, and never start the real plugin in a test of something else.

`ManualSchedulers` also records which context each piece of work was given to, in order: `contextsUsed()` returns `async`, `global`, `region` or `entity`. It is how a test checks that work went to the right thread, as `AdministrationCommandsTest` does for the reload: run off the tick threads, then answered from the player's region, or the global one for the console.

To check what an administrator reads in the console, give the class under test a `RecordingLogger` (`dev.foliate.testing`) instead of `NOPLogger`: `lines()` returns each message, formatted, after its level (`WARN config.yml: 'leftover' is not a setting of this plugin...`).

### Testing a command

Run the command through a Brigadier dispatcher, as a player:

```java
@BeforeEach
void setUp() throws Exception {
    server = MockBukkit.mock();
    plugin = MockBukkit.createMockPlugin();
    PluginYml.registerPermissions(server); // the permissions and defaults of your plugin.yml
    MessageService messages = new MessageService(
            directory, getClass().getClassLoader()::getResourceAsStream, NOPLogger.NOP_LOGGER);
    messages.enable(); // without it a message is shown as its key; it copies messages.yml into directory
    dispatcher = TestCommands.dispatcher(new PingCommand(messages)); // /foliate, with this subcommand only
}

@Test
void pingAnswersToWhoMayUseIt() throws Exception {
    PlayerMock player = server.addPlayer("Alex");

    dispatcher.execute("foliate ping", new CommandSource(player));

    assertEquals("[Foliate] Pong", TestCommands.plain(player.nextComponentMessage()));
}
```

- **`CommandSource`** (in `dev.foliate.testing`) is the `CommandSourceStack` MockBukkit does not give you. `new CommandSource(player)` is a player typing the command, `new CommandSource(server.getConsoleSender())` the console.
- **`/execute as`**: give the dispatcher a minimal `execute as <player name> run ...` with `TestCommands.registerExecuteAs(dispatcher, server)`, and type it: `dispatcher.execute("execute as Alex run foliate ping", new CommandSource(server.getConsoleSender()))`. As on the server, the requirements are checked with the source as typed, and the executor only changes when the command runs. Do not build a `CommandSource` with the executor already set: it passes checks that the server does not. `MenuCommandTest` and `ProfileCommandTest` do this.
- **`PluginYml.registerPermissions(server)`** reads the permissions of the generated `plugin.yml`, defaults included, without starting your plugin. Without it every `execute` throws a `CommandSyntaxException` for lack of permission, with no hint why. **Do not use `MockBukkit.load(YourPlugin.class)` for this**: it starts the plugin's modules, and their listeners and timers then react to every player the test adds.
- **A command the sender may not use** throws `CommandSyntaxException` (the same "unknown command" a player gets): `assertThrows`.
- **Grant a permission** with `player.addAttachment(plugin, PingCommand.PERMISSION, true)`; make an operator with `player.setOp(true)`.
- **A command with an argument** is `dispatcher.execute("foliate pay Sam 4", source)`; suggestions are `dispatcher.getCompletionSuggestions(dispatcher.parse("foliate pay S", source)).get()`.
- Messages come out as raw keys when `messages.enable()` was not called. `directory` is a `@TempDir Path` of the test class.

The test sits next to its subcommand, in the same package: `ProfileCommandTest` (in `modules/profile/command`) has more than a dozen of these, `AdministrationCommandsTest` covers `info` and `reload`, and `core.command.RootCommandTest` covers how the command is assembled.

### When a test fails after you added something

| You added | Test that fails | Do |
| --- | --- | --- |
| a setting, or changed a default | `PluginConfigTest#freshInstallWritesTheReferenceFile` | update `src/test/resources/config-reference.yml` ([Configuration](Configuration)) |
| a migration | tests that build the database | append the script to `ProfileModule.MIGRATIONS` (or your module's list, gathered in `FoliatePlugin.MIGRATIONS`): the tests read it |
| an edit to a migration that shipped, or a renamed one | `DatabaseUpgradeTest` | put the old script back and append a new one ([Storage and player data](Storage-and-player-data#databases-of-earlier-versions)) |
| a permission | `PluginYmlTest#theCodeAndThePluginYmlNameTheSamePermissions` | a `PERMISSION` constant next to the subcommand **and** the node in `build.gradle.kts` |
| a `messages.send(..., "key")` | `MessageKeysTest` | add the key to `src/main/resources/messages.yml`, or fix its spelling |
| a class in a new package | `ArchitectureTest` | add `package-info.java` with `@NullMarked` (it checks that too); keep to the layering ([Architecture](Architecture)) |
| code that can give or take `null` | the compilation, `[NullAway]` | every package is `@NullMarked`: mark what may be null with `@Nullable` (from `org.jspecify.annotations`), or make sure it is not. NullAway checks the plugin and the server test; unit tests are left out |
| anything | the compilation, a `[CheckName]` warning | Error Prone found a likely bug (an ignored future, a comparison by identity...): fix it, or assign a future nobody needs to `_` |
| a listener or a timer in the plugin | other tests, "Already mocking" | do not start the real plugin in tests ([above](#testing-a-command)) |

## The smoke test

```bash
./gradlew runFolia -PserverTest=true
```

starts a real Folia server with the server test jar instead of the plugin jar, lets the plugin test itself, stops the server, and fails unless everything went well. It checks that:

- each scheduler context runs on the right thread;
- an entity timer stops when cancelled, and stops by itself, without staying among the timers the plugin keeps, when its entity is removed;
- a teleport requested from another thread moves the entity;
- work for a removed entity is rejected;
- two regions 10,000 blocks apart tick at the same time, on two threads (`distantRegionsTickInParallel`): an entity timer in each, each run on its own region, and the two seen running at once;
- the commands are registered and run, the database answers, and every module reloads;
- every expected module is enabled, and the plugin logged no error.

CI runs it on every pull request, with and without the optional plugins. `./gradlew runServer -PserverTest=true` does the same on Paper.

The Folia test server runs **2 region threads**. Before each start, `runFolia` writes `threads: 2` under `threaded-regions` in `run/config/paper-global.yml` (`testServerRegionThreads` in `build.gradle.kts`): only that line on an existing file, and only that section on a fresh one, which the server completes on its first start with a warning that the file has no version. Without it, Folia would tick every region on one thread below ten cores, which covers CI runners and most laptops: nothing would run in parallel, and `distantRegionsTickInParallel` fails with one thread. The step loads chunks 5,000 blocks on each side of spawn, so the run allows 90 seconds in all, for a fresh world on a slow runner.

It needs the Minecraft EULA accepted like any other run. The build and release workflows pass `-PacceptEula=true` instead of editing `run/eula.txt`; remove those steps from `.github/workflows/` if you do not agree to the EULA.

### Where it lives

The server test is not in the plugin. It is a Gradle source set of its own, `src/serverTest/java`, compiled against the plugin:

| Class | What it does |
| --- | --- |
| `servertest/ServerTestPlugin` | extends `FoliatePlugin`. The plugin calls `started(Parts)` at the end of `onEnable` and `failedToStart(String)` when it gives up; both do nothing in the plugin. Here the first starts the server test, the second logs the failure and stops the server, so the run fails at once instead of waiting for its timeout |
| `servertest/ServerTest` | the steps, run on the real server |
| `servertest/PlayerCheck` | what a module's check implements, for [a connected client](#with-a-connected-client) |
| `ProfileCheck`, `ScoreboardCheck` | one check per module, each in the package of the module it checks (`modules/profile`, `modules/scoreboard`) |
| `core/scheduler/SchedulerChecks` | what the server test asks of `FoliaSchedulers` beyond its interface (whether a timer is still kept), from the scheduler's package |
| `core/player/PlayerStoreChecks` | what the check of any module that keeps a `PlayerStore` shares: a store is a part of a module and has no check of its own |

The task `serverTestJar` builds `build/server-test/…-server-test.jar`: the plugin jar, entry for entry, plus the server test, with a `plugin.yml` whose `main` is `ServerTestPlugin`. So the smoke test runs exactly what is released, and what is released contains no test code. `runFolia` and `runServer` install that jar with `-PserverTest=true` and the plugin jar otherwise; `./gradlew build` builds it too (`check` depends on it), so a server test that no longer compiles fails the build. **Never install it on a server**: it loads the spawn chunk, reloads every module and stops the server.

### Extend it

Add a step to the chain in `ServerTest#run`, in `src/serverTest/java`; it runs on the real server, on the scheduler you give it. When you add a module the smoke test should insist on, add its name to `expectedModules` in `build.gradle.kts`: a module that silently failed to start then fails the run, which is the reminder.

```java
.thenCompose(ignored -> schedulers.global().run(this::pingIsRegistered))
```

```java
private void pingIsRegistered() {
    check(server.dispatchCommand(server.getConsoleSender(), "foliate ping"), "'foliate ping' is not registered");
}
```

A check that cannot fail proves nothing: after writing one, break the thing it checks (comment out the registration) and see the run go red, then put it back. The smoke test also fails on any `ERROR` of your plugin in the log, whatever the step.

What it does **not** see is whatever needs a player: a join handler, a command's output, a listener reacting to a block break. Run those by hand ([Debugging](Debugging)); to have a connected client check them in CI, see below.

### What it cannot see

On its own it connects no player. That is the next section.

## With a connected client

CI also runs `.github/scripts/client-test.sh`. It starts the test server with `-PserverTest=true -PclientTest=true`, which puts the server in offline mode and makes the server test wait for a player, then joins with the real Minecraft client, run headlessly by [HeadlessMC](https://github.com/headlesshq/headlessmc) with an offline account (HeadlessMC only allows one in CI, and `-PclientTest` refuses to run outside it). There are two visits, as the same player (`VISITS` in the script, `-PclientVisits` for Gradle): a player who joins, then the same one coming back. For each, the server test checks that:

- every module that has a check did its part for the player: the scoreboard has a board, the profile is loaded, saved and counted again on the return;
- the example menu opens, when zMenu is installed;
- the client is still connected a few seconds later;
- after the player is kicked, no module kept anything of them.

### Check a module for a connected player

A module's check is a class that implements `PlayerCheck`: `problemWith(player, visit)` is called after the join, `problemAfterQuit(id, name)` after the quit (its default returns `null`). Each returns a sentence about what is wrong, naming the player, or `null`. Both run off the tick threads: they may block, and must not touch the world or the player's body. `ServerTest` never has to know the module.

`ScoreboardCheck` is the shortest example. Yours takes three steps:

1. **In the module, a package-private accessor** for what the check needs, such as `ScoreboardModule#hasBoard(UUID)`, which asks `Scoreboards`. It stays out of the module's public API. It goes on the module, in the feature's own package, where the check lives too, rather than on a class below it, a role or a concept such as `Scoreboards` in `board/`: the module passes the question on (see [Laying out a feature](Architecture#laying-out-a-feature)).
2. **The check, `<Feature>Check`, in the module's package but in `src/serverTest/java`**, for instance `src/serverTest/java/dev/foliate/modules/tally/TallyCheck.java`. Being in the same package is what lets it call the accessor; being in this source set keeps it out of the plugin jar. Do not give it a `package-info.java`: the module's covers the package, and a second would be a duplicate entry in the jar (`ArchitectureTest` and `serverTestJar` both refuse it). A package that exists only in `src/serverTest` needs its own, with `@NullMarked`, like any other.
3. **Register it by hand** in `ServerTestPlugin#checks`, which creates one check per enabled module of that type:

   ```java
   modules.enabledOf(TallyModule.class).forEach(tally -> checks.add(new TallyCheck(tally)));
   ```

A check can have unit tests like any other class: `src/test` sees the server test's classes, and `ScoreboardModuleTest` tests `ScoreboardCheck`. A module that keeps data in a `PlayerStore` can reuse `PlayerStoreChecks` (loaded, saved, gone after the quit), as `ProfileCheck` does.

When you delete a module, delete its check and its line in `ServerTestPlugin` too: the server test no longer compiles otherwise, and `./gradlew build` fails in `compileServerTestJava`.

### The variant that types

One variant (hooks on, `typed` true) runs a **Fabric** client with the mod [hmc-specifics](https://github.com/headlesshq/hmc-specifics), which lets the script write into HeadlessMC's shell through a pipe, and makes the client type `/foliate menu` (`-PclientTyped`). The server test then waits for that command from the player in each visit and checks the menu is open: hearing a command proves little, since the server hears it before it checks the permission. The script fails if the typed command was not reported once per visit.

### Things to know

- The job downloads the Minecraft client from Mojang, and falls under the EULA like the smoke test: remove it from the workflow if you do not agree.
- Pinned: the HeadlessMC launcher jar and the hmc-specifics jar, each by version and SHA-256. Renovate does not bump them, since it cannot compute the checksum of a release's file: the comment at the top of `client-test.sh` says how to bump a version and its checksum together, by hand. Not pinned: the Fabric installer and loader that HeadlessMC resolves at run time, and the Minecraft client, so a new Fabric release can change the typed variant without a change of ours.
- When you change the Minecraft version in `gradle/libs.versions.toml`, the script follows it, but `SPECIFICS_VERSION` and `SPECIFICS_SHA256` in `.github/scripts/client-test.sh` must be changed with it (the jar is named after the Minecraft version), and the cache key changes by itself.
- A headless client draws nothing, so what the screen shows is not checked. Clicking in a menu is not covered: the client's `click` command logs the coordinates it was given but the server saw no inventory click ([#56](https://github.com/pkhemae/foliate/issues/56)).

## On MySQL and MariaDB

`ProfileStorageOnMysqlTest` runs the profile storage through the plugin's own `Database` and migrations against a real server, and `DatabaseUpgradeTest` starts there on the databases of earlier versions (see [Storage and player data](Storage-and-player-data#databases-of-earlier-versions); on SQLite it runs in every build). Their MySQL tests run only when `FOLIATE_TEST_MYSQL_PORT` is set (so `./gradlew build` skips them), against the database `foliate_test` whose tables they drop: point them at a throwaway one. CI starts MySQL 8.4 and MariaDB 11.4 and fails if either class was skipped.

## The renamed template

CI renames the template (`renameTemplate`) with the configuration cache on, checks that nothing of its name is left in the files or their names, and builds and tests the result. It also checks that a name the task must refuse (a Java keyword once lower-cased) is refused and leaves the tree untouched. In a plugin made from the template that job has nothing to do and skips itself; you can delete it.
