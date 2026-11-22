# Getting started

## Requirements

A JDK to launch Gradle. Gradle downloads Java 25, which the plugin is compiled with, if you do not have it.

## Build

```bash
./gradlew build
```

compiles the plugin, runs the tests, and writes two jars to `build/libs/`. The one **without** `-plain` in its name is the one to install on a server: it contains the bundled libraries.

It also writes a third jar, in `build/server-test/`, whose name ends in `-server-test`: the plugin plus its [server test](Testing#the-smoke-test), which the smoke test installs instead of the plugin. **Never put it on a server**: it loads the spawn chunk, reloads every module and stops the server.

## Run on a test server

```bash
./gradlew runFolia
```

starts a Folia server in `run/` with the plugin, PlaceholderAPI and zMenu installed. On first start the server stops and asks you to accept the [Minecraft EULA](https://aka.ms/MinecraftEULA) in `run/eula.txt`; or add `-PacceptEula=true` to the command, which accepts it for you (CI does). To type commands, join with a client or change the port, see [Debugging](Debugging).

| Command | What it does |
| --- | --- |
| `./gradlew runFolia` | Folia server with the optional plugins |
| `./gradlew runFolia -Phooks=false` | Folia server without PlaceholderAPI and zMenu |
| `./gradlew runServer` | Paper server |
| `./gradlew runFolia -PacceptEula=true` | the same, accepting the EULA without editing `run/eula.txt` |
| `./gradlew runFolia -PserverTest=true` | the [smoke test](Testing): the server gets the server test jar instead of the plugin's, the plugin tests itself, then the server stops |

Always check a change on Folia, not only with `./gradlew build`: Paper and the unit tests run everything on one thread and cannot see a threading mistake.

## What you get on the server

- `/foliate info`: the plugin version, the server and the enabled modules.
- `/foliate reload`: reloads the configuration, the messages, the menus and the scoreboard.
- `/foliate menu`: opens the example menu, when zMenu is installed.
- `/foliate profile [player]`: shows a player's profile (first seen, joins).
- `plugins/Foliate/config.yml`, `messages.yml`, `inventories/` and `data.db`.

## How the code is organised

```
dev.foliate
├── FoliatePlugin        the entry point: everything is created and wired here, by hand
├── PluginConfig         the content of config.yml, composed from the settings of each part
├── core/                reusable infrastructure
│   ├── scheduler/       Schedulers, TaskContext
│   ├── module/          Module, ModuleManager
│   ├── config/          ConfigService, which loads any settings class
│   ├── message/         MessageService
│   ├── storage/         Database, Migrations, StorageSettings, SqlErrors
│   ├── command/         RootCommand, Subcommand, SubcommandProvider, PlayerTarget
│   ├── placeholder/     PlaceholderRegistry
│   ├── player/          PlayerStore: data kept per player, loaded before they exist and saved in order
│   ├── yaml/            Yaml, the one YAML dialect for the plugin's files
│   └── io/              FileErrors: a short reason for a file error, without its path
├── contracts/           what features offer each other: interfaces and value types (none yet)
├── modules/             the features: scoreboard, profile (with its subcommand)
├── hooks/               integrations with other plugins: placeholderapi, zmenu (with its subcommand)
└── commands/            the subcommands about the whole plugin: info, reload
```

That is `src/main/java`, the plugin. The server test the smoke test runs is in `src/serverTest/java`, out of the plugin jar: `ServerTest` and `ServerTestPlugin` in `dev.foliate.servertest`, and one check per module in that module's package (see [Testing](Testing)).

Dependencies are passed through constructors. There are no static singletons and no injection framework: `FoliatePlugin#start` is the one place that shows what depends on what. See [Architecture](Architecture) for the rules behind this layout, and [Laying out a feature](Architecture#laying-out-a-feature) for the one layout every feature follows inside its package.

Next: [Folia for Bukkit developers](Folia-for-Bukkit-developers) if you come from Bukkit or Paper, then [Scheduling](Scheduling).
