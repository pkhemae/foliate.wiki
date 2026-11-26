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

A feature is a module (`modules/<feature>`) or a hook (`hooks/<plugin>`). Whatever its size, every feature is laid out the same way, and grows the same way, so that someone who has read one knows where to look in all the others. It grows by the parts of its domain, as plugins that stay tidy over the years do, never by kinds of code:

```
modules/elytra/
├── ElytraModule.java        the entry point: wiring only
├── ElytraSettings.java      its section of config.yml, when it has one
├── ElytraPlaceholders.java  its placeholders, when it has some
├── Kit.java, Restorations.java, Workshop.java   what the whole feature shares, or ties its concepts together
├── command/                 roles: one class per subcommand…
├── listener/                       …per listener…
├── storage/                        …and per repository
├── course/                  concepts: Course, Courses, Ring, RingBlocks
├── editor/                            Editors, Tool
└── race/                              ElytraGame, Race, Racer, Records
```

A class that uses several concepts sits above them, in the feature's own package. `Workshop` edits courses, but checks the race and the edit mode first: in `course`, it would make `course` and `editor` use each other in a circle, which the test refuses.

- **The feature's own package** holds the entry point, the settings, the placeholders, and what the whole feature shares. The entry point builds the feature, follows `enable`, `reload` and `disable`, offers the subcommands and lists the `MIGRATIONS`, and holds no logic. The scoreboard is the example: `ScoreboardModule` only wires, and the boards (showing, hiding, drawing, the `running` flag) are `Scoreboards`.
- **Roles** are `command`, `listener` and `storage`, and only those, each made when it gets a class:
  - `command/` holds the subcommands, one class each (see [Commands](Commands));
  - `listener/` holds the listeners. A listener turns an event into a call on the domain and does nothing else: `ScoreboardListener` calls `Scoreboards#show` on a join and `Scoreboards#hide` on a quit;
  - `storage/` holds the repositories, and whatever only the SQL needs (see [Storage and player data](Storage-and-player-data)).

  Every subcommand of the feature is in `command/`, whichever part of the feature it serves, and so on.
- **Concepts** are the other subpackages, each named after a part of the domain: the courses of a race, its edit mode, the race itself, the round of a game, the buttons of a menu.
  - **When to make one:** when the feature's own package would pass 10 classes, or as soon as a few classes clearly make one part.
  - **Its name:** one lowercase noun, singular: `course`, `editor`, `race`, `round`, `session`, `button`. It is never a kind of code: no `util`, `helper`, `manager`, `model`, `data`, `service`, `impl`, `common`, `shared`, `config`, `repository`… The test lists them all.
  - **What it holds:** a value and the code that works on it, side by side. Not records in one package and their logic in another.

Three rules keep the tree readable:

- **One level.** Nothing goes below a role or a concept. A concept past 15 classes is two concepts; a feature that needs a deeper tree is two features, which talk through `contracts`.
- **Concepts are layered.** When `race` uses `course`, `course` does not use `race`, directly or through another concept. The feature's own package and its roles may use any concept; a concept may use the feature's own package and `storage`, never its commands or listeners.
- **Shared code is never copied.** What two features share goes in `core` if it knows nothing of either: finding a player by name, running work on a player's thread, `RefusedException` to refuse with a message. It goes in `contracts` if one feature offers it to the other.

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
| a domain class | a noun for what it holds, never a `Manager`, `Utils` or `Helper`; the plural for the collection of a value | `Scoreboards`, `PlayerProfile` |
| the placeholders | `<Feature>Placeholders` | |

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

- a feature's subpackages are its roles (`command`, `listener`, `storage`) and its concepts, one level deep, a concept being one lowercase word that is not a kind of code;
- the feature's own package holds 10 classes at most and a concept 15 (roles have no limit);
- the concepts of a feature never use each other in a circle, in the bytecode or through the imports;
- outside a feature, only the feature's own package is used;
- nothing depends on a feature's commands and listeners but the feature's own package and classes of the same role;
- every subcommand is named `*Command`, and a feature's subcommands live in its `command` package; a feature's listeners are named `*Listener` and live in its `listener` package;
- every feature has exactly one entry point, a `Module` in its own package, named after the package whatever the case: `ProfileModule` for `profile`, `ZMenuHook` for `zmenu`.

A new role is not created by making a folder: it is added to `ROLES` in `ArchitectureTest` on purpose, and to this page. A name that turns out to be a kind of code rather than a part of the domain joins `NOT_CONCEPTS`.

## Why this shape

- A reader can tell from a package name whether it is infrastructure or a feature.
- Removing or replacing a feature does not touch `core`, and a bug in one feature cannot reach another.
- `core` can be read, tested and reused without knowing what this plugin does: its tests use settings classes of their own.
