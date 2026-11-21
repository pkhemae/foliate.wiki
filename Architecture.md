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
2. **A feature never depends on another feature.** `modules/scoreboard` does not import `modules/profile`. Infrastructure that two features both need belongs in `core`. When a feature needs only to *use* (or to change one value of) what another one keeps, `contracts` holds a narrow interface that the other feature implements, such as a `Wallet` an economy module would offer: the one who needs it never imports the one who implements it. A subcommand of a feature is not another feature: it lives in the feature's package and needs no contract.
3. **A contract is not infrastructure.** A contract such as a `Wallet` that an economy module offers is about a feature of this plugin, so it does not belong in `core`, which must stay reusable without knowing what the plugin does. That is why `contracts` is a layer of its own: it may name the plugin's features, `core` may not. It is not a public API for other plugins either: these are internal seams between the parts of this one, free to change with them.
4. **A module owns its settings.** Its settings class lives in its package and the module receives a supplier of it, so it never sees the rest of the configuration. See [Configuration](Configuration).
5. **Only the composition root wires things.** Dependencies are passed through constructors, in `FoliatePlugin#start`, which is the one place that shows what depends on what. There are no static singletons and no injection framework.

A feature is therefore a package (its subcommands included) plus one line in `FoliatePlugin` and one field in `PluginConfig`, plus its contract in `contracts` when other features use it. Deleting it is described in [Making it yours](Making-it-yours); adding one in [Modules](Modules) and [Optional integrations](Optional-integrations).

## It is enforced

`ArchitectureTest` checks the plugin's compiled classes with [ArchUnit](https://www.archunit.org/): a layered architecture (the composition root, then `core`, `contracts`, and the modules, hooks and commands), and slices within `modules` and `hooks` that must not depend on each other. It fails, naming the class, the line and the dependency, when a part reaches for something it may not depend on: `core` for `contracts` or a feature, a feature for another feature, anything for the composition root. Being on the bytecode, it sees every real dependency (an import, a constant, a lambda) and no mention in a comment. A rule that nobody checks erodes, so a change that breaks the layout does not pass the build. The server test's source set is left out of the rule, since it tests everything.

## Why this shape

- A reader can tell from a package name whether it is infrastructure or a feature.
- Removing or replacing a feature does not touch `core`, and a bug in one feature cannot reach another.
- `core` can be read, tested and reused without knowing what this plugin does: its tests use settings classes of their own.
