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
4. **A module owns its settings.** Its settings class lives in its `config` package and the module receives a supplier of it, so it never sees the rest of the configuration. See [Configuration](Configuration).
5. **Only the composition root wires things.** Dependencies are passed through constructors, in `FoliatePlugin#start`, which is the one place that shows what depends on what. There are no static singletons and no injection framework.

A feature is therefore a package (its roles and its concepts included, laid out as below) plus one line in `FoliatePlugin` and one field in `PluginConfig`, plus its contract in `contracts` when other features use it. Deleting it is described in [Making it yours](Making-it-yours); adding one in [Modules](Modules) and [Optional integrations](Optional-integrations).

## Laying out a feature

A feature is a module (`modules/<feature>`) or a hook (`hooks/<plugin>`). Whatever its size, every feature is laid out the same way, and grows the same way, so that someone who has read one knows where to look in all the others. It grows by the parts of its domain, as plugins that stay tidy over the years do, never by kinds of code:

```
modules/<feature>/           (or hooks/<plugin>/)
├── <Feature>Module.java     the entry point (<Plugin>Hook for a hook), alone here: wiring only
├── command/                 roles: one class per subcommand…
├── listener/                       …per listener…
├── placeholder/                    …its <Feature>Placeholders…
├── config/                         …its <Feature>Settings…
├── storage/                        …and its repositories
└── <concept>/               concepts: the domain, one package per part of it
```

- **The feature's own package** holds the entry point and nothing else, its nested types aside (`ScoreboardModule.SupportCheck`). The entry point builds the feature, follows `enable`, `reload` and `disable`, offers the subcommands through `SubcommandProvider` and lists the `MIGRATIONS`, and holds no logic. It is where a reader starts, not a heap: everything else goes to a role or a concept.
- **Roles** are `command`, `listener`, `placeholder`, `config` and `storage`, and only those, each made when it gets a class:
  - `command/` holds the subcommands, one class each (see [Commands](Commands));
  - `listener/` holds the listeners. A listener turns an event into a call on the domain and does nothing else: `ScoreboardListener` calls `Scoreboards#show` on a join and `Scoreboards#hide` on a quit;
  - `placeholder/` holds `<Feature>Placeholders`, which registers the feature's placeholders (see [Placeholders](Placeholders));
  - `config/` holds `<Feature>Settings`, the feature's section of `config.yml`, its sub-sections as nested classes (see [Configuration](Configuration));
  - `storage/` holds the repositories, and whatever only the SQL needs (see [Storage and player data](Storage-and-player-data)).

  Every subcommand of the feature is in `command/`, whichever part of the feature it serves, and so on. Commands, listeners and placeholders are what the server calls into: only the entry point, which creates them, and classes of the same role use them. A concept may use `config` and `storage`.
- **Concepts** are the other subpackages, each named after a part of the domain: the boards of the scoreboard, the menus of the zMenu hook, the courses of a race, the round of a game.
  - **Its name:** one lowercase noun: `board`, `menu`, `player`, `course`, `round`. It is never a kind of code: no `util`, `helper`, `manager`, `model`, `data`, `service`, `impl`, `common`, `shared`, `repository`… The test lists them all.
  - **What it holds:** a value and the code that works on it, side by side. Not records in one package and their logic in another.
  - **Its size:** 15 classes at most. A concept past that is two concepts.

Four rules keep the tree readable:

- **One level.** Nothing goes below a role or a concept. A feature that needs a deeper tree is two features, which talk through `contracts`.
- **Concepts are layered.** When `race` uses `course`, `course` does not use `race`, directly or through another concept. A class that ties several concepts together is a concept above them: a `workshop` that edits courses but checks the race and the edit mode first. In `course`, it would make `course` and `editor` use each other in a circle, which the test refuses. The entry point and its roles may use any concept.
- **Nothing below the entry point uses it.** The entry point builds the roles and the concepts and hands them what they need, through their constructors. A class below that reached back to it would make a circle that the layering of concepts cannot see.
- **Shared code is never copied.** What two features share goes in `core` if it knows nothing of either: finding a player by name, running work on a player's thread, `RefusedException` to refuse with a message. It goes in `contracts` if one feature offers it to the other.

