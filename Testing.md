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
SidebarModule sidebar = new SidebarModule(plugin, schedulers, config, messages, boards, check);
sidebar.enable();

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
- the command is registered, the database answers, and every module reloads;
- every expected module is enabled, and the plugin logged no error.

CI runs it on every pull request, with and without the optional plugins. `./gradlew runServer -PselfTest=true` does the same on Paper.

It needs the Minecraft EULA accepted like any other run. The build and release workflows pass `-PacceptEula=true` instead of editing `run/eula.txt`; remove those steps from `.github/workflows/` if you do not agree to the EULA.

### Extend it

Add a step to the chain in `SelfTest#run`. When you add a module the smoke test should insist on, add its name to `expectedModules` in `build.gradle.kts`.

### What it cannot see

On its own it connects no player. That is the next section.

## With a connected client

CI also runs `.github/scripts/client-test.sh`. It starts the test server with `-PselfTest=true -PclientTest=true`, which puts the server in offline mode and makes the self-test wait for a player, then joins with the real Minecraft client, run headlessly by [HeadlessMC](https://github.com/headlesshq/headlessmc) with an offline account (HeadlessMC only allows one in CI, and `-PclientTest` refuses to run outside it). The self-test then checks that:

- every module that implements `PlayerCheck` did its part for the player (the sidebar has a board, the profile is loaded and saved);
- the example menu opens as the player, when zMenu is installed;
- the client is still connected a few seconds later;
- after the player is kicked, no module kept anything of them.

To check something else for a connected player, implement `PlayerCheck` in the module: `problemWith(player)` after the join, `problemAfterQuit(id, name)` after the quit; each returns a sentence about what is wrong, or `null`. The self-test never has to know the module.

The job downloads the Minecraft client from Mojang and falls under the EULA like the smoke test: remove it from the workflow if you do not agree. A headless client draws nothing, commands are run as the player and not typed by one, and a second join is not exercised ([#56](https://github.com/pkhemae/foliate/issues/56)).
