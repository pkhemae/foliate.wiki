# Architecture

The code is organised in layers with one rule: a part may depend on the parts below it, never on its neighbours.

```
FoliatePlugin, PluginConfig          know everything: they compose the plugin
        │
        ▼
modules/   hooks/   commands/        depend on contracts and core, never on each other
        │
        ▼
contracts/                           interfaces and value types features offer each other
        │
        ▼
core/                                knows nothing of the plugin
```

## What each part is

| Part | What it holds | Can depend on |
| --- | --- | --- |
| `core/` | Reusable infrastructure: scheduling, the module lifecycle, the command (`RootCommand`, `Subcommand`, `SubcommandProvider`, `PlayerTarget`), configuration loading, messages, the database, the machinery for per-player data, YAML | itself |
| `contracts/` | What one feature offers the others, one package each. Empty in the template, whose features need nothing from each other. Interfaces and value types only: the implementations stay in their module or hook | `core` and itself |
| `modules/` | The plugin's features, one package each: `scoreboard`, `profile`, each with its subcommands if it has any | `core`, `contracts` and itself |
| `hooks/` | Integrations with other plugins, one package each: `placeholderapi`, `zmenu` | `core`, `contracts` and itself |
| `commands/` | The subcommands about the plugin as a whole: `info`, `reload` | `core` and `contracts` |
| `FoliatePlugin`, `PluginConfig` | The composition root: they create the parts and wire them together | everything |

The server test is not a part of the plugin. It lives in its own source set, `src/serverTest/java`, is compiled against the plugin and may use any of it, and never goes into the plugin jar; nothing in `src/main` can see it. See [Testing](Testing).

## The rules

1. **`core` knows nothing of the plugin's features.** It never imports a module, a hook, a command, `contracts` or `PluginConfig`. A service of `core` that needs a setting, or a list of the plugin's data such as the database migrations, receives it from the caller.
2. **A feature never depends on another feature.** `modules/scoreboard` does not import `modules/profile`. Infrastructure that two features both need belongs in `core`. When a feature needs only to *use* (or to change one value of) what another one keeps, `contracts` holds a narrow interface that the other feature implements, such as a `Wallet` an economy module would offer: the one who needs it never imports the one who implements it. A subcommand of a feature is not another feature: it lives in the feature's `command` package and needs no contract.
3. **A contract is not infrastructure.** A contract such as a `Wallet` that an economy module offers is about a feature of this plugin, so it does not belong in `core`, which must stay reusable without knowing what the plugin does. That is why `contracts` is a layer of its own: it may name the plugin's features, `core` may not. It is not a public API for other plugins either: these are internal seams between the parts of this one, free to change with them.
4. **A module owns its settings.** Its settings class lives in its package and the module receives a supplier of it, so it never sees the rest of the configuration. See [Configuration](Configuration).
5. **Only the composition root wires things.** Dependencies are passed through constructors, in `FoliatePlugin#start`, which is the one place that shows what depends on what. There are no static singletons and no injection framework.

A feature is therefore a package (its `command`, `listener` and `storage` packages included, laid out as below) plus one line in `FoliatePlugin` and one field in `PluginConfig`, plus its contract in `contracts` when other features use it. Deleting it is described in [Making it yours](Making-it-yours); adding one in [Modules](Modules) and [Optional integrations](Optional-integrations).

## Laying out a feature

A feature is a module (`modules/<feature>`) or a hook (`hooks/<plugin>`). Whatever its size, every feature is laid out the same way, so that someone who has read one knows where to look in all the others:

```
modules/fly/
├── FlyModule.java      the entry point: wiring only
├── FlySettings.java    its section of config.yml, when it has one
├── FlySessions.java    the domain: what the feature holds and does
├── command/            FlyCommand, SpeedCommand: one class per subcommand
├── listener/           FlyListener
└── storage/            FlyRepository, and what only the SQL needs
```

- **The feature's own package** holds the entry point, the settings and the domain. The entry point builds the feature, follows `enable`, `reload` and `disable`, offers the subcommands and lists the `MIGRATIONS`, and holds no logic. The domain is what the feature keeps and does: its state, its rules, its records, its exceptions. The scoreboard is the example: `ScoreboardModule` only wires, and the boards (showing, hiding, drawing, the `running` flag) are `Scoreboards`.
- **`command/`** holds the subcommands, one class each (see [Commands](Commands)).
- **`listener/`** holds the listeners. A listener turns an event into a call on the domain and does nothing else: `ScoreboardListener` calls `Scoreboards#show` on a join and `Scoreboards#hide` on a quit.
- **`storage/`** holds the repository, and whatever only the SQL needs (see [Storage and player data](Storage-and-player-data)).

There is no other subpackage, and each of these three is made only when it gets a class: the scoreboard has no `command/`, the profile no `listener/`. There is no `util/`, `model/` or `service/` either. A record, a settings class or an exception stays in the feature's own package. A helper that knows nothing of the feature, such as finding a player by name or running work on a player's thread, belongs in `core`, where it is written once for every feature. A feature too large for one package is two features, which talk through `contracts`.