### The template's features

The template's own features follow this layout, whatever their size:

```
modules/profile/
├── ProfileModule.java       the store, its placeholder and its command, wired; MIGRATIONS
├── command/                 ProfileCommand
├── placeholder/             ProfilePlaceholders
├── storage/                 ProfileRepository
└── player/                  PlayerProfile, the value; ProfileLifecycle, what a join and a quit do to it

modules/scoreboard/
├── ScoreboardModule.java    the boards and their listener, wired; SupportCheck, nested
├── config/                  ScoreboardSettings
├── listener/                ScoreboardListener
└── board/                   Scoreboards, ScoreboardDisplay, FastBoardScoreboard, ScoreboardUnavailableException

hooks/zmenu/
├── ZMenuHook.java           Menus and MenuCommand, wired
├── command/                 MenuCommand
└── menu/                    Menus, MenuException
```

`ScoreboardModule` only wires: the boards (showing, hiding, drawing, the `running` flag) are `Scoreboards`, in `board`, with the interface the board library hides behind. `ZMenuHook` creates a `Menus` and passes the lifecycle on to it (`load`, `reload`, `unload`); `Menus` holds the logic: the names of the menus in `MENUS`, loading them into zMenu, the reload with its claim and its timeout, opening one for a player. The PlaceholderAPI hook is laid out the same way: `PlaceholderApiHook` alone in its package, `FoliateExpansion` and `PlaceholderApiException` in `hooks/placeholderapi/expansion/`.

### Names

A class's name says which feature it belongs to and what role it has:

