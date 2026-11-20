# Testing

There are two kinds of test, because one cannot do the other's job.

## Unit tests

```bash
./gradlew build
```

runs them with JUnit and [MockBukkit](https://github.com/MockBukkit/MockBukkit), a fake server. They are fast and cover logic: configuration, messages, commands, modules.

They run everything on **one thread**, so they prove nothing about thread safety.

### Testing something that schedules

Code that schedules depends on the `Schedulers` interface. In tests, give it `ManualSchedulers` from the test sources: nothing runs until the test says so.

```java
ManualSchedulers schedulers = new ManualSchedulers();
ScoreboardModule scoreboard = new ScoreboardModule(plugin, schedulers, config, messages, boards, check);
scoreboard.enable();

server.addPlayer("Alex");
schedulers.tick(1);

assertEquals("Foliate", board.title);
assertEquals(List.of("entity"), schedulers.contextsUsed());
```

| Method | Use |
| --- | --- |
| `tick(n)` | advance time by `n` ticks, running what comes due |
| `contextsUsed()` | which kind of context each task was given to: the only way to check the right one was chosen |
| `retire(entity)` | make an entity count as gone, like a player who is disconnecting |
| `pendingTasks()` | how many tasks are still scheduled |

MockBukkit's own schedulers cannot cancel a task, which is why timers need this fake.

## The smoke test

```bash
./gradlew runFolia -PselfTest=true
```

starts a real Folia server, lets the plugin test itself, stops the server, and fails unless everything went well. It checks that:

- each scheduler context runs on the right thread;
- an entity timer stops when cancelled;
- a teleport requested from another thread moves the entity;
- work for a removed entity is rejected;
- the commands are registered and run, the database answers, and every module reloads;
- every expected module is enabled, and the plugin logged no error.

CI runs it on every pull request, with and without the optional plugins. `./gradlew runServer -PselfTest=true` does the same on Paper.

It needs the Minecraft EULA accepted like any other run. The build and release workflows pass `-PacceptEula=true` instead of editing `run/eula.txt`; remove those steps from `.github/workflows/` if you do not agree to the EULA.

### Extend it

Add a step to the chain in `SelfTest#run`. When you add a module the smoke test should insist on, add its name to `expectedModules` in `build.gradle.kts`.

### What it cannot see

On its own it connects no player. That is the next section.

## With a connected client

CI also runs `.github/scripts/client-test.sh`. It starts the test server with `-PselfTest=true -PclientTest=true`, which puts the server in offline mode and makes the self-test wait for a player, then joins with the real Minecraft client, run headlessly by [HeadlessMC](https://github.com/headlesshq/headlessmc) with an offline account (HeadlessMC only allows one in CI, and `-PclientTest` refuses to run outside it). There are two visits, as the same player: a client set to English, then one set to French (`-PclientLanguages`). For each, the self-test checks that:

- the client reports the language it was set to;
- every module that implements `PlayerCheck` did its part for the player: the scoreboard has a board, the profile is loaded, saved and counted again on the return, the messages are in the player's language (a player must not be served the default language's text when their own has one);
- the example menu opens, when zMenu is installed;
- the client is still connected a few seconds later;
- after the player is kicked, no module kept anything of them.

To check something else for a connected player, implement `PlayerCheck` in the module: `problemWith(player, visit)` after the join, `problemAfterQuit(id, name)` after the quit; each returns a sentence about what is wrong, or `null`. The self-test never has to know the module.

### The variant that types

One variant (hooks on, `typed` true) runs a **Fabric** client with the mod [hmc-specifics](https://github.com/headlesshq/hmc-specifics), which lets the script write into HeadlessMC's shell through a pipe, and makes the client type `/foliate menu` (`-PclientTyped`). The self-test then waits for that command from the player in each visit and checks the menu is open: hearing a command proves little, since the server hears it before it checks the permission. The script fails if the typed command was not reported once per visit.

### Things to know

- The job downloads the Minecraft client from Mojang, and falls under the EULA like the smoke test: remove it from the workflow if you do not agree.
- Pinned: the HeadlessMC launcher jar and the hmc-specifics jar, each by version and SHA-256. Not pinned: the Fabric installer and loader that HeadlessMC resolves at run time, and the Minecraft client, so a new Fabric release can change the typed variant without a change of ours.
- When you change the Minecraft version in `gradle/libs.versions.toml`, the script follows it, but `SPECIFICS_VERSION` and `SPECIFICS_SHA256` in `.github/scripts/client-test.sh` must be changed with it (the jar is named after the Minecraft version), and the cache key changes by itself.
- A headless client draws nothing, so what the screen shows is not checked. Clicking in a menu is not covered: the client's `click` command logs the coordinates it was given but the server saw no inventory click ([#56](https://github.com/pkhemae/foliate/issues/56)).

## On MySQL and MariaDB

`ProfileStorageOnMysqlTest` runs the profile storage through the plugin's own `Database` and migrations against a real server. It runs only when `FOLIATE_TEST_MYSQL_PORT` is set (so `./gradlew build` skips it), against the database `foliate_test` whose plugin tables it drops: point it at a throwaway one. CI starts MySQL 8.4 and MariaDB 11.4 and fails if a test was skipped.

## The renamed template

CI renames the template (`renameTemplate`), checks that nothing of its name is left in the files or their names, and builds and tests the result. In a plugin made from the template that job has nothing to do and skips itself; you can delete it.