### Names

A class's name says which feature it belongs to and what role it has:

| What | Named | In the template |
| --- | --- | --- |
| the package | the feature's name, one lowercase word, which `name()` returns too | `profile`, `scoreboard`, `zmenu` |
| the entry point | `<Feature>Module`, or `<Plugin>Hook` for a hook | `ProfileModule`, `ZMenuHook` |
| the settings | `<Feature>Settings` | `ScoreboardSettings` |
| the repository | `<Feature>Repository` | `ProfileRepository` |
| an exception | `<Reason>Exception` | `ScoreboardUnavailableException` |
| a subcommand | `<Word>Command`, after the word typed after `/foliate`: `/foliate speed` is `SpeedCommand`, and what the command does typed alone (see [Commands](Commands#the-command-typed-alone)) is `<Feature>Command`, `FlyCommand` | `ProfileCommand`, `MenuCommand` |
| a listener | `<Topic>Listener` | `ScoreboardListener` |
| a domain class | a noun for what it holds, never a `Manager`, `Utils` or `Helper` | `Scoreboards`, `PlayerProfile` |

The words typed after `/foliate` are shared by every feature, and so are the `command.<word>.` messages and the `foliate.command.<word>` permission nodes that follow them: pick a word that another feature will not want.

### Resources

The resources follow the feature's name too:

- its migrations: `migrations/<feature>/NNN_<what>.sql`, such as `migrations/profile/001_create_profiles.sql`;
- in `messages.yml`, its messages under `<feature>.` (`zmenu.unknown`), and those of its subcommands under `command.<word>.` (`command.menu.player-required`);
- in `config.yml`, its section `<feature>:`;
- its permission nodes: `foliate.command.<word>` for a subcommand, with `.others` to act on another player (`foliate.command.profile.others`), and `foliate.<feature>.<what>` for anything else.

Tests mirror the package of the class they test: `ProfileCommandTest` is in `modules/profile/command`, `ProfileRepositoryTest` in `modules/profile/storage`. A feature's check on a real server is `<Feature>Check`, in the feature's own package of the server test's source set (see [Testing](Testing)).

### Public, but private to the feature

Java has no visibility between a package and the packages below it: for `ProfileModule` to create a `ProfileCommand` from `modules/profile/command`, the class and its constructor have to be public. Here, public only means "reachable by the feature's own package". It does not make the class part of an API, and `ArchitectureTest` holds that line: outside a feature, only the feature's own package is used (its entry point and its settings, which `FoliatePlugin` and `PluginConfig` need), and nothing but that package, and classes of the same role, depends on its commands and listeners.

So a subcommand or a listener does not reach into the module. It receives what it needs through its constructor, ideally a function rather than the module itself: `ProfileCommand` takes a `Function<UUID, Optional<PlayerProfile>>`, which `ProfileModule` gives as `this::find`, and `MenuCommand` a `BiConsumer<Player, String>` that opens a menu, which `ZMenuHook` gives as `this::open`. Package-private is still the tool inside the feature's own package: `ScoreboardModule#hasBoard` exists for the server test's check, which lives in that package.

## It is enforced

`ArchitectureTest` checks the plugin's compiled classes with [ArchUnit](https://www.archunit.org/): a layered architecture (the composition root, then `core`, `contracts`, and the modules, hooks and commands), and slices within `modules` and `hooks` that must not depend on each other. It fails, naming the class, the line and the dependency, when a part reaches for something it may not depend on: `core` for `contracts` or a feature, a feature for another feature, anything for the composition root. Being on the bytecode, it sees every real dependency (a type, a method, a lambda) and no mention in a comment; a `static final` constant, which javac copies into the class that uses it and so leaves no trace there, is caught by checking the imports of the sources against the same rules. A rule that nobody checks erodes, so a change that breaks the layout does not pass the build. The server test's source set is left out of the rule, since it tests everything.

It checks the layout of each feature as well:

- a feature has no subpackage but `command`, `listener` and `storage`, and nothing below them;
- outside a feature, only the feature's own package is used;
- nothing depends on a feature's commands and listeners but the feature's own package and classes of the same role;
- every subcommand is named `*Command`, and a feature's subcommands live in its `command` package; a feature's listeners are named `*Listener` and live in its `listener` package;
- every feature has exactly one entry point, a `Module` in its own package, named after the package whatever the case: `ProfileModule` for `profile`, `ZMenuHook` for `zmenu`.

A new role is not created by making a folder: it is added to `ROLES` in `ArchitectureTest` on purpose, and to this page.

## Why this shape

- A reader can tell from a package name whether it is infrastructure or a feature.
- Removing or replacing a feature does not touch `core`, and a bug in one feature cannot reach another.
- `core` can be read, tested and reused without knowing what this plugin does: its tests use settings classes of their own.