| What | Named | In the template |
| --- | --- | --- |
| the package | the feature's name, one lowercase word, which `name()` returns too | `profile`, `scoreboard`, `zmenu` |
| the entry point | `<Feature>Module`, or `<Plugin>Hook` for a hook | `ProfileModule`, `ZMenuHook` |
| the settings | `<Feature>Settings`, in `config/` | `ScoreboardSettings` |
| the placeholders | `<Feature>Placeholders`, in `placeholder/` | `ProfilePlaceholders` |
| the repository | `<Feature>Repository` | `ProfileRepository` |
| an exception | `<Reason>Exception` | `ScoreboardUnavailableException`, `MenuException` |
| a subcommand | `<Word>Command`, after the word typed after `/foliate`: `/foliate speed` is `SpeedCommand`, and what the command does typed alone (see [Commands](Commands#the-command-typed-alone)) is `<Feature>Command`, `FlyCommand` | `ProfileCommand`, `MenuCommand` |
| a listener | `<Topic>Listener` | `ScoreboardListener` |
| a domain class | a noun for what it holds, never a `Manager`, `Utils` or `Helper`; the plural for the collection of a value | `Scoreboards`, `PlayerProfile`, `Menus` |

The words typed after `/foliate` are shared by every feature, and so are the `command.<word>.` messages and the `foliate.command.<word>` permission nodes that follow them: pick a word that another feature will not want.

### Resources

The resources follow the feature's name too:

- its migrations: `migrations/<feature>/NNN_<what>.sql`, such as `migrations/profile/001_create_profiles.sql`;
- in `messages.yml`, its messages under `<feature>.` (`zmenu.unknown`), and those of its subcommands under `command.<word>.` (`command.menu.player-required`);
- in `config.yml`, its section `<feature>:`;
- in the data folder, its files under `<feature>/`; a hook keeps what its plugin reads where that plugin looks, as zMenu's menus are in `inventories/`;
- its permission nodes: `foliate.command.<word>` for a subcommand, with `.others` to act on another player (`foliate.command.profile.others`), and `foliate.<feature>.<what>` for anything else. A node is a `PERMISSION` constant next to the subcommand that checks it, declared in `build.gradle.kts`.

Tests mirror the package of the class they test: `ProfileCommandTest` is in `modules/profile/command`, `ProfileRepositoryTest` in `modules/profile/storage`, `MenusTest` in `hooks/zmenu/menu`. A feature's check on a real server is `<Feature>Check`, in the feature's own package of the server test's source set, so that it reaches the entry point's package-private accessors (see [Testing](Testing)).

### Public, but private to the feature

Java has no visibility between a package and the packages below it: for `ProfileModule` to create a `ProfileCommand` from `modules/profile/command`, the class and its constructor have to be public. Here, public only means "reachable by the feature's own package". It does not make the class part of an API, and `ArchitectureTest` holds that line: outside a feature, only its entry point and its `config` package are used (which `FoliatePlugin` and `PluginConfig` need), and nothing but the entry point, and classes of the same role, depends on its commands, listeners and placeholders.

So nothing below the entry point reaches into it. A subcommand, a listener, a placeholder or a concept receives what it needs through its constructor, ideally a function rather than an object: `ProfileCommand` and `ProfilePlaceholders` take a `Function<UUID, Optional<PlayerProfile>>`, which `ProfileModule` gives as `this::find`, and `MenuCommand` a `BiConsumer<Player, String>` that opens a menu, which `ZMenuHook` gives as `menus::open`. Package-private is still the tool inside the feature's own package: `ScoreboardModule#hasBoard` exists for the server test's check, which lives in that package, and asks `Scoreboards`.

## It is enforced

`ArchitectureTest` checks the plugin's compiled classes with [ArchUnit](https://www.archunit.org/): a layered architecture (the composition root, then `core`, `contracts`, and the modules, hooks and commands), and slices within `modules` and `hooks` that must not depend on each other. It fails, naming the class, the line and the dependency, when a part reaches for something it may not depend on: `core` for `contracts` or a feature, a feature for another feature, anything for the composition root. Being on the bytecode, it sees every real dependency (a type, a method, a lambda) and no mention in a comment; a `static final` constant, which javac copies into the class that uses it and so leaves no trace there, is caught by checking the imports of the sources against the same rules. A rule that nobody checks erodes, so a change that breaks the layout does not pass the build. The server test's source set is left out of the rule, since it tests everything.

It checks the layout of each feature as well:

- a feature's subpackages are its roles (`command`, `listener`, `placeholder`, `config`, `storage`) and its concepts, one level deep, a concept being one lowercase word that is not a kind of code;
- every feature has exactly one entry point, a `Module` in its own package, named after the package whatever the case: `ProfileModule` for `profile`, `ZMenuHook` for `zmenu`;
- the feature's own package holds that entry point alone, with its nested types, and a concept holds 15 classes at most (roles have no limit);
- every subcommand is named `*Command`, and a feature's subcommands live in its `command` package; a feature's listeners are named `*Listener` and live in its `listener` package; its `config` package holds only `*Settings` and its `placeholder` package only `*Placeholders`, and a class with either name lives in that package;
- outside a feature, only its entry point and its `config` package are used;
- nothing depends on a feature's commands, listeners and placeholders but its entry point and classes of the same role;
- nothing below a feature's own package uses its entry point, in the bytecode or through the imports;
- the concepts of a feature never use each other in a circle, in the bytecode or through the imports.

A new role is not created by making a folder: it is added to `ROLES` in `ArchitectureTest` on purpose, and to this page. A name that turns out to be a kind of code rather than a part of the domain joins `NOT_CONCEPTS`.

## Why this shape

- A reader can tell from a package name whether it is infrastructure or a feature.
- Removing or replacing a feature does not touch `core`, and a bug in one feature cannot reach another.
- `core` can be read, tested and reused without knowing what this plugin does: its tests use settings classes of their own.
